# 02. 글리치 — 다이아몬드 의존과 중간 상태

> 같은 원천이 두 갈래로 흘러 다시 만날 때, 잘못된 *순서*로 갱신하면 *한 순간 거짓인 값*이 보인다.

## 🎯 핵심 질문

1. "글리치"란 정확히 무엇이고, 왜 *다이아몬드 의존*에서만 도드라지는가?
2. RxJS `combineLatest`는 왜 글리치를 흘리고, MobX `computed`는 왜 안 흘리는가?
3. *topological sort*가 글리치를 막는 일반 해법이라는 말은 무슨 뜻인가?
4. 글리치는 DB의 어떤 현상과 동형인가?
5. 글리치 없는 시스템이라도 *지연된 effect*에서는 다시 글리치가 보일 수 있는가?

## 🔍 왜 이게 존재하는가

### UI 쪽 출발점

파생 상태가 *한 단계*만이면 문제가 없다. `a → b`만 있으면 `a`를 바꾸고 `b`를 다시 계산하면 끝이다. 그런데 같은 `a`가 여러 갈래로 갈라졌다가 다시 만나면 — *다이아몬드* — 갱신 순서가 답을 바꾼다.

```
        a
       / \
      b   c
       \ /
        d   ← b와 c 모두에 의존
```

`a`가 바뀌면 `b`, `c`, `d`가 모두 더티가 된다. 만약 `d`를 *`b`만 갱신되고 `c`는 아직 안 된 상태*에서 계산하면, `d`는 한 순간 "절반 새 값, 절반 옛 값"으로 거짓이 된다. 이를 **글리치**라 부른다.

### DB 쪽 출발점

DB에서 같은 일이 일어난다. 한 트랜잭션이 두 행 `b`, `c`를 모두 갱신하는데, 다른 트랜잭션이 그 사이에 둘을 합쳐 읽으면 *부분 갱신*이 보인다. 이를 *dirty read* 또는 *non-repeatable read*라 부른다. 일관성 레벨(`REPEATABLE READ`, `SERIALIZABLE`)이 글리치 방지 메커니즘이다.

## 😱 잘못된 이해 (Before)

**오해 1 — "비동기에서만 글리치가 생긴다."**
동기 시스템에서도 *전파 순서*가 잘못되면 글리치다. RxJS `combineLatest`는 동기적으로도 글리치를 만든다.

**오해 2 — "글리치는 잠깐일 뿐 무해하다."**
글리치 값에서 *부수효과*(네트워크 호출, 로그, DOM 업데이트, DB 쓰기)가 일어나면 영구히 잘못된다. UI 한 프레임 깜빡임은 사용자도 본다.

**오해 3 — "내가 쓰는 라이브러리는 글리치를 막을 거다."**
모두가 막진 않는다. RxJS, EventEmitter 기반 시스템, 단순 callback 그래프는 막지 않는다. MobX/Vue/Solid는 막는다. React는 *batch*로 *대부분*은 막지만, store의 외부 변경은 ch04(tearing)로 이어진다.

## ✨ 올바른 이해 (After)

글리치 = **의존 그래프의 갱신 순서가 *위상 정렬* 순서가 아닐 때 보이는 일시적 잘못된 값**.

해법은 *위상 정렬된 전파*이다.

1. 원자가 바뀌면 도달 가능한 모든 노드를 *더티*로 표시 (mark phase).
2. 누가 읽을 때, 의존부터 갱신하고 나에게 도달한다 (read pull). 또는 위상 정렬 큐로 차례차례 push.

핵심은 "**의존이 모두 새 값으로 정착하기 전엔 다운스트림을 계산/통보하지 않는다**"이다.

## 🔬 내부 동작 원리

### 다이아몬드 예시 — RxJS의 글리치

```js
import { BehaviorSubject, combineLatest, map } from "rxjs";

const a = new BehaviorSubject(1);
const b = a.pipe(map(x => x * 2));      // b = 2a
const c = a.pipe(map(x => x + 10));     // c = a + 10
const d = combineLatest([b, c]).pipe(map(([b, c]) => b + c)); // d = b + c

d.subscribe(v => console.log("d =", v));
// d = 12   (b=2, c=11)

a.next(3);
// d = 16   ← 글리치! (b=6, c=11 옛 값)
// d = 19   (b=6, c=13)
```

