# 03 · SwiftUI & React — "한 버전을 본다"는 같은 약속

> **Chapter 6: 같은 개념, 여러 구현 — 3/6**

---

## 🎯 핵심 질문

> **"iOS의 SwiftUI `@State`와 React의 외부 스토어 + `useSyncExternalStore`는, *일관성*이라는 같은 약속을 어떻게 다른 문법으로 구현하는가?"**

02번이 *추적과 batch*에 초점을 맞췄다면, 03번은 *읽기의 일관성*에 초점을 맞춘다. SwiftUI는 "한 트랜잭션 동안 한 값을 본다", React는 "한 렌더 동안 한 스냅샷을 본다". 단어는 다른데, 약속은 같다.

---

## 🔍 왜 이게 존재하는가

### "일관성"이라는 같은 단어, 다른 발음

SwiftUI와 React는 *컴포넌트 다시 그리기*가 핵심인 선언적 UI 시스템이다. 둘 다 "값이 바뀌면 다시 그리기"를 자동화한다. 그런데 다음 질문에 답하기는 쉽지 않다.

> "한 컴포넌트가 두 개의 파생 값을 동시에 읽을 때, 그 둘이 *같은 시점*의 베이스 상태에서 계산됐다는 걸 무엇이 보장하는가?"

SwiftUI는 `Transaction` + 렌더 프레임으로, React는 `useSyncExternalStore`의 `getSnapshot` 계약으로 답한다. 둘은 정확히 같은 자리를 메우려는 메커니즘이다.

### 외부 스토어를 강제하는 이유

React 컴포넌트의 `useState`만 쓰면 위 질문이 흐려진다. 모든 상태가 컴포넌트 내부에 있으면 *컴포넌트 함수*가 자연스럽게 일관된 시점이 된다. 그런데 **상태가 외부에 있고 비동기로 변경된다면?** (Redux, Zustand, 진행 중인 fetch, 다른 탭, WebSocket 등) 그때 React는 `useSyncExternalStore`로 답한다.

이게 *Compose snapshot*과 직접 닮은 자리다. 그래서 우리는 React를 *외부 스토어 모드*로 강제한다.

---

## 😱 잘못된 이해 (Before)

### 오해 1: "SwiftUI의 `@State`는 그냥 변수다"

**틀린 생각.** `@State`는:

- **소유권**: SwiftUI 런타임이 라이프사이클을 관리
- **트랜잭션**: 변경이 `Transaction`에 묶여 한 프레임에서 합쳐짐
- **격리**: 한 view body 실행 동안 같은 값을 본다 (스냅샷)

변수가 아니라 *런타임이 관리하는 상태 셀*이다.

### 오해 2: "`useSyncExternalStore`는 외부 라이브러리 어댑터일 뿐이다"

이건 *결과*고 *목적*은 다르다. 진짜 목적은 *Concurrent React*에서 **tearing 방지**다. 즉:

- 한 렌더에서 같은 스토어를 여러 번 읽으면 *같은 값*을 본다
- 렌더 도중에 스토어가 바뀌어도 그 렌더는 *옛 값*으로 끝낸다
- 다음 렌더에서 *새 값*으로 다시 그린다

이게 *transactional read*다. `getSnapshot`이라는 이름이 단서다.

### 오해 3: "SwiftUI와 React는 너무 다르다"

표면은 다르지만 본질은:

- 둘 다 *컴포넌트 = 상태 → UI* 함수
- 둘 다 *한 번의 렌더는 한 시점의 상태* 약속
- 둘 다 *외부에서 바뀌어도 진행 중인 렌더가 흔들리지 않게* 보호

세 약속이 정확히 같다. 단지 SwiftUI는 *불투명한 런타임*에 맡기고, React는 *명시적 hook*으로 사용자에게 묻는다.

---

## ✨ 올바른 이해 (After)

다음 추상이 두 시스템에 공통이다.

