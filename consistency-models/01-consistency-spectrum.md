# 01. 일관성 스펙트럼 — UI·DB·분산이 같은 축 위에 있다

> **Chapter 5의 시작.** Chapter 4에서 "Compose Snapshot ≅ InnoDB MVCC"라는 동형성을 증명했다. 이제 그 일관성 개념을 **분산 시스템까지** 확장한다. 같은 축 위에서 UI tearing 방지, DB 격리 수준, 분산 일관성 모델이 서로 어떻게 대응되는지를 본다.

---

## 🎯 핵심 질문

1. "일관성(consistency)"이라는 단어는 UI·DB·분산에서 같은 뜻인가, 다른 뜻인가?
2. Linearizability, Sequential, Causal, Eventual은 어떻게 다르고, 각각 어떤 보장을 주는가?
3. DB의 격리 수준(READ COMMITTED, REPEATABLE READ, SERIALIZABLE)은 이 스펙트럼의 어디에 위치하는가?
4. UI의 "tearing 없는 렌더"는 어떤 일관성 모델에 해당하는가?
5. CAP 정리는 왜 이 스펙트럼의 끝점을 강제하는가?

---

## 🔍 왜 이게 존재하는가

상태가 여러 곳에 존재하는 순간 — 메모리 캐시와 서버, 마스터와 레플리카, 두 사용자의 디바이스, 한 컴포저블의 두 reader — "**누가 무엇을 언제 보는가**"라는 질문이 생긴다.

답은 하나가 아니다. *얼마나 강하게 보장하느냐*에 따라 시스템의 **응답 속도, 가용성, 구현 비용**이 모두 달라진다. 강한 보장은 비싸고, 약한 보장은 빠르지만 사용자가 혼란을 느낀다. 그래서 시스템 설계자는 **일관성 스펙트럼**의 어느 점을 선택할지 결정해야 한다.

놀라운 점은 이 스펙트럼이 **UI·DB·분산에서 같은 모양**이라는 것이다. React가 `useSyncExternalStore`로 tearing을 막는 이유와, PostgreSQL이 `SERIALIZABLE`을 제공하는 이유와, Spanner가 TrueTime으로 linearizability를 보장하는 이유는 — 전부 같은 축의 같은 점이다.

> 깊은 이론은 [`distributed-systems-theory-deep-dive`](../../distributed-systems-theory-deep-dive/) 레포에 위임한다. 이 챕터는 **연결**에 집중한다.

---

## 😱 잘못된 이해 (Before)

### 오해 1: "일관성은 켜고 끄는 스위치다"

> "DB는 ACID라서 일관적이고, NoSQL은 일관적이지 않다."

틀렸다. 일관성은 이분법이 아니라 **스펙트럼**이다. PostgreSQL도 기본값이 `READ COMMITTED`인데, 이건 **REPEATABLE READ보다 약하다**. DynamoDB도 옵션으로 strong read를 줄 수 있다. 같은 DB도 트랜잭션마다 다른 일관성을 선택할 수 있다.

### 오해 2: "UI는 일관성과 무관하다"

> "일관성은 백엔드 얘기지, 화면에는 그냥 데이터를 그리면 된다."

틀렸다. 한 화면 안에서 두 컴포넌트가 *서로 다른 버전의 상태*를 보면, 그게 바로 **UI tearing**이다. React 18이 `useSyncExternalStore`를 도입한 이유, Compose가 `Snapshot`이라는 개념을 만든 이유는 — 분산 DB가 격리 수준을 정의하는 이유와 정확히 같다.

### 오해 3: "CAP 정리는 NoSQL 광고 슬로건이다"

> "CAP은 그냥 '셋 중 둘만 골라라'는 유행어 아닌가?"

CAP은 *네트워크 분할 상황에서* 일관성(C)과 가용성(A) 중 하나를 포기해야 한다는 정리다. UI에도 똑같이 적용된다 — 네트워크가 끊겼을 때 "오프라인 편집 허용(AP)"이냐 "에러 표시(CP)"냐의 선택. local-first UI는 명시적으로 AP를 고른 결과다.