`a`를 3으로 바꾸면 `b`가 먼저 6이 되고 `combineLatest`가 *그 즉시* 발화한다. `c`는 아직 11이다. → 글리치 `16`. 그다음 `c`가 13으로 갱신되며 `19`로 정착.

### MobX는 왜 안 흘리는가

MobX는 *두 단계* 전파를 한다.

1. **변경 단계:** `a`를 바꾸면 도달 가능한 모든 `computed`(`b`, `c`, `d`)에 더티 표시만.
2. **반응 단계:** 트랜잭션(또는 batch) 끝에서 *관찰자*(autorun/reaction)가 자기 의존을 *pull*. 그 안에서 `d`를 읽으면 `d`가 `b`를 pull → `b`가 새 값 계산. 그다음 `c`도 pull → 새 값. 그다음 `d`가 계산.

읽기가 *위상순*으로 자연스럽게 정렬된다. 중간 값은 *외부에 노출되지 않는다*.

### Solid의 push 모델 + 위상 정렬

Solid는 push 기반이지만 *내부 스케줄러*가 위상순 큐를 만든다. `a`가 바뀌면 `b`, `c`, `d`를 모두 더티 마크하고, **깊이 순**으로 실행한다. `d`는 `b`, `c`가 모두 새 값이 된 뒤 한 번만 실행된다.

### 동형: DB의 dirty read

```sql
-- 트랜잭션 T1
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;  -- b 갱신
UPDATE accounts SET balance = balance + 100 WHERE id = 2;  -- c 갱신
COMMIT;
```

다른 트랜잭션 T2가 READ UNCOMMITTED로 *중간*에 들어와 `SELECT SUM(balance) FROM accounts`를 하면 `-100`이 보인다. 두 줄이 모두 정착하기 전에 *합*(파생 상태!)을 본 것이다. **이것이 글리치다.**

`REPEATABLE READ`/`SERIALIZABLE`은 T2에게 *원자 a 이전의 일관된 스냅샷*을 보여줌으로써 글리치를 막는다. UI의 `runInAction`이 외부에 *batch 중간*을 노출하지 않는 것과 같은 발상.

### 다이어그램으로 본 글리치 vs 글리치 없는

```
[글리치 있는 push (RxJS)]
   a=3
    │
    ├──► b=6 ──► d 발화 (c=11 옛 값) → d=17 ❌
    └──► c=13 ──► d 발화 → d=19 ✅

[글리치 없는 pull (MobX) 또는 위상 push (Solid)]
   a=3 (mark b,c,d dirty)
        │
   읽기 시점:
     d 요청 → b 요청(새값 6) → c 요청(새값 13) → d=19 ✅
   d는 한 번만 보인다.
```

## 💻 실험으로 확인하기

### MobX (글리치 없음)

```js
import { makeAutoObservable, autorun } from "mobx";

class S {
  a = 1;
  constructor() { makeAutoObservable(this); }
  get b() { return this.a * 2; }
  get c() { return this.a + 10; }
  get d() { return this.b + this.c; }
}
const s = new S();
autorun(() => console.log("d =", s.d));
// d = 13

s.a = 3;
// d = 19  ← 한 번만, 글리치 없음
```

### Compose (Snapshot 시스템)

```kotlin
var a by mutableStateOf(1)
val b by derivedStateOf { a * 2 }
val c by derivedStateOf { a + 10 }
val d by derivedStateOf { b + c }

@Composable fun View() { Text("d=$d") }
// a = 3 → d=19 한 번만 보임 (다음 챕터 Snapshot 동형성 참고)
```

### RxJS (글리치 있음 → 해결: `auditTime(0)` 또는 `withLatestFrom`)

```js
// 해결책: microtask 끝에 한 번만 발화
import { combineLatest, auditTime } from "rxjs";
d = combineLatest([b, c]).pipe(auditTime(0), map(([b,c]) => b+c));
```

