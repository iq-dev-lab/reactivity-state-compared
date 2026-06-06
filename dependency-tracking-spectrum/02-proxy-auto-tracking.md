# 02. Proxy 자동 추적 — MobX & Valtio

> 사람이 알리지 않아도 *읽기 자체가* 구독을 만든다.
> JavaScript `Proxy`가 모든 접근을 가로채는 순간, 추적은 *암시적*이 된다.

---

## 🎯 핵심 질문

1. Proxy `get` 트랩 안에서 *무엇을* 어디에 등록해야 자동 추적이 성립하는가?
2. MobX의 `observable` 객체와 Vue 3의 `reactive` 객체는 같은 아이디어인가, 다른가?
3. 왜 Proxy 추적은 *깊은 객체*와 *배열 인덱스*에서 까다로워지는가?
4. Proxy 추적이 만든 의존성 그래프와 InnoDB의 *read view*는 어떤 의미에서 같은가?
5. Redux의 명시적 통지에 비해 *무엇을 얻고, 무엇을 잃는가*?

---

## 🔍 왜 이게 존재하는가

명시적 통지(Chapter 2-01)의 가장 큰 비용은 **"개발자가 의존성을 일일이 선언해야 한다"**는 점이었다. 셀렉터, `useMemo` 디펜던시 배열, `connect()`의 mapStateToProps — 모두 *수동 의존성 표기*다.

Proxy 자동 추적의 발상은 단순하다.

> 코드가 `state.user.name`을 *읽는 순간*,
> 그 읽기를 가로채서 "이 reaction은 `user.name`에 의존한다"고 기록하자.

이러면 *의존성 선언이 사라진다*. 코드는 그냥 객체를 읽고 쓰고, 시스템이 알아서 그래프를 만든다.

```js
// MobX
const s = observable({ count: 0, name: 'A' });
autorun(() => console.log(s.count));  // count만 읽음 → count에만 구독
s.name = 'B';  // 반응 없음
s.count++;    // 반응!
```

> JS의 Proxy 의미론 자체는 `javascript-deep-dive` 레포의
> [Proxy & Reflect](../javascript-deep-dive/06-meta/01-proxy-reflect.md) 챕터에서 다룬다.
> 이 문서는 *추적 스펙트럼의 한 점으로서* Proxy를 위치시킨다.

---

## 😱 잘못된 이해 (Before)

### 오해 1: "Proxy는 마법이다 — 어떤 객체든 추적된다"

```js
const s = observable({ items: [] });
autorun(() => console.log(s.items[0]?.name));

s.items.push({ name: '신상' });   // 잡힐까?
s.items[0].name = '리뉴얼';      // 잡힐까?
```

답: 라이브러리 구현과 *프록시 재귀화* 정책에 따라 다르다. MobX는 push도 잡고, 새로 들어온 객체도 *읽혀야* 비로소 추적 대상이 된다. 즉 "모든 접근이 잡힌다"는 직관은 **읽힌 적 없는 경로에는 적용되지 않는다**.

### 오해 2: "Proxy 추적은 항상 가장 세밀하다"

Proxy는 *키 단위*다. 하지만 Signal(다음 글)은 *값 자체가 노드*다. 같은 키 안의 부분 변화는 Proxy도 결국 그 키 전체를 통지로 처리한다. "프록시가 세밀함의 최대치"는 *틀리다*.

### 오해 3: "Proxy = Object.defineProperty의 신버전"

`defineProperty`는 *알려진 키*만 가로챈다. Proxy는 *임의 키*를 가로챈다. 동적 키, `in` 연산자, `delete`, `Object.keys()` 모두 트랩이 있다. Vue 2 → Vue 3의 가장 큰 점프가 정확히 이 차이였다.

---

## ✨ 올바른 이해 (After)

Proxy 자동 추적의 정의:

> **객체 접근을 가로채, *현재 실행 중인 reaction*을 (객체, 키) 쌍에 등록한다.**
> 쓰기 시 그 쌍에 등록된 reaction들을 깨운다.

핵심 자료구조는 두 개의 맵이다.

```
WeakMap<Object, Map<Key, Set<Reaction>>>
   │              │       └─ 이 (obj, key)에 의존하는 effects
   │              └─ 객체 내부 키 단위 의존자 모음
   └─ 객체별, GC 시 자동 정리
```

읽기 = "current reaction 있으면, 이 (obj, key)의 Set에 자기 자신을 push".
쓰기 = "그 Set의 모든 reaction을 다시 실행 큐에 넣음".

### Redux와의 결정적 차이

