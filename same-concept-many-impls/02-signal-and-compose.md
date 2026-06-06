# 02 · Signal & Compose — 웹과 안드로이드, 의외로 같은 답안지

> **Chapter 6: 같은 개념, 여러 구현 — 2/6**

---

## 🎯 핵심 질문

> **"브라우저의 Solid Signal과 안드로이드의 Jetpack Compose Snapshot은, 같은 과제(count + doubled + 동시 변경 + 일관 읽기)에 얼마나 닮은 코드로 답할까?"**

웹과 모바일은 보통 *완전히 다른 세계*로 취급된다. 라이브러리, 런타임, 언어, 도구 모두 다르다. 그런데 *같은 시험지*를 풀게 하면 두 답안지가 거의 같은 모양을 띤다. 이 문서는 그 닮음을 코드로 보여준다.

---

## 🔍 왜 이게 존재하는가

### 두 시스템을 같은 페이지에 놓는 이유

Solid는 *fine-grained signal* 모델의 대표주자고, Compose는 *transactional snapshot* 모델의 대표주자다. 표면적으로:

- Solid는 *추적이 본질*: 누가 누구를 읽는지 그래프를 만든다
- Compose는 *스냅샷이 본질*: 누가 어느 버전을 보는지 기록한다

둘은 다른 출발점에서 시작했다. 그런데 도착지를 보면 — `createMemo` ↔ `derivedStateOf`, `batch` ↔ `Snapshot.withMutableSnapshot` — *대응이 너무 정확*해서 우연이 아니다.

### 과제와의 매칭

01번 문서의 빈칸:

```text
<state>      <derived>      <observe>      <transaction>
```

Solid와 Compose는 각각 다음 단어로 채운다.

| 빈칸 | Solid | Compose |
|---|---|---|
| `<state>` | `createSignal` | `mutableStateOf` |
| `<derived>` | `createMemo` | `derivedStateOf` |
| `<observe>` | `createEffect` | `snapshotFlow` / `LaunchedEffect` |
| `<transaction>` | `batch` | `Snapshot.withMutableSnapshot` |

이 표를 만든 게 이 문서의 결과다. 본문은 이 표가 *어떻게 코드로 정당화되는지* 보인다.

---

## 😱 잘못된 이해 (Before)

### 오해 1: "Solid Signal과 Compose State는 그냥 옵저버 패턴이다"

**틀린 생각.** 두 시스템 모두 *옵저버 패턴 + α*다. α가 본질이다.

- Solid의 α: **자동 의존성 추적** — 옵저버가 어떤 시그널을 구독할지 *런타임에 함수 호출로* 결정
- Compose의 α: **스냅샷 격리** — 옵저버가 보는 *시간*을 트랜잭션 단위로 고정

옵저버 패턴은 "값이 바뀌면 알려 줘"인 반면, 두 시스템은 "**바뀐 게 정확히 너에게 어떻게 영향을 미치는지 시스템이 안다**"가 추가된다.

### 오해 2: "batch는 그냥 성능 최적화다"

`batch` / `withMutableSnapshot`을 "리렌더링 모아서 한 번에 하는 트릭"으로만 보면 절반만 본 거다. 진짜 역할은:

- **원자성 보장**: 묶음 안의 변경은 옵저버에게 *전부 보이거나 전부 안 보임*
- **중간 상태 은닉**: count=10 → count=20 사이의 (count=10, doubled=20)은 절대 노출 안 됨

성능은 결과고, **원자성이 본질**이다.

### 오해 3: "derivedStateOf와 createMemo는 캐싱이다"

이것도 절반만 본 거다. 캐싱은 부수효과다. 진짜 역할:

- **파생을 일급으로 만든다**: 파생도 추적·갱신·일관성 시스템의 *시민*
- **불변식의 코드화**: `doubled = count * 2`라는 약속이 *시스템이 책임지는 형태*로 들어감

평범한 변수에 `count * 2`를 대입하는 것과 본질적으로 다른 이유다.

---

## ✨ 올바른 이해 (After)

Solid와 Compose는 *같은 추상의 두 인스턴스화*다.

```
공통 추상 (abstract):
  - 변경 가능한 상태 셀 (state cell)
  - 상태 셀의 함수로 정의되는 파생 (derived cell)
  - 변경을 묶는 트랜잭션 (batch)
  - 변경이 끝났을 때 알림을 받는 옵저버 (effect)

차이는 *구현 디테일*:
  - Solid: push 기반 (변경 시 의존자에게 즉시 알림 전파)
  - Compose: pull 기반 (스냅샷에서 읽고 검증)
  - Solid: 그래프 추적
  - Compose: 버전 기록
```

