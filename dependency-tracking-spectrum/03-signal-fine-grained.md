# 03. Signal 세밀 추적 — SolidJS, Preact, Vue 3 ref

> 객체의 *키*도, 컴포넌트의 *경계*도 아니다.
> **값 그 자체가 노드**가 되어, 읽힌 곳만 정확히 갱신된다.

---

## 🎯 핵심 질문

1. Signal의 "값 단위 추적"은 Proxy의 "키 단위 추적"과 *어떻게* 다른가?
2. SolidJS에서 `<div>{count()}</div>`는 컴포넌트가 *다시* 실행되지 않는데, 그게 어떻게 가능한가?
3. `createSignal`, `createEffect`, `createMemo`는 같은 기본 블록의 *세 변형*인가?
4. Signal이 *DB의 행 단위 락*보다 세밀한 이유는?
5. "컴포넌트가 사라진" Signal 모델이 React의 함수형 UI 모델과 *호환*되는가?

---

## 🔍 왜 이게 존재하는가

Proxy 추적은 "키 단위"라는 더 세밀한 갱신을 줬다. 하지만 거기서 한 발 더 나아갈 수 있다.

> "키"는 *객체에 묶인* 단위다. 값은 객체 없이도 존재할 수 있다.
> *값 자체*를 1차 시민(first-class node)으로 만들면, 더 세밀하고 더 합성 가능해진다.

이것이 Signal이다. SolidJS의 `createSignal`, Preact의 `signal()`, Vue 3의 `ref`, Svelte 5의 `$state`, Angular의 `signal()`이 모두 같은 아이디어를 공유한다.

```js
// SolidJS
const [count, setCount] = createSignal(0);
createEffect(() => console.log(count()));  // count()만 의존
```

핵심은 **`count()` 호출 자체가 "구독"**이라는 점이다. Proxy처럼 객체 가로채기가 아니라, *함수 호출*이 트래킹 포인트다.

> 더 깊은 비교 — SolidJS의 fine-grained reactivity, Vue 3 ref의 내부 — 는
> `frontend-state-management-deep-dive` 레포의
> [Signal 모델](../frontend-state-management-deep-dive/04-signal/01-fine-grained.md) 챕터에 위임한다.

---

## 😱 잘못된 이해 (Before)

### 오해 1: "Signal은 Hooks의 신버전"

Hooks(useState 등)는 *컴포넌트 함수의 재실행*을 전제한다. Signal은 *재실행하지 않는다*. 두 모델은 같은 문제의 다른 답이다. SolidJS의 컴포넌트 함수는 마운트 시 *딱 한 번* 실행되고, 이후 갱신은 effect들이 자기 자리에서 일어난다.

### 오해 2: "Signal 추적은 컴파일 마법이다"

Signal 추적은 *순수 런타임* 메커니즘이다. Svelte 5/Vue/SolidJS의 JSX 컴파일러는 *문법 설탕*을 풀어줄 뿐이고, 추적의 본질은 "getter가 currentObserver에 자신을 push" 한 줄이다.

### 오해 3: "값 단위 = Proxy 키 단위와 사실 같다"

다르다. Proxy는 *"이 객체 안에서 어떤 키"* 추적이다. 같은 객체 두 키는 *그 객체*를 통해서만 묶인다. Signal은 어떤 객체에도 묶이지 않은 *독립 노드*다. 합성(`createMemo`)이 자연스럽고, 두 신호의 파생값을 만드는 비용이 0에 가깝다.

---

## ✨ 올바른 이해 (After)

Signal의 정의:

> **값을 (getter, setter) 쌍으로 감싸고, getter 호출이 *현재 effect*를 자신의 구독자 집합에 등록한다.**
> setter가 호출되면 등록된 effect들을 깨운다.

추적의 단위 비교:

```
명시적 통지 ──► "스토어가 바뀜"        (가장 거침)
Proxy ────────► "(obj, key)가 바뀜"
Signal ───────► "이 값 노드가 바뀜"     (가장 세밀)
```

SolidJS의 진짜 신박한 점은 다음이다.

```jsx
function Counter() {
  const [n, setN] = createSignal(0);
  return <button onClick={() => setN(n() + 1)}>{n()}</button>;
}
```

