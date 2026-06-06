# 05 · 코드/구조 비교 — 다섯 답안지를 한 페이지에

> **Chapter 6: 같은 개념, 여러 구현 — 5/6**

---

## 🎯 핵심 질문

> **"5구현(Solid·Compose·SwiftUI·React+Store·MySQL)의 핵심 코드를 한 표에 넣을 때, *닮음의 패턴*은 어디에 있고 *진짜 차이*는 어디에 있는가?"**

이 문서는 *종합*이다. 02~04에서 본 코드를 *한 페이지로 압축*해서, 동형성을 코드 레벨에서 *증명*한다.

---

## 🔍 왜 이게 존재하는가

### 압축하면 패턴이 보인다

각 시스템의 코드를 *맥락 없이*, *나란히*, *같은 줄에 같은 의미*로 놓으면, 그제야 *진짜 차이*가 드러난다.

- 닮은 것: 80%
- 다른 것: 20%, 그러나 결정적

이 비율을 *눈으로 본 적이 있는 사람*과 *없는 사람*은 시스템 설계에 대한 직관이 다르다.

### Ch6의 클라이맥스

이 챕터의 마지막 종합 페이지. 다음 문서(06)는 이 종합을 *코드로 합쳐* 미니 라이브러리를 만든다.

---

## 😱 잘못된 이해 (Before)

### 오해 1: "다섯 답안지를 한 표에 넣으면 너무 추상적이 된다"

**그 반대.** 표면적인 비교(이름, 문법)는 추상적이지만, *코드 라인 매핑*은 매우 구체적이다. "이 줄은 저 줄과 같은 일을 한다"는 *명료한 주장*이다.

### 오해 2: "5구현 비교는 너무 백과사전적이다"

이 문서는 *백과사전이 아니라 매핑*이다. 각 칸이 *왜* 거기 있는지 이유가 있고, *어디서* 다른지 결론이 있다.

### 오해 3: "비교가 끝나면 결론은 하나뿐 — 모두 좋다"

**틀린 결론.** 진짜 결론은:

- *상태 + 파생 + 트랜잭션 + 옵저버*는 보편 추상
- *동시성 모델*은 분기점 (단일 vs 멀티 스레드, push vs pull, lock vs MVCC)
- *충돌 정책*은 도메인이 결정 (UI는 머지/last-wins, DB는 deadlock/serialization)

"모두 좋다"가 아니라 "**왜 다르게 진화했는지**"가 결론.

---

## ✨ 올바른 이해 (After)

다섯 답안지의 *해부도*가 다음과 같다.

```
┌─────────────────┬──────────────┬──────────────┬──────────────┬──────────────┬──────────────┐
│                 │ Solid        │ Compose      │ SwiftUI      │ React+Store  │ MySQL        │
├─────────────────┼──────────────┼──────────────┼──────────────┼──────────────┼──────────────┤
│ 상태 선언       │ createSignal │ mutableStateOf│ @State /     │ external     │ CREATE TABLE │
│                 │              │              │ @Observable  │ store        │              │
├─────────────────┼──────────────┼──────────────┼──────────────┼──────────────┼──────────────┤
│ 파생            │ createMemo   │ derivedStateOf│ computed prop│ useMemo /    │ GENERATED    │
│                 │              │              │              │ selector     │ COLUMN       │
├─────────────────┼──────────────┼──────────────┼──────────────┼──────────────┼──────────────┤
│ 옵저버          │ createEffect │ snapshotFlow │ View body    │ useSync...   │ trigger /    │
│                 │              │ Recomposer   │              │ Store        │ LISTEN/CDC   │
├─────────────────┼──────────────┼──────────────┼──────────────┼──────────────┼──────────────┤
│ 트랜잭션        │ batch        │ withMutable  │ withTrans... │ batched /    │ START TRX /  │
│                 │              │ Snapshot     │              │ store-level  │ COMMIT       │
├─────────────────┼──────────────┼──────────────┼──────────────┼──────────────┼──────────────┤
│ 일관성 메커니즘 │ sync graph   │ MVCC         │ frame capture│ getSnapshot  │ MVCC         │
├─────────────────┼──────────────┼──────────────┼──────────────┼──────────────┼──────────────┤
│ 충돌 정책       │ last-write   │ apply except │ merge        │ store policy │ deadlock /   │
│                 │              │              │              │              │ serialization│
└─────────────────┴──────────────┴──────────────┴──────────────┴──────────────┴──────────────┘
```