이 차이가 *코드 모양*은 다르게 만들지만, *과제를 푸는 방식*은 거의 같게 만든다.

---

## 🔬 내부 동작 원리

### Solid의 메커니즘 (요약)

```
1. createSignal(0) → [get, set]
2. createMemo(() => get() * 2) → memo
   - 실행 시 currentOwner에 자기를 push
   - get() 호출되면 그 signal에 자기를 dependent로 등록
   - currentOwner를 pop
3. set(1) → signal의 dependents 순회 → memo invalidate → memo 재계산
4. batch(fn) → 동안 set 호출은 큐에 모음 → fn 끝나면 한 번에 flush
```

자세한 내부는 `reactivity-foundations` 레포 참조.

### Compose의 메커니즘 (요약)

```
1. mutableStateOf(0) → state (record 리스트 보유)
2. derivedStateOf { state.value * 2 } → derived state
   - 읽는 동안 readObserver가 호출됨
   - 의존성 기록
3. state.value = 1
   - 현재 스냅샷의 새 record를 추가 (이전 record는 다른 스냅샷이 봄)
4. Snapshot.withMutableSnapshot { ... }
   - mutable snapshot 생성 → 안에서 쓴 것은 격리됨
   - apply() 시 충돌 검사 후 글로벌에 반영
```

자세한 내부는 `snapshot-isomorphism` 레포 참조.

### 핵심 닮음

```
        Solid                       Compose
        ─────                       ───────
   createSignal               mutableStateOf
        │                            │
        ▼                            ▼
    [추적 그래프]              [버전 record들]
        │                            │
        ▼                            ▼
    createMemo                derivedStateOf
        │                            │
        ▼                            ▼
   createEffect             snapshotFlow / Recomposer
        │                            │
        ▼                            ▼
       batch              Snapshot.withMutableSnapshot
```

세로축이 같다는 게 핵심이다.

---

## 💻 실험으로 확인하기

### Solid 구현 (TypeScript)

```typescript
// solid-task.ts
import { createSignal, createMemo, createEffect, batch } from "solid-js";
import { createRoot } from "solid-js";

createRoot(() => {
  // 1. 상태 선언
  const [count, setCount] = createSignal(0);

  // 2. 파생 선언
  const doubled = createMemo(() => count() * 2);

  // 3. 옵저버
  createEffect(() => {
    // count와 doubled를 같이 읽는다 → 둘 다 의존성에 등록됨
    console.log(`[observer] count=${count()} doubled=${doubled()}`);
  });

  // 4. 단일 변경
  console.log("--- single update ---");
  setCount(1);
  // → [observer] count=1 doubled=2

  // 5. 트랜잭션 (batch)
  console.log("--- batch ---");
  batch(() => {
    setCount(10);
    setCount(20);
  });
  // 중간 (10, ?)는 노출되지 않음
  // → [observer] count=20 doubled=40

  // 6. 동시 변경 (단일 스레드이므로 인터리브 시뮬레이션)
  console.log("--- two updates ---");
  setCount(c => c + 1);   // 21
  setCount(c => c + 1);   // 22
  // → [observer] count=21 doubled=42
  // → [observer] count=22 doubled=44
});
```

### Solid 구현 — 자동 추적의 시연

```typescript
// solid-tracking.ts
import { createSignal, createMemo, createEffect } from "solid-js";

const [a, setA] = createSignal(1);
const [b, setB] = createSignal(10);
const [useB, setUseB] = createSignal(false);

const derived = createMemo(() => {
  return useB() ? a() + b() : a() * 2;
});
//      ▲
//      └─ useB가 false면 b는 의존성이 *아니다*
//         → b를 바꿔도 derived는 재계산되지 않음

createEffect(() => console.log("derived =", derived()));
// → derived = 2

setB(99);
// → 출력 없음 (b는 의존성 아님)

setUseB(true);
// → derived = 100   (a=1, b=99이므로)

setB(100);
// → derived = 101   (이제 b가 의존성)
```

이게 Solid의 "함수 실행으로 그래프를 만든다"는 본질이다.

### Compose 구현 (Kotlin)