| 차원         | Redux (명시적)                      | MobX/Valtio (Proxy)             |
| ------------ | ----------------------------------- | ------------------------------- |
| 의존성       | 셀렉터의 *모양*에 암묵적            | (obj, key) 그래프로 *실체화*    |
| 구독자       | "store를 본 컴포넌트들"             | "이 키를 읽은 reaction들"        |
| 변경 판단    | 결과값 `===` 비교                   | (obj, key) 키 매칭              |
| 누락 원인    | 셀렉터가 다른 키를 통과해 읽음      | 분기 안에 숨겨진 읽기, 동적 키  |

### DB의 read view와의 연결

InnoDB 트랜잭션은 시작 시점의 *read view*(어떤 트랜잭션의 변경을 볼지)를 구성한다. 그리고 *읽은 행*들은 락(또는 MVCC 스냅샷) 측면에서 추적된다. Proxy 자동 추적과 같은 모양이다.

```
Proxy autorun(() => f(state))
  - f가 실행되며 (obj, key)들 읽음 → 자동 등록
  - 다음 write 때, 그 키에 등록된 reaction 깨움

InnoDB SELECT ... (트랜잭션 내)
  - 읽힌 행들의 버전이 read view에 고정
  - 다른 트랜잭션의 commit이 이 트랜잭션 가시성에 영향
```

둘 다 **"읽음 = 의존이 생긴다"**는 한 줄짜리 원리다. Chapter 4에서 다시 만난다.

---

## 🔬 내부 동작 원리

### MobX-스타일 미니 구현

```js
let currentReaction = null;
const deps = new WeakMap();  // obj -> Map<key, Set<reaction>>

function track(obj, key) {
  if (!currentReaction) return;
  let m = deps.get(obj);
  if (!m) deps.set(obj, m = new Map());
  let s = m.get(key);
  if (!s) m.set(key, s = new Set());
  s.add(currentReaction);          // ★ 자기 등록
}

function trigger(obj, key) {
  const m = deps.get(obj); if (!m) return;
  const s = m.get(key);    if (!s) return;
  [...s].forEach(r => r());        // ★ 일괄 깨움
}

function reactive(obj) {
  return new Proxy(obj, {
    get(t, k, r) {
      track(t, k);
      const v = Reflect.get(t, k, r);
      return typeof v === 'object' && v ? reactive(v) : v;  // 깊은 추적
    },
    set(t, k, v, r) {
      const old = t[k];
      const ok = Reflect.set(t, k, v, r);
      if (old !== v) trigger(t, k);
      return ok;
    }
  });
}

function autorun(fn) {
  const run = () => { currentReaction = run; try { fn(); } finally { currentReaction = null; } };
  run();
}
```

### 흐름 다이어그램

```
   reactive(obj) ──► Proxy 인스턴스
        │
   autorun(() => state.a + state.b.c)
        │           ▲
        ▼           │ get 트랩이 (state,'a'), (state.b,'c')에 자기 등록
   currentReaction = run
        │
        ▼
   상태 쓰기: state.a = 9
        │
   set 트랩 ─► trigger(state, 'a') ─► 등록된 run 호출
```

### 한계: 잡히지 않는 패턴

```js
const s = reactive({});
autorun(() => console.log(s.newKey));    // ① 읽힌 적 있음
s.newKey = 1;                           // get 트랩이 트리거함, 추적됨
delete s.newKey;                        // ② deleteProperty 트랩 필요
const a = reactive([]);
autorun(() => console.log(a.length));    // length 읽음
a.push(1);                              // 'length' 와 '0' 모두에 set 발생
                                        // 라이브러리가 어떻게 트리거하느냐가 관건
```

새 속성 추가, 배열 변형 메서드, `Map`/`Set` 같은 컬렉션 — 라이브러리마다 별도 처리(MobX는 `observableArray`, Vue 3는 `collectionHandlers`)를 만들어 채운다.

---

## 💻 실험으로 확인하기

```js
const state = reactive({ a: 1, b: { c: 10 } });

let runs = 0;
autorun(() => { runs++; void state.a; });

state.b.c = 99;  // 반응 없음 (b.c 안 읽었으므로)
state.a = 2;     // 반응!
console.log(runs);  // 2 (초기 1 + a 변경 1)
```

이제 *분기*가 들어오면 어떻게 되는지:

```js
const s = reactive({ flag: false, x: 0, y: 0 });
autorun(() => { console.log(s.flag ? s.x : s.y); });
//  처음엔 flag=false → y만 읽음 → y에만 구독
s.x = 7;   // 반응 없음 (정확)
s.flag = true;  // 반응 → 이번엔 x를 읽음 → 이제 x에도 구독
s.x = 8;   // 반응 (성공)
```

