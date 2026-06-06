# 01. 명시적 통지 — Redux & React setState

> "변했어요!" 라고 *개발자가 직접* 외치는 방식.
> 가장 오래되고, 가장 예측 가능하며, 가장 거친(coarse-grained) 추적.

---

## 🎯 핵심 질문

1. Redux `dispatch`와 React `setState`는 *어떤 의미에서* "추적"인가? (사실 추적이 아니다 — *통지*다)
2. 왜 React는 "변경된 컴포넌트만"이 아니라 "변경된 컴포넌트의 *서브트리 전체*"를 다시 그리는가?
3. `useSelector(state => state.user.name)` 같은 셀렉터는 자동 추적과 *어떻게 다른가*?
4. over-subscription(과구독)과 under-subscription(누락) 중 React/Redux는 어느 쪽으로 기우는가?
5. SQL `UPDATE` 문이 본질적으로 *같은 모양*이라는 게 무슨 뜻인가?

---

## 🔍 왜 이게 존재하는가

반응성의 본질은 "상태 변화 → 의존자에게 알림 → 갱신"이다. *알림*을 누가 만드냐가 첫 갈림길이다.

- **명시적 통지**: 사람이 "지금 바뀌었어요" 라고 호출한다.
- **암시적 추적**: 시스템이 읽기를 가로채 *자동으로* 알림 경로를 만든다.

명시적 통지는 가장 단순하고 가장 디버깅이 쉽다. 변경의 출처가 코드에 *명백히 적혀 있기 때문*이다.

```js
// Redux: 변경은 항상 action을 통해서만
dispatch({ type: 'INCREMENT' });

// React: 변경은 항상 setState/dispatch를 통해서만
setCount(c => c + 1);
```

이 두 줄은 "이 시점에 상태가 바뀐다"를 *런타임이 아니라 코드가* 선언한다. 런타임은 그 호출이 들어올 때까지 아무것도 모른다.

> 자세한 메커니즘은 `frontend-state-management-deep-dive` 레포의
> [Redux: 단방향 데이터 흐름](../frontend-state-management-deep-dive/02-redux/01-philosophy.md) 챕터와
> [React Fiber Reconciliation](../frontend-state-management-deep-dive/03-react-internals/02-fiber.md) 챕터에서 다룬다.
> 이 문서는 *추적 방식의 한 극단으로서* 이를 자리매김한다.

---

## 😱 잘못된 이해 (Before)

### 오해 1: "React는 변경된 컴포넌트만 다시 그린다"

```jsx
function Parent() {
  const [count, setCount] = useState(0);
  return (
    <div>
      <button onClick={() => setCount(c => c+1)}>{count}</button>
      <ExpensiveChild />   {/* count랑 무관한데도 다시 호출됨 */}
    </div>
  );
}
```

`ExpensiveChild`는 `count`를 *읽지 않는다*. 하지만 `setCount`가 호출되면 React는 **`Parent`의 서브트리 전체를 다시 평가**한다. React는 "누가 무엇을 읽었는지" 추적하지 *않기* 때문이다.

### 오해 2: "Redux의 셀렉터는 자동 추적이다"

```js
const name = useSelector(state => state.user.name);
```

겉보기엔 "state.user.name에 의존" 같지만, 실제로는 *모든* dispatch마다 셀렉터가 다시 실행되고 결과를 이전과 `===`로 비교할 뿐이다. 의존성은 *코드의 형태*에 있을 뿐, *시스템이 기록*하지 않는다.

### 오해 3: "명시적 통지는 구식이고 비효율적이다"

오히려 정반대: 추적 비용이 0이고, 변경 시점이 명확해 *디버깅이 가장 쉽다*. 트레이드오프는 "갱신 범위가 거칠다"는 것이지, "느리다"가 아니다.

---

## ✨ 올바른 이해 (After)

명시적 통지의 진짜 정의는 이렇다.

> **"어떤 *값*이 어디서 읽혔는지"는 추적하지 않는다.**
> 대신 **"어떤 *컨테이너*가 바뀌었는지"를 사람이 선언**하고,
> 시스템은 그 컨테이너에 *구독한 영역*을 일괄 갱신한다.

