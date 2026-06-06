# 05. 나란히 — UI 일관성 ↔ DB 격리 ↔ 분산 일관성 한 페이지 정리

> 01~04를 통해 일관성이라는 하나의 축이 UI·DB·분산에서 *같은 모양*으로 반복됨을 봤다. 이 문서는 그 축을 한 표에 정렬하고, 다음 챕터(*같은 과제를 다섯 시스템으로*)로 다리를 놓는다.

---

## 🎯 핵심 질문

1. UI의 강한 일관성, DB의 SERIALIZABLE, 분산의 linearizability는 같은 위치인가?
2. Compose snapshot은 DB의 어느 격리 수준에 대응되는가? 왜 그 위치인가?
3. local-first UI와 DynamoDB의 eventual read는 어떻게 같은 트레이드오프를 공유하는가?
4. 한 시스템 안에서 *데이터마다 다른 일관성*을 두는 게 정당한가?
5. 다음 챕터에서 풀 "동일한 문제를 다섯 시스템으로"라는 과제는 어떤 가치를 가지는가?

---

## 🔍 왜 이게 존재하는가

지금까지 본 모든 것 — `useSyncExternalStore`, Compose Snapshot, MVCC, OCC, CRDT, CAP — 은 결국 두 질문의 답이다:

1. **"여러 reader가 보는 상태는 얼마나 같은가?"** (일관성 강도)
2. **"그 보장을 만들기 위해 무엇을 포기하는가?"** (트레이드오프)

이 두 질문은 *어느 레이어*에서도 같은 모양이다. 그래서 UI 엔지니어가 DB 격리 수준을 이해하면 *훨씬 깊이* React를 다룰 수 있고, DB 엔지니어가 CRDT를 이해하면 *훨씬 다양한* 트랜잭션 모델을 설계할 수 있다. 이 챕터의 마지막은 *그 다리*를 영구적으로 놓는 데 있다.

---

## 😱 잘못된 이해 (Before)

### 오해 1: "UI 일관성과 DB 일관성은 비유적으로만 비슷하다"

> "단어가 같다고 본질이 같진 않다. UI는 화면 일이고 DB는 트랜잭션 일이다."

이 챕터 전체가 *반박이다*. 둘은 *수학적으로 동형*이다. MVCC와 Compose Snapshot은 자료구조까지 같고, OCC와 `onMutate`는 알고리즘까지 같다. "비유"가 아니라 "구현"이다.

### 오해 2: "강한 일관성이 항상 옳다"

> "약한 모델은 임시방편이고, 가능하면 강한 모델로 가야 한다."

틀렸다. 강한 모델은 *비용*을 만든다. 좋아요 카운트를 strong하게 만들면 매 좋아요마다 합의 비용을 치른다. 사용자 누구도 이걸 원하지 않는다. *도메인에 맞는* 일관성을 고르는 게 엔지니어링이다.

### 오해 3: "한 시스템 안에서 일관성 모델은 하나로 통일해야 한다"

대형 시스템에서 *전혀 그렇지 않다*. 같은 앱 안에서 결제는 SERIALIZABLE, 게시글은 snapshot, 좋아요는 eventual, 협업 편집은 CRDT를 동시에 쓴다. 데이터마다 다른 모델을 *명시적으로 분리*하는 게 좋은 아키텍처다.

---

## ✨ 올바른 이해 (After)

세 가지 영역의 일관성 모델은 *같은 스펙트럼의 다른 표현*이다.

```
강함 ─────────────────────────────────────────── 약함

[UI]
useSyncExternalStore   Compose Snapshot   낙관적+인과   SWR / Yjs
+ 단일 store           SwiftUI Transaction  추적 업데이트  CRDT 기반

[DB]
SERIALIZABLE           REPEATABLE READ    READ COMMITTED  eventual
(+ 동기 복제)          Snapshot Isolation                   read replica

[분산]
Linearizability        Sequential         Causal          Eventual
(Spanner, etcd)        (단일 마스터)      (COPS, Eiger)   (DynamoDB)
```

