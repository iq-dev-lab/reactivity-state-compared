# 01. 파생 상태 — `computed`·`derivedStateOf`·`@DerivedState`

> 의존이 변하면 재계산되는 *함수형 상태*. 메모이제이션의 토대.

## 🎯 핵심 질문

1. "상태"는 저장되는 값인데, 왜 *함수*가 상태가 될 수 있는가?
2. `computed`·`derivedStateOf`·SwiftUI `body`는 같은 도구인가, 우연히 닮은 것인가?
3. 파생 상태는 언제 *재계산*되고, 언제 *캐시*에서 답하는가?
4. lazy 평가는 왜 파생 상태의 본질인가?
5. DB의 View/Materialized View도 같은 발상인가?

## 🔍 왜 이게 존재하는가

### UI 쪽 출발점

UI 컴포넌트는 원자 상태(예: `firstName`, `lastName`)뿐 아니라 그것들을 합친 *유도값*(예: `fullName = firstName + " " + lastName`)을 자주 다룬다. 매 렌더마다 다시 계산해도 되지만, 그것이 *비싼* 연산이거나 *여러 곳에서 같은 값을 본다면* 두 가지 욕구가 생긴다.

- **재사용:** 한 번 계산한 결과를 다른 의존자가 다시 쓰고 싶다.
- **일관성:** 같은 시점에서 모든 의존자가 *같은 답*을 보아야 한다.

원자 상태는 *값*이고 파생 상태는 *값을 만드는 식*이다. 식 자체를 상태로 등록해두면, 의존하는 원자 상태가 바뀔 때만 재실행된다.

### DB 쪽 출발점

DB도 같은 욕구가 있다. 같은 조인/집계를 매 쿼리마다 다시 계산하기 싫다. View는 식의 별칭, Materialized View는 *캐싱된 파생 상태*, Indexed View는 자동으로 동기화되는 파생 상태다. 의존하는 베이스 테이블이 갱신될 때 무효화 또는 재계산되는 구조는 UI의 `computed`와 같다.

## 😱 잘못된 이해 (Before)

**오해 1 — "파생 상태는 그냥 함수다."**
함수는 호출할 때마다 *처음부터* 계산한다. 파생 상태는 의존이 안 바뀌면 *지난 결과를 그대로 돌려준다*. 둘은 캐싱·무효화의 차이로 갈린다.

**오해 2 — "값이 바뀌면 즉시 재계산된다."**
대부분의 reactive 시스템에서 파생 상태는 **lazy**다. 의존이 바뀌면 *더티 플래그*가 켜질 뿐, 실제 식은 *누군가 읽을 때* 다시 돌아간다. 아무도 보지 않는 파생값은 계산되지 않는다.

**오해 3 — "Compose의 `remember { ... }`와 `derivedStateOf`는 같다."**
`remember`는 리컴포지션 사이 값을 보관할 뿐 의존성 그래프에 끼지 않는다. `derivedStateOf`는 *읽힌 상태*를 추적해, 의존 상태가 *실제로 결과값을 바꿀 때만* 다운스트림 리컴포지션을 일으킨다. "스크롤 위치가 0보다 큰가" 같은 *불리언 게이트* 패턴에서 차이가 가장 뚜렷하다.

## ✨ 올바른 이해 (After)

파생 상태 = **(식, 의존 집합, 캐시, 더티 플래그)의 네쌍**.

- **식**: 어떻게 계산할지.
- **의존 집합**: 식 실행 중 *읽힌 reactive 값*들. 보통 자동으로 추적된다 (Ch2 참고).
- **캐시**: 가장 최근 계산 결과.
- **더티 플래그**: 의존 중 하나라도 바뀌면 켜진다. 켜진 상태에서 누가 읽으면 식이 재실행되어 캐시가 갱신되고 플래그가 내려간다.

이 네쌍은 UI 프레임워크 간 *같은 모양*으로 나타난다. SwiftUI의 `body`는 별도의 `derivedStateOf`가 없는 대신, body 전체가 곧 파생 상태고 의존 추적이 그 안에서 자동으로 이뤄진다.

## 🔬 내부 동작 원리

### 동형 매핑