---

## 🔬 내부 동작 원리 — 다섯 시스템의 메커니즘 한눈에

### 다섯 시스템의 추적 메커니즘

```
[Solid] — push 그래프
  signal --register--> currentEffect (런타임 컨텍스트)
  set 호출 → dependents 큐 flush

[Compose] — pull + MVCC
  state --read observer--> 현재 스냅샷의 invalidated set
  apply → 다른 스냅샷들에게 invalidation 전파

[SwiftUI] — 불투명 AttributeGraph
  @State 읽기 → AttributeGraph의 dependency edge
  쓰기 → invalidation → 다음 frame body 재실행

[React + store] — getSnapshot 계약
  렌더 시작 → getSnapshot()으로 시점 고정
  store 변경 → subscribe된 컴포넌트 rerender 스케줄

[MySQL] — ReadView + undo
  트랜잭션 시작 → ReadView 캡처 (active trx set)
  UPDATE → 새 row version + undo log entry
  COMMIT → trx_id가 committed 마킹
```

### 핵심 닮음 코드

```text
■ 상태 생성
  Solid:    const [c, setC] = createSignal(0)
  Compose:  val c = mutableStateOf(0)
  SwiftUI:  @State var c: Int = 0
  React:    store.snapshot = { c: 0 }
  MySQL:    CREATE TABLE t (c INT NOT NULL DEFAULT 0);

■ 파생 선언
  Solid:    const d = createMemo(() => c() * 2)
  Compose:  val d = derivedStateOf { c.value * 2 }
  SwiftUI:  var d: Int { c * 2 }
  React:    const d = useMemo(() => snap.c * 2, [snap.c])
  MySQL:    ALTER TABLE t ADD d INT GENERATED ALWAYS AS (c * 2) VIRTUAL;

■ 일관 읽기
  Solid:    createEffect(() => { log(c(), d()) })
  Compose:  snapshotFlow { c.value to d.value }
  SwiftUI:  var body: some View { Text("\(c) \(d)") }
  React:    const s = useSyncExternalStore(sub, getSnap); log(s.c, s.d)
  MySQL:    SELECT c, d FROM t WHERE id=1;

■ 트랜잭션
  Solid:    batch(() => { setC(10); setC(20); })
  Compose:  Snapshot.withMutableSnapshot { c.value = 10; c.value = 20 }
  SwiftUI:  withTransaction(...) { c = 10; c = 20 }
  React:    store.withTransaction(() => { set(10); set(20); })
  MySQL:    START TRANSACTION; UPDATE t SET c=10; UPDATE t SET c=20; COMMIT;
```

같은 줄을 가로로 읽으면 *같은 일*을 하고 있다.

---

## 💻 실험으로 확인하기 — 같은 출력 보장

### 다섯 구현 모두 같은 출력

모든 구현이 다음 시퀀스에 대해 같은 *추상적 결과*를 낸다.

```text
입력 시퀀스:
  1. set c = 1
  2. observe (c, d)        → 기대 (1, 2)
  3. transaction { c=10; c=20 }
  4. observe (c, d)        → 기대 (20, 40)
  5. 두 동시 transaction: c += 1, c += 1
  6. observe (c, d)
     → 기대 (22, 44) [충돌 없이 둘 다 적용된 경우]
     또는 (21, 42) [충돌로 한쪽이 실패한 경우]
     → 절대 금지: (22, 42), (21, 44), 그 외 찢어진 쌍
```

### 5구현 통합 테스트 (의사코드)

```text
fn assert_invariants(observer: Observer):
    let (c, d) = observer.read()
    assert d == c * 2, "TORN PAIR"

fn run_scenario(impl: Implementation):
    impl.create_state("c", 0)
    impl.create_derived("d", "c * 2")

    impl.observer = make_observer()
    impl.set("c", 1)
    assert_invariants(impl.observer)

    impl.transaction(fn: ||
        impl.set("c", 10)
        impl.set("c", 20)
    )
    assert_invariants(impl.observer)

    parallel(
        impl.transaction(|| impl.update("c", |v| v + 1)),
        impl.transaction(|| impl.update("c", |v| v + 1))
    )
    assert_invariants(impl.observer)

run_scenario(Solid)
run_scenario(Compose)
run_scenario(SwiftUI)
run_scenario(ReactWithStore)
run_scenario(MySQL)
```