이 컴포넌트는 *마운트 시 한 번만 실행된다*. `{n()}` 자리에는 *텍스트 노드를 갱신하는 미니 effect*가 들어간다. 클릭 → effect만 실행 → 텍스트 노드만 바뀜. 컴포넌트 함수는 다시 호출되지 *않는다*.

### DB의 행 단위 추적과 비교

| 추적 단위        | UI                | DB                            |
| ---------------- | ----------------- | ----------------------------- |
| 거친(coarse)     | 컴포넌트/서브트리 | 테이블/페이지                 |
| 중간             | 객체 키 (Proxy)   | 행 단위 락                    |
| 세밀(fine)       | **값 노드 (Signal)** | 컬럼 단위 트리거 (드묾)    |

Signal이 행 단위 락보다 *세밀하다*고 말하는 건 이런 의미다. DB는 보통 "행"이 가장 작은 변경 단위인데, UI에서는 한 행 안의 한 셀에 해당하는 *값 하나*가 노드가 될 수 있다.

---

## 🔬 내부 동작 원리

### 미니 Signal 구현

```js
let currentObserver = null;
const stack = [];

function createSignal(v) {
  const subs = new Set();
  const read  = () => {
    if (currentObserver) subs.add(currentObserver);  // ★ 자기 등록
    return v;
  };
  const write = (nv) => {
    if (Object.is(v, nv)) return;
    v = nv;
    [...subs].forEach(e => e.run());                 // ★ 일괄 깨움
  };
  return [read, write];
}

function createEffect(fn) {
  const effect = {
    run() {
      stack.push(currentObserver);
      currentObserver = effect;
      try { fn(); } finally { currentObserver = stack.pop(); }
    }
  };
  effect.run();
}

function createMemo(fn) {
  const [r, w] = createSignal();
  createEffect(() => w(fn()));   // 파생 = effect + signal
  return r;
}
```

`createMemo`가 *그저 effect+signal의 합성*이라는 사실을 보라. 세 API가 같은 기본 블록의 변형이다.

### 흐름

```
   createSignal(0) ─► (read, write)
        │
   createEffect(() => console.log(read()))
        │
   currentObserver = effect; effect 실행
        │
   read() 호출 → subs.add(effect)
        │
   write(1) → subs 안의 effect.run() → effect 재실행
```

### Proxy와의 결정적 차이

```
Proxy:  state.count++  ── set 트랩 ── trigger(state, 'count')
                          ↑ 객체와 키가 함께 운반됨

Signal: setCount(c+1)  ── write 함수가 직접 자기 subs 호출
                          ↑ 객체 매개 없음, 노드가 *자율*
```

이 자율성 덕분에 Signal은 *어디든 들고 다닐 수 있다*. 컴포넌트 밖에서, 모듈 어디에서나 그냥 값처럼.

### SolidJS의 컴파일 트릭

JSX `<div>{count()}</div>`는

```js
const el = document.createElement('div');
const text = document.createTextNode('');
createEffect(() => text.data = String(count()));  // ← 미니 effect
el.append(text);
```

로 컴파일된다. 컴포넌트 함수는 *DOM 만들고 effect들 설치하고 끝*. 갱신은 effect 안에서 일어난다. 이게 "컴포넌트가 사라진다"의 정체.

---

## 💻 실험으로 확인하기

### Solid 스타일로 갱신 범위 측정

```js
let renders = 0;
const [a, setA] = createSignal(1);
const [b, setB] = createSignal(2);
const sum = createMemo(() => { renders++; return a() + b(); });

createEffect(() => console.log('sum=', sum()));
// 출력: sum= 3, renders=1

setA(10);  // 출력: sum= 12, renders=2
setB(20);  // 출력: sum= 30, renders=3

// 비교: Redux라면 a, b를 담은 store에 어떤 dispatch든 모든 셀렉터 재실행
// Proxy라면 (state,'a') (state,'b')의 set이 트리거하지만 동일 reaction
// Signal이라면 정확히 a 또는 b만 트리거됨
```

### 조건부 의존성 자동 정리

```js
const [flag, setFlag] = createSignal(false);
const [x, setX] = createSignal(0);
const [y, setY] = createSignal(0);

createEffect(() => console.log(flag() ? x() : y()));
// 첫 실행: flag, y에 구독
setX(99);   // 반응 없음 (정확)
setFlag(true);  // 실행 → 이제 flag, x에 구독, y는 자동 해제
setY(99);   // 반응 없음
setX(100);  // 반응
```