---

## ✨ 올바른 이해 (After)

일관성은 **"여러 reader가 보는 상태가 얼마나 같은 시점인가"** 의 척도다. 강한 쪽 끝에는 *모든 reader가 같은 전역 순서를 본다*는 **Linearizability**가 있고, 약한 쪽 끝에는 *언젠가 수렴하기만 하면 된다*는 **Eventual Consistency**가 있다.

같은 축의 다른 표현이:

- **UI**: tearing 없이 한 프레임 전체가 같은 상태 스냅샷 → 강한 쪽
- **DB**: `SERIALIZABLE` 트랜잭션 → 강한 쪽
- **분산**: 단일 마스터 + 동기 복제 → 강한 쪽

그리고 약한 쪽으로 가면:

- **UI**: 캐시 먼저 보여주고 서버 데이터로 나중에 교체 → 약한 쪽
- **DB**: 비동기 복제, eventual read → 약한 쪽
- **분산**: DynamoDB eventual read, CRDT 기반 시스템 → 약한 쪽

**같은 스펙트럼, 다른 도메인.** 이걸 알면 React Query의 `staleTime` 옵션과 MySQL의 `read_replica_lag` 처리가 *같은 문제*임을 알게 된다.

---

## 🔬 내부 동작 원리 — 동형 매핑

### 스펙트럼의 네 점

```
강함 ────────────────────────────────────────── 약함
 │                                                │
 Linearizable   Sequential   Causal   Eventual
 (실시간 순서)   (어떤 전역    (인과     (수렴만
                  순서 존재)    관계만     보장)
                              유지)
```

#### Linearizability (선형성)
모든 연산이 *실제 발생 시각*에 따른 전역 순서가 있고, 모든 reader가 그 순서를 본다. "강한 일관성"의 끝.
- 분산: Spanner, etcd, ZooKeeper
- DB: SERIALIZABLE + 동기 복제
- UI: `useSyncExternalStore` + 단일 스토어

#### Sequential Consistency (순차 일관성)
어떤 전역 순서가 존재하고 모든 노드가 그걸 보지만, 그 순서가 실제 시각과 일치할 필요는 없다.
- 분산: 단일 마스터 + 비동기 복제(마스터 기준)
- UI: 단일 Redux store에서 dispatch 순서

#### Causal Consistency (인과 일관성)
"A가 B의 원인"인 경우에만 모든 reader가 A→B 순서로 본다. 인과관계 없는 연산은 순서 자유.
- 분산: COPS, Eiger 같은 시스템
- UI: 좋아요 → 알림처럼 인과적인 흐름은 보장, 무관한 두 위젯은 독립

#### Eventual Consistency (최종 일관성)
"언젠가는 모두 같은 값으로 수렴한다." 그 사이에는 어떤 일이든 일어날 수 있다.
- 분산: DynamoDB(default), Cassandra
- UI: SWR `stale-while-revalidate`, local-first CRDT

### UI ↔ DB ↔ 분산 매핑표

| 일관성 모델 | UI에서의 모습 | DB 격리 수준 | 분산 시스템 |
|---|---|---|---|
| Linearizable | `useSyncExternalStore`, Compose Snapshot 내부 | SERIALIZABLE + 동기 복제 | Spanner, etcd |
| Sequential | 단일 store 기반 Redux | SERIALIZABLE (단일 노드) | 단일 마스터 |
| Snapshot Isolation | Compose snapshot 읽기 | REPEATABLE READ / Snapshot | MVCC 기반 시스템 |
| Read Committed | "확정된 값만 표시" 패턴 | READ COMMITTED | — |
| Causal | 낙관적 업데이트 + 인과 추적 | — | COPS, Eiger |
| Eventual | SWR, local-first, CRDT UI | 비동기 read replica | DynamoDB, Cassandra |