**모든 구현에서 assert가 통과해야 한다.** 그게 동형성의 *실증*이다.

### 다섯 구현의 *고유 코드*가 드러나는 곳

위 시나리오 외에 *각 시스템 고유*한 패턴이 있다.

```text
[Solid 고유] — 의존성 동적 변경
  const d = createMemo(() => useB() ? a() + b() : a() * 2)
  // b는 useB가 true일 때만 의존성

[Compose 고유] — 멀티 스레드 안전 쓰기
  launch(Dispatchers.IO) {
    Snapshot.withMutableSnapshot { c.value += 1 }
  }
  // 다른 스레드라도 안전, 충돌 시 예외

[SwiftUI 고유] — Transaction의 애니메이션 컨텍스트
  withTransaction(Transaction(animation: .spring)) {
    c += 1
  }
  // 변경의 *시각적 효과*까지 묶임

[React 고유] — Concurrent Mode tearing 방지
  // 비싼 렌더 도중 store가 바뀌어도 같은 snapshot 유지
  // useSyncExternalStore 호출 후 다음 commit 전까지

[MySQL 고유] — 다중 격리 수준
  SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
  // RR보다 더 강한 격리, phantom read 방지
```

이 고유한 부분이 *각 시스템의 DNA*다.

---

## 📊 측정/비교 — 종합 표

### 다섯 시스템의 5축 매트릭스

| 축 | Solid | Compose | SwiftUI | React+Store | MySQL |
|---|---|---|---|---|---|
| **추적 방식** | push 그래프 | pull MVCC | AttributeGraph | getSnapshot 계약 | ReadView |
| **추적 시점** | runtime read | runtime read | runtime read | hook call | trx start |
| **갱신 단위** | signal | state record | view body | render | row |
| **갱신 방향** | push (즉시) | pull (lazy) | push (frame) | push (rerender) | pull (SELECT) |
| **트랜잭션 격리** | batch 약함 | snapshot 강함 | frame 강함 | render 강함 | RR 강함 |
| **충돌 처리** | last-write-wins | exception | merge | store-dependent | deadlock |
| **재시도 책임** | 없음 | 호출자 | 자동 머지 | store 정책 | 애플리케이션 |
| **멀티 스레드** | ❌ | ✅ | MainActor | store-dependent | ✅ |
| **지속성** | ❌ | ❌ | ❌ | ❌ | ✅ |
| **분산** | ❌ | ❌ | ❌ | store-dependent | ✅ (cluster) |

### 코드 라인 매핑 — 5x5 표

| 항목 | Solid | Compose | SwiftUI | React+Store | MySQL |
|---|---|---|---|---|---|
| **상태 생성** | `createSignal(0)` | `mutableStateOf(0)` | `@State var c=0` | `store={c:0}` | `CREATE TABLE` |
| **상태 읽기** | `c()` | `c.value` | `self.c` | `snap.c` | `SELECT c` |
| **상태 쓰기** | `setC(v)` | `c.value=v` | `c=v` | `store.set(v)` | `UPDATE SET c=v` |
| **파생 생성** | `createMemo(fn)` | `derivedStateOf{...}` | `var d: T { ... }` | `useMemo` | `GENERATED COLUMN` |
| **트랜잭션** | `batch` | `withMutableSnapshot` | `withTransaction` | `batched/store-level` | `START..COMMIT` |
| **옵저버** | `createEffect` | `snapshotFlow` | View body | `useSyncExternalStore` | trigger/CDC/poll |
| **충돌** | (없음) | `SnapshotApply...Exception` | merge auto | store-dependent | `ER_LOCK_DEADLOCK` |

### "닮음의 정도" 매트릭스

| 두 시스템 | 닮음 점수 | 핵심 닮음 |
|---|---|---|
| Solid ↔ Compose | ★★★★☆ | API 모양 1:1 |
| Compose ↔ SwiftUI | ★★★★☆ | 트랜잭션·일관성 모델 |
| Compose ↔ MySQL | ★★★★★ | MVCC 그 자체 |
| SwiftUI ↔ React | ★★★★☆ | 컴포넌트 + 외부 스토어 |
| Solid ↔ React | ★★★☆☆ | 컴포넌트 모델 비슷 |
| Solid ↔ MySQL | ★★☆☆☆ | 추적은 비슷, 격리 다름 |
| SwiftUI ↔ MySQL | ★★★☆☆ | 격리는 비슷, 추적 다름 |