| 개념        | Redux                          | React (useState)                    |
| ----------- | ------------------------------ | ----------------------------------- |
| 컨테이너    | store                          | 컴포넌트 인스턴스                   |
| 통지 호출   | `dispatch(action)`             | `setState(value)`                   |
| 구독 단위   | `useSelector` 호출하는 컴포넌트| 그 컴포넌트와 *그 자손 전부*        |
| 갱신 결정   | 셀렉터 결과 `===` 비교         | Fiber reconciliation + memo 비교    |
| 추적 비용   | 0 (런타임 추적 없음)           | 0                                   |

그리고 이 모양은 *데이터베이스의 SQL UPDATE*와 동형이다.

```sql
UPDATE users SET name = '김' WHERE id = 1;
-- "id=1 행이 바뀐다"를 개발자가 선언
-- DB는 그 행을 인덱스/뷰에 어떻게 반영할지를 결정
```

`dispatch`도 `UPDATE`도, **변경은 명령으로 들어온다**. 차이는 변경을 받은 후 *얼마나 영리하게 자신을 갱신하는가*이다.

---

## 🔬 내부 동작 원리

### Redux의 흐름

```
            dispatch(action)
                  │
                  ▼
        ┌────────────────────┐
        │ reducer(state, ac) │  순수함수, 새 state 반환
        └────────────────────┘
                  │
                  ▼
        store.setState(new)   ◄── 통지의 핵심
                  │
                  ▼
     모든 subscriber 호출 (useSelector 등)
                  │
                  ▼
   각자 셀렉터 실행 → 이전 결과와 === 비교
                  │
                  ▼
        변했으면 컴포넌트 rerender
```

핵심은 **"모든 subscriber가 매번 셀렉터를 다시 실행한다"**는 점이다. 추적된 의존성을 *조회하는 게 아니라*, 셀렉터를 *재계산해서 결과 동일성을 확인*한다.

### React setState의 흐름

```
       setState(v)
            │
            ▼
   해당 Fiber에 update 큐 push
            │
            ▼
   scheduler가 work loop 진입
            │
            ▼
   Fiber 서브트리 재귀적 reconcile
   ─ child가 React.memo면 props 비교 후 skip
   ─ 아니면 함수 컴포넌트 다시 호출
            │
            ▼
        diff → commit DOM
```

여기서도 *읽기 추적은 없다*. "이 컴포넌트가 변했다"는 선언만 있고, 자식들은 *자기가 변했는지 알 길이 없어서 일단 다시 평가*된다.

### DB와의 동형 매핑

| 단계        | Redux/React           | InnoDB                          |
| ----------- | --------------------- | ------------------------------- |
| 변경 선언   | `dispatch` / `setState`| `UPDATE` / `INSERT`            |
| 변경 적용   | reducer가 새 state    | undo log + 행에 새 버전 기록    |
| 통지        | subscriber 일괄 호출  | 변경 로그 → 인덱스 갱신 트리거  |
| 영향 결정   | 셀렉터 재계산 + 비교  | 인덱스 키 비교 후 변경 행만 반영|

핵심은 **"변경의 *출처*를 명령이 운반한다"**는 점에서 둘이 같다. 다음 문서들의 추적 방식들은 *출처를 시스템이 추론*한다는 점에서 다르다.

---

## 💻 실험으로 확인하기

### Mini-Redux로 통지의 본질 보기

```js
function createStore(reducer, initial) {
  let state = initial;
  const listeners = new Set();
  return {
    getState: () => state,
    dispatch(action) {
      state = reducer(state, action);
      listeners.forEach(l => l());  // ★ 일괄 통지
    },
    subscribe(l) { listeners.add(l); return () => listeners.delete(l); }
  };
}

const store = createStore(
  (s = { a: 0, b: 0 }, act) =>
    act.type === 'A' ? { ...s, a: s.a + 1 } : s,
  undefined
);

// b만 보는 구독자도 a 변경에 깨어난다
store.subscribe(() => console.log('listener fired, b=', store.getState().b));
store.dispatch({ type: 'A' });  // → 'listener fired, b= 0'
```

`b`만 보는 코드도 모든 dispatch에 반응한다. 셀렉터의 동일성 비교가 *체크포인트*일 뿐, *읽기 추적*은 일어나지 않는다.

### React에서 over-render 측정

```jsx
let renders = 0;
function Child() { renders++; return <div>child</div>; }

function App() {
  const [n, setN] = useState(0);
  return <><button onClick={() => setN(n+1)}>+</button><Child/></>;
}
// 클릭 5번 → renders = 5 (Child는 n과 무관해도 렌더)
```