그리고 *같은 축 위에서* 각 도메인이 비슷한 곳에 마커를 찍는다.

---

## 🔬 통합 매핑표

### 핵심 매핑

| 일관성 모델 | UI 구현 | DB 격리 수준 | 분산 시스템 | CAP 위치 |
|---|---|---|---|---|
| **Linearizable (실시간 직렬화)** | `useSyncExternalStore` + 단일 store | SERIALIZABLE + 동기 복제 | Spanner, etcd, ZooKeeper | CP |
| **Sequential (전역 순서 존재)** | 단일 Redux store | SERIALIZABLE (단일 노드) | 단일 마스터 + 비동기 복제(마스터 기준) | CP-ish |
| **Snapshot Isolation** | Compose Snapshot, SwiftUI Transaction | REPEATABLE READ (InnoDB), Snapshot (PostgreSQL) | MVCC 기반 분산 DB | 중간 |
| **Read Committed** | "확정된 응답만 표시" | READ COMMITTED (PG 기본) | 약한 노드 합의 | 중간 |
| **Causal** | 낙관적 업데이트 + 인과 추적 | — (직접 지원 드뭄) | COPS, Eiger | AP-ish |
| **Eventual** | SWR, React Query stale, local-first CRDT | 비동기 read replica | DynamoDB(default), Cassandra | AP |

### "같은 본질"로 환원

세 도메인은 사실 *같은 세 가지 결정*을 한다:

1. **읽기는 어떤 버전을 보는가?** — 가장 최신? 트랜잭션 시작 시점? 아무거나?
2. **쓰기 충돌은 어떻게 해결되는가?** — 직렬화? 마지막 쓰기 승? CRDT merge?
3. **네트워크 분할에서 무엇을 우선하는가?** — 일관성? 가용성?

이 세 결정의 답이 모이면 한 점이 된다. 그 점이 *UI든 DB든 분산이든* 같은 좌표.

### 시각화: 일관성-가용성-지연 3축

```
            가용성 ↑
                │
                │
                │      eventual / local-first / SWR
                │           ●
                │
                │   causal           snapshot
                │      ●                ●
                │                          REPEATABLE READ
                │                              ●
                │                                       SERIALIZABLE
                │                                            ●
                │                                                linearizable
                │                                                     ●
                └────────────────────────────────────────────────────→ 일관성
```

(지연은 화살표를 따라 *반대로* 증가한다 — 일관성을 강하게 할수록 지연이 늘어난다.)

---

## 💻 실험으로 확인하기

### 같은 도메인을 세 가지 일관성으로 구현

**도메인: 좋아요 카운트**

#### A. 강한 일관성 (linearizable)
```jsx
// React: useSyncExternalStore + 서버에 매번 동기 확인
function LikeCount({ id }) {
  return useSyncExternalStore(
    (cb) => subscribeToServer(id, cb),
    () => getServerValue(id) // 매번 서버 라운드트립
  );
}
```
지연: 100ms+. 일관성: 강. 가용성: 오프라인 시 못 봄.

#### B. Snapshot (REPEATABLE READ급)
```jsx
function LikeCount({ id }) {
  // 한 페이지가 머무는 동안에는 같은 값
  const { data } = useQuery(['like', id], () => fetchLike(id), {
    staleTime: Infinity,
  });
  return data;
}
```
지연: 첫 fetch 후 0ms. 일관성: 페이지 머무는 동안 consistent.

#### C. Eventual (CRDT 기반)
```jsx
function LikeCount({ id }) {
  const counter = useYMap('likes', id);
  return counter.get('count'); // 로컬, 백그라운드 sync
}
```
지연: 0ms. 일관성: 결국 수렴.

### DB로 같은 도메인