**최강 닮음은 Compose ↔ MySQL.** 다른 모든 쌍보다 이 쌍이 더 닮았다. 이게 Ch4 동형성의 *결론*이다.

### 의외의 발견

- **Solid는 React보다 Compose에 더 가깝다** (둘 다 fine-grained, runtime tracking)
- **SwiftUI는 React보다 Compose/MySQL에 더 가깝다** (격리 모델)
- **React는 *가장 독특한 위치*에 있다** — 컴포넌트 함수 재실행이라는 *어색한* 추적 모델 때문

---

## 🤔 트레이드오프 — 다섯 시스템의 *진화 압력*

### 왜 이렇게 다양해졌나

같은 문제(상태 + 파생 + 일관성)에 *왜* 다른 답이 나왔는가:

| 시스템 | 진화 압력 |
|---|---|
| Solid | "최소 런타임으로 fine-grained 반응성, 그리고 작은 번들" |
| Compose | "Android의 멀티 스레드 + 함수형 UI" |
| SwiftUI | "Apple 생태계의 강한 정렬 + 메인 액터 강제" |
| React | "범용 컴포넌트 모델, 외부 통합 자유도" |
| MySQL | "분산·지속성·다중 사용자" |

각자 *최우선 가치*가 달라서, 같은 추상을 다른 모양으로 빚었다. 그 결과 **닮음 80%, 차이 20%**가 됐다.

### 차이가 *결정적*인 곳

20%의 차이가 큰 곳:

1. **동시성 모델**: 단일 vs 멀티 스레드 → 충돌 정책이 갈림
2. **추적 정밀도**: fine-grained vs 컴포넌트 단위 → 성능과 DX
3. **격리 강도**: batch vs snapshot → 중간 상태 노출 여부
4. **지속성**: 인메모리 vs 디스크 → 도메인 자체가 갈림

이 네 결정이 *시스템의 정체성*이다.

### 미래의 수렴

흥미롭게도, 모든 시스템이 *Compose/MySQL의 MVCC 모델 쪽으로* 수렴하고 있다.

- React 19: Signal 도입 논의, tearing 방지 강화
- SwiftUI: `@Observable` 매크로로 명시적 추적
- Solid: store + transaction 패턴 추가
- 신규 DB (Materialize, RisingWave): UI식 derived 추적을 DB에 이식

수렴점이 *Compose Snapshot ≡ InnoDB MVCC*다. 이게 Ch6이 마지막에 보여주려는 그림.

---

## 📌 핵심 정리

- 5구현의 핵심 코드를 *한 줄씩 매핑* — 80%는 닮음
- 결정적 차이는 *동시성·격리·충돌* 네 축에 집중
- 닮음의 정점은 **Compose ↔ MySQL** — Ch4 동형성의 코드 증명
- 진화 압력의 차이가 같은 추상을 다른 모양으로 만듦
- 미래의 수렴점은 *MVCC 모델* — 모든 시스템이 그쪽으로 이동 중
- **이 표 하나가 Ch6 전체의 핵심 다이어그램**

> **다음 문서 예고:** `06-mini-reactive-impl.md` — 이 닮음을 *직접 구현*한다. 100~200줄의 TypeScript로 미니 반응성 라이브러리를 만들고, 그 위에 *버전 스냅샷*을 얹어 MVCC를 이식한다. 챕터의 마무리.

---

## 🤔 생각해볼 문제

### 문제 1

표를 보면 *React만 유난히 외로워* 보인다. 다른 네 시스템과 모두 닮음 점수가 낮다. 왜 React는 *이 표에서 가장 독특한 위치*에 있는가? 그게 React의 *약점*인가 *강점*인가?

<details>
<summary>💡 해설</summary>

- React가 외로운 이유: *컴포넌트 함수 재실행*이라는 추적 모델이 다른 어떤 시스템과도 다르다. 다른 시스템들은 *fine-grained*(Solid, Compose, SwiftUI) 또는 *row 단위*(MySQL)인데, React는 *컴포넌트 단위*다.
- 이 모델의 약점:
  - 컴포넌트 전체를 다시 실행하므로 비효율
  - 의존성 추적이 명시적(`useMemo`의 deps array)이라 휴먼 에러 가능
  - tearing 방지를 위한 *명시적 hook*이 필요