```
한 렌더 단위:
  1. 상태에서 스냅샷을 얻는다 (getSnapshot / @State 읽기)
  2. 스냅샷으로 UI를 계산한다 (View body / render)
  3. 그 사이 외부 변경은 격리된다 (Transaction / store subscription)
  4. 끝나면 다음 렌더를 트리거한다 (invalidation)
```

이 추상이 *Compose의 snapshot*과도 닮았다는 게 04번 문서에서 다시 확인된다.

---

## 🔬 내부 동작 원리

### SwiftUI `@State` + `Transaction`

```
[@State var count = 0]
        │
        ▼
   [State storage in SwiftUI runtime]
        │
        ▼
   View body 실행 시: 스냅샷 캡처
        │
        ▼
   count = 1 → invalidate → 다음 프레임에서 새 body
        │
        ▼
   withTransaction { count = 10; count = 20 }
   → 같은 Transaction context에서 두 변경이 합쳐짐
   → body는 (count=20)으로 한 번만 실행
```

내부적으로 SwiftUI의 `AttributeGraph`가 의존성을 관리한다. View body 실행 중 `count`를 읽으면 *그 시점의 값*이 잠긴다. body가 끝날 때까지 그 잠금이 유지된다.

### React + `useSyncExternalStore`

```
[External store: { count, setCount }]
        │
        ▼
[useSyncExternalStore(subscribe, getSnapshot)]
        │
        ▼
   렌더 시작 시 getSnapshot() 호출 → snap_v1
        │
        ▼
   렌더 도중 store가 바뀌어도 snap_v1을 계속 사용
        │
        ▼
   렌더 끝 → React가 getSnapshot() 재호출 → snap_v2
   v1 ≠ v2면 다음 렌더에서 다시 그림 (tearing 방지)
```

`getSnapshot`이 *불변 값을 반환*해야 한다는 규약이 핵심. 그래야 같은 렌더에서 두 번 호출해도 같은 결과.

### 두 메커니즘의 대응

```
        SwiftUI                       React
        ───────                       ─────
       @State                       external store
          │                              │
          ▼                              ▼
    View body capture           getSnapshot()
          │                              │
          ▼                              ▼
   Transaction context          render scope
          │                              │
          ▼                              ▼
   withTransaction { }     unstable_batchedUpdates() / automatic batching
          │                              │
          ▼                              ▼
   invalidate next frame       schedule rerender
```

세로축이 같다.

---

## 💻 실험으로 확인하기

### SwiftUI 구현 (Swift)

```swift
// SwiftUITask.swift
import SwiftUI

// 1. 외부에서도 접근 가능한 ObservableObject로 만든다
//    (@State는 view 내부 상태라 동시 변경 시나리오에 약함)
@MainActor
final class CounterStore: ObservableObject {
    @Published private(set) var count: Int = 0

    // 2. 파생 — computed property
    var doubled: Int { count * 2 }

    // 3. 트랜잭션 — withTransaction
    func incrementTransaction() {
        withTransaction(Transaction(animation: nil)) {
            count = 10
            count = 20   // 같은 transaction 안에서 두 번
        }
        // View는 (count=20, doubled=40)으로 한 번만 그려짐
    }

    // 4. 동시 변경 시뮬레이션 (메인 액터라 실제로는 순차)
    func raceTwoWrites() async {
        async let a: Void = increment()
        async let b: Void = increment()
        _ = await (a, b)
    }

    func increment() {
        count += 1
    }
}

// 5. View — observer 역할
struct CounterView: View {
    @StateObject var store = CounterStore()

    var body: some View {
        VStack {
            // 한 body 실행 동안 store.count와 store.doubled는
            // 같은 시점의 값이 보장됨 (SwiftUI runtime이 capture)
            Text("count: \(store.count)")
            Text("doubled: \(store.doubled)")

            // 불변식 시각화
            Text(store.doubled == store.count * 2
                ? "OK"
                : "TORN!")
                .foregroundColor(
                    store.doubled == store.count * 2 ? .green : .red
                )

            Button("transaction") {
                store.incrementTransaction()
            }
            Button("race") {
                Task { await store.raceTwoWrites() }
            }
        }
    }
}
```