```sql
-- A. 강한
BEGIN ISOLATION LEVEL SERIALIZABLE;
SELECT count FROM likes WHERE post_id = 42;
COMMIT;

-- B. Snapshot
BEGIN ISOLATION LEVEL REPEATABLE READ;
SELECT count FROM likes WHERE post_id = 42;
COMMIT;

-- C. Eventual (read from replica)
SET TRANSACTION READ ONLY;
SELECT count FROM likes WHERE post_id = 42; -- replica, lag 허용
```

### 분산 시스템으로 같은 도메인

```
A. Spanner: 강하게 일관된 글로벌 카운터 (트랜잭션, TrueTime)
B. PostgreSQL Citus: 샤드 마스터에서 snapshot read
C. Cassandra: 일관성 레벨 ONE으로 read, 빠르고 eventual
```

같은 문제를 세 영역, 각 영역마다 세 강도로 구현. *아키텍처가 거울처럼 반복*되는 것을 본다.

---

## 📊 비교 — 한 표로

### 종합 정리표

| | 강 | 중 | 약 |
|---|---|---|---|
| **UI 메커니즘** | `useSyncExternalStore`, SSOT | Compose Snapshot, Query staleTime | SWR, local-first CRDT |
| **DB 격리** | SERIALIZABLE | REPEATABLE READ / Snapshot | READ COMMITTED / eventual |
| **분산 모델** | Linearizable | Sequential / Causal | Eventual |
| **읽기 지연** | 높음 | 중 | 낮음 |
| **쓰기 지연** | 높음 | 중 | 낮음 |
| **가용성** | 낮음 (CP) | 중 | 높음 (AP) |
| **구현 비용** | 매우 높음 | 높음 | 단순 (도구가 받쳐주면) |
| **적합한 도메인** | 결제, 권한 | 게시글, 카탈로그 | 좋아요, 협업 편집 |

### 같은 시스템 안의 혼합 예시 (대형 SaaS)

| 데이터 | 일관성 | UI 처리 | 저장소 |
|---|---|---|---|
| 결제 | linearizable | 동기 화면, 확인 모달 | SERIALIZABLE PostgreSQL |
| 권한 | snapshot | 로딩 후 캐시 | PostgreSQL replica |
| 게시글 본문 | snapshot | React Query | PostgreSQL primary |
| 좋아요 | eventual | 낙관적 업데이트 | Redis + 비동기 sync |
| 댓글 알림 | causal | 낙관적 + 인과 추적 | Kafka stream |
| 협업 문서 | eventual+CRDT | local-first | Yjs + WebSocket |

*하나의 앱*이 *다양한 일관성*을 동시에 운영한다. 이게 현실이다.

---

## 🤔 트레이드오프

**일관성을 도메인별로 다르게 두는 이점:**
- 비용 최적화: 비싼 보장은 정말 필요한 곳에만.
- 사용자 경험 최적화: "즉각성"과 "정확성"을 데이터별로 분리.
- 확장성: eventual 영역은 거의 무한 확장.

**대가:**
- 멘탈 모델 복잡도: 개발자가 "이 데이터는 어떤 보장이지?"를 매번 알아야.
- 경계의 위험: 강한 영역과 약한 영역이 *섞이면* 약한 쪽으로 침식.
- 디버깅 난도: 버그가 어느 일관성 모델의 문제인지 분리하기 어려움.

**완화책:**
- 코드 레벨에서 *경계 표시*: "이 모듈은 eventual"이라고 명시.
- 타입으로 인코딩: `EventuallyConsistent<T>`처럼.
- 도메인 모델 문서화: 어떤 엔티티가 어떤 보장을 갖는지.

---

## 📌 핵심 정리

- UI·DB·분산의 일관성 모델은 *같은 스펙트럼*에 있는 다른 표현이다.
- 한 좌표는 (일관성, 가용성, 지연) 세 축의 한 점.
- 한 시스템 안에 *여러 좌표*를 두는 게 현실의 답이다.
- 이 챕터를 마치면, 한 도메인에서 배운 일관성 지식이 *다른 도메인에서도 즉시 통용된다*.

---