| 시스템 | 파생 상태 표현 | 의존 추적 | 무효화 | lazy? |
|---|---|---|---|---|
| MobX | `computed(() => ...)` | proxy get 후크 | 자동 | ✅ (관찰자 없으면 보존 옵션) |
| Vue | `computed(() => ...)` | getter 후크 | 자동 | ✅ |
| Solid | `createMemo(() => ...)` | get 호출 시 의존 push | 자동 | ⚠️ eager (구독 시 즉시) |
| Compose | `derivedStateOf { ... }` | `Snapshot` 읽기 후크 | 자동 | ✅ |
| SwiftUI | `body` 자체 | 환경 추적 + `@State` 읽기 | 자동 | 렌더 시점 |
| React | `useMemo(fn, deps)` | **수동** deps 배열 | 수동 | 렌더 시점 |
| MySQL | `CREATE VIEW v AS SELECT ...` | 쿼리 시 베이스 참조 | — (매번 재계산) | ✅ |
| MySQL | `CREATE TABLE m ... ; trigger` (수동 materialized) | 트리거로 등록 | 트리거로 갱신 | ❌ (eager) |
| PostgreSQL | `MATERIALIZED VIEW` | 명시 의존 | `REFRESH MATERIALIZED VIEW` | ❌ |

핵심: **추적 메커니즘은 다르지만, 모두 "의존 → 캐시 → 무효화" 같은 골격**.

### 더티 전파의 두 가지 모드

대부분의 시스템은 *두 단계*다.

1. **mark (eager):** 원자 상태가 바뀌면 그래프를 따라 *더티 비트*를 즉시 칠한다. 값은 다시 안 만든다.
2. **read (lazy):** 누가 파생 상태를 *읽을 때* 더티면 식을 다시 돌리고 캐시를 갱신한다.

mark는 *동기적이고 싸다*. read는 *비싸지만 필요할 때만 일어난다*. 이 분리는 다음 문서(02-glitches)에서 **순서 보장**과 짝을 이룬다.

### `derivedStateOf`의 *값 변화* 게이트

Compose `derivedStateOf`는 단순 메모이제이션을 넘어 한 가지를 더 한다. 의존이 바뀌어도 *결과 값이 같으면 다운스트림에 알리지 않는다*. 예:

```kotlin
val showButton by remember {
    derivedStateOf { scrollState.firstVisibleItemIndex > 0 }
}
```

`firstVisibleItemIndex`는 스크롤마다 바뀌지만 *0보다 큰가*는 거의 일정하다. 이 게이트가 없으면 매 스크롤 픽셀마다 버튼이 리컴포즈된다. MobX `computed`도 기본 `equals`로 같은 효과를 낸다.

## 💻 실험으로 확인하기

### UI: Compose

```kotlin
@Composable
fun Demo() {
    var count by remember { mutableStateOf(0) }
    val parity by remember {
        derivedStateOf {
            println("[derived] computing parity")
            if (count % 2 == 0) "even" else "odd"
        }
    }
    Column {
        Text("count=$count")
        Text("parity=$parity")
        Button(onClick = { count += 2 }) { Text("+2") }
    }
}
```

`count`가 2씩 늘면 `parity`는 항상 `"even"`. 콘솔에는 식이 매번 돌지만, `parity`를 읽는 `Text`는 *값이 안 바뀌었으므로* 리컴포즈되지 않는다.

### UI: MobX (글리치 없는 컴퓨티드)

```js
import { makeAutoObservable, autorun } from "mobx";

class S {
  a = 1; b = 2;
  constructor() { makeAutoObservable(this); }
  get sum() { console.log("sum recompute"); return this.a + this.b; }
}
const s = new S();
autorun(() => console.log("sum =", s.sum));
s.a = 10; // sum recompute → sum = 12
```

`autorun` 없이는 `sum` 식이 *전혀* 안 돈다. 관찰자가 붙는 순간 처음 계산되고 캐시된다.

### DB: View vs Materialized View

```sql
-- 매번 다시 계산 (lazy)
CREATE VIEW order_totals AS
SELECT user_id, SUM(amount) AS total
FROM orders GROUP BY user_id;

-- 캐시됨 (eager, 명시 갱신)
CREATE MATERIALIZED VIEW order_totals_m AS
SELECT user_id, SUM(amount) AS total
FROM orders GROUP BY user_id;
-- 베이스가 바뀐 뒤:
REFRESH MATERIALIZED VIEW order_totals_m;
```

