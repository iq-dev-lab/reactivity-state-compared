# 04. UI tearing — 같은 트리에서 다른 값을 보는 화면

> 동시 렌더는 *시간을 잘게 쪼개* 일을 나눈다. 그 사이에 외부 상태가 바뀌면 한 화면이 *두 시점*을 섞어 보인다. `useSyncExternalStore`는 이 균열을 막는다.

## 🎯 핵심 질문

1. tearing이란 정확히 어떤 현상이고, 왜 React 18 *이후*에만 두드러지는가?
2. 외부 store와 React state의 차이는 무엇이고, 왜 batch만으로는 부족한가?
3. `useSyncExternalStore`의 `getSnapshot`이 *일관된 한 버전*을 어떻게 보장하는가?
4. 이 문제는 단일 스레드 JS에도 왜 일어나는가?
5. tearing은 사실 *DB가 70년대에 풀었던 문제*의 재발견인가?

## 🔍 왜 이게 존재하는가

### React 18 동시 렌더가 바꾼 것

React 17까지 렌더는 *동기적 한 호흡*이었다. 한 번 시작하면 끝까지 간다. 그 사이에 자바스크립트의 다른 코드가 끼어들 수 없으니 *상태가 도중에 변할 수도 없다*.

React 18은 그 호흡을 끊었다. 렌더가 *작업 단위*로 쪼개지고, 중간에 브라우저에 양보(yield)한다. 이 양보 사이에 외부 store가 자기 스케줄로 변경되면 — *렌더 안에서* 두 번 같은 store를 읽었을 때 다른 값이 돌아온다. 한 컴포넌트가 옛 값을, 다른 컴포넌트가 새 값을 화면에 그리면 — **tearing**.

### 외부 store가 문제인 이유

React state(`useState`, `useReducer`)는 React의 lane 시스템 안에서 *시간 여행 가능한* 값으로 관리된다. 한 렌더는 *한 lane의 한 버전*만 본다.

외부 store(zustand, redux의 `useSelector`, custom EventEmitter, browser API)는 *지금 이 순간의 값*만 노출한다. 렌더가 양보 후 재개될 때 그 값이 바뀌어 있다면 동일 렌더 안에서 *서로 다른 두 값*을 받는다.

### DB 쪽 출발점

DB는 이걸 50년 전에 풀었다. 한 트랜잭션이 같은 행을 두 번 읽었을 때 *다른 값이 보이면* "non-repeatable read"라 부르고, 격리 수준 `REPEATABLE READ`가 막는다. MVCC는 *읽기 시점에 스냅샷을 고정*해서 트랜잭션 내내 같은 버전을 보게 한다. **React의 `useSyncExternalStore`는 같은 발상이다.**

## 😱 잘못된 이해 (Before)

**오해 1 — "JS는 단일 스레드인데 tearing이 왜?"**
tearing은 *진정한 동시성*이 아니라 *렌더의 분할*에서 온다. 양보 → 외부 변경 → 재개. 단일 스레드라도 시간이 *나뉘면* 균열이 생긴다.

**오해 2 — "batch만 잘 쓰면 tearing은 안 일어난다."**
batch는 *쓰기 쪽* 일관성이다. *읽기 쪽*에서 시간이 쪼개진 상황엔 영향 없다. 외부 store가 *언제* 바뀌었느냐가 아니라 *렌더 중간에* 바뀌었느냐가 핵심.

**오해 3 — "tearing은 이론적 문제일 뿐 실제로 잘 안 보인다."**
대량 리스트, 외부 EventEmitter 기반 store(socket.io, push 알림), `transition` 안에서 흔히 재현된다. 화면 일부는 새 값, 일부는 옛 값으로 *동시에 그려진다*.

## ✨ 올바른 이해 (After)

tearing = **동시 렌더가 시간 단위로 쪼개진 동안 외부 상태가 변하여, *같은 commit*에 *두 버전*이 섞인 상태**.

해법 = **렌더 동안 외부 store에 대해 *일관된 한 스냅샷*을 약속**.

`useSyncExternalStore(subscribe, getSnapshot)`이 그 약속을 React에 등록한다. React는 렌더 전체에서 `getSnapshot()`이 같은 값을 돌려준다고 *신뢰*하고, 만약 렌더 도중 변경 알림이 오면 *그 렌더를 폐기하고 다시 시작*한다.

## 🔬 내부 동작 원리

### tearing이 만들어지는 순간 — 시간선

```
시간 →

렌더 시작 ──┐
            │ 컴포넌트 A: store.value → 1
            │ (yield)
            │           ◀── store가 외부에서 2로 변경
            │ 컴포넌트 B: store.value → 2
            │ commit
            ▼

화면: A는 1, B는 2 → tearing
```

### `useSyncExternalStore`가 막는 방식

