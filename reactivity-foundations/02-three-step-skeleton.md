# 02. 세 단계 뼈대 — 읽기 추적 → 변경 감지 → 의존자 알림

> **Chapter 1: 반응성의 근본 구조 — 2/5**

## 🎯 핵심 질문

1. Signal, Compose, SwiftUI, MobX, MVCC가 *동일한 3단계*를 따른다는 주장은 사실인가? 어디서 그게 깨지는가?
2. "읽기 추적(track)"은 정확히 *언제, 무엇을, 어디에* 기록하는 행위인가?
3. "변경 감지(detect)"는 *값 비교*인가, *호출 가로채기*인가, *명시 통지*인가?
4. "의존자 알림(notify)"의 *순서·중복 제거·일관성* 은 누가 책임지는가?
5. 3단계 중 한 단계가 빠지면 어떤 버그가 생기는가? (예: 추적 없는 알림 = ?)

---

## 🔍 왜 이게 존재하는가

이전 문서([`01-common-question.md`](./01-common-question.md))에서 우리는 모든 반응성·일관성 시스템이 "S → S'의 가시성"이라는 한 질문에 답한다는 것을 보았다. 그 답이 *어떤 모양*인지는 놀랍게도 거의 항상 같다.

**모든 반응성은 다음 세 단계를 반드시 거친다**:

```
   ① 추적(Track)       :  "누가 무엇을 보고 있는가"를 기록
   ② 감지(Detect)      :  "S → S' 가 일어났음"을 감지
   ③ 알림(Notify)      :  ①에서 기록한 의존자에게만 변화 전달
```

이 3단계는 *데이터 구조도*, *프로그래밍 모델도*, *언어도*, *런타임도* 관계없이 거의 보편적이다. UI 프레임워크는 물론 InnoDB MVCC, 분산 캐시, pub/sub 시스템, 심지어 OS의 `inotify`까지 모두 같은 모양을 가진다.

이걸 한 번 보고 나면, 새로운 반응성 시스템을 만났을 때 "①을 어떻게 하지? ②는? ③은?" 세 칸만 채우면 그 시스템을 이해할 수 있다.

---

## 😱 잘못된 이해 (Before)

### 오해 1. "Signal은 마법이다 / Compose는 컴파일러가 다 해준다"

`createSignal`이나 `mutableStateOf`를 처음 보면 "어떻게 자동으로 추적되지?"가 마술처럼 느껴진다. 그래서 *내부 메커니즘을 블랙박스* 로 둔다.

하지만 어느 시스템도 마법이 아니다. **모두 ①에서 *어딘가에 의존성 정보를 적는다***. Signal은 thread-local "current observer" 변수에, Compose는 Slot Table의 슬롯 위치에, SwiftUI는 AttributeGraph의 노드 간 엣지에 적는다. 적는 *장소*만 다를 뿐이다.

### 오해 2. "React는 추적 없이도 잘 돌아가니까 3단계 모델은 안 맞다"

React `useState`/`useReducer`만 보면 "추적이 없다"고 생각하기 쉽다. 개발자가 `setState`를 호출하면 그냥 컴포넌트를 다시 그릴 뿐이지 않나?

실제로는 React도 ①을 한다 — 단, ***컴포넌트 단위로 거칠게* 한다**. "이 컴포넌트가 어떤 state를 쓴다"는 정보를 Fiber에 기록한다. 그래서 `setState` 호출 시 *그 state를 가진 Fiber 노드 아래 서브트리*를 갱신 대상으로 표시한다. 추적이 없는 게 아니라, *입자가 컴포넌트 단위로 굵을 뿐*이다.

### 오해 3. "MVCC는 반응성이 아니다, 그건 동시성 제어다"

MVCC는 분명히 동시성 제어 메커니즘이지만, 동시에 **세 단계 뼈대를 완벽히 따르는 반응성 시스템**이기도 하다:

- ① 추적: 트랜잭션 시작 시 *read view(어떤 트랜잭션 ID까지 보일지)* 기록
- ② 감지: 다른 트랜잭션의 commit
- ③ 알림: 새 트랜잭션이 *새 버전 체인을 읽음* (lazy notify)

알림이 *push*가 아닌 *pull*이라는 점만 다를 뿐, 뼈대는 동일하다.

---

## ✨ 올바른 이해와 패턴 (After)