- 이 모델의 강점:
  - *극도로 일반적*인 추상 — 외부 스토어, async, 서버 컴포넌트, 모두 끼울 수 있음
  - 컴포넌트 = 함수라는 모델이 *말로 설명하기 쉬움*
  - 라이브러리 생태계 폭발의 원천
- 결론: React의 *부정확함*이 *유연성*과 *생태계*를 낳았다. 다른 시스템은 *정확함*과 *제약*을 택했다. 이 분기가 프론트엔드 역사의 두 흐름.
- 그리고 React 19의 *Signals* 도입은 *정확함 쪽으로 합쳐지는* 신호. 가장 외로운 자리에서 *중앙으로* 이동 중.

</details>

### 문제 2

표에서 *Compose ↔ MySQL이 닮음 점수 ★★★★★*다. 그런데 *추적 시점*은 한쪽이 "스냅샷 readObserver"고 다른 쪽이 "trx start ReadView 캡처"라 다르다. 이게 진짜 *같은 것*이라 부를 수 있는가?

<details>
<summary>💡 해설</summary>

- 표면적으로 다르게 보이는 이유: Compose는 *read* 시점을 추적(어느 state를 봤는지), MySQL은 *transaction start* 시점을 캡처(어느 trx가 활성인지).
- 그러나 *목적은 같다*: "이 시점 이후의 *내가 안 본* 변경은 보이지 않게 격리하기."
- 차이는 *입자성*:
  - Compose: state 단위로 readObserver — *세밀*
  - MySQL: 트랜잭션 단위로 ReadView — *큰 단위*
- 그러나 *효과*는 동일: SELECT/derivedStateOf 읽기 시 ReadView/snapshot ID로 *어느 버전을 볼지* 결정.
- 더 깊이: MySQL도 사실 *내부적으로* 매 row read에서 trx_id를 본다. 이게 Compose의 readObserver와 더 가까운 자리. 그리고 Compose도 사실 *스냅샷 단위*로 격리 — readObserver는 *invalidation 추적*용일 뿐.
- 결론: 두 시스템의 *내부*를 깊이 보면 거의 동일한 알고리즘이다. 표현 단위(read 시점 vs trx 시점)는 *API 표면*의 차이.
- 그래서 ★★★★★는 정당하다.

</details>

### 문제 3

이 표를 *반대로* 사용해서, *내가 새 반응성 시스템을 설계*한다면, 다음 칸을 어떻게 채우겠는가?

- 추적: ?
- 갱신: ?
- 트랜잭션: ?
- 충돌: ?

본인의 도메인(예: 모바일 게임, 협업 에디터, IoT 대시보드)을 가정하고 답하라.

<details>
<summary>💡 해설</summary>

이 문제는 정답이 없지만, *논증*이 좋아야 한다. 예시:

**협업 에디터 (Google Docs 류)**
- 추적: fine-grained (Compose 류) — 어느 문단이 바뀌었는지 정밀하게
- 갱신: pull + MVCC — 여러 사용자가 동시에 보고 쓰므로
- 트랜잭션: CRDT 또는 OT — 충돌을 *자동 머지*해야 함 (SwiftUI 모델에 가까움)
- 충돌: never-fail merge — 사용자가 작업을 *잃지 않아야* 함

**모바일 게임**
- 추적: 컴포넌트/시스템 단위 (ECS) — 매 프레임 일괄 갱신
- 갱신: push, 매 frame — React/SwiftUI 모델
- 트랜잭션: frame boundary가 자연 트랜잭션
- 충돌: last-write-wins — 60fps에서 *완벽한 정확성*보다 *부드러움*

**IoT 대시보드**
- 추적: store 단위 (React+Store 류) — 외부 소스(센서)가 push
- 갱신: 외부 스토어 + getSnapshot — 진행 중 렌더 보호
- 트랜잭션: 거의 없음 — 매 갱신이 독립
- 충돌: store가 처리, 보통 timestamp 최신 우선

각 도메인의 *제약*이 다른 칸을 강제한다. 이게 *왜 5구현이 다른지*를 거꾸로 설명해 준다 — 모두 자기 도메인의 압력에 맞게 진화했다.

</details>

---

<div align="center">

**[⬅️ 이전: DB로 같은 과제](./04-db-same-task.md)** | **[다음: 미니 반응성 구현 ➡️](./06-mini-reactive-impl.md)**

</div>