매 실행 시 *옛 구독은 해제하고 새 구독을 그린다*. 이것이 fine-grained의 또 다른 강점.

---

## 📊 측정/비교

| 항목                   | Redux         | Proxy          | **Signal**            | Compose (다음) |
| ---------------------- | ------------- | -------------- | --------------------- | -------------- |
| 추적 단위              | 컴포넌트       | 객체 키        | **값 노드**           | 위치(slot)     |
| 갱신 범위 (counter+다른뷰) | 양쪽 다 렌더 | 양쪽 reaction  | **카운터 텍스트만**   | 그 위치만      |
| 컴포넌트 재실행        | 자주           | 자주           | **마운트 시 1회**     | 스마트 스킵    |
| 합성(memo) 비용        | reselect 별도 | computed 별도  | **effect+signal 결합**| derivedState   |
| 디버깅                 | action 로그    | reaction 그래프| 신호 의존도 도구       | recomposer 로그|

---

## 🤔 트레이드오프

**얻는 것**
- *가장 세밀한 갱신* — 텍스트 노드까지.
- *컴포넌트 재실행 0* (SolidJS 류).
- *조건부 의존성 자동 추적*.

**잃는 것**
- *멘탈 모델 전환*: "함수가 매번 실행된다"는 React 직관과 다름.
- *getter 호출 강제*: `count`가 아니라 `count()` — 잊으면 정적 값.
- *생태계 단절*: React 컴포넌트는 그대로 호환되지 않음 (Solid는 별도 프레임워크).

---

## 📌 핵심 정리

```
Signal = 값 노드가 자기 구독자를 안다. getter 호출 = 구독.
  ├ SolidJS / Preact Signals / Vue 3 ref / Angular signal
  ├ createMemo = createEffect + createSignal 합성
  └ 컴포넌트 재실행 없이 텍스트 노드 단위 갱신

★ 스펙트럼의 가장 세밀한 끝 — 추적 비용은 등록 한 번뿐
```

다음 글 → **`04-position-memory.md`**: 그런데 *함수형 UI*에서 "이 호출이 어떤 인스턴스인지"는 어떻게 식별할까. Jetpack Compose의 *위치 기억(Positional Memoization)* 으로 갈아탄다.

---

## 🤔 생각해볼 문제

1. `createMemo(() => a() + b())`가 의존하는 `a, b` 중 *둘 다* 같은 frame에 변할 때, memo는 한 번만 재계산되는가, 두 번인가?
2. SolidJS 컴포넌트가 "마운트 시 한 번만 실행"되는데도 *조건부 렌더링*(`<Show when={...}>`)이 가능한 이유는?
3. Signal을 *행 단위가 아닌 값 단위*로 본 DB가 있다면(가설), 그 DB는 어떤 보장과 어떤 한계를 가질까?

<details>
<summary>💡 해설</summary>

**1.** 구현에 따라 다르지만 SolidJS는 *배칭*이 있어 동기 블록 내 여러 set은 한 번에 합쳐져 memo도 한 번만 재계산된다. 배칭 없는 순진 구현이라면 두 번. "한 번"으로 만드는 것이 reactivity의 *glitch 방지*의 핵심.

**2.** `<Show when={cond}>`는 컴파일러가 *effect*로 변환한다. cond signal이 바뀌면 effect 안에서 DOM 노드를 다시 만들고 자식 effect들을 마운트/언마운트한다. 컴포넌트 함수 자체는 안 돌지만, *내부 effect*가 trees of effects를 동적으로 짓는다.

**3.** 보장: 행보다 세밀한 변경 단위 → 동시성 충돌 감소. 한계: 행 ID + 컬럼 키의 곱이 노드 폭발, 트랜잭션 격리 정의가 어려움 ("내가 본 값 노드가 일관적인가?"의 의미가 흐려짐). Chapter 4의 "스냅샷 일관성"이 정확히 이 질문에 답하는 자리.

</details>

---

<div align="center">

**[⬅️ 이전: Proxy 자동 추적](./02-proxy-auto-tracking.md)** | **[다음: 위치 기억 ➡️](./04-position-memory.md)**

</div>