### 한 문장으로

> **반응성을 안다는 것은 "①②③을 *어떻게 구현했는지*"와 "각 단계의 *비용·일관성·정밀도*"를 안다는 것이다.**

### 다섯 시스템의 ①②③ 매핑

| 시스템 | ① 추적: 어디에 적나 | ② 감지: 무엇이 트리거 | ③ 알림: 누구에게 |
|---|---|---|---|
| **Signal (Solid)** | `currentObserver` 전역에 push, signal 내부 `Set<Observer>` | `setter()` 호출 | `Set<Observer>`를 순회 → effect 재실행 |
| **MobX** | autorun 안에서 읽힌 observable이 자신을 추가 | observable의 setter | derivation 그래프 따라 dirty 전파 |
| **React `useState`** | Fiber에 hook list로 state 기록 | `setState`로 update queue에 enqueue | Fiber 트리 reconcile, 서브트리 리렌더 |
| **Compose** | 컴파일러가 `composer.start/end` 삽입, Slot Table에 위치 기록 | `MutableState.value = ...` → snapshot에 write 기록 | invalidation 등록된 슬롯만 recompose |
| **SwiftUI** | View body 실행 시 AttributeGraph가 read 추적, 노드 간 edge 생성 | `@State`/`@Binding` 변경 → transaction | reachable 노드 invalidate, body 재호출 |
| **InnoDB MVCC** | 트랜잭션 시작 시 *read view*(active trx id 집합) 저장 | 다른 트랜잭션 COMMIT | (pull) 새 트랜잭션이 버전 체인 따라 자기 view 기준 행을 읽음 |

위 표가 이 레포에서 가장 중요한 표 중 하나다. 모든 후속 챕터는 이 표의 한 열을 **확대**한다.

### 다이어그램으로 한 번 더

```
┌─────────────────────────────────────────────────────────────┐
│                  TRACK ─►  DETECT ─►  NOTIFY                │
├──────────────┬───────────────┬───────────────┬──────────────┤
│  Signal      │ getter 호출   │ setter 호출   │ 등록 effect  │
│  Compose     │ State.value   │ State.value = │ 슬롯 위치     │
│              │ read          │ x             │ 재구성       │
│  SwiftUI     │ body 실행 시  │ @State 변경   │ AG reachable │
│              │ edge 생성     │ → transaction │ 노드 invali  │
│  React state │ useState 호출 │ setState      │ 서브트리 diff│
│  MVCC        │ read view     │ T2 commit     │ 새 T가 새    │
│              │ 생성          │               │ 버전 읽음    │
└──────────────┴───────────────┴───────────────┴──────────────┘
```

---

## 🔬 내부 동작 원리

### Signal: 최소 구현으로 ①②③ 보기

50줄짜리 Signal 구현은 3단계 모델을 가장 투명하게 보여준다.

```typescript
// ─── 전역 상태: 현재 실행 중인 observer ───
let currentObserver: (() => void) | null = null;  // (★ 추적 정보가 적힐 자리)

function createSignal<T>(initial: T) {
  let value = initial;
  const observers = new Set<() => void>();

  return {
    get: () => {
      // ① TRACK
      if (currentObserver) observers.add(currentObserver);
      return value;
    },
    set: (next: T) => {
      // ② DETECT (단순한 setter 호출이 곧 감지)
      value = next;
      // ③ NOTIFY
      for (const obs of observers) obs();
    },
  };
}

function effect(fn: () => void) {
  const run = () => {
    currentObserver = run;
    fn();              // 이 fn 안에서 호출된 signal.get()이 자기를 등록
    currentObserver = null;
  };
  run();
}
```

이 30줄에 모든 게 들어 있다. Solid, Preact Signal, Vue 3 reactivity가 이 구조의 정교한 버전이다.

### MVCC: pull 방식의 ①②③

MVCC도 같은 구조지만 **③이 pull(읽을 때 lazy)** 이다.

```sql
-- ① TRACK : 트랜잭션 T1 시작 시 read view 생성
BEGIN;  -- snapshot = {active_trx_ids: {...}, max_trx_id: 100}

-- 다른 곳에서 ② DETECT
-- T2: UPDATE row SET v=2; COMMIT;  (새 버전 row_v2 생성, trx_id=101)

-- ③ NOTIFY (lazy / pull)
SELECT * FROM row WHERE id=1;
-- T1은 자기 snapshot.max_trx_id=100을 보고
-- row_v2(trx_id=101)는 "내 view 이후"라 무시
-- → 버전 체인을 따라 자기 view 기준 가장 최신 버전 반환
COMMIT;
```