### CAP 정리 짧게

네트워크 분할(P)이 발생하면 — 그리고 분산 시스템에서 분할은 *반드시* 일어난다 — 다음 둘 중 하나를 골라야 한다:
- **CP**: 일관성을 지키기 위해 응답 거부 (etcd, ZooKeeper)
- **AP**: 일관성을 양보하고 응답 계속 (DynamoDB, Cassandra)

**UI에도 똑같이 적용된다.** 네트워크가 끊긴 모바일 앱에서:
- CP 선택: 오프라인이면 화면을 막거나 에러 표시
- AP 선택: 오프라인에서도 편집 허용, 나중에 sync

Figma·Linear·Notion이 AP를 택했고, 은행 앱은 보통 CP를 택한다.

---

## 💻 실험으로 확인하기

### UI 쪽: tearing 재현

```js
// React 17 이전 패턴 — 외부 store를 잘못 구독하면 tearing 발생
let externalCounter = 0;
const listeners = new Set();

function increment() {
  externalCounter++;
  listeners.forEach((l) => l());
}

// 잘못된 구독: 동시성 모드에서 두 컴포넌트가 서로 다른 값을 볼 수 있음
function useBadCounter() {
  const [, setTick] = useState(0);
  useEffect(() => {
    const l = () => setTick((t) => t + 1);
    listeners.add(l);
    return () => listeners.delete(l);
  }, []);
  return externalCounter; // 렌더 중 직접 읽음 — tearing 위험
}

// 올바른 구독: linearizable 한 스냅샷 보장
function useGoodCounter() {
  return useSyncExternalStore(
    (cb) => { listeners.add(cb); return () => listeners.delete(cb); },
    () => externalCounter
  );
}
```

`useSyncExternalStore`는 React가 한 렌더 패스 안에서 *같은 값*을 모든 reader에게 강제로 보여준다. 이게 UI에서의 linearizability다.

### DB 쪽: 격리 수준 비교

```sql
-- 트랜잭션 A
BEGIN;
SELECT balance FROM accounts WHERE id = 1; -- 결과: 100
-- (이 시점에 다른 트랜잭션이 balance를 150으로 변경 후 커밋)
SELECT balance FROM accounts WHERE id = 1; -- ?
COMMIT;
```

- `READ COMMITTED` (PostgreSQL 기본): 두 번째 SELECT는 150을 본다. *non-repeatable read*.
- `REPEATABLE READ` (MySQL InnoDB 기본): 두 번째 SELECT도 100을 본다. 트랜잭션 시작 스냅샷 유지.
- `SERIALIZABLE`: 동시에 실행된 트랜잭션이 직렬 순서로 실행된 것과 같은 결과만 허용.

Compose의 `Snapshot.takeSnapshot { ... }`은 정확히 `REPEATABLE READ`와 같은 보장을 *UI 안*에서 제공한다.

---

## 📊 측정/비교

| 축 | Linearizable | Snapshot | Causal | Eventual |
|---|---|---|---|---|
| 보장 강도 | 최강 | 강 | 중 | 약 |
| 가용성 | 낮음 | 중 | 중 | 높음 |
| 지연 | 높음 (합의 비용) | 중 | 중 | 낮음 |
| 구현 복잡도 | 매우 높음 | 높음 | 매우 높음 | 낮음 |
| UI 비유 | 단일 store + sync | Compose snapshot | 낙관적 + 인과 추적 | SWR / CRDT |
| DB 예 | Spanner | InnoDB MVCC | — | DynamoDB |
| 네트워크 분할 시 | 거부 (CP) | 거부 (CP) | 부분 동작 | 계속 동작 (AP) |

---

## 🤔 트레이드오프

**강한 일관성을 택할 때 잃는 것:**
- *지연*: 모든 reader가 같은 값을 보려면 writer가 모든 곳에 전파될 때까지 기다려야 한다.
- *가용성*: 합의가 안 되면 응답 못 한다.
- *확장성*: 단일 마스터 또는 합의 그룹이 병목이 된다.

