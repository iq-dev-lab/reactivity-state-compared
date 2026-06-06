# 03. SwiftUI AttributeGraph — 그래프 위의 트랜잭션

> **★ Chapter 4: 스냅샷 — UI와 DB의 동형성 — 3/7**

## 🎯 핵심 질문

1. SwiftUI의 `@State` 는 Compose의 `mutableStateOf` 와 *무엇이 같고 무엇이 다른가* ?
2. `AttributeGraph` 라는 이름은 무엇을 가리키는가 — 데이터인가, 의존성인가, 둘 다인가?
3. `withTransaction` 과 `withAnimation` 이 만드는 "트랜잭션" 은 DB의 트랜잭션과 *같은 종류* 인가?
4. SwiftUI는 데이터 측이 아니라 *그래프 측* 에 시간 좌표를 둔다 — 왜 그런 선택을 했고, 그 결과는?
5. 결국 SwiftUI도 *같은 본질* (다중 버전 + 충돌 회피)에 도달했다는 사실은 어떻게 드러나는가?

---

## 🔍 왜 이게 존재하는가

### Apple이 풀려고 한 같은 문제

Compose가 풀려고 한 문제 — "상태 변경과 렌더링이 동시에 일어날 때 시각적 일관성을 어떻게 보장하는가" — 는 Apple도 똑같이 풀어야 했다. SwiftUI는 Compose보다 *한 발 먼저* (2019 WWDC) 공개됐고, 같은 시기 같은 문제에 *다른 해법* 으로 도달했다.

Compose의 선택: **데이터(State)에 버전을 둔다.** 모든 `MutableState` 가 자기 자신의 버전 체인을 가진다.

SwiftUI의 선택: **그래프(AttributeGraph) 노드에 invalidation 비트를 둔다.** 데이터는 그저 노드의 *attribute* 일 뿐. 시간 좌표는 *transaction* 으로 관리.

표면적으로는 완전히 다르다. 하지만 *깊이 보면* 둘 다 "다중 버전 + 충돌 회피" 라는 같은 본질에 도달한다. 그 증명이 이 문서의 목표.

> 선행 문서: AttributeGraph 자체의 내부 구조는 별도 레포 [`swiftui-internals-deep-dive`](../../swiftui-internals-deep-dive) 에서 다룬다. 여기서는 *DB와의 비교* 에 필요한 만큼만.

---

## 😱 잘못된 이해 (Before)

### 오해 1. "`@State` 는 그냥 SwiftUI 버전의 `useState` 다"

React의 `useState`, SwiftUI의 `@State`, Compose의 `mutableStateOf` — 다 같은 거 아닌가? 라고 생각한다.

세부는 *전혀 다르다* . React는 함수 호출의 위치(call site)에 상태를 매단다. SwiftUI는 **AttributeGraph라는 그래프의 *노드 attribute*** 로 상태를 관리한다. Compose는 *Slot Table 위치 + MVCC 셀* 이다.

세 시스템은 같은 *개발자 인터페이스* 를 제공하지만, *그 뒤의 메커니즘이 본질적으로 다르다* . AttributeGraph를 이해해야 SwiftUI를 이해한 것.

### 오해 2. "withAnimation은 그냥 애니메이션 보간기"

`withAnimation { state = newValue }` 가 부드러운 transition을 만들어 주니까, 단순한 *애니메이션 헬퍼* 라고 생각한다.

실제로는 그 한 줄이 **transaction** 을 생성한다. 그 안에서 일어난 모든 state 변경은 *같은 transaction 컨텍스트* 에 묶이고, 같은 갱신 라운드에서 *원자적으로* 처리된다. 즉 *DB의 트랜잭션과 같은 의미* 의 트랜잭션이다.

### 오해 3. "AttributeGraph는 그냥 의존성 그래프"

"노드 = 컴포넌트, 엣지 = 데이터 흐름, 그게 다 아닌가" 라고 보기 쉽다.

AttributeGraph는 단순한 의존성 그래프가 아니라 **시간 좌표를 가진 incremental compute graph** 다. 각 노드는 *어느 버전에서 마지막으로 계산됐는지* 를 안다. transaction이 생성되면 그 안에서 변경된 노드는 *그 transaction의 시간 좌표* 로 invalidation 마크가 찍힌다. 이는 InnoDB가 row에 `DB_TRX_ID` 를 박는 것과 정확히 같은 패턴.

---

## ✨ 올바른 이해 (After)

### 한 문장으로

> **SwiftUI의 transaction은 "한 갱신 라운드 안에서 *모든 의존 노드가 같은 새 버전을* 보아야 한다" 는 원자성 약속이다 — 즉, ACID의 A와 I를 UI에 가져온 것.**