차이는 단 하나: Signal은 setter가 *바로 모든 observer를 호출(push)*, MVCC는 *다음 read 때 자기 view 기준으로 결정(pull)*. **push vs pull은 알림 *시점*의 차이일 뿐, 뼈대는 같다.**

### Compose: 슬롯 위치 기반 추적

```kotlin
@Composable
fun Counter() {
    val count by remember { mutableStateOf(0) }
    // 컴파일러가 이 호출 위치(slot index)를 Slot Table에 기록
    // count가 무효화되면 이 슬롯만 다시 호출

    Text("$count")  // count read → 이 슬롯이 count의 observer가 됨
    Button(onClick = { count++ }) { Text("+") }
    // count++ → snapshot write → 이 슬롯 invalidate → 다음 frame recompose
}
```

①은 *컴파일러가 삽입한 슬롯 등록*, ②는 *snapshot write*, ③은 *invalid 슬롯만 재구성*. Slot Table은 곧 "누가 누구를 보고 있는지"의 자료구조다.

---

## 💻 실험으로 확인하기

같은 *반응적 카운터* 를 세 가지 방식으로.

### Signal

```typescript
const count = createSignal(0);
const doubled = createSignal(0);
effect(() => doubled.set(count.get() * 2));
effect(() => console.log("doubled =", doubled.get()));

count.set(1);  // → doubled=2, log "doubled = 2"
count.set(2);  // → doubled=4, log "doubled = 4"
```

`count`를 *읽은* effect만 다시 실행된다. ①이 정밀하기 때문에 ③도 정밀하다.

### React

```jsx
function App() {
  const [count, setCount] = useState(0);
  const doubled = count * 2;
  return <button onClick={() => setCount(c => c + 1)}>{doubled}</button>;
}
```

①이 *컴포넌트 단위* 이므로 ③도 컴포넌트 전체. `doubled` 계산은 매번 다시 수행된다 (`useMemo`로 좁힐 수 있지만, 기본값은 "다 다시 한다").

### MVCC (개념적 등가)

```sql
-- count 테이블 = signal
BEGIN;  -- (①)
SELECT count FROM counter;            -- 0
-- (다른 트랜잭션이 +1을 해도)
SELECT count FROM counter;            -- 여전히 0 (snapshot 일관성)
COMMIT;

BEGIN;
SELECT count FROM counter;            -- 새 값 1 (③: pull로 알림)
```

UI의 "한 프레임 안에서 같은 값을 본다"가 DB의 "한 트랜잭션 안에서 같은 값을 본다"와 *문자 그대로 같은 보장*임을 다시 확인할 수 있다.

---

## 📊 측정/비교

| 단계 | 비용이 어디에 드나 | 정밀도가 어디서 결정 | 일관성을 누가 책임 |
|---|---|---|---|
| ① 추적 | 메모리 (의존성 그래프 / read view) | **정밀도의 90%가 여기서 결정** | (해당 단계 자체는 일관성과 무관) |
| ② 감지 | CPU (값 비교 / setter 가로채기) | (이미 결정됨) | "감지의 단위" = 일관성의 단위 |
| ③ 알림 | CPU (의존자 순회 / 재계산) | ①에 의해 제약됨 | 알림 *순서*가 일관성에 직접 영향 |

> 정밀도는 ①에서 결정된다. ③은 ①을 *상속*할 뿐이다. 그래서 Signal이 React보다 정밀한 이유는 "Signal이 더 똑똑해서"가 아니라 ***①을 더 세밀하게 했기 때문***이다.

---

## 🤔 트레이드오프

- **자동 추적(①을 런타임이)**: 정확도 ↑, 추적 비용 + 디버깅 난이도 ↑
- **수동 추적(①을 개발자가)**: 비용 0, 누락 위험
- **즉시 알림(push)**: 응답성 ↑, *글리치(중간 상태 노출)* 위험
- **지연 알림(pull, batched)**: 일관성 ↑, 응답 지연
- **거친 단위(컴포넌트, 페이지)**: 메타데이터 ↓, 과도 갱신
- **세밀한 단위(값, 행)**: 갱신 최소, 메타데이터 ↑

