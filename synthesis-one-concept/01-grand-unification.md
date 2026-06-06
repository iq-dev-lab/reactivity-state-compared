# 01. 대통일 — 의존성 추적 + 일관된 스냅샷

> **한 문장 요약**: UI 프레임워크, 모바일 선언형 UI, 데이터베이스, 분산 시스템은 모두 *의존성 추적*과 *일관된 스냅샷*이라는 두 축으로 환원된다.

---

## 🎯 핵심 질문

> **"React, Vue, SolidJS, Compose, SwiftUI, PostgreSQL, InnoDB, Redis, Spanner — 이들 사이에 진짜로 공통된 무언가가 있는가? 아니면 단지 비유에 불과한가?"**

지금까지 우리는 6개의 챕터를 거쳐 왔습니다. Ch1에서 "신호 → 무효화 → 재계산"이라는 3단계 뼈대를 추출했고, Ch2에서 Push와 Pull이 같은 그래프의 두 순회 방향임을 보았고, Ch3에서 모바일 선언형 UI도 같은 골격을 따른다는 것을 확인했습니다. Ch4가 이 레포의 하이라이트였습니다 — Compose의 Snapshot과 InnoDB의 MVCC는 *놀랍도록 같은 구조*를 가지고 있었습니다. Ch5에서는 그래프·관찰자·반응 스트림이라는 분산 영역까지 같은 추상을 확장했고, Ch6에서는 100줄짜리 미니 반응성 구현으로 본질을 직접 손에 쥐었습니다.

이제 마지막 질문이 남았습니다: **이 모든 것이 정말로 같은 것인가?**

이 문서는 그 통일을 시도합니다. 우리의 주장은 단순합니다: **두 단어로 모든 것을 설명할 수 있다 — 의존성 추적(Dependency Tracking)과 일관된 스냅샷(Consistent Snapshot)**.

---

## 🔍 왜 이게 존재하는가

모든 변화하는 시스템은 두 가지 근본 문제를 풉니다.

**문제 1: "무엇이 무엇에 영향을 주는가?"** — 값 A가 바뀌면 누가 알아야 하나? 직접 의존하는 값 B, B에 의존하는 C, ... 변경을 어디까지, 어떻게 전파할지를 결정해야 합니다. 이것이 *의존성 추적* 문제입니다.

**문제 2: "관찰자는 어떤 시점의 상태를 보는가?"** — 변화가 중간에 일어나는 동안 누군가 읽고 있다면, 그는 무엇을 봐야 할까? 옛 값? 새 값? 부분적으로 섞인 값? 이것이 *일관된 스냅샷* 문제입니다.

이 두 문제는 분리할 수 없습니다. 의존성을 추적해야 *무엇을* 갱신할지 알고, 일관된 스냅샷이 있어야 *언제* 갱신할지 안전하게 정할 수 있습니다. 반대로 스냅샷이 없으면 추적이 무의미하고(읽는 도중 바뀌면?), 추적이 없으면 스냅샷이 비효율적입니다(전체를 매번 복사할 수는 없으니).

이것이 UI에서도, DB에서도, 분산에서도 같은 두 축이 등장하는 이유입니다. **문제가 같기 때문에 해법의 골격도 같습니다.**

---

## 😱 잘못된 이해 (Before)

### 오해 1: "React와 Postgres는 전혀 다른 세계의 것이다"

> *"하나는 브라우저에서 DOM을 그리고, 다른 하나는 디스크에 데이터를 저장한다. 비교할 수 있는 게 없다."*

표면 어휘는 다릅니다 — `useState`와 `BEGIN TRANSACTION`은 같은 단어가 아닙니다. 하지만 본질에서 두 시스템 모두 "*어떤 값이 바뀌었고, 그것이 다른 무엇에 영향을 미치며, 관찰자에게 어떤 시점의 상태를 노출할지*"라는 동일한 결정을 내립니다. 어휘의 다름과 본질의 다름은 다른 차원입니다.

### 오해 2: "비유는 흥미롭지만 실용적 가치는 없다"

> *"Compose Snapshot ≈ MVCC라는 비교는 멋있는 농담이지 엔지니어링 도구는 아니다."*

이것이 바로 이 레포가 반박하려는 오해입니다. *지형도(landscape map)* 가 있으면 새 프레임워크를 만났을 때 학습 시간이 절반으로 줄어듭니다. SolidJS를 처음 봐도 "Signal = fine-grained 추적, batching = 작은 스냅샷"이라 위치시키면 즉시 이해가 시작됩니다. 비유는 *위치시키는 좌표계*입니다.