```
렌더 시작 ──┐
            │ A: getSnapshot() → 1   (React가 1 기억)
            │ (yield)
            │           ◀── store 변경 알림 → React가 *이 렌더 폐기*
            │ B: getSnapshot() → ...
            │ (재시작)
            │ A: getSnapshot() → 2
            │ B: getSnapshot() → 2
            │ commit (2 일관)
            ▼
```

React는 commit 직전에 모든 `useSyncExternalStore` 인스턴스의 `getSnapshot()`을 다시 호출해 *렌더 중에 봤던 값과 같은지* 검증한다. 다르면 *렌더 폐기 + 재시작* (이를 "tearing detection"이라 한다).

### `getSnapshot`의 계약

- **immutable한 값**을 돌려줘야 한다. 객체라도 변경 시 새 참조여야 한다.
- **두 번 호출하면 같은 값** (변경 없는 한). React가 `Object.is`로 비교한다.
- `subscribe`가 알린 *후*에 `getSnapshot` 값이 변해야 한다 (알림 후 일관성).

### 동형: MVCC read view

InnoDB는 `REPEATABLE READ`에서 트랜잭션 시작 시 *read view*를 고정한다. 같은 행을 100번 읽어도 *그 트랜잭션 내내* 같은 버전이 보인다. 다른 트랜잭션이 변경/커밋해도 *내 read view*는 안 바뀐다.

`useSyncExternalStore` ↔ MVCC read view:

| 측면 | `useSyncExternalStore` | InnoDB MVCC |
|---|---|---|
| 일관 단위 | 한 렌더 | 한 트랜잭션 |
| 스냅샷 식별 | (암묵, 렌더 내) | 트랜잭션 ID + view |
| 변경 감지 | `subscribe` 콜백 | undo log |
| 일관 위반 시 | 렌더 폐기 → 재시도 | (해당 없음, 항상 일관) |

### 다이어그램 — 같은 본질

```
   React 렌더 (시간 쪼개짐)            DB 트랜잭션 (시간 쪼개짐)
   ───────────────────                ───────────────────────
   [scope: render]                    [scope: txn]
   getSnapshot() → v1                 SELECT ... → v1
   ...yield...                         ...do work...
   ◀── 외부 변경 (다른 commit)         ◀── 다른 트랜잭션 commit
   getSnapshot() → v2 (tearing!)      SELECT ... → v1 (MVCC가 v1로 고정)

   해법: useSyncExternalStore         자체 기능: REPEATABLE READ
   → 폐기 후 v2로 일관 재렌더          → 트랜잭션 내내 v1 일관
```

차이는 *어떻게* 일관을 만드는가뿐이다 — React는 *재시도*, DB는 *고정*. 다음 챕터에서 Compose Snapshot이 *고정*도 함을 본다.

## 💻 실험으로 확인하기

### tearing 재현

```jsx
// 외부 store (React 바깥)
let value = 0;
const listeners = new Set();
const store = {
  get: () => value,
  set: (v) => { value = v; listeners.forEach(l => l()); },
  subscribe: (l) => { listeners.add(l); return () => listeners.delete(l); },
};

// ❌ 직접 읽기 — tearing 위험
function Slow({ id }) {
  const v = store.get();             // 매 렌더 시 *현재* 값
  // 인위적 지연 (대량 트리를 시뮬레이션)
  const t0 = performance.now();
  while (performance.now() - t0 < 5) {}
  return <div>{id}: {v}</div>;
}

function App() {
  return (
    <React.StartTransition>
      {Array.from({length: 1000}, (_, i) => <Slow key={i} id={i} />)}
    </React.StartTransition>
  );
}

// 다른 코드가 렌더 도중 store.set(1)을 부르면
// 일부 Slow는 0, 일부는 1을 그린다 → tearing
```

### `useSyncExternalStore` 적용

```jsx
import { useSyncExternalStore } from "react";

function Slow({ id }) {
  const v = useSyncExternalStore(store.subscribe, store.get);
  // 렌더 전반에 걸쳐 같은 v 보장 (tearing 시 React가 재렌더)
  return <div>{id}: {v}</div>;
}
```

`store.get`이 `getSnapshot`이다. React는 commit 전에 다시 호출해 일관성 검증.

### DB 비교 — `REPEATABLE READ`

```sql
-- 세션 1
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
BEGIN;
SELECT balance FROM accounts WHERE id = 1;   -- 100
-- (세션 2가 그 사이 100 → 200 변경 + COMMIT)
SELECT balance FROM accounts WHERE id = 1;   -- 여전히 100 (스냅샷 고정)
COMMIT;
```

같은 트랜잭션 안에서 같은 행이 *두 값으로 보이지 않음*. `useSyncExternalStore`가 한 렌더 안에서 같은 store가 두 값으로 보이지 않게 하는 것과 동형.