---

## 📌 핵심 정리

```
              ① TRACK ──► ② DETECT ──► ③ NOTIFY
                  │            │             │
   "어디에 적나"   │            │             │  "누구에게"
                  └─► 정밀도   └─► 일관성   └─► 응답성
```

- 모든 반응성·일관성 시스템은 ①②③의 *어떤 조합*이다.
- 정밀도는 ①, 일관성은 ②, 응답성은 ③이 결정한다.
- React·Signal·Compose·SwiftUI·MVCC의 차이는 이 세 칸을 어떻게 채우는가의 차이일 뿐.

### 다음 문서 예고

[`03-manual-vs-automatic.md`](./03-manual-vs-automatic.md): ①을 *누가* 하는가 — 개발자(수동)인가 런타임(자동)인가. "공짜 같아 보이는 자동 추적"의 진짜 비용을 본다.

---

## 🤔 생각해볼 문제

### 문제 1
"옵저버 패턴(GoF)"의 `subject.notify()`는 ①②③ 중 어느 단계에 해당하는가? 빠진 단계는?

<details>
<summary>💡 해설</summary>

GoF 옵저버 패턴은 *명시적인 `subject.attach(observer)` + `subject.notify()`* 로 ①과 ③을 직접 다룬다. 그러나 **② 감지가 *개발자의 책임***이다 — `notify()`를 *불러야 한다는 사실*을 개발자가 알아야 한다. 그래서 옵저버 패턴은 "수동 ② + 수동 ①"의 가장 원시적인 형태다. Signal은 정확히 이 두 단계를 자동화한 진화형이다: ①은 getter 호출이, ②는 setter 호출이 한다. 옵저버 패턴이 "거의 안 쓰이게 된 이유"는 그래서다 — *수동 단계가 너무 많아 누락이 잦다*.

</details>

### 문제 2
MVCC가 "pull 방식의 ③"이라고 했다. 그럼 *push 방식의 DB 시스템* 도 존재하는가?

<details>
<summary>💡 해설</summary>

존재한다 — **트리거(trigger), materialized view 갱신, change data capture(CDC), DB의 LISTEN/NOTIFY(Postgres)** 가 모두 push 형태의 ③이다. 특히 PostgreSQL `LISTEN/NOTIFY`는 "한 트랜잭션이 commit하면 다른 세션에 *즉시 알림이 간다*" — 그야말로 Signal과 동일한 push 모델이다. 흥미로운 사실: **push DB 메커니즘들은 일관성 보장이 더 약하다.** Materialized view는 *언제 갱신되는지* 가 시점에 따라 다르고, NOTIFY는 *commit 전후 글리치*가 가능하다. UI 세계의 "push vs pull, 일관성 vs 응답성" 트레이드오프가 DB에서도 똑같이 나타난다.

</details>

### 문제 3
한 시스템이 *①은 정밀한데 ③은 거칠다*면 어떤 일이 벌어질까? 반대의 경우는?

<details>
<summary>💡 해설</summary>

**①은 정밀, ③은 거침**: 의존성을 정확히 기록은 하지만 알림은 "관련된 사람 다 호출". 이건 *오버 갱신*이다. 정확한 정보를 갖고도 활용하지 못한다 — 마치 DB가 행 단위로 변경 로그를 갖고 있으면서 *테이블 전체를 재인덱싱* 하는 것과 같다.

**①은 거침, ③은 정밀**: 누가 무엇을 보는지 모호한데 정밀하게 알리려 하면, 결국 *알림 누락(under-notify)* 이 발생한다. "이 사람도 알아야 했는데 빼먹었다." 이건 *stale UI / stale read* 의 원인이다.

따라서 **①과 ③은 *같은 정밀도* 여야 한다**. ①을 좁히면 ③도 좁아지고(Signal), ①을 넓히면 ③도 넓어진다(React 서브트리). 정밀도의 *불일치*는 거의 항상 버그를 낳는다. 다음 문서에서 이 정밀도 결정을 자세히 본다.

</details>

---

<div align="center">

**[⬅️ 이전: 공통 질문](./01-common-question.md)** | **[다음: 수동 vs 자동 ➡️](./03-manual-vs-automatic.md)**

</div>