### SwiftUI — Transaction의 깊은 의미

```swift
// Transaction은 단순한 batch가 아니라 *애니메이션/스타일 컨텍스트*까지 묶는다
withTransaction(Transaction(animation: .easeInOut)) {
    store.count = 100
    // 이 변경으로 인한 모든 view 업데이트가 같은 애니메이션으로
}

// 트랜잭션 머지 — SwiftUI 고유
// 두 withTransaction이 같은 프레임에 들어오면 SwiftUI가 *머지*한다
// (Compose의 conflict 예외와 다른 결정)
withTransaction(Transaction(animation: .linear)) {
    store.count = 1
}
withTransaction(Transaction(animation: .easeIn)) {
    store.count = 2
}
// 결과: 둘 다 반영, 마지막 트랜잭션의 컨텍스트가 우선
```

### React 구현 — 외부 스토어 (TypeScript)

```typescript
// store.ts — 의도적으로 *원시 스토어*를 직접 만든다
type Listener = () => void;

interface Snapshot {
  count: number;
  doubled: number;
}

class CounterStore {
  private snapshot: Snapshot = { count: 0, doubled: 0 };
  private listeners = new Set<Listener>();
  private inTransaction = false;
  private pending: Partial<Snapshot> | null = null;

  // getSnapshot 규약: 같은 입력이면 같은 *참조* 반환
  getSnapshot = (): Snapshot => this.snapshot;

  subscribe = (listener: Listener) => {
    this.listeners.add(listener);
    return () => this.listeners.delete(listener);
  };

  setCount(value: number) {
    if (this.inTransaction) {
      // 트랜잭션 도중: pending에만 기록
      this.pending = { count: value, doubled: value * 2 };
      return;
    }
    // 즉시 반영 + 알림
    this.snapshot = { count: value, doubled: value * 2 };
    this.notify();
  }

  // 트랜잭션 — Compose의 withMutableSnapshot 대응
  withTransaction(fn: () => void) {
    this.inTransaction = true;
    this.pending = null;
    try {
      fn();
      if (this.pending) {
        // 한 번에 새 *불변* 스냅샷으로 교체
        this.snapshot = { ...this.snapshot, ...this.pending };
      }
    } finally {
      this.inTransaction = false;
      this.pending = null;
      this.notify();
    }
  }

  private notify() {
    this.listeners.forEach(l => l());
  }
}

export const counterStore = new CounterStore();
```

```tsx
// CounterView.tsx
import { useSyncExternalStore, useMemo } from "react";
import { counterStore } from "./store";

export function CounterView() {
  // useSyncExternalStore: 같은 렌더 동안 같은 snapshot 보장
  const snap = useSyncExternalStore(
    counterStore.subscribe,
    counterStore.getSnapshot
  );

  // 두 값을 같이 읽는다 — 절대 찢어지지 않음
  const { count, doubled } = snap;
  const ok = doubled === count * 2;

  return (
    <div>
      <p>count: {count}</p>
      <p>doubled: {doubled}</p>
      <p style={{ color: ok ? "green" : "red" }}>
        {ok ? "OK" : "TORN!"}
      </p>
      <button onClick={() => counterStore.setCount(count + 1)}>
        +1
      </button>
      <button
        onClick={() =>
          counterStore.withTransaction(() => {
            counterStore.setCount(10);
            counterStore.setCount(20);
          })
        }
      >
        transaction
      </button>
    </div>
  );
}
```

### React — tearing 방지의 실증