### 오해 3: "통일은 결국 모든 차이를 지워버린다"

> *"전부 같다고 하면, 각 시스템의 고유한 디자인 결정을 놓치게 된다."*

오히려 반대입니다. 공통 골격을 알아야 *차이가 차이로 보입니다*. SwiftUI의 `@State`와 Compose의 `mutableStateOf`가 둘 다 "관찰 가능한 상자"라는 것을 알기 때문에, *왜 SwiftUI는 구조체 비교에 의존하고 Compose는 명시적 invalidation을 쓰는가*라는 *진짜* 차이가 도드라집니다.

---

## ✨ 올바른 이해 (After)

> **모든 반응성·일관성 시스템은 두 가지 축의 좌표로 표현된다 — 의존성 추적의 *형태*와 일관된 스냅샷의 *강도*. 표면 어휘가 달라도, 두 좌표가 같으면 본질도 같다.**

이 명제를 구체화하면:

1. **의존성 추적(Dependency Tracking)** — "A가 바뀌면 누구에게 알리는가"의 결정.
2. **일관된 스냅샷(Consistent Snapshot)** — "관찰자가 어떤 시점을 보는가"의 결정.

Ch1의 3단계 뼈대(신호 → 무효화 → 재계산)는 *의존성 추적의 절차*이고, Ch4의 스냅샷 동형성은 *일관성 보장의 구조*입니다. 두 축이 함께 모든 챕터의 통찰을 흡수합니다.

---

## 🔬 내부 동작 원리 — 종합 매핑

### 의존성 추적의 5가지 형태

지금까지 살펴본 모든 시스템의 *추적 메커니즘*은 다섯 가지로 분류됩니다.

| 형태 | 어떻게 추적하나 | 대표 시스템 | 정밀도 |
|------|---------------|-------------|--------|
| **Diff (전역 재계산 + 비교)** | 변경 사실을 명시 안 함. 새 상태를 전체 계산 후 이전과 diff | Redux + React render, 초기 jQuery | 가장 거침 |
| **Proxy 기반 자동 추적** | getter/setter 가로채서 읽힌 키를 기록 | Vue 3 Reactivity, MobX | 정밀 |
| **Signal (명시적 의존)** | `effect` 안에서 호출된 signal을 currentObserver로 등록 | SolidJS, Svelte 5 Runes, Preact Signal | 매우 정밀 |
| **Slot (compiler 주입)** | 컴파일러가 함수 호출마다 slot을 만들어 group단위로 추적 | Jetpack Compose | 정밀 (그룹 단위) |
| **Graph (선언적 그래프 + 알림)** | 노드 간 의존성을 선언, 변경 시 그래프 traversal | RxJS, Excel, Incremental, Make/Bazel | 정밀 |

> **포인트**: 추적 정밀도가 높을수록 "정확한 노드만 다시 계산"이 가능하지만, *추적 자체의 비용*(메모리, dirty bit, getter 오버헤드)이 듭니다.

### 일관된 스냅샷의 3가지 구현

이번엔 *관찰자가 보는 시점*을 어떻게 일관되게 만드는가입니다.

| 구현 | 어떻게 일관성을 만드나 | 대표 시스템 |
|------|--------------------|-------------|
| **Persistent / Copy-on-Write** | 변경 시 새 버전 객체 생성, 기존은 그대로. 관찰자는 자기가 "받은" 버전을 본다 | Compose Snapshot, Immutable.js, Clojure persistent data, SwiftUI 구조체 |
| **MVCC (다중 버전, txn-id 라벨링)** | 모든 행에 버전 라벨. 트랜잭션은 자기 시작 시점 이전의 버전만 본다 | InnoDB, PostgreSQL, Spanner, CockroachDB |
| **Locking / Single-writer** | 쓰는 동안 읽기 막거나, 단일 쓰레드 보장 | 단순 객체 + mutex, JavaScript main thread, Redis(single-threaded) |

이 세 구현은 *같은 보장*(읽기-쓰기 격리)을 *다른 비용*으로 제공합니다. Persistent는 메모리를, MVCC는 가비지 수집(VACUUM)을, Locking은 동시성을 비용으로 지불합니다.

### 두 축의 교차표

