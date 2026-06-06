# 02. UI의 일관성 — 단일 진실 원천(SSOT)과 tearing 없는 렌더

> 01에서 일관성 스펙트럼을 그렸다. 이제 그 스펙트럼의 **강한 쪽**, UI가 도달할 수 있는 가장 엄격한 보장을 본다. *단일 진실 원천*은 단순한 디자인 원칙이 아니라, DB의 `SERIALIZABLE`과 같은 *수학적 보장*이다.

---

## 🎯 핵심 질문

1. SSOT(Single Source of Truth)는 왜 "강한 일관성"과 같은 말인가?
2. React 18의 `useSyncExternalStore`는 정확히 어떤 보장을 강제하는가?
3. Jetpack Compose의 `Snapshot`은 한 프레임 안에서 어떤 일관성을 보장하는가?
4. UI tearing은 DB의 어떤 격리 위반과 같은가?
5. "캐시 + 서버 상태"라는 흔한 패턴은 왜 일관성을 깨뜨리는가?

---

## 🔍 왜 이게 존재하는가

UI는 *여러 reader가 동시에 같은 상태를 본다*. 하나의 카운터 값이 헤더에도 있고, 사이드바에도 있고, 메인 패널에도 있다. 만약 한 프레임 안에서 어떤 reader는 5를 보고 어떤 reader는 6을 보면, 사용자는 *불가능한 상태*를 화면에서 본다. 이게 **UI tearing**이다.

DB 세계에서 동일한 현상은 *non-repeatable read* 또는 *write skew*다. 같은 트랜잭션 안에서 같은 row를 두 번 읽었는데 다른 값이 나오는 것. DB는 이걸 격리 수준으로 막고, UI는 *렌더 일관성 메커니즘*으로 막는다. **이름만 다르지 같은 문제, 같은 해법.**

---

## 😱 잘못된 이해 (Before)

### 오해 1: "상태가 어디 있든 결과만 같으면 된다"

> "캐시에도 있고, 서버 상태도 있고, 로컬 state에도 있지만 같은 데이터니까 괜찮다."

틀렸다. *같은 데이터*라는 보장이 없다. 캐시는 30초 전 값, 서버 상태는 방금 fetch한 값, 로컬 state는 사용자가 막 입력한 값일 수 있다. 한 화면에 셋이 동시에 보이면 사용자는 "어느 게 진짜?"를 묻는다. SSOT는 이 질문을 *원천 차단*하는 설계 원칙이다.

### 오해 2: "React state는 자동으로 일관적이다"

> "`useState`만 쓰면 React가 알아서 일관성을 보장한다."

부분적으로만 맞다. `useState`로만 만든 트리는 React가 한 reconciliation pass에서 같은 스냅샷을 전달하므로 일관적이다. 하지만 *외부 store*(Zustand, Redux store, 전역 변수, `localStorage`)를 끌어들이는 순간 보장이 사라진다. React 18은 동시성 렌더링으로 인해 이게 더 위험해졌고, 그래서 `useSyncExternalStore`가 등장했다.

### 오해 3: "tearing은 이론적 문제일 뿐, 실제로는 안 보인다"

React 17까지는 사실상 안 보였다(렌더가 동기적이어서). React 18 concurrent 모드부터는 *명확히 재현*된다. 특히 `useTransition` 안에서 외부 store가 변하면 일부 컴포넌트는 새 값, 일부는 옛 값을 본 채 화면이 그려질 수 있다.

---

## ✨ 올바른 이해 (After)

UI의 강한 일관성 = **"한 프레임이 그려지는 동안, 모든 reader가 같은 상태 스냅샷을 본다."**

이 보장을 주는 메커니즘들:

- **React**: 단일 reconciliation pass + `useSyncExternalStore`의 "tearing 감지 후 동기 렌더 폴백"
- **Compose**: `Snapshot` — 한 composition pass 안에서 모든 `State<T>` 읽기는 같은 버전을 본다
- **SwiftUI**: `Transaction` — 한 transaction 안의 모든 변경은 원자적으로 적용된다
- **Vue**: 단일 reactivity scheduler — 같은 tick의 모든 dependent는 같은 값을 본다

이게 바로 **UI에서의 SERIALIZABLE**이다. 사용자가 보는 한 프레임은 "어떤 직렬 상태 변화 시점의 스냅샷"과 정확히 같다.

---

## 🔬 내부 동작 원리

### React의 `useSyncExternalStore`

```js
const value = useSyncExternalStore(
  subscribe,        // (cb) => unsubscribe
  getSnapshot,      // () => T
  getServerSnapshot // SSR용
);
```

핵심은 React가 매 렌더마다 `getSnapshot()`을 호출하고, **렌더 도중 값이 바뀌면 그 렌더를 버리고 동기적으로 재렌더**한다는 것이다. 이게 tearing을 막는다.

내부적으로:
1. 렌더 시작 시 `getSnapshot()` 호출 → 값 A 캡처
2. 렌더 도중 다른 컴포넌트도 `getSnapshot()` 호출 → 값 B가 나오면 *tearing 감지*
3. 즉시 동기 렌더로 폴백, 모든 컴포넌트가 B를 보도록 강제