**이게 자동 추적의 진짜 강점이다**: 의존성이 *런타임 분기를 따라 자기 모양을 바꾼다*. Redux 셀렉터로 같은 걸 정확히 하려면 if 두 갈래로 명시해야 한다.

---

## 📊 측정/비교

| 항목                | Redux + selector      | MobX/Valtio (Proxy)        | Signal (다음)        |
| ------------------- | --------------------- | -------------------------- | -------------------- |
| 의존성 그래프 실체 | 없음 (코드 형태에 암묵) | (obj, key) 맵으로 실체화   | (signal, effect) 쌍 |
| 추적 단위           | 컴포넌트              | 객체 키                    | 값(signal) 자체      |
| 분기 추적           | 수동                  | 자동                       | 자동                 |
| 새 키 처리          | 자동                  | 트랩 필요 (지원)           | 노드를 새로 만드는 식|
| 디버깅              | action 로그           | reaction 그래프 도구 필요  | 신호별 의존도 표시   |
| 메모리              | 낮음                  | (obj, key) 맵 비용         | 신호 노드 비용       |

---

## 🤔 트레이드오프

**얻는 것**
- *제로 보일러플레이트*: 일반 객체처럼 쓰면 끝.
- *런타임 분기 따라가는 의존성*.
- *세밀한 갱신*: 키 단위.

**잃는 것**
- *예측 가능성 일부*: "왜 이게 반응했지/안 했지"가 그래프를 봐야 보인다.
- *Proxy 제약*: 일부 환경(IE, 구형 RN), `===` 동일성 깨짐 가능, `instanceof` 주의.
- *컬렉션·동적 키 처리의 복잡도*가 라이브러리 내부에 숨음.

---

## 📌 핵심 정리

```
Proxy 자동 추적 = 읽기 트랩이 (obj, key) → reaction 그래프를 실체화
  ├ MobX:    observable + autorun/reaction
  ├ Valtio:  proxy + useSnapshot
  ├ Vue 3:   reactive + watchEffect
  └ DB유사:  InnoDB read view (읽힌 행이 의존성 됨)

★ 분기 따라가는 자동 의존성 / 갱신 단위는 키 / 새 키·컬렉션은 트랩이 메움
```

다음 글 → **`03-signal-fine-grained.md`**: "키 단위"도 충분히 세밀하지 않다. *값 자체*를 노드로 보는 Signal로 한 단계 더 내려간다.

---

## 🤔 생각해볼 문제

1. `autorun(() => state.user.profile.address.city)`에서 `state.user.profile`을 *통째 교체*하면 무슨 일이 일어나는가? 추적은 어떻게 갱신되는가?
2. Proxy 자동 추적과 InnoDB read view를 "같은 본질의 다른 구현"이라 부를 수 있는 *공통 형식적 정의*는 무엇인가?
3. Proxy로는 추적이 어려운 패턴 하나를 들고, 그것을 Signal이라면 어떻게 해결할지 상상해보라.

<details>
<summary>💡 해설</summary>

**1.** 첫 실행에서 `(state,'user')`, `(user,'profile')`, `(profile,'address')`, `(address,'city')`가 모두 등록된다. `state.user.profile = {...}`를 하면 `(user,'profile')` 트리거 → autorun 재실행 → 새 profile/address/city의 *새 객체*에 대해 다시 등록된다. *과거 객체*의 의존성은 다음 GC에서 정리(WeakMap 키이므로). **자동 추적은 매 실행마다 그래프를 새로 그린다**는 점이 핵심.

**2.** "*실행 컨텍스트 C가 자료 단위 D를 읽으면, D의 다음 변경은 C에 알려진다*" 라는 추상. Proxy의 (obj,key), InnoDB의 (row, version) 모두 D의 한 인스턴스다. Chapter 4에서 이 추상을 더 엄밀히 다룬다.

**3.** 예: `arr.reduce((s,x) => s + x.price, 0)`. Proxy는 배열 length와 각 인덱스를 읽으므로 어떤 요소든 변하면 전체가 재실행된다. Signal이라면 각 `x.price`를 *개별 노드*로, total을 *파생 노드*로 두어 *바뀐 항목 하나만* 차분 갱신 가능. — 다음 문서 주제.

</details>

---

<div align="center">

**[⬅️ 이전: 명시적 통지](./01-explicit-notification.md)** | **[다음: Signal 세밀 추적 ➡️](./03-signal-fine-grained.md)**

</div>