```tsx
// 의도적으로 tearing을 시도해 본다
// React 17 (concurrent X)에서는 tearing 가능
// React 18 + useSyncExternalStore 에서는 방지됨

function TearingTest() {
  const snap = useSyncExternalStore(
    counterStore.subscribe,
    counterStore.getSnapshot
  );

  // 의도적으로 *비싼 작업* — 렌더 도중 yield 발생
  const expensive = useMemo(() => {
    let s = 0;
    for (let i = 0; i < 1_000_000; i++) s += i;
    return s + snap.count;
  }, [snap.count]);

  // 이 렌더 동안 snap.count, snap.doubled, expensive는
  // *같은 시점*의 값을 사용
  // 도중에 setCount가 호출되어도 이 렌더는 옛 snapshot으로 끝남

  return (
    <div>
      count={snap.count}, doubled={snap.doubled}, expensive={expensive}
      {snap.doubled !== snap.count * 2 && <span>TORN!</span>}
    </div>
  );
}
```

### React — Zustand 패턴 (실무용)

```typescript
// store.ts (Zustand)
import { create } from "zustand";

interface State {
  count: number;
  doubled: () => number;
  setCount: (n: number) => void;
  transaction: (fn: (set: (n: number) => void) => void) => void;
}

export const useCounter = create<State>((set, get) => ({
  count: 0,
  doubled: () => get().count * 2,
  setCount: (n) => set({ count: n }),
  transaction: (fn) => {
    // 모든 set을 한 번에 묶음
    const updates: number[] = [];
    fn((n) => updates.push(n));
    if (updates.length > 0) {
      set({ count: updates[updates.length - 1] });
    }
  },
}));
```

```tsx
// CounterView.tsx
function CounterView() {
  // selector — 같은 렌더 동안 일관 보장
  const count = useCounter((s) => s.count);
  const doubled = useCounter((s) => s.count * 2);
  // 위 두 selector는 *같은 store snapshot*에서 계산됨

  return <p>{count} → {doubled}</p>;
}
```

### 네 코드를 한 페이지에

```text
┌──────────────────────────────────┬──────────────────────────────────┐
│ SwiftUI                          │ React + useSyncExternalStore     │
├──────────────────────────────────┼──────────────────────────────────┤
│ class Store: ObservableObject {  │ class Store {                    │
│   @Published var count = 0       │   snapshot = { count: 0 }        │
│   var doubled: Int { count*2 }   │   getSnapshot = () => snapshot   │
│ }                                │ }                                │
│                                  │                                  │
│ struct V: View {                 │ function V() {                   │
│   @StateObject var s = Store()   │   const s = useSyncExternalStore(│
│   var body: some View {          │     store.subscribe,             │
│     Text("\(s.count)")           │     store.getSnapshot)           │
│     Text("\(s.doubled)")         │   return <>                      │
│   }                              │     <p>{s.count}</p>             │
│ }                                │     <p>{s.doubled}</p>           │
│                                  │   </>                            │
│ withTransaction(...) {           │ }                                │
│   s.count = 10                   │ store.withTransaction(() => {    │
│   s.count = 20                   │   store.setCount(10)             │
│ }                                │   store.setCount(20)             │
│                                  │ })                               │
└──────────────────────────────────┴──────────────────────────────────┘
```

문법은 다르지만, *구조*는 동일하다.

---

## 📊 측정/비교

| 항목 | SwiftUI | React + 외부 스토어 |
|---|---|---|
| **상태 위치** | `@State` (view 내) / `ObservableObject` (외부) | 외부 store + `useSyncExternalStore` |
| **파생** | computed property | useMemo / selector |
| **읽기 단위** | View body | Component render |
| **스냅샷** | View body capture (불투명) | `getSnapshot()` (명시적) |
| **트랜잭션** | `withTransaction(_)` | `unstable_batchedUpdates` / store-level |
| **일관성 보장** | 같은 frame 안에서 같은 값 | 같은 render 안에서 같은 snapshot |
| **tearing 방지** | 런타임이 자동 | hook 계약 (getSnapshot 불변성) |
| **충돌 처리** | Transaction merge | store에 위임 |
| **자연스러운 외부 스토어 지원** | `ObservableObject`로 1급 지원 | hook으로 임의 store 연결 가능 |
| **멀티 스레드** | MainActor 강제 → 자연스럽게 순차화 | store가 처리 |