근본 해결은 라이브러리 차원에서 *위상 정렬*을 보장하는 것 (Solid/MobX의 길). RxJS는 *모든 스트림 합류*가 글리치 위험을 내장한다.

## 📊 측정/비교

| 시스템 | 다이아몬드 글리치 | 메커니즘 |
|---|---|---|
| RxJS `combineLatest` | ❌ 발생 | 각 입력 변경마다 즉시 발화 |
| MobX | ✅ 없음 | 더티 mark + lazy pull |
| Vue 3 | ✅ 없음 | 스케줄러 + lazy effect |
| Solid | ✅ 없음 | 위상 정렬 push |
| Compose | ✅ 없음 | Snapshot + apply 시 일괄 |
| React (state) | ✅ batch 안에서 없음 | automatic batching |
| React (외부 store) | ⚠️ tearing 가능 | → 04장 |
| MySQL READ UNCOMMITTED | ❌ 글리치(dirty read) | 격리 없음 |
| MySQL REPEATABLE READ | ✅ 없음 | MVCC read view |

## 🤔 트레이드오프

- **위상 정렬 비용:** 그래프가 깊고 넓으면 정렬·큐 관리에 비용. 단순 콜백 모델보다 무겁다.
- **lazy의 부작용:** 글리치는 안 보이지만 *효과 실행 시점*이 늦어진다. side effect를 어디서 발화할지 — `reaction` vs `autorun` — 설계가 필요.
- **글리치 허용이 합리적인 경우:** 마지막 값만 중요한 *디바운스성* 스트림(마우스 위치 등)은 글리치를 그냥 흘려보내고 *마지막에 정착*하는 게 더 단순할 수도 있다.

## 📌 핵심 정리

- 글리치는 다이아몬드에서 *순서*가 잘못된 갱신 때문에 잠깐 보이는 거짓 값.
- 해법은 위상 정렬된 전파 — push 모델은 큐, pull 모델은 lazy.
- DB의 dirty read는 *DB 차원의 글리치*다. 격리 수준이 곧 글리치 방지 정책이다.

**다음 문서 예고 →** 글리치는 *한 변경에서의 순서*만 다뤘다. 그런데 *여러 변경을 한 번에* 일으킬 때 중간 상태를 어떻게 숨길까? `batch`·`runInAction`·트랜잭션 — **일관된 전파**의 다음 단계.

## 🤔 생각해볼 문제

1. RxJS에 *반드시 글리치가 없다*고 보장할 패턴이 있을까? `withLatestFrom`은 글리치를 막는가, 옮기는가?
2. Compose `derivedStateOf`로 다이아몬드를 짜고 `a`를 한 번에 바꿔도 `b`, `c`, `d`가 어떤 순서로 평가되는지 어떻게 *관찰*하는가?
3. DB에서 글리치 없는 격리 수준을 골랐는데도 *애플리케이션 캐시*는 글리치를 보일 수 있다. 왜인가?

<details>
<summary>💡 해설</summary>

1. `withLatestFrom`은 *주축 스트림*만 발화 신호로 삼아 글리치를 *주축이 아닌 쪽*으로 옮긴다 — 비대칭. 진짜 해법은 *모든 입력 합류 시점을 microtask로 미루는 스케줄러*(Solid가 하는 일)다.

2. 식 안에 `println`을 넣고 변경 한 번에 몇 번 평가되는지 본다. `derivedStateOf`는 *값이 변할 때만* 다운스트림에 알리므로 평가 ≠ 통지 회수다.

3. DB가 일관된 스냅샷을 줘도 *애플리케이션*이 이미 옛 값을 로컬에 캐싱해 두면 화면에서는 합쳐서 글리치처럼 보인다. 캐시 무효화가 *읽기 일관성*과 별개로 설계되어야 한다 — 다시 한 번 "캐시 무효화는 어렵다"의 변주.
</details>

---

<div align="center">

**[⬅️ 이전: 파생 상태](./01-derived-state.md)** | **[다음: 일관된 전파 ➡️](./03-consistent-propagation.md)**

</div>
