# 05. DB와의 연결 — UI tearing과 일관된 읽기는 같은 문제

> 같은 트리에서 두 시점이 섞이는 것 ↔ 같은 트랜잭션에서 두 버전이 섞이는 것. 다른 *이름*, 같은 *형*. 그리고 같은 *해법*.

## 🎯 핵심 질문

1. UI tearing 시나리오와 DB의 non-repeatable read 시나리오를 *문자 그대로* 같다고 말할 수 있는가?
2. `READ UNCOMMITTED`/`READ COMMITTED`/`REPEATABLE READ`는 UI의 어떤 상태에 각각 대응하는가?
3. `useSyncExternalStore`와 `REPEATABLE READ`가 *동형*이라면, 같은 트레이드오프를 공유하는가?
4. 그러면 *해결책 자체*도 동형일까? (다음 챕터의 강력한 예고)
5. UI에는 왜 격리 수준이라는 이름이 없었나 — 그게 *언어의 빈자리*는 아닌가?

## 🔍 왜 이 다리가 필요한가

이 챕터의 1–4는 UI 쪽에서 출발했다. 의존 그래프, 글리치, batch, tearing. 그러나 *모두* 50년 전 DB 사람들이 풀었던 문제다. 그들은 그것을 **격리 수준(isolation level)** 이라 불렀고, **MVCC**라는 메커니즘으로 풀었다.

UI 사람들은 다른 길로 같은 산을 올라왔다. 다른 이름표를 붙였지만 — *글리치*, *tearing*, *consistent rendering*, *snapshot* — 모양은 같다. 이 다리를 명시적으로 놓는 것이 이 레포의 핵심이다. **다음 챕터(스냅샷 동형성 ★)는 다리를 건너 *해결책 자체*가 동형임을 본다.**

## 😱 잘못된 이해 (Before)

**오해 1 — "DB와 UI는 서로 다른 문제 영역이다."**
구조적으로는 같은 *동시성 + 파생 상태 + 일관성* 문제. 영역이 다른 게 아니라 *이름*과 *해결 시점*이 달랐을 뿐.

**오해 2 — "DB는 진짜 격리를 하고, UI는 흉내만 낸다."**
정도의 차이지 종류의 차이가 아니다. Compose Snapshot은 *진짜 MVCC*에 가까운 격리를 한다 — 다음 챕터.

**오해 3 — "이 비교는 그냥 비유다."**
비유가 아니라 *동형(homomorphism)* 이다. 입력·출력·상태 전이 규칙이 일대일로 대응한다.

## ✨ 올바른 이해 (After)

| 추상 개념 | UI 이름 | DB 이름 |
|---|---|---|
| 파생값 | computed / derivedStateOf / body | View / Materialized View |
| 변경 묶음 | batch / runInAction / action | Transaction |
| 부분 노출 | glitch (다이아몬드) | dirty read |
| 시점이 섞임 | tearing | non-repeatable read |
| 한 스냅샷 약속 | useSyncExternalStore | REPEATABLE READ / MVCC read view |
| 원자 격리 | (다음 챕터: Compose Snapshot) | Transaction + MVCC |
| 충돌 시 처리 | 폐기 후 재시도 | rollback / serialization failure |

이 표는 *문장* 단위로 읽어야 한다. "computed는 View와 같다." "tearing은 non-repeatable read와 같다." 다른 두 분야가 *같은 단어*를 안 썼을 뿐.

## 🔬 내부 동작 원리

### 시나리오 — 나란히

#### 시나리오 A: UI tearing

```
시간 →
[render 시작]
  컴포넌트1: store.get() → "balance: 100"
  (yield)
              ◀── 외부 store.set("balance: 200")
  컴포넌트2: store.get() → "balance: 200"
[commit]
화면: 두 컴포넌트가 100/200 → tearing
```

#### 시나리오 B: DB non-repeatable read

```
시간 →
[Txn T2 시작, READ COMMITTED]
  SELECT balance FROM acc WHERE id=1 → 100
  (..다른 일..)
              ◀── Txn T1: UPDATE acc SET balance=200 WHERE id=1; COMMIT
  SELECT balance FROM acc WHERE id=1 → 200
[T2 commit]
T2: 같은 행이 두 값으로 보임 → non-repeatable read
```

**두 시나리오는 같은 그림이다.** "렌더"가 "트랜잭션"이다. "컴포넌트 읽기"가 "SELECT"이다. "외부 store 변경"이 "다른 트랜잭션의 commit"이다.