### Compose와의 닮음 비교 (추가)

| 측면 | Compose | SwiftUI | React+Store |
|---|---|---|---|
| 스냅샷 격리 | 명시적 MVCC | 프레임 단위 | render 단위 |
| 트랜잭션 | withMutableSnapshot | withTransaction | store-level |
| 충돌 처리 | 예외 | 머지 | store 정책 |
| 일관성 단위 | 스냅샷 | View body | render |

세 시스템이 *대각선상*에 있다. Compose가 명시적 MVCC라면, SwiftUI는 불투명한 자동 처리, React는 사용자가 짜는 계약. *같은 약속의 세 가지 정도*다.

---

## 🤔 트레이드오프

### SwiftUI: 불투명한 런타임의 유혹과 부담

✅ 사용자는 *그냥 적는다*. AttributeGraph가 알아서 처리.
❌ 일관성이 *어떻게* 보장되는지 사용자가 검증하기 어렵다.
❌ 외부 비동기 소스와의 통합이 번거롭다 (`Combine`, `AsyncSequence` 거쳐야).

**철학**: "런타임을 믿어라". 잘 동작하면 최고, 안 되면 디버깅이 지옥.

### React: 명시적 계약의 비용과 자유

✅ `getSnapshot` 계약을 *사용자가 안다* — 어디서 무엇이 잠기는지 명시적
✅ 임의의 외부 소스(WebSocket, IndexedDB, 워커, …)와 연결 가능
❌ 사용자가 *getSnapshot의 불변성*을 깨면 silent tearing
❌ 보일러플레이트가 많다 (subscribe / getSnapshot / 불변 스냅샷 관리)

**철학**: "사용자에게 계약을 주고 책임도 준다". 자유롭고 무겁다.

### 두 모델의 수렴

흥미롭게도 두 시스템 모두 *최근 방향*은 서로에게 가까워지고 있다.

- SwiftUI는 `@Observable` 매크로로 *명시적 추적*을 도입 (Swift 5.9+) — React의 명시성 흡수
- React 19 / Signals 논의는 *자동 추적*을 도입하려 함 — SwiftUI의 자동성 흡수

수렴점이 바로 *Compose Snapshot 모델*이다. 이게 우연이 아니다.

---

## 📌 핵심 정리

- SwiftUI와 React(+외부 스토어)는 *일관성*을 같은 자리에서 보장한다
- SwiftUI: View body 단위 + `Transaction`, React: render 단위 + `getSnapshot`
- 둘 다 *Compose snapshot*과 닮은 형태 — "한 단위는 한 버전을 본다"
- SwiftUI는 불투명한 자동 처리, React는 명시적 계약
- 두 시스템의 진화 방향은 *서로에게 가까워지고* 있다 (Observable 매크로, React Signals)
- 닮음의 정점은 04번에서 — **DB 트랜잭션도 정확히 같은 약속**을 한다

> **다음 문서 예고:** `04-db-same-task.md` — MySQL InnoDB의 REPEATABLE READ로 같은 과제를 푼다. UI의 *withMutableSnapshot*과 DB의 *BEGIN/COMMIT*이 코드 모양마저 닮아 있음을 보인다.

---

## 🤔 생각해볼 문제

### 문제 1

React의 `useSyncExternalStore`가 *없던* 시절(React 17 이하)에는 외부 스토어와 어떻게 통합했는가? 그때 *tearing*은 정말 발생할 수 있었는가?

<details>
<summary>💡 해설</summary>