**약한 일관성을 택할 때 잃는 것:**
- *프로그래머의 정신건강*: "이 값이 진짜 최신인가?"라는 의심을 매번 해야 한다.
- *사용자 혼란*: 좋아요를 눌렀는데 다른 탭에서는 아직 안 눌린 상태일 수 있다.
- *충돌 해결 복잡도*: 두 동시 수정이 발생했을 때 누가 이기는가?

**현실의 답: 도메인마다 다른 점을 고른다.** 결제는 linearizable, 게시글 조회수는 eventual, 협업 편집은 causal+CRDT.

---

## 📌 핵심 정리

- 일관성은 스위치가 아니라 **스펙트럼**이다.
- 같은 스펙트럼이 UI·DB·분산에서 **같은 모양**으로 나타난다.
- 강한 쪽은 안전하지만 비싸고, 약한 쪽은 빠르지만 복잡하다.
- CAP 정리는 분할 상황에서의 *선택 강제*다 — UI에도 동일하게 적용된다.

**다음 문서 예고:** 02에서는 *UI에서의 일관성*을 깊이 본다. "단일 진실 원천(SSOT)"이 왜 강한 일관성과 같은 말인지, `useSyncExternalStore`와 Compose snapshot이 정확히 어떤 보장을 주는지를 파고든다.

---

## 🤔 생각해볼 문제

**Q1.** "이 시스템은 강한 일관성을 제공한다"는 마케팅 문구를 만났을 때, 무엇을 확인해야 신뢰할 수 있는가?

<details>
<summary>💡 해설</summary>

세 가지를 봐야 한다. (1) *어떤 종류*의 강한 일관성인가 — linearizable인가 sequential인가 snapshot인가. (2) *어떤 조건*에서 보장되는가 — 같은 리전 안에서만? 모든 read에? 아니면 특정 옵션 켰을 때만? (3) *네트워크 분할 시* 어떻게 행동하는가 — CP인가 AP인가. "강한 일관성"이라고만 적힌 문구는 보통 sequential 정도이고, 종종 비동기 복제 슬레이브는 예외다.

</details>

**Q2.** React `useState`로만 만든 카운터는 어떤 일관성 모델에 해당하는가? 한 컴포넌트 안에서, 그리고 부모-자식 사이에서.

<details>
<summary>💡 해설</summary>

한 컴포넌트 안에서는 *linearizable*이다 — `setState` 후 다음 렌더는 그 값을 본다. 부모-자식 사이에서도 React가 단일 reconciliation pass에서 같은 상태 스냅샷을 전달하므로 linearizable. 하지만 *외부 store*(전역 변수, 다른 라이브러리)를 끼면 보장이 깨진다. 이게 `useSyncExternalStore`가 등장한 이유다.

</details>

**Q3.** DynamoDB는 기본 read가 eventual인데, 왜 그렇게 설계했을까? 만약 모두 strong read로 강제하면 무엇이 문제인가?

<details>
<summary>💡 해설</summary>

DynamoDB는 *수평 확장*과 *가용성*을 우선한다. Strong read는 (1) 같은 파티션의 모든 레플리카에 합의 같은 조율이 필요하고, (2) 그래서 지연이 2배 이상 늘고, (3) 읽기 단가가 비싸지고(실제로 strong read는 eventual의 2배 비용), (4) 네트워크 분할 시 응답 거부해야 한다. 절대다수의 워크로드(피드, 카탈로그, 조회수)는 eventual로 충분하므로 디폴트를 eventual로 둔 것이다. Strong이 필요한 경우만 옵션으로 켠다.

</details>

---

<div align="center">

**[⬅️ 이전 챕터](../snapshot-isomorphism/07-side-by-side.md)** | **[다음: UI의 일관성 ➡️](./02-ui-consistency.md)**

</div>