### 핵심 4개 객체

| 객체 | 역할 | DB 대응 |
|---|---|---|
| `AttributeGraph` 노드 | 한 계산 단위 (View body 등) | 한 row 또는 view |
| `@State` 의 storage | 노드 attribute의 한 슬롯 | row의 한 컬럼 + 버전 체인 |
| `Transaction` | 한 원자적 갱신의 시간 좌표 | DB Transaction |
| `withTransaction` / `withAnimation` | transaction 시작 | `START TRANSACTION` |

---

## 🔬 내부 동작 원리

### 1. AttributeGraph 노드의 구조

```
                         ┌──────────────────┐
                         │   View Body      │
                         │   (node #42)     │
                         │   version: 17    │
                         └────────┬─────────┘
                                  │ depends on
                ┌─────────────────┼─────────────────┐
                ▼                 ▼                 ▼
       ┌─────────────┐   ┌─────────────┐   ┌─────────────┐
       │  @State a   │   │  @State b   │   │  computed   │
       │  v: 12      │   │  v: 14      │   │  (node #43) │
       │  value: 5   │   │  value: "x" │   │  version:13 │
       └─────────────┘   └─────────────┘   └─────────────┘
```

각 노드는 **version number** 를 가진다. View body는 자기가 의존하는 모든 노드의 *현재 version* 을 기억한다. 누가 그 의존 노드를 *더 높은 버전으로* 갱신하면, 이 노드는 *invalidated* 표시되고 다음 라운드에 재계산된다.

이 구조의 핵심 — *값 자체가 아니라 version이 정체성* 이다. Compose는 `StateRecord` 가 *값을 들고 있다* . SwiftUI는 노드의 attribute가 *값을 들고, 버전은 노드 자체에 박혀 있다* . 다른 접근, 같은 목적.

### 2. Transaction의 의미

```swift
withTransaction(Transaction(animation: .easeInOut)) {
    user.name = "Alice"
    user.age  = 30
    counter  += 1
}
```

이 한 블록에서 *세 개의 변경* 이 일어난다. SwiftUI는 이 세 변경을 *하나의 transaction 컨텍스트* 에서 처리한다.

내부적으로:
1. **트랜잭션 컨텍스트 시작** — 현재 스레드에 transaction이 푸시됨.
2. **변경된 모든 노드에 invalidation 마크** — 이 transaction ID로.
3. **블록 종료 시 한 번의 갱신 라운드 트리거** — 모든 의존 view가 *같은 라운드* 에서 재계산.
4. **그 라운드는 한 시점의 일관된 값을 본다** — 세 변경이 *모두 보이거나 모두 안 보임* (원자성).

이 4단계는 정확히 DB transaction의 4단계 (`BEGIN`, write, intent, `COMMIT`)와 대응된다.

### 3. 같은 렌더 패스 = 같은 read view

```
   t = 0
   ─────────────────────────────────────
   user.name = "Alice"  ← invalidation
   user.age  = 30       ← invalidation
   counter += 1         ← invalidation
   ─────────────────────────────────────
   t = 1
   render pass starts (transaction t의 모든 변경을 본다)
   ─────────────────────────────────────
   ProfileView.body
       reads user.name → "Alice" ✓
       reads user.age  → 30      ✓
   CounterView.body
       reads counter  → new value ✓
   ─────────────────────────────────────
   t = 2: 다음 transaction
```

같은 렌더 패스에서 모든 의존 노드는 *새 버전을 본다* . 절반은 옛 값, 절반은 새 값 — 그런 상태는 *원천 차단* 됨. 이게 Compose의 "한 컴포지션 패스 = 한 스냅샷" 과 *동형* 이다.

### 4. 동형 매핑 (Compose ↔ SwiftUI ↔ InnoDB)

이번에는 3-way 매핑으로.

| 추상 개념 | Compose | SwiftUI | InnoDB |
|---|---|---|---|
| 시간 좌표 단위 | `Snapshot` | `Transaction` | `Transaction (read view)` |
| 데이터 셀 | `MutableState` + record chain | AttributeGraph node + version | row + Undo Log |
| 격리된 쓰기 | `MutableSnapshot.enter { }` | `withTransaction { }` | DML inside `BEGIN..COMMIT` |
| 원자적 반영 | `apply()` | block 종료 + 다음 render pass | `COMMIT` |
| 충돌 처리 | `SnapshotApplyConflictException` | (대체로 메인 스레드 직렬화) | deadlock / first-committer-wins |
| 가시성 규칙 | invalid set | dirty flag + version compare | read view + `DB_TRX_ID` 비교 |