- React 17까지는 `useSubscription` (외부 라이브러리) 또는 `useState + useEffect` 패턴을 썼다. subscribe해서 setState하는 식.
- React 17은 *동기 렌더*라 한 렌더 안에서 외부 스토어가 바뀌어도 *그 렌더는 끝까지 동일한 상태*를 사용했다. tearing은 *실제로는 잘 안 보였다*.
- React 18의 *concurrent rendering*이 들어오면서 렌더가 *중단·재개*될 수 있게 됐다. 그 사이 외부 스토어가 바뀌면 *같은 렌더 안에서 다른 값이 보일 수* 있다 → **tearing**.
- 그래서 `useSyncExternalStore`가 *concurrent React 시대의 필수 hook*으로 도입됨. 이름의 `Sync`가 단서: "외부 스토어와 *동기적으로* 일관되게 본다"는 뜻.
- SwiftUI는 *원래부터* 메인 액터 강제 + AttributeGraph로 이 문제가 노출되지 않았다. 자동 처리의 장점.

</details>

### 문제 2

SwiftUI의 `Transaction`과 Compose의 `Snapshot`은 둘 다 *변경을 묶는 단위*다. 한 가지 결정적 차이가 있다 — *Transaction은 머지되고 Snapshot은 충돌난다*. 이 차이가 두 플랫폼의 *UX 가정*에 어떤 영향을 받았는가?

<details>
<summary>💡 해설</summary>

- **SwiftUI Transaction 머지**: 애니메이션을 다루는 UI에서 두 변경이 *경합*해도 *사용자에게 보일 결과는 하나*여야 한다. 충돌 예외는 UX에서 의미가 없다. 그래서 머지 + 마지막 컨텍스트 우선.
- **Compose Snapshot 충돌**: Compose는 *백그라운드 스레드에서 상태를 변경*하는 시나리오를 1급으로 본다. 백그라운드 코드는 *재시도가 자연스러운 위치*에 있다. 충돌 예외 → 코루틴 재시도가 UX에 영향 없이 가능.
- 즉, **UI 스레드만 쓰는 가정 vs 멀티 스레드 가정**이 *충돌 정책*에 반영됐다.
- 이걸 일반화하면: *DB도 같은 갈림길*에 있다. 어떤 DB는 *last-write-wins*(Cassandra 류), 어떤 DB는 *optimistic concurrency control*(InnoDB의 데드락, Postgres의 serializable). 같은 갈림길의 다른 자리.

</details>

### 문제 3

SwiftUI `@State`는 *View 내부 상태*다. 그런데 우리는 이 문서에서 *ObservableObject (외부 스토어)*를 썼다. 왜 `@State`만으로는 *진짜 동시 변경 시나리오*를 만들기 어려운가? 그게 SwiftUI의 *한계*인가 *설계 의도*인가?

<details>
<summary>💡 해설</summary>

- `@State`는 View 라이프사이클에 묶여 있다. View가 사라지면 같이 사라진다. 외부에서 직접 변경할 *주소가 없다* — Binding으로 넘겨야 함.
- 따라서 "두 백그라운드 작업이 동시에 같은 `@State`를 변경"이 *언어 차원에서 어렵게* 돼 있다. 이게 한계가 아니라 **설계 의도** — "이 상태는 이 View의 사적 상태"라는 캡슐화.
- 공유 상태가 필요하면 `ObservableObject` (또는 Swift 5.9+의 `@Observable`)를 쓰라는 게 SwiftUI 모델.
- 이게 *React의 외부 스토어 도입과 정확히 같은 자리*에 있다. "공유 상태는 명시적으로 외부에 두라"는 약속.
- 결론: SwiftUI든 React든, *공유·동시·일관*이 필요하면 *상태를 외부로 빼라*. 그 외부가 무엇인가가 시스템의 본성을 결정한다 — Compose snapshot, Redux store, ObservableObject, 그리고 *데이터베이스*.

</details>

---

<div align="center">

**[⬅️ 이전: Signal & Compose](./02-signal-and-compose.md)** | **[다음: DB로 같은 과제 ➡️](./04-db-same-task.md)**

</div>