### `react-internals-deep-dive`로 위임

이 메커니즘의 내부 — *어떻게* 렌더 폐기·재시도가 lane 시스템에 통합되는지, `getSnapshot` 비교가 정확히 어느 phase에서 일어나는지 — 는 **`react-internals-deep-dive` 레포의 동시 렌더 챕터**를 참고. 여기서는 *연결*만 한다.

## 📊 측정/비교

| 시스템 | 렌더/읽기 단위 | 시간 분할? | tearing 가능? | 방지 메커니즘 |
|---|---|---|---|---|
| React 17 | 동기 렌더 | ❌ | ❌ | 자연히 일관 |
| React 18 state | concurrent | ✅ | ❌ (React state는 lane 격리) | lane 시스템 |
| React 18 외부 store + 직접 읽기 | concurrent | ✅ | ✅ | — |
| React 18 + `useSyncExternalStore` | concurrent | ✅ | ❌ | 폐기 후 재렌더 |
| Vue 3 | sync flush | ❌ (보통) | ❌ | 자연히 일관 |
| Compose | snapshot + apply | snapshot 격리 | ❌ | snapshot 고정 |
| MySQL REPEATABLE READ | 트랜잭션 | (개념적) ✅ | ❌ | MVCC read view |
| MySQL READ COMMITTED | 트랜잭션 | ✅ | ✅ (non-repeatable read) | — |

## 🤔 트레이드오프

- **재시도 비용:** `useSyncExternalStore`는 변경이 잦은 store에서 *재렌더 폭주*를 일으킬 수 있다. selector로 잘게 잘라 *내가 보는 슬라이스만* 구독해야 한다.
- **`getSnapshot`의 안정성 요구:** 매 호출마다 새 객체를 만들면 `Object.is`가 항상 다르다고 판단해 무한 렌더. selector + memoization 필요.
- **transition과의 상호작용:** `useTransition`은 *느린 렌더를 미루는* 기능. 그 동안 외부 store가 변하면 tearing 위험이 가장 크다 — `useSyncExternalStore`가 거기서 가장 빛난다.
- **DB와 달리 *진짜 격리*는 못 한다:** `useSyncExternalStore`는 *외부 변경을 감지해 재시도*할 뿐, *변경을 안 보이게* 못 한다. 진짜 격리가 필요하면 다음 챕터(Snapshot)로.

## 📌 핵심 정리

- tearing은 *시간을 쪼갠 렌더*가 외부 store와 만났을 때 생긴다.
- `useSyncExternalStore` = "렌더 동안 한 스냅샷"의 약속.
- DB의 `REPEATABLE READ` / MVCC와 *같은 발상*이다.

**다음 문서 예고 →** UI tearing과 DB의 일관된 읽기를 *나란히 놓아* 같은 문제임을 못 박는다. 그리고 다음 챕터(★ **스냅샷 동형성**)에서 *해결책 자체*(Compose Snapshot ↔ InnoDB MVCC)가 동형임을 본다.

## 🤔 생각해볼 문제

1. `useSyncExternalStore` 없이 *항상* zustand store를 안전하게 쓰는 방법이 있는가? (concurrent feature를 다 끄면?)
2. `getSnapshot`이 매 호출마다 *깊은 객체*를 만들면 어떤 일이 생기고, 어떻게 해결하는가?
3. React가 tearing 감지 시 *재시도*가 아니라 *고정*(MVCC처럼)을 선택했다면 어떤 트레이드오프가 달라졌을까?

<details>
<summary>💡 해설</summary>

1. concurrent feature(transition, Suspense의 lazy load)를 안 쓰면 렌더가 동기적이고 tearing이 *실질적으로* 안 생긴다. 하지만 React 18이 내부적으로 사용하는 동시성 경로가 늘어남에 따라 점점 위험해진다 — 라이브러리 자체가 `useSyncExternalStore`를 쓰는 것을 권장.

2. 무한 렌더. `Object.is`가 매번 다르다고 판단해 렌더가 끝없이 폐기-재시도. 해법: selector로 *원시값*만 뽑거나, 외부에서 안정적 참조를 캐싱(zustand의 `useStore(selector, shallow)`).

3. *고정*은 변경을 *놓친다* (사용자가 옛 값을 더 오래 봄). *재시도*는 항상 최신을 그리지만 *작업이 버려진다*. React는 UI라 "최신성"을 택했고, DB는 일관성·재현성을 택했다. Compose는 *고정*에 가깝다 — 다음 챕터.
</details>

---

<div align="center">

**[⬅️ 이전: 일관된 전파](./03-consistent-propagation.md)** | **[다음: DB와의 연결 ➡️](./05-bridge-to-db.md)**

</div>