DB 비유: PostgreSQL의 SSI(Serializable Snapshot Isolation)가 *읽기 충돌*을 감지하면 트랜잭션을 abort하고 재시도하는 것과 동형이다.

### Compose의 `Snapshot`

```kotlin
// 모든 @Composable 함수는 암묵적으로 한 Snapshot 안에서 실행됨
@Composable
fun Counter(state: MutableState<Int>) {
    Text("Count: ${state.value}")  // snapshot read
    Button(onClick = { state.value++ }) { Text("+") }
}
```

Compose는 *한 recomposition pass*가 시작될 때 `Snapshot.takeSnapshot()`을 암묵적으로 실행한다. 그 pass 안의 모든 `State<T>.value` 읽기는 같은 버전을 본다. 만약 pass 도중 다른 스레드가 값을 바꿔도, *이 pass는 옛 값을 본다*. 새 값은 다음 pass에서 적용.

이게 정확히 **Snapshot Isolation**이다. InnoDB의 MVCC와 같은 알고리즘.

### SwiftUI의 `Transaction`

```swift
withAnimation(.easeInOut) {
    isExpanded.toggle()
    rotation += 90
}
```

`withAnimation` 블록은 두 state 변경을 *하나의 transaction*으로 묶는다. SwiftUI는 다음 렌더 패스에서 둘을 *원자적으로* 반영한다 — 사용자는 절대 "isExpanded는 바뀌었지만 rotation은 안 바뀐" 중간 상태를 보지 않는다.

DB 비유: BEGIN ... COMMIT 트랜잭션. 둘 다 *원자적 가시성*을 보장.

### 양립 불가능한 두 사례

**사례 A: 캐시 + 서버 상태 동시 노출**

```jsx
function ProductCard({ id }) {
  const cached = useLocalCache(id);          // 30초 전 값
  const live = useServerState(id);           // 방금 fetch
  return (
    <div>
      <h2>{cached.name}</h2>  {/* 옛 이름 */}
      <p>{live.price}</p>      {/* 새 가격 */}
    </div>
  );
}
```

한 카드 안에서 이름과 가격이 다른 시점의 값. 가격은 할인 적용 가격인데 이름은 할인 전 상품일 수 있다. *불가능한 상태*가 화면에 보인다.

**사례 B: 두 개의 store**

```jsx
// Redux store와 Zustand store를 동시에 사용
const cartCount = useSelector((s) => s.cart.count);     // Redux
const cartTotal = useCartTotal();                        // Zustand
```

두 store의 업데이트가 *서로 다른 batch*로 처리되면, 한 프레임에서 count는 3인데 total은 2개 가격의 합일 수 있다. SSOT 원칙은 이런 상태를 *불가능*하게 만든다.

### DB의 `SERIALIZABLE`과의 매핑

| UI 메커니즘 | DB 격리 수준 | 보장 |
|---|---|---|
| `useSyncExternalStore` + 단일 store | SERIALIZABLE | 어떤 직렬 실행과 같은 결과만 보임 |
| Compose Snapshot | REPEATABLE READ / Snapshot Isolation | 한 트랜잭션 내 같은 read는 같은 값 |
| SwiftUI Transaction | BEGIN...COMMIT | 묶인 변경은 원자적으로 가시화 |
| 캐시 + 서버 혼용 | READ UNCOMMITTED | dirty read 가능 |

---

## 💻 실험으로 확인하기

### UI 쪽: tearing 재현과 수정

```jsx
// 외부 store
let store = { count: 0 };
const listeners = new Set();
function subscribe(cb) { listeners.add(cb); return () => listeners.delete(cb); }
function increment() {
  store = { count: store.count + 1 };
  listeners.forEach((l) => l());
}

// 잘못된 hook — concurrent 모드에서 tearing 발생 가능
function useBadStore() {
  const [, force] = useState({});
  useEffect(() => subscribe(() => force({})), []);
  return store.count;  // 직접 읽기 — 위험
}

// 올바른 hook
function useGoodStore() {
  return useSyncExternalStore(subscribe, () => store.count);
}

function Demo() {
  const a = useGoodStore();
  // useTransition 안에서 startTransition 직후 외부 변경이 들어와도
  // 모든 reader가 같은 a를 보도록 React가 강제
  return <>{a}</>;
}
```

### DB 쪽: SERIALIZABLE 비교

```sql
-- T1, T2 동시 실행
-- T1
BEGIN ISOLATION LEVEL SERIALIZABLE;
SELECT SUM(amount) FROM expenses WHERE category = 'food'; -- 100
INSERT INTO expenses(category, amount) VALUES ('food', 50);
COMMIT;

-- T2
BEGIN ISOLATION LEVEL SERIALIZABLE;
SELECT SUM(amount) FROM expenses WHERE category = 'food'; -- 100
INSERT INTO expenses(category, amount) VALUES ('food', 30);
COMMIT;
```