## 🌉 다리: 다음 챕터로

지금까지 우리는 *같은 일관성 개념이 여러 시스템에서 같은 모양*임을 보았다. 그 다음 자연스러운 질문은:

> **"같은 *과제*를 여러 시스템으로 구현하면, 진짜 같은 모양이 나타나는가?"**

다음 챕터 [**`same-concept-many-impls`**](../same-concept-many-impls/01-task-definition.md)에서는 하나의 구체적 과제를 골라 — 예를 들어 *"카운트 + 협업 + 일관성 보장"* — React/Compose/SwiftUI/PostgreSQL/CRDT 다섯 시스템으로 구현해 본다. 그러면 이 챕터에서 본 매핑이 *실제 코드의 모양*으로 드러난다.

---

## 🤔 생각해볼 문제

**Q1.** "이 데이터는 SERIALIZABLE이 필요하다"고 누가 결정하는가? 제품 매니저? 백엔드 엔지니어? UX 디자이너? 그 책임의 적절한 위치는 어디인가?

<details>
<summary>💡 해설</summary>

답은 *셋 모두*다. 하지만 *순서*가 있다. 먼저 (1) 제품 매니저/UX가 "사용자가 *언제* 정확함을 기대하는가"를 정의 — 결제 화면? 좋아요? (2) 그 기대를 백엔드/프론트 엔지니어가 일관성 모델로 *번역* — "이 데이터는 linearizable, 저 데이터는 eventual". (3) 코드에서 *경계를 강제* — 코드 리뷰, 타입 시스템, 아키텍처 결정 기록(ADR). 가장 흔한 실패: 제품이 "당연히 정확해야지"라고 하고 엔지니어가 *그게 비용을 얼마나 만드는지* 설명 못 함. 그래서 일관성을 *언어로 명시*하는 게 팀의 공용 어휘가 되어야 한다.

</details>

**Q2.** Compose Snapshot이 REPEATABLE READ에 매핑된다고 했는데, 두 가지 다른 점이 있다면 무엇인가?

<details>
<summary>💡 해설</summary>

(1) *시간 범위*가 다르다. DB의 REPEATABLE READ는 `BEGIN`부터 `COMMIT`까지로 사용자가 정의. Compose snapshot은 *한 recomposition pass*로 프레임워크가 정의 — 보통 ms 단위. (2) *충돌 처리*가 다르다. DB는 충돌 시 `SQLException`을 던지고 사용자가 재시도. Compose는 *조용히 다음 pass에서 새 값으로 갱신* — 사용자는 충돌의 존재를 모름. 본질적 알고리즘은 같지만 *경계*와 *사용자 노출*이 다르다.

</details>

**Q3.** "한 앱 안에서 여러 일관성 모델을 혼용하는 것"이 좋은 설계라고 했다. 그런데 어떤 조건이 충족되어야 *나쁜 설계*가 되는가?

<details>
<summary>💡 해설</summary>

(1) 경계가 *문서화되지 않을 때* — 신규 개발자가 어느 데이터가 어떤 보장을 갖는지 알 수 없으면 약한 쪽을 가정해 코드 짜다 깨진다. (2) 약한 영역의 값이 *강한 영역의 invariant 검사에 쓰일 때* — 예: eventual한 좋아요 수를 보고 강한 일관성의 결제 한도를 정하면, 한도 위반이 가능해진다. (3) UX가 어느 영역에 있는지 *사용자에게 일관되지 않을 때* — 한 화면에서 어떤 부분은 즉시 반영되고 다른 부분은 5초 늦는다면 혼란. 핵심: *혼용은 명시적이고 격리되어야* 한다. 의도된 혼용은 강력하고, *암묵적인* 혼용은 재앙이다.

</details>

---

<div align="center">

**[⬅️ 이전: 최종 일관성 UI](./04-eventually-consistent-ui.md)** | **[다음 챕터 ➡️](../same-concept-many-impls/01-task-definition.md)**

</div>