```kotlin
// ComposeTask.kt
import androidx.compose.runtime.*
import androidx.compose.runtime.snapshots.Snapshot
import kotlinx.coroutines.runBlocking

fun main() = runBlocking {
    // 1. 상태 선언
    val count = mutableStateOf(0)

    // 2. 파생 선언
    val doubled = derivedStateOf { count.value * 2 }

    // 3. 옵저버 (snapshotFlow는 일관된 쌍을 emit)
    val job = launch {
        snapshotFlow { count.value to doubled.value }
            .collect { (c, d) ->
                println("[observer] count=$c doubled=$d")
            }
    }

    delay(50)  // 옵저버가 초기값 받을 시간

    // 4. 단일 변경
    println("--- single update ---")
    count.value = 1
    Snapshot.sendApplyNotifications()  // 명시적으로 알림
    delay(50)
    // → [observer] count=1 doubled=2

    // 5. 트랜잭션
    println("--- mutable snapshot ---")
    Snapshot.withMutableSnapshot {
        count.value = 10
        count.value = 20
    }
    Snapshot.sendApplyNotifications()
    delay(50)
    // → [observer] count=20 doubled=40   (중간 (10, ?)은 안 보임)

    job.cancel()
}
```

### Compose 구현 — 동시 변경 (진짜 멀티 스레드)

```kotlin
// ComposeRace.kt
import androidx.compose.runtime.*
import androidx.compose.runtime.snapshots.Snapshot
import kotlinx.coroutines.*

fun main() = runBlocking {
    val count = mutableStateOf(0)
    val doubled = derivedStateOf { count.value * 2 }

    // 두 코루틴이 동시에 count를 증가
    val a = launch(Dispatchers.Default) {
        Snapshot.withMutableSnapshot {
            val current = count.value
            // 의도적으로 시간을 벌어 race를 만든다
            delay(10)
            count.value = current + 1
        }
    }
    val b = launch(Dispatchers.Default) {
        Snapshot.withMutableSnapshot {
            val current = count.value
            delay(10)
            count.value = current + 1
        }
    }

    a.join(); b.join()
    Snapshot.sendApplyNotifications()

    println("final count=${count.value} doubled=${doubled.value}")
    // 가능한 결과:
    //   - count=2 doubled=4  (두 트랜잭션이 순차 commit)
    //   - count=1 doubled=2  (한쪽이 SnapshotApplyConflictException)
    //                        → 호출자가 retry 책임
}
```

여기서 *Compose 고유*인 행동이 드러난다: 충돌 시 **예외**를 던진다. 이게 InnoDB의 **데드락 패배자**와 같은 자리에 있다 (Ch4).

### 두 구현 나란히

```text
┌─────────────────────────────────┬────────────────────────────────────┐
│ Solid (TypeScript)              │ Compose (Kotlin)                   │
├─────────────────────────────────┼────────────────────────────────────┤
│ const [c, setC] = createSignal(0)│ val c = mutableStateOf(0)          │
│ const d = createMemo(            │ val d = derivedStateOf {           │
│   () => c() * 2)                 │   c.value * 2 }                    │
│ createEffect(() => {             │ snapshotFlow {                     │
│   console.log(c(), d())          │   c.value to d.value               │
│ })                               │ }.collect { ... }                  │
│ batch(() => {                    │ Snapshot.withMutableSnapshot {     │
│   setC(10); setC(20);            │   c.value = 10                     │
│ })                               │   c.value = 20                     │
│                                  │ }                                  │
└─────────────────────────────────┴────────────────────────────────────┘
```

*거의 한 줄씩 대응*된다. 이게 우연이 아니다.

---

## 📊 측정/비교

| 항목 | Solid (Signal) | Compose (Snapshot) |
|---|---|---|
| **상태 생성** | `createSignal(0)` | `mutableStateOf(0)` |
| **파생** | `createMemo(() => ...)` | `derivedStateOf { ... }` |
| **읽기 (안에서)** | `signal()` 함수 호출 | `state.value` 프로퍼티 |
| **쓰기** | `setSignal(v)` | `state.value = v` |
| **옵저버** | `createEffect` | `snapshotFlow` / `Recomposer` |
| **트랜잭션** | `batch(fn)` | `Snapshot.withMutableSnapshot { }` |
| **일관성 메커니즘** | 동기 그래프 갱신 (push) | 스냅샷 격리 (pull/MVCC) |
| **충돌 처리** | 없음 (마지막 쓰기 승리) | `SnapshotApplyConflictException` |
| **추적 시점** | effect/memo 실행 중 read | 스냅샷의 readObserver |
| **갱신 전파** | dependent 큐 flush | apply 시 invalidated observers 호출 |
| **단위** | signal 단위 fine-grained | state record + 스냅샷 |
| **자연 동시성** | 단일 스레드 가정 | 멀티 스레드 안전 |