`SERIALIZABLE`에서는 둘 중 하나가 abort된다(write skew 방지). UI에서 `useSyncExternalStore`가 tearing을 감지하고 동기 폴백하는 것과 같은 정신.

---

## 📊 측정/비교

| 보장 | React (`useSyncExternalStore`) | Compose Snapshot | SwiftUI Transaction | DB SERIALIZABLE |
|---|---|---|---|---|
| 같은 패스 내 같은 값 | ✅ | ✅ | ✅ | ✅ |
| 동시 변경 감지 | ✅ (tearing detect) | ✅ (snapshot conflict) | ✅ (transaction merge) | ✅ (SSI) |
| 충돌 시 처리 | 동기 재렌더 | 최신 상태로 다음 pass | 마지막 transaction 우선 | abort |
| 적용 범위 | 컴포넌트 트리 | composition | view tree | 트랜잭션 |
| 비용 | 중 | 중 | 낮음 | 높음 (abort/retry) |

---

## 🤔 트레이드오프

**SSOT의 비용:**
- *유연성 감소*: 모든 상태가 한 곳을 통과해야 한다.
- *보일러플레이트*: action, reducer, selector 같은 인프라.
- *지연*: 단일 채널을 통과하므로 partial update가 어렵다.

**SSOT 안 할 때의 비용:**
- *디버깅 지옥*: "이 값이 어디서 왔지?"라는 질문이 매 버그마다 반복.
- *사용자가 본 상태 재현 불가*: 캐시/서버/로컬의 조합은 무한.
- *tearing*: 진짜로 일어난다, 특히 동시성 렌더링에서.

**현실의 답:** 핵심 도메인 상태는 *반드시* SSOT, 순수 UI 상태(스크롤 위치 등)는 로컬로 둬도 무방.

---

## 📌 핵심 정리

- UI에서의 강한 일관성 = "한 프레임이 한 상태 스냅샷에 대응" = SSOT.
- `useSyncExternalStore`, Compose Snapshot, SwiftUI Transaction은 *같은 보장의 다른 구현*.
- 이 보장은 DB의 `SERIALIZABLE`/`Snapshot Isolation`과 *동형*이다.
- "캐시 + 서버 상태 혼용"은 READ UNCOMMITTED와 같은 위험을 내포한다.

**다음 문서 예고:** 03에서는 *낙관적 업데이트*를 본다. UI를 즉시 반영하고 서버 응답으로 확정하는 패턴은, DB의 낙관적 동시성 제어(OCC)와 정확히 같은 구조다.

---

## 🤔 생각해볼 문제

**Q1.** 한 페이지에 React Query 결과와 Zustand store를 동시에 사용하는 게 흔하다. 이게 SSOT 원칙을 위반하는가? 만약 위반이라면 실무에서 어떻게 정당화하는가?

<details>
<summary>💡 해설</summary>

엄격히는 위반이다 — 서버 상태와 클라이언트 상태가 별도 채널을 가진다. 정당화 방법은 *도메인 분리*다. "서버 진실의 캐시"(React Query)와 "UI 모달 상태/필터 등"(Zustand)이 *겹치지 않는다*는 것을 코드 리뷰로 강제한다. 만약 둘이 같은 사실(예: 좋아요 수)을 표현하면 즉시 깨진다. 그래서 React Query의 `setQueryData`로 단방향 통일하거나, 도메인을 명확히 분리한다.

</details>

**Q2.** Compose의 Snapshot은 한 composition pass 안에서만 일관성을 보장한다. 그렇다면 *두 개의 다른 화면*(다른 Activity)에 같은 데이터가 보일 때 일관성은 누가 책임지는가?

<details>
<summary>💡 해설</summary>

Compose 자체가 아니라 *그 아래 데이터 계층*이 책임진다. 보통 Repository + Flow 패턴: 단일 `StateFlow`를 두 화면이 구독하면, Compose snapshot 메커니즘 위에 *애플리케이션 레벨 SSOT*가 한 층 더 쌓인다. 이게 깨지면(예: 두 ViewModel이 같은 데이터를 각자 fetch) 두 화면이 어긋난다. UI 일관성은 *레이어드*다.

</details>

**Q3.** `useSyncExternalStore`는 tearing을 감지하면 *동기적으로* 재렌더한다. 이게 왜 concurrent 모드의 이점을 부분적으로 무효화하지 않는가?

<details>
<summary>💡 해설</summary>

대부분의 경우 tearing은 *드물게* 일어난다 — 외부 store가 렌더 도중 바뀌어야 한다. 일반 경로에서는 비동기 concurrent 렌더가 잘 동작한다. tearing이 감지된 *그 렌더만* 동기 폴백된다. 즉 React는 "낙관적으로 concurrent, 비관적으로 sync"를 한다. 이건 DB의 OCC와 같은 정신: 충돌이 드물다고 가정하고 빠르게 가다가, 충돌이 감지되면 안전한 경로로 폴백.

</details>

---

<div align="center">

**[⬅️ 이전: 일관성 스펙트럼](./01-consistency-spectrum.md)** | **[다음: 낙관적 업데이트 ➡️](./03-optimistic-updates.md)**

</div>