```
                       추적 형태 →
                Diff   Proxy   Signal  Slot   Graph
스냅샷         ┌──────┬──────┬───────┬──────┬───────┐
강도          │      │      │       │      │       │
↓             │      │      │       │      │       │
Persistent    │ —    │ MobX*│ Solid │Compose│ Incr  │
MVCC          │ —    │ —    │ —     │ —    │Postgres│
Locking       │Redux │ Vue2 │ —     │ —    │ RxJS  │
              └──────┴──────┴───────┴──────┴───────┘
* MobX는 트랜잭션 모드에서 사실상 작은 스냅샷을 만든다
```

이 한 장의 표가 이 레포 전체의 응축본입니다. 각 셀에 시스템이 들어가고, 빈 셀은 *아직 탐색되지 않은 설계 공간*을 가리킵니다.

### Ch1~6 통찰의 통합

| 챕터 | 핵심 통찰 | 두 축으로의 환원 |
|------|---------|----------------|
| Ch1 | 3단계 뼈대 (신호 → 무효화 → 재계산) | 의존성 추적의 *절차*를 형식화 |
| Ch2 | Push vs Pull | 추적 그래프 위에서의 *순회 방향* — 본질 같음 |
| Ch3 | 모바일 선언형 UI도 같은 뼈대 | 같은 추적 + 같은 스냅샷 (Compose=Slot+CoW, SwiftUI=Diff+CoW) |
| Ch4 | Compose Snapshot ≈ InnoDB MVCC | 스냅샷 강도 축에서 *동형* |
| Ch5 | 그래프·관찰자·반응 스트림 | 다섯 추적 형태 중 Graph 형태의 변형들 |
| Ch6 | 100줄 미니 구현 | 두 축이 *진짜로* 100줄 안에 들어간다는 실증 |

---

## 💻 실험으로 확인하기 — 분류 연습

새 시스템을 만나면 다음 8가지 질문에 답하세요. 답이 모이면 그 시스템의 *좌표*가 정해집니다.

### 분류 질문 8가지

1. **어떤 단위로 변경을 알리는가?** (전체 / 컴포넌트 / 표현식 / 단일 값)
2. **추적은 자동인가 명시적인가?** (Proxy/Slot은 자동, Graph는 선언)
3. **읽기와 쓰기가 분리되는가?** (스냅샷 강도)
4. **쓰는 동안 읽을 수 있는가?** (격리 수준)
5. **변경 전파는 동기인가 비동기인가?** (Push/Pull 타이밍)
6. **롤백 가능한가?** (트랜잭션 의미)
7. **여러 동시 쓰기를 어떻게 처리하나?** (OCC / 락 / single-writer)
8. **재계산 단위가 무엇인가?** (Component, Effect, Query, Cell)

### 연습: Recoil(예전 React state 라이브러리)을 분류해 보자

- (1) atom 단위 (2) 명시적 selector 선언 (3) snapshot API 있음 (4) 가능, (5) 동기에 가깝지만 Suspense는 비동기 (6) snapshot 복원으로 가능 (7) main thread (8) selector

→ **좌표: Graph 추적 + Persistent-ish 스냅샷**. 즉, "JavaScript판 Incremental"에 가깝습니다. 이렇게 좌표가 잡히면 학습이 쉬워집니다.

### 연습: Redis Streams를 분류해 보자

- (1) 스트림 항목 단위 (2) consumer group 명시 (3) offset 기반 스냅샷 (4) 가능, (5) push (6) 명시적 ack/replay (7) single-threaded server (8) consumer

→ **좌표: 명시적 Graph + Locking-ish(single-writer)**. RxJS, Kafka와 같은 자리입니다.

---

## 📊 측정/비교 — 종합 표

| 시스템 | 추적 형태 | 스냅샷 강도 | 격리 수준(유사) | 재계산 단위 |
|--------|---------|-----------|----------------|-----------|
| React (no memo) | Diff | Locking-ish (sync render) | — | Component subtree |
| React + Signals proposal | Signal | Persistent-ish | — | Single signal sub |
| Vue 3 | Proxy | Microtask batching | — | Effect |
| SolidJS | Signal | Microtask batching | — | Effect |
| Jetpack Compose | Slot (compiler) | Persistent (CoW snapshot) | Snapshot Isolation | Recompose group |
| SwiftUI | Diff + identity | Persistent (struct CoW) | — | View body |
| MobX | Proxy | Locking + transaction | — | Reaction |
| RxJS / Combine | Graph | Locking + replay | — | Observable chain |
| Excel | Graph (셀 의존) | Recalc mode | — | Cell |
| Incremental (Jane St.) | Graph | Stabilize 시점 | — | Node |
| InnoDB | Graph (인덱스/row) | MVCC | RC / RR | Statement / Txn |
| PostgreSQL | Graph | MVCC | RC / RR / SI | Statement / Txn |
| Spanner | Graph + 시계 | MVCC + TrueTime | Strong SI / Linearizable | Txn |
| Redis | — (KV) | Single-thread | — | Command |
| CRDT (Y.js) | Op log | Causal merge | Causal | Op |