### 격리 수준 ↔ UI 보호 수준

| 격리 수준 | 무엇을 막는가 | UI 대응 |
|---|---|---|
| READ UNCOMMITTED | (거의 안 막음) | batch 없이 set을 흘림 — *글리치 노출* |
| READ COMMITTED | dirty read | batch 사용 — 끝에서 한 번 공개 |
| REPEATABLE READ | non-repeatable read | `useSyncExternalStore` — 한 렌더에 한 스냅샷 |
| SERIALIZABLE | phantom + 모든 이상 | Compose `withMutableSnapshot` — 충돌 검사 후 apply |

마지막 줄은 *다음 챕터의 ★*이다.

### 해법의 같은 모양

`useSyncExternalStore`(UI)와 `REPEATABLE READ`(DB) 둘 다:

1. 작업 시작 시점에 *일관된 한 버전을 고정*하기로 약속한다.
2. 그 약속이 깨질 가능성을 *감지*한다 (`getSnapshot` 재호출 / 충돌 검사).
3. 깨지면 *재시도* 또는 *오류*로 일관성을 강제한다.

| 단계 | UI | DB |
|---|---|---|
| 1. 시작 | render 진입 | BEGIN |
| 2. 첫 읽기 | getSnapshot() → v1 | SELECT → v1 |
| 3. 외부 변경 | subscribe 콜백 발화 | undo log 갱신 |
| 4. 다음 읽기 | getSnapshot() → v? | SELECT → v1 (고정) |
| 5. commit 전 검증 | 모든 snapshot 비교 | (자연히 일관) |
| 6. 불일치 처리 | render 폐기 + 재시도 | (해당 없음 / SERIALIZABLE에선 abort) |

### 왜 UI에는 *고정* 대신 *재시도*인가

DB는 `BEGIN`이 명시적이고 끝(COMMIT)도 명시적이다. *진짜 격리*를 위한 자원(undo log, read view)을 잡아둘 자연스러운 경계가 있다.

UI 렌더는 *언제나 일어나는* 자동 작업이다. 모든 렌더마다 전체 store의 *스냅샷을 카피*해 두는 건 비용이 크다. 그래서 React는 *옅은 약속 + 변경 시 폐기*로 같은 효과를 *값싸게* 낸다.

**Compose Snapshot은 다른 길을 택했다.** *진짜로 카피해서 격리*한다. 그래서 DB MVCC에 더 가깝다 — 다음 챕터.

## 💻 실험으로 확인하기

### 같은 시나리오를 양쪽에서 재현

#### UI

```jsx
// 외부 카운터
let counter = 0;
const subs = new Set();
const counterStore = {
  get: () => counter,
  inc: () => { counter++; subs.forEach(s => s()); },
  subscribe: (cb) => { subs.add(cb); return () => subs.delete(cb); },
};

function Row({ i }) {
  const v = useSyncExternalStore(counterStore.subscribe, counterStore.get);
  return <li>row {i}: {v}</li>;
}

// startTransition + 큰 리스트 + 다른 setInterval(counterStore.inc, 5)
// 결과: useSyncExternalStore 덕분에 한 commit에는 한 버전만 보임.
//      대신 React가 자주 재렌더한다.
```

#### DB

```sql
-- 세션 2 (관찰자)
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
BEGIN;
SELECT COUNT(*) FROM rows WHERE counter = (SELECT MAX(counter) FROM rows);
-- 100ms 대기
SELECT COUNT(*) FROM rows WHERE counter = (SELECT MAX(counter) FROM rows);
COMMIT;
-- 두 SELECT가 같은 결과를 약속받음 (스냅샷 고정).

-- 격리를 READ COMMITTED로 낮추면 두 결과가 다를 수 있음 → non-repeatable read.
```

격리 수준 한 줄 차이가 UI 한 후크 차이와 *기능적으로 같다*.

### 한 줄 비교로 못 박기

```text
useSyncExternalStore(store.subscribe, store.getSnapshot)
                              ≡
                  SET TRANSACTION ISOLATION LEVEL REPEATABLE READ
```

문법은 다르지만 *약속하는 바*는 같다 — "이 작업 단위 동안 같은 값."

## 📊 측정/비교