세 시스템 모두 *같은 추상 구조* 의 다른 구현이다. 이 표가 곧 *동형성의 증거* 이며, 다음 두 문서(04, 05)가 이를 *더 강하게* 입증한다.

---

## 💻 실험으로 확인하기

### 실험 A: Transaction 원자성

```swift
import SwiftUI

class Model: ObservableObject {
    @Published var a: Int = 0
    @Published var b: Int = 0
}

struct CompareView: View {
    @StateObject var m = Model()
    var body: some View {
        VStack {
            Text("a=\(m.a), b=\(m.b)")
            // a + b 가 *항상 짝수* 라는 invariant를 지키고 싶다.
            Button("update") {
                withTransaction(Transaction()) {
                    m.a += 1
                    m.b += 1
                }
            }
        }
        // 이 view는 a와 b를 *동시에* (같은 transaction에서) 본다.
        // 결과 = 항상 짝수.
    }
}
```

`withTransaction` 없이 단순히 a, b를 *순차 변경* 해도 SwiftUI는 보통 *한 갱신 라운드로 묶어* 처리하지만(`@Published` 의 batching), 명시적으로 *원자성을 표현* 하고 싶다면 transaction이 답이다.

### 비교 — Compose 평행 코드

```kotlin
val a = mutableStateOf(0)
val b = mutableStateOf(0)

// 원자적 갱신
Snapshot.withMutableSnapshot {
    a.value += 1
    b.value += 1
}
// withMutableSnapshot 블록 종료 시 apply() — UI는 둘 다 갱신된 상태만 본다
```

`Snapshot.withMutableSnapshot { }` ≈ `withTransaction { }` . 같은 의미, 다른 이름.

### 비교 — MySQL 평행 코드

```sql
START TRANSACTION;
UPDATE counter SET a = a + 1 WHERE id = 1;
UPDATE counter SET b = b + 1 WHERE id = 1;
COMMIT;
-- 다른 트랜잭션은 a, b 가 *둘 다 옛 값* 이거나 *둘 다 새 값* 인 모습만 본다.
```

세 코드가 *같은 일* 을 *같은 의미로* 한다.

### 실험 B: withAnimation 안에서 일어나는 일

```swift
@State var width: CGFloat = 100

var body: some View {
    Button("expand") {
        withAnimation(.easeInOut(duration: 0.5)) {
            width = 300
        }
    }
    .frame(width: width)
}
```

이 안에서 SwiftUI가 하는 일:
1. **transaction 컨텍스트 생성** — animation 정보가 첨부됨.
2. **변경된 노드에 invalidation** — 이 transaction의 id로.
3. **다음 갱신 라운드** — width의 *옛 값 → 새 값* 보간이 시작됨.
4. **각 보간 단계 자체가 또 다른 transaction** — 매 프레임마다 새 transaction.

즉 *animation = 시간상에 분산된 다중 transaction* 이다. 각 프레임은 자기의 transaction을 본다. 이건 UI 영역만의 특수성이지만, *transaction 이라는 추상* 자체는 그대로 DB와 동형.

---

## 📊 측정/비교

### 세 시스템의 *시간 좌표* 비교

| 시스템 | 시간 좌표 단위 | 좌표 생성 트리거 | 좌표가 박제하는 것 |
|---|---|---|---|
| Compose | `Snapshot ID` (int) | `takeMutableSnapshot()` 또는 자동 | 그 시점의 모든 State 값 |
| SwiftUI | `Transaction` | `withTransaction { }` 또는 자동 | 그 시점의 모든 AttributeGraph 노드 버전 |
| InnoDB | `trx_id` + read view | `START TRANSACTION` | commit된 행 버전 집합 (`m_ids`) |

세 항목이 *완전히 같은 역할* 을 한다. 이름만 다를 뿐.

---

## 🤔 트레이드오프

### 데이터 측 버전 (Compose) vs 그래프 측 버전 (SwiftUI)

**Compose의 선택 (data-side):**
- 장점: 멀티스레드에서 *각 State 단위로* 충돌 감지 가능 (`apply()` 가 명확한 진입점).
- 단점: State마다 record 체인 메모리.

**SwiftUI의 선택 (graph-side):**
- 장점: 그래프 자체가 *어느 노드가 stale 한지* 알기에 minimal recompute가 자연스러움.
- 단점: 멀티스레드 변경에 약함 → Apple은 *대부분의 state 변경을 메인 스레드에서* 직렬화하는 모델로 회피.

두 트레이드오프는 *깊이* 보면 같은 구조 — *어디에 버전을 박을 것인가* 의 선택일 뿐.

### 트랜잭션이 너무 크면