### 닮음 점수

| 측면 | 닮음 정도 | 비고 |
|---|---|---|
| API 모양 | ★★★★★ | 1:1 대응 |
| 추적 방식 | ★★★★☆ | 둘 다 read 시점에 등록 |
| 트랜잭션 | ★★★★☆ | batch ≈ snapshot, 단 격리 강도 다름 |
| 충돌 처리 | ★★☆☆☆ | 여기가 가장 다름 |
| 멀티 스레드 | ★★☆☆☆ | Compose만 진짜 안전 |

API 표면은 매우 닮았고, *동시성 모델*에서 갈라진다. 이 갈라짐이 04번 문서(MySQL)에서 다시 의미를 갖는다.

---

## 🤔 트레이드오프

### Solid의 선택

**push 기반 + 단일 스레드 가정**의 결과:

- ✅ 매우 빠른 갱신 (직접 의존자만 호출)
- ✅ 메모리 가벼움 (record 사본 없음)
- ❌ 멀티 스레드 쓰기 안전성 없음
- ❌ 트랜잭션 격리 약함 (batch는 *집계*이지 *격리*가 아님)

웹의 단일 스레드 환경에서 *완벽한 선택*. 그러나 멀티 스레드로 일반화하기 어렵다.

### Compose의 선택

**pull 기반 + MVCC**의 결과:

- ✅ 멀티 스레드 안전 (각 스레드가 자기 스냅샷)
- ✅ 강한 격리 (트랜잭션 도중 외부 변경 안 보임)
- ❌ record 사본 비용 (메모리)
- ❌ 충돌 처리 책임이 호출자에게 (예외 처리 필요)

안드로이드는 UI 스레드와 백그라운드 작업이 흔하다. 멀티 스레드 비용을 지불하는 게 합리적. 이 비용이 04번 문서(MySQL InnoDB)에서 *원래부터 지불하는 비용*과 같다.

### 어디서 갈라지는가

| 질문 | Solid의 답 | Compose의 답 |
|---|---|---|
| "동시에 두 작업이 같은 state를 바꾸면?" | 마지막 게 이김 | 충돌 예외, 호출자가 재시도 |
| "옵저버가 트랜잭션 중간 상태를 보는가?" | batch 안이면 안 봄 | 절대 안 봄 (다른 스냅샷이라) |
| "파생을 동기로 일관되게 보려면?" | createMemo, 동기 보장 | derivedStateOf, 같은 스냅샷이면 보장 |

### 둘 다 옳다

Solid는 "단일 스레드 웹"에 *완벽한* 솔루션이고, Compose는 "멀티 스레드 안드로이드"에 *완벽한* 솔루션이다. 잘못된 비교는 "어느 게 더 좋은가?"고, 옳은 비교는 "**어느 환경에 더 맞는가?**"다.

---

## 📌 핵심 정리

- **API 표면이 1:1로 대응**: `createSignal ↔ mutableStateOf`, `createMemo ↔ derivedStateOf`, `batch ↔ withMutableSnapshot`
- **추적 시점이 같다**: 옵저버 실행 중 read하면 의존성 등록
- **갈라지는 곳은 동시성**: Solid는 단일 스레드, Compose는 MVCC
- **batch와 snapshot은 *원자성*이 본질**, 성능은 부수효과
- **이 닮음이 우연이 아닌 이유**: 둘 다 *같은 추상*(상태 셀 + 파생 + 트랜잭션 + 옵저버)의 인스턴스화

> **다음 문서 예고:** `03-swiftui-and-react.md` — iOS의 `@State`와 React의 외부 스토어로 같은 과제를 푼다. 일관성에 더 초점을 맞추고, *Compose snapshot과의 닮음*을 추가로 확인한다.

---

## 🤔 생각해볼 문제

### 문제 1

Solid의 `batch`와 Compose의 `withMutableSnapshot`은 *원자성*을 보장하지만, 한 가지 결정적 차이가 있다. **batch 내부에서 다른 코루틴/스레드가 같은 signal을 읽으면 무엇을 보는가?** Compose의 같은 상황과 비교하라.