| 문제 | UI 이름 | DB 이름 | 막는 도구 (UI) | 막는 도구 (DB) |
|---|---|---|---|---|
| 부분 갱신 노출 | 글리치 | dirty read | computed / 위상 정렬 | READ COMMITTED |
| 중간 묶음 노출 | (이름 없음) | dirty read | batch / runInAction | READ COMMITTED |
| 시점 섞임 | tearing | non-repeatable read | useSyncExternalStore | REPEATABLE READ |
| 존재 행 집합 흔들림 | (이름 없음, 가상화 리스트에서 발생) | phantom read | (3rd-party concurrent stores) | SERIALIZABLE |
| 충돌 시 | (대부분 마지막 쓴 사람 승) | serialization failure | (다음 챕터의 Snapshot) | abort + retry |

빈자리(이름 없음 칸)가 흥미롭다. UI 분야는 *현상은 알지만 이름을 안 붙인* 자리가 있다. DB의 어휘를 빌리면 *논의가 정교해진다*.

## 🤔 트레이드오프

- **고정(snapshot) vs 재시도:** 고정은 메모리/카피 비용, 재시도는 작업 폐기 비용. UI는 재시도가 싸고 DB는 고정이 싸다 (지속성·트랜잭션 경계).
- **격리 수준의 *비용은 실재한다*:** 더 높은 격리는 lock 또는 더 큰 undo. UI에서도 더 강한 일관성은 더 잦은 재렌더로 나타난다.
- **개발자 인지 부하:** UI 사람도 격리 수준을 알면 *세 번째 단계*에 진입한다 — "이건 글리치인가, tearing인가, 아니면 stale 캐시인가?" 분류가 가능해진다.

## 📌 핵심 정리

- UI tearing = DB non-repeatable read.
- `useSyncExternalStore` = `REPEATABLE READ` (MVCC read view) — *동형*.
- batch ↔ 트랜잭션, 글리치 ↔ dirty read, derived state ↔ View — 모두 같은 표의 다른 행.
- 그러면 *해결책 자체*가 동형일 가능성이 매우 높다.

**다음 챕터 예고 ★ →** **스냅샷 동형성**. Compose의 Snapshot 시스템과 InnoDB의 MVCC가 *문자 그대로 같은 구조*임을 본다. 분기, 충돌, apply/commit, 폐기/rollback — 변수 이름을 바꿔도 동작이 같다. 이 챕터까지의 모든 *대응*이 거기서 *한 형태로 수렴*한다.

## 🤔 생각해볼 문제

1. UI 분야에 "phantom read"에 해당하는 명명되지 않은 현상이 있는가? 가상화 리스트나 무한 스크롤에서 본 적 있는가?
2. `useSyncExternalStore`가 `REPEATABLE READ`와 동형이라면, *write skew* 같은 더 미묘한 이상도 UI에 존재할까?
3. 만약 DB가 50년 전에 React 같은 *재시도 모델*을 선택했다면 — 오늘날 OLTP는 어떻게 다를까? 왜 *고정*이 더 좋은 선택이었나?

<details>
<summary>💡 해설</summary>

1. *있다.* 가상화 리스트에서 스크롤 도중 새 항목이 *위*에 추가되면 같은 인덱스가 다른 행을 가리킨다 — "기존 행 집합의 멤버십이 흔들리는" phantom read의 UI 버전. 보통 stable key + 정렬 안정성으로 우회한다.

2. *있다.* 두 컴포넌트가 각자 *일관된* 스냅샷을 봤지만 *상호 일치하지 않는* 결정을 내리는 경우 — 예: 둘 다 "잔액 충분"을 보고 각자 인출 액션을 보냄. UI는 이를 *서버에서* 직렬화해 푼다 (낙관적 업데이트 + 서버 충돌 처리).

3. 재시도 모델은 *작업이 멱등하지 않으면* 위험하다. UPDATE는 멱등이 아니므로 재시도 시 두 번 차감될 수 있다. 또 트랜잭션은 *영속*이라 폐기·재시도가 *비용*이 너무 크다. 고정(MVCC)은 카피 비용이 들지만 *영속 작업의 일관성*을 보장한다. UI는 *작업이 가볍고 재시도 가능*해서 다른 선택지를 골랐다.
</details>

---

<div align="center">

**[⬅️ 이전: UI tearing](./04-ui-tearing.md)** | **[다음 챕터 ★ ➡️](../snapshot-isomorphism/01-snapshot-idea.md)**

</div>