- **UI 측:** 한 transaction에 *수천 개* state 변경이 들어가면 한 갱신 라운드가 *프레임 예산* (16ms)을 넘김 → 프레임 드랍.
- **DB 측:** 한 트랜잭션이 너무 길면 *Undo Log* 가 폭증, *purge가 막혀* 메모리 폭발.

문제의 *모양* 도 같다.

---

## 📌 핵심 정리

- SwiftUI의 `@State` = AttributeGraph 노드의 attribute. 버전은 *노드 자체* 가 가진다.
- `withTransaction` / `withAnimation` = transaction 시작 — *DB의 트랜잭션과 같은 의미* 의 원자적 갱신 단위.
- 같은 렌더 패스 = 같은 transaction = *모든 의존 노드가 같은 버전을 봄* (Compose의 한 컴포지션 패스와 동형).
- Compose는 *데이터 측* 에, SwiftUI는 *그래프 측* 에 버전을 두지만 — *추상 구조는 같다* .
- 이로써 두 UI 프레임워크와 DB가 모두 *시간 좌표 + 다중 버전* 이라는 같은 답에 도달했다는 사실이 드러난다.

### 다음 문서 예고

다음 문서 [`04-innodb-mvcc.md`](./04-innodb-mvcc.md) 에서는 마지막 한 변을 채운다 — InnoDB MVCC의 구체적 메커니즘. `DB_TRX_ID`, `DB_ROLL_PTR`, Undo Log, read view. 그러고 나면 [`05-isomorphism-proof.md`](./05-isomorphism-proof.md) 에서 세 시스템을 *한 다이어그램에* 합치는 결정적 증명을 한다.

---

## 🤔 생각해볼 문제

1. **그래프 측 vs 데이터 측:** SwiftUI가 *그래프 측* 에 버전을 두는 선택을 했을 때, 멀티스레드 변경(예: 백그라운드 큐에서 `@Published var x = ...` )을 *어떻게* 처리해야 하는가? Compose의 `apply()` 같은 명시적 충돌 감지가 없는데 어떻게 안전성을 보장하는가? (힌트: `@MainActor` , `DispatchQueue.main` .)

2. **데이터-그래프 동치:** 만약 SwiftUI의 AttributeGraph 노드 버전을 *각 attribute의 record chain* 으로 풀어쓴다면, Compose의 SnapshotMutableState 구조와 *형식적으로 같은* 자료구조가 되는가? 어디가 다른가?

3. **DB로의 거꾸로 매핑:** InnoDB에 "transaction" 이 있다는 건 자연스럽지만, *왜 UI에 transaction이 필요한가* ? 일반 UI 개발자가 한 줄의 `state = newValue` 를 쓸 때, 그 한 줄이 *왜 자동으로 transaction이 되어야* 했는가? 만약 안 됐다면 어떤 시각 깨짐이 생기는가?

> 💡 **해설**
>
> **1.** SwiftUI는 명시적 `apply()` 가 없는 대신 *대부분의 state mutation을 메인 스레드에 집중* 하는 모델을 권장한다. 백그라운드에서 데이터를 받으면 `await MainActor.run { ... }` 로 메인 스레드에서 변경. 이렇게 직렬화하면 *write-write conflict가 원천 발생하지 않는다* . 대신 그 비용 = 백그라운드 스레드는 *상태를 직접* 변경할 수 없다는 제약. Compose는 락-프리 멀티스레드 변경을 허용하지만 충돌 처리 책임을 사용자에게.
>
> **2.** *형식적으로는* 같다. SwiftUI 노드의 version + attribute storage 를 풀면 = 각 attribute가 (version, value) 쌍의 체인을 갖는 구조 = Compose의 record chain. 다른 점은 *체인의 단위* — Compose는 각 State가 *독립적인 체인* . SwiftUI는 노드 단위로 *묶인 체인* (한 노드의 모든 attribute가 같은 transaction에서 함께 갱신). 후자는 attribute 간 *원자성* 을 자연스럽게 보장.
>
> **3.** UI에 transaction이 없다면, `setState(a)` 직후 렌더가 시작되고 *중간에* `setState(b)` 가 들어오면 ProfileView는 *새 a + 옛 b* 를 본다. 이 상태가 *invariant를 깬다면* (예: a + b 짝수 약속) UI에 잘못된 값 표시. transaction은 이 *작은 시간 창* 을 닫는 메커니즘. 안 그러면 모든 setState 사용자가 *마이크로 일관성* 을 직접 관리해야 함 — 그게 옛 명령형 UI가 어렵던 이유.

---

<div align="center">

**[⬅️ 이전: Compose Snapshot State](./02-compose-snapshot.md)** | **[다음: InnoDB MVCC ➡️](./04-innodb-mvcc.md)**

</div>