> 비어 보이는 격리 수준 칸은 UI에서는 *암묵적*이라 그렇지, 실제로는 "Snapshot Isolation에 해당"하는 등으로 매핑됩니다. (자세히는 Ch4 참조)

---

## 🤔 트레이드오프

**통일이 좋은 점:**

- 새 시스템 학습 시간 단축
- 디자인 결정의 *왜*가 보임 (대안과의 비교 가능)
- 도메인 간 아이디어 이식 가능 (DB의 MVCC → UI의 Snapshot은 실제로 이런 길을 걸었음)

**통일이 위험한 점:**

- 디테일 무시로 잘못된 가정을 옮길 수 있음 (예: Compose Snapshot에는 "다른 트랜잭션을 보고 락 대기"가 없음)
- 어휘를 강제로 통일하면 각 커뮤니티의 문화적 맥락을 놓침
- "같다"의 *강도*를 혼동하기 쉬움 (구조적 동형 vs 행동적 동형)

→ **권장**: 통일은 *지도*이지 *영토*가 아닙니다. 위치 확인 후, 그 시스템의 구체적 문서로 들어가세요.

---

## 📌 핵심 정리

1. **단 두 단어로 환원된다** — 의존성 추적 + 일관된 스냅샷.
2. **추적은 5가지 형태**: Diff, Proxy, Signal, Slot, Graph.
3. **스냅샷은 3가지 구현**: Persistent, MVCC, Locking.
4. **모든 시스템은 이 두 축의 좌표를 가진다**. 좌표가 같으면 본질도 같다.
5. **Ch1~6의 모든 통찰은 이 두 축에 흡수된다** — 3단계 뼈대는 추적의 절차, 스냅샷 동형성은 스냅샷의 형식, Push/Pull은 추적 그래프의 순회 방향.

---

## 🤔 생각해볼 문제

1. **WebGPU의 command buffer**(GPU에 명령을 모았다가 한 번에 제출)는 이 두 축에서 어디에 위치하는가?
2. **Git**(버전 관리)을 이 프레임에 넣으면 어떤 좌표인가? *commit*은 스냅샷인가?
3. **빌드 시스템 Bazel**의 의존 그래프는 어떤 *추적 형태*에 해당하나? 빌드 캐시는 스냅샷의 어떤 구현인가?

### 💡 해설

1. **WebGPU command buffer**: *Graph 추적*(렌더 패스 의존성) + *Locking-ish 스냅샷*(buffer 제출 시점에 batch 확정). 사실상 비동기 트랜잭션. UI 재계산과 DB 트랜잭션의 중간쯤. 큰 단위로 변경을 모아 한 번에 적용한다는 점에서 Compose의 microtask batching과 같은 마음입니다.

2. **Git**: *Graph 추적*(파일/디렉터리의 머클 트리) + *Persistent 스냅샷*(모든 commit이 immutable). commit은 사실상 git판 MVCC tuple이고, branch는 사실상 read view입니다. 충돌 해결(merge)은 OCC와 같은 마음. Git이 *분산 MVCC*라는 말은 농담이 아닙니다.

3. **Bazel**: *Graph 추적*(BUILD 파일이 명시적 의존 그래프) + *Persistent 스냅샷*(action cache는 모든 입력 해시 → 출력 매핑 immutable). 의존 추적 정밀도가 매우 높아서(파일 단위, hermetic) 변경 영향을 정확히 좁힐 수 있습니다. 빌드 시스템은 UI보다 DB에 가까운 디자인 — 둘 다 *재현 가능성*과 *증분 계산*이 핵심이기 때문입니다.

---

<div align="center">

**[⬅️ 이전 챕터](../same-concept-many-impls/06-mini-reactive-impl.md)** | **[다음: 트레이드오프 ➡️](./02-tradeoffs.md)**

</div>