<details>
<summary>💡 해설</summary>

- **Solid (batch 안에서 다른 read)**: 다른 코드(setTimeout 콜백 등)가 같은 틱에 끼면 *중간 상태가 보일 수 있다*. batch는 *알림 지연*이지 *격리*가 아니다. 정확히 말하면, `setC(10)`가 호출된 순간 `count()`는 이미 10을 반환한다. 단지 effect/memo 실행이 batch 끝까지 지연될 뿐.
- **Compose**: mutable snapshot 안의 변경은 *그 스냅샷 내부에서만* 보인다. 다른 스레드는 자기 스냅샷(이전 버전)에서 계속 읽음. apply 전까지는 절대 새 값을 보지 못함.
- 이 차이가 **"batch ≠ 트랜잭션 격리"**라는 점을 보여준다. 트랜잭션 격리는 Compose가, *그리고 04번 문서의 MySQL이* 진짜로 제공하는 것이다.
- 실무적으로: Solid 단일 스레드라서 이 문제가 거의 안 보이는데, 비동기 작업을 batch 안에 넣으면 즉시 문제가 된다. `batch(async () => ...)`가 권장되지 않는 이유.

</details>

### 문제 2

Compose의 `derivedStateOf`는 의존성을 *런타임에* 추적한다. Solid의 `createMemo`도 마찬가지다. 그렇다면 다음 코드에서 *재계산은 몇 번* 일어나는가?

```kotlin
val a = mutableStateOf(1)
val b = mutableStateOf(2)
val d = derivedStateOf { if (a.value > 0) a.value else b.value }

a.value = 10   // (i)
b.value = 20   // (ii)
a.value = -1   // (iii)
b.value = 30   // (iv)
```

<details>
<summary>💡 해설</summary>

- (i) `a > 0`이라 a만 의존성. a 바뀜 → 재계산. d = 10. 의존성은 여전히 {a}.
- (ii) b는 의존성 아님 → 재계산 *안 함*. d는 캐시된 10.
- (iii) a 바뀜 → 재계산. `a > 0` 거짓이라 b 읽음. d = 20. 의존성은 이제 {a, b}.
- (iv) b가 이제 의존성. 재계산. d = 30.

총 3번 재계산. Solid도 동일한 결과. 이게 *동적 의존성 그래프*의 본질 — 코드 경로에 따라 의존성이 바뀐다. 컴파일 타임에 알 수 없고 *반드시 런타임 추적*이 필요한 이유. 정적 그래프(예: 일부 RxJS 패턴)는 (ii)에서도 재계산할 가능성이 있다.

</details>

### 문제 3

이 두 라이브러리에서 *완전히 같은 과제*에 대해 코드가 거의 1:1로 대응한다. 그런데 **만약 React Server Components의 `useState`나 Vue의 `ref`, Svelte의 `$state`를 추가로 비교한다면**, 어디까지 같은 표에 들어갈 수 있을까?

<details>
<summary>💡 해설</summary>

- **Vue `ref` + `computed`**: 거의 정확히 대응. `ref(0)` ↔ `createSignal(0)`, `computed(() => ...)` ↔ `createMemo`. 표에 그대로 추가 가능.
- **Svelte 5 `$state`, `$derived`**: 컴파일 타임에 추적 그래프를 만든다. 표에 들어가지만 *"추적 시점"* 칸이 다름 — "컴파일 타임 + 런타임 fallback".
- **React `useState`**: 들어가긴 하는데 *결정적으로 다른 모델*. 함수 컴포넌트 전체가 다시 실행되는 게 기본이고, fine-grained 추적이 *없다*. `useMemo`로 흉내내지만 의존성 배열을 명시해야 함 (자동 추적 X).
- **결론**: Solid/Vue/Svelte/Compose는 *같은 표*에, React는 *별도 표*에. 그래서 03번 문서가 React를 따로 다루고 *외부 스토어*를 통해 비슷한 모양으로 끌어들인다.
- 더 나아가: SolidJS의 창시자 Ryan Carniato가 명시적으로 *signal* 모델을 React에 일반화하려 노력한 이유가 이 분리를 메우려는 것. React 19의 use() / 시그널 논의가 이 맥락에 있다.

</details>

---

<div align="center">

**[⬅️ 이전: 과제 정의](./01-task-definition.md)** | **[다음: SwiftUI & React ➡️](./03-swiftui-and-react.md)**

</div>