`VIEW`는 `computed`처럼 매 읽기마다 식을 돌린다. `MATERIALIZED VIEW`는 캐시를 가진 파생 상태이고, `REFRESH`가 곧 *무효화 후 재계산*이다.

## 📊 측정/비교

| 항목 | `useMemo` | MobX `computed` | Compose `derivedStateOf` | SQL `VIEW` | SQL `MATERIALIZED VIEW` |
|---|---|---|---|---|---|
| 의존 추적 | 수동 (deps) | 자동 | 자동 | 자동 (쿼리) | 자동 (의존 그래프) |
| 캐시 | 렌더 동안만 | 영구 (관찰 중) | 영구 | 없음 | 있음 |
| 무효화 | deps 변경 | 의존 변경 | 의존 변경 | 즉시 | `REFRESH` |
| lazy? | 렌더 시 | ✅ | ✅ | ✅ | ❌ |
| 값 동등 게이트 | ❌ (참조) | ✅ (`equals`) | ✅ | — | — |

## 🤔 트레이드오프

- **lazy의 함정:** 관찰자가 없으면 캐시도 못 만든다. 다음 읽기에서 *느릴 수 있다*. MobX는 `keepAlive` 옵션으로 보존 가능.
- **너무 잘게 쪼개기:** 매 줄을 `computed`로 만들면 그래프가 깊어진다. 그래프 자체가 비용이다.
- **수동 deps의 함정:** React `useMemo`는 deps를 놓치면 *stale closure*가 된다 — 자동 추적 시스템의 정확성과는 다른 모델.
- **DB materialized view의 stale:** 명시 `REFRESH`까지의 시간만큼 stale. 트리거로 동기화하면 쓰기 비용 증가.

## 📌 핵심 정리

- 파생 상태 = (식, 의존, 캐시, 더티)의 네쌍.
- UI(`computed`/`derivedStateOf`/`body`)와 DB(`VIEW`/`MATERIALIZED VIEW`)는 *같은 골격*.
- mark는 eager, read는 lazy — 이 분리는 다음 문서의 *순서 문제*로 이어진다.

**다음 문서 예고 →** 파생 상태가 여러 개 얽혀 *다이아몬드*가 되면, 더티 전파의 *순서*가 잘못될 때 **글리치**(중간 잘못된 값)가 잠시 보인다. MobX·Solid는 어떻게 이를 막는가?

## 🤔 생각해볼 문제

1. `useMemo(() => expensive(a, b), [a, b])`와 MobX `computed(() => expensive(a, b))`의 *근본적* 차이는 무엇인가?
2. Compose `derivedStateOf` 없이 `scrollState.firstVisibleItemIndex > 0`을 그대로 `if`에 쓰면 무엇이 잘못되는가?
3. PostgreSQL `MATERIALIZED VIEW`를 *항상 fresh*로 유지하려면 어떤 패턴이 필요한가? 그 비용은?

<details>
<summary>💡 해설</summary>

1. **수명과 정확성.** `useMemo`의 캐시는 컴포넌트 인스턴스 수명과 묶이고 deps는 *수동*이라 빠뜨릴 수 있다. `computed`는 캐시가 그래프에 묶이고 deps는 *자동 정확*하다. 또한 React의 `useMemo`는 의미상 "권고"라 React가 캐시를 버릴 수 있다 — 파생 상태가 아니라 *재계산 회피 힌트*에 가깝다.

2. 매 렌더가 의존되어 *스크롤 픽셀마다* 다운스트림이 리컴포즈된다. `derivedStateOf`의 값 동등 게이트가 픽셀 단위 신호를 불리언 단위로 줄여준다.

3. 트리거(또는 logical replication + incremental view maintenance)로 베이스 변경 시 자동 `REFRESH`. 비용: 쓰기 경로가 무거워지고, 재계산이 베이스 트랜잭션 *안*에서 일어나면 lock 경합이 생긴다. 이는 UI에서 모든 변경마다 모든 `computed`를 즉시 계산하는 것과 같은 비용 — 그래서 대부분 lazy를 택한다.
</details>

---

<div align="center">

**[⬅️ 이전 챕터](../dependency-tracking-spectrum/06-side-by-side.md)** | **[다음: 글리치 ➡️](./02-glitches.md)**

</div>