`React.memo(Child)`로 감싸면 0이 된다. 즉 명시적 통지의 갱신 범위는 *기본적으로 서브트리 전체*이며, *명시적으로 가지치기*해야 좁아진다.

---

## 📊 측정/비교

| 항목                | Redux + useSelector       | React setState (memo 없음) | Proxy (다음 글) | Signal (다음 글)     |
| ------------------- | ------------------------- | -------------------------- | --------------- | -------------------- |
| 갱신 범위           | 구독 컴포넌트 전체        | 호출 Fiber의 서브트리      | 사용 객체별     | 값별 (텍스트 노드까지)|
| 추적 비용 (write)   | 0                         | 0                          | O(읽힌 키 수)   | O(읽힌 신호 수)      |
| 추적 비용 (read)    | 셀렉터 매번 재실행        | 0                          | get 트랩 비용   | 등록 비용 (push 한 번)|
| 디버깅 용이성       | 매우 높음 (action 로그)   | 높음                       | 중간            | 중간                 |
| 누락 가능성         | 가능 (셀렉터 식별성)      | 거의 없음 (과갱신으로 보완)| 가능 (새 속성)  | 가능 (조건부 읽기)   |

---

## 🤔 트레이드오프

**얻는 것**
- *예측 가능성*: 변경의 모든 진입점이 코드에 있다.
- *시간여행 디버깅*: action 리플레이가 가능하다.
- *추적 오버헤드 0*.

**잃는 것**
- *세밀함*: 컴포넌트보다 작은 단위로 잘게 갱신 못 한다 (memo로 *수동* 가지치기 필요).
- *보일러플레이트*: 모든 변경이 명시되어야 한다.
- *동기화의 어려움*: 같은 데이터를 두 store에 두면 양쪽 dispatch가 필요.

---

## 📌 핵심 정리

```
명시적 통지 = "변했다"를 사람이 선언, 영향은 컨테이너 단위
  ├ Redux:  dispatch → 전 subscriber → 셀렉터 비교
  ├ React:  setState → Fiber 서브트리 재평가
  └ DB:     UPDATE   → 행 + 의존 인덱스 갱신

★ 추적 비용 0, 갱신 범위 거침, 디버깅 최강
```

다음 글 → **`02-proxy-auto-tracking.md`**: 그러면 *읽기를 가로채* 추적해보면 어떨까. MobX와 Valtio의 Proxy 자동 추적으로 옮겨간다.

---

## 🤔 생각해볼 문제

1. **셀렉터에 `state.users.find(u => u.id === 1).name`을 적었다. 어떤 dispatch에서 컴포넌트가 다시 렌더될까?**
2. **React에서 부모만 setState 했는데 모든 자식이 렌더되는 걸 "자동 추적"으로 막으려면 시스템이 무엇을 알아야 할까?**
3. **`UPDATE users SET name='김' WHERE id=1`과 `dispatch({type:'UPDATE_USER_NAME', id:1, name:'김'})`을 *같다*고 말하려면 어떤 추상화 층에서 봐야 할까?**

<details>
<summary>💡 해설</summary>

**1.** 모든 dispatch에서 셀렉터가 재실행되고, `users` 배열이 새 참조로 바뀌면 `find`도 *새 객체*를 반환할 수 있어 `===` 비교가 실패해 렌더된다. id가 1이 아닌 유저가 바뀌었는데도. 이게 명시적 통지의 *over-subscription* 함정이다. `reselect`의 메모이즈가 이 문제를 손으로 메우는 도구다.

**2.** "이 컴포넌트가 어떤 *값*을 읽었나"를 런타임이 알아야 한다. 즉 읽기를 가로채는 메커니즘 — Proxy, getter 등. 다음 두 문서의 주제다.

**3.** *"누군가 명령으로 상태 변경을 선언했고, 시스템은 그 명령을 받은 후에야 의존자를 깨운다"* 라는 *통신 패턴* 수준에서. 데이터 모델·언어·실행 환경은 다르지만, **변경 전파의 트리거가 외부 명령이라는 점**이 동형이다. Chapter 4에서 InnoDB MVCC가 이 같은 명령을 받고 *어떻게 다른 트랜잭션에게 보일지*를 결정하는지로 이어진다.

</details>

---

<div align="center">

**[⬅️ 이전 챕터](../reactivity-foundations/05-comparison-frame.md)** | **[다음: Proxy 자동 추적 ➡️](./02-proxy-auto-tracking.md)**

</div>
