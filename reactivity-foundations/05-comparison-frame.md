# 05. 비교 프레임 — 추적 방식 · 정밀도 · 일관성 · 동시성

> **Chapter 1: 반응성의 근본 구조 — 5/5**

## 🎯 핵심 질문

1. 이 레포의 모든 후속 챕터가 *어떤 표* 로 돌아오는가?
2. 다섯 시스템(Signal/React/Compose/SwiftUI/MVCC)을 *네 축* 으로 좌표화하면 어떻게 보이는가?
3. *동일한 4축* 이 왜 UI 프레임워크와 DB 시스템 양쪽 모두에 적용 가능한가?
4. 두 시스템이 *같은 좌표*에 있다면 그것은 무엇을 의미하는가? *다른 좌표*에 있다면?
5. 이 프레임을 갖고 *새로운 시스템*을 만났을 때 어떻게 분류하는가?

---

## 🔍 왜 이게 존재하는가

이 챕터의 앞 네 문서에서 우리는 다음을 보았다.

- **01**: 모든 반응성·일관성 시스템은 *같은 한 질문* 에 답한다.
- **02**: 모두 *3단계 뼈대* 를 공유한다 — track / detect / notify.
- **03**: ①③의 *주체* 가 수동/자동의 스펙트럼을 만든다.
- **04**: ①의 *단위* 가 정밀도의 스펙트럼을 만든다.

이제 이 모든 관찰을 *하나의 좌표계* 로 압축해야 한다. 이 레포의 모든 후속 챕터가 **같은 4축 좌표** 로 돌아올 것이고, 새로운 시스템을 만날 때마다 이 좌표에 핀을 꽂는 방식으로 비교가 이루어진다.

```
   "이 새 프레임워크는 어떤 시스템인가?"
        ↓
   네 축에 좌표를 찍어라:
     (추적 방식, 정밀도, 일관성, 동시성)
        ↓
   기존 시스템과의 거리/위치로 이해 완료
```

---

## 😱 잘못된 이해 (Before)

### 오해 1. "각 프레임워크는 고유의 기준으로 비교해야 한다"

React는 reconciliation으로, Vue는 reactivity로, Compose는 recomposition으로 — 각자의 *전문 용어* 가 너무 강력해서 *공통 비교 기준이 없다* 고 결론짓기 쉽다.

이건 매우 비싼 오해다. 공통 기준이 없으면 *각 프레임워크를 따로 외워야* 한다. 학습 시간이 N배가 된다.

### 오해 2. "DB와 UI는 다른 평가축이 필요하다"

DB는 ACID·격리수준·격리이상 같은 *DB 고유 용어*로 평가된다고 생각하기 쉽다. 그러나 격리 수준이 본질적으로 **"읽기가 어느 시점의 일관된 세상을 보는가"** 라면, 이건 UI의 **"한 프레임이 어느 시점의 일관된 상태를 보는가"** 와 *완전히 같은 축*이다.

### 오해 3. "4축이면 시스템을 다 설명할 수 있다"

물론 아니다. 어떤 4축도 시스템의 전부를 표현할 수 없다. 그러나 **80%의 비교를 위한 *최소 충분 축*** 은 존재하고, 그것이 이 레포에서 사용하는 좌표다. 나머지 20%는 챕터마다 *서브축*으로 확장된다.

---

## ✨ 올바른 이해와 패턴 (After)

### 한 문장으로

> **모든 반응성·일관성 시스템은 *4차원 좌표공간(추적 방식 × 정밀도 × 일관성 × 동시성)* 의 한 점이다. 새 시스템을 이해한다 = 이 점을 찍는다.**

### 4축 정의

#### 축 1. 추적 방식 (Tracking Style)

> ①을 *누가 어떻게* 하는가.

```
   manual ◄────────────────────────────────► automatic
   ─────────────────────────────────────────────────
   Redux        useState     MobX      Signal     Compose/SwiftUI
   dispatch     setState     observable  getter   compiler/AG
   (개발자)     (반자동)     (런타임)    (런타임)  (런타임 + 컴파일러)
```

값: `manual` / `semi-auto` / `runtime-auto` / `compiler+runtime-auto`

#### 축 2. 정밀도 (Granularity)

> ①의 *단위* 가 무엇인가.

```
   coarse ◄────────────────────────────────► fine
   ─────────────────────────────────────────────────
   tree         component    slot      node     value      row
   (전체)       React        Compose   SwiftUI  Signal    InnoDB
                            슬롯위치    AG 노드   값        행
```

값: `tree` / `component` / `slot` / `node` / `value` / `row`

#### 축 3. 일관성 (Consistency)

> 한 *경계(boundary)* 안에서 본 상태가 *얼마나 안 흔들리는가*.

```
   weak ◄──────────────────────────────────► strong
   ─────────────────────────────────────────────────
   READ          Component   Snapshot   Trans    Serial
   UNCOMMITTED   render      isolation  action   izable
                 (React)     (Compose)  (SwiftUI)(MVCC SI+)
```

UI의 일관성 단위: *한 프레임*, *한 effect 실행*, *한 snapshot*.
DB의 일관성 단위: *한 트랜잭션*, *한 read view*.
**둘은 같은 종류의 보장이다.**

값: `none` / `per-render` / `per-snapshot` / `per-transaction` / `serializable`

#### 축 4. 동시성 (Concurrency)

> *여러 갱신/읽기가 동시에 진행될 때* 의 모델.

```
   single-thread ◄─────────────────────────► multi-version concurrent
   ─────────────────────────────────────────────────
   React          MobX         Compose     SwiftUI    InnoDB
   (event loop)   (single)     (snapshot)  (AG +     (MVCC)
                                            trans.)
```

UI의 동시성: *오프 메인스레드 렌더링*, *concurrent rendering*(React 18+), *snapshot에서의 동시 mutation*(Compose).
DB의 동시성: *MVCC 다중 버전 동시 read*.

값: `single-thread` / `cooperative` / `concurrent-render` / `mvcc`

### 첫 좌표 매핑

| 시스템 | 추적 방식 | 정밀도 | 일관성 | 동시성 |
|---|---|---|---|---|
| **Redux** | manual | component | per-render | single-thread |
| **React `useState`** | semi-auto | component | per-render | concurrent-render |
| **MobX** | runtime-auto | value (object key) | per-derivation | single-thread |
| **Solid Signal** | runtime-auto | value | per-effect | single-thread |
| **Vue 3** | runtime-auto (Proxy) | value | per-render | single-thread |
| **Compose** | compiler+runtime-auto | slot | per-snapshot | snapshot-concurrent |
| **SwiftUI** | runtime-auto (AG) | node | per-transaction | AG-concurrent |
| **InnoDB MVCC** | runtime-auto (read view) | row | per-transaction | mvcc |

이 표가 **이 레포 전체의 *항해 지도*** 다. 모든 후속 챕터는 이 표의 *한 칸* 또는 *한 비교*를 깊게 파고든다.

---

## 🔬 내부 동작 원리

### 4축이 *상호 독립이 아니다*

축들 사이에는 *결합*이 있다.

```
   추적 자동성  ─────► 정밀도 가능 범위 결정
       │                    │
       ▼                    ▼
   일관성 비용 결정     동시성 모델 제한
       │                    │
       └──── 서로 영향 ────┘
```

예: **자동 추적**이 *값 단위* 까지 가려면, *어딘가에 그 값을 식별할 메타데이터* 가 필요하고, 그 메타데이터를 *thread-safe하게 보호* 해야 하니까 *동시성 모델*에 제약이 생긴다. SwiftUI의 AttributeGraph가 *AG 노드 단위 락*을 갖는 이유다.

### 두 시스템이 *같은 좌표*에 있다면?

거의 같은 *문제 공간*을 푼다. 예를 들어:

- **Compose ↔ SwiftUI**: 둘 다 *자동 추적 + 노드/슬롯 단위 + per-snapshot/transaction + 동시 가능* → 둘은 *해법의 사촌*. 한쪽을 알면 다른 쪽을 70% 이해한다.
- **Solid Signal ↔ Vue 3 reactivity**: 둘 다 *runtime-auto + value + per-effect/render + single-thread* → 거의 동형. API 표면만 다르다.
- **Compose Snapshot ↔ InnoDB MVCC**: 둘 다 *자동 + per-snapshot/transaction + 다중 버전 동시* → *이게 이 레포의 가장 강력한 동형성*이고, 다음 챕터들의 핵심 주제.

### 두 시스템이 *다른 좌표*에 있다면?

근본적으로 *다른 트레이드오프* 를 선택한 것이다. 예:

- **Redux ↔ Signal**: 추적 방식이 manual ↔ runtime-auto 극단. *학습/디버깅 모델 자체가 다름*. 한쪽 멘탈 모델을 다른 쪽에 강요하면 실패한다.
- **React ↔ MVCC**: 정밀도 component ↔ row, 일관성 per-render ↔ per-transaction. *유사한 보장이지만 입자가 한참 다름*. 그래서 React에서 SQL 트랜잭션을 흉내내려면 *명시적 staging*이 필요하다.

---

## 💻 실험으로 확인하기

새로운 시스템을 만났을 때 4축에 핀을 꽂는 *루틴*.

### 예제 1. Recoil (Jotai)

```typescript
const countAtom = atom({ key: 'count', default: 0 });
const doubledSel = selector({
  key: 'doubled',
  get: ({ get }) => get(countAtom) * 2,
});

function App() {
  const count = useRecoilValue(countAtom);
  const setCount = useSetRecoilState(countAtom);
  // ...
}
```

핀을 꽂아 보자:

- 추적 방식: `useRecoilValue`로 *명시적*이지만 `get(countAtom)`은 *자동* → **semi-auto** (Redux보다 자동, Signal보다 수동)
- 정밀도: atom 단위 → **value-like (atom)**
- 일관성: 한 렌더 단위 → **per-render**
- 동시성: React 위에 얹힘 → **concurrent-render**

좌표: *Redux와 Signal 사이, React보다는 더 자동*. 학습할 때 *어떤 기존 시스템과 가깝게 생각해야 할지*가 즉시 보인다.

### 예제 2. PostgreSQL `LISTEN/NOTIFY`

```sql
-- 발신자
LISTEN events;
-- ...
NOTIFY events, 'count updated';
```

- 추적: 명시적 `LISTEN` → **manual**
- 정밀도: 채널 단위 → **channel (coarse)**
- 일관성: 메시지 단위, 트랜잭션 commit 후에만 발송 → **per-transaction**
- 동시성: 다중 클라이언트 → **mvcc-friendly**

→ "*manual + coarse + per-transaction + mvcc*" 좌표. React Redux pub/sub와 매우 유사한 좌표지만 *동시성*만 mvcc.

### 예제 3. RxJS

```typescript
const count$ = new BehaviorSubject(0);
const doubled$ = count$.pipe(map(c => c * 2));
doubled$.subscribe(console.log);
count$.next(1);
```

- 추적: `.subscribe()`로 *명시적* → **manual**
- 정밀도: stream(observable) 단위 → **value-like**
- 일관성: 한 emission 단위 → **per-event**
- 동시성: scheduler에 따라 다름 → **cooperative**

좌표: *명시적 + 값 단위 + 이벤트 일관성*. 옛 jQuery/EventEmitter의 *체계화된 진화형*.

---

## 📊 측정/비교

### 좌표 거리표 (정성적)

각 시스템 쌍의 "*거리*"를 4축 차이의 합으로 (가까울수록 학습 전이 쉬움).

| | Signal | Vue 3 | MobX | Compose | SwiftUI | MVCC |
|---|---|---|---|---|---|---|
| Signal | — | 매우 가까움 | 가까움 | 중간 | 중간 | 중간 |
| Vue 3 | 매우 가까움 | — | 가까움 | 중간 | 중간 | 중간 |
| MobX | 가까움 | 가까움 | — | 중간 | 중간 | 중간 |
| Compose | 중간 | 중간 | 중간 | — | **매우 가까움** | **가까움** |
| SwiftUI | 중간 | 중간 | 중간 | **매우 가까움** | — | **가까움** |
| MVCC | 중간 | 중간 | 중간 | **가까움** | **가까움** | — |

**가장 놀라운 결과**: Compose ↔ SwiftUI ↔ MVCC 클러스터. 셋이 *서로의 사촌*이다. 이게 이 레포의 핵심 명제다.

---

## 🤔 트레이드오프

### 4축의 트레이드오프 (요약)

| 한쪽 끝 | 비용 | 반대쪽 끝 | 비용 |
|---|---|---|---|
| 추적 manual | 보일러플레이트, 누락 | 추적 auto | 디버깅, 추적 비용 |
| 정밀도 coarse | 과도 갱신 | 정밀도 fine | 메타데이터 폭증 |
| 일관성 weak | 글리치, race | 일관성 strong | 응답성 ↓, 메모리 ↑ |
| 동시성 단일 | 동시 처리 ↓ | 동시성 mvcc | 버전 관리, GC 비용 |

### 좌표 선택 휴리스틱

```
   "DB를 만드나, UI를 만드나?"
       ▼  UI                     ▼  DB
   ┌──────────────┐         ┌──────────────┐
   │ 화면 잔잔?    │         │ 격리 강하게  │
   │  → Signal    │         │  → MVCC      │
   │ 화면 큰 덩어리│         │ 격리 약하게  │
   │  → React     │         │  → READ      │
   │ 그래프 깊음   │         │   COMMITTED  │
   │  → SwiftUI   │         │              │
   │ Android      │         │              │
   │  → Compose   │         │              │
   └──────────────┘         └──────────────┘
```

---

## 📌 핵심 정리

```
   ┌─────────────────────────────────────────────────────┐
   │       이 레포의 좌표계: 4축                          │
   │                                                     │
   │   1. 추적 방식  (manual ↔ auto)                     │
   │   2. 정밀도     (tree ↔ row)                        │
   │   3. 일관성     (none ↔ serializable)               │
   │   4. 동시성     (single-thread ↔ mvcc)              │
   │                                                     │
   │   모든 후속 챕터가 이 좌표로 돌아온다.               │
   └─────────────────────────────────────────────────────┘
```

- 새로운 시스템 = 4축에 핀 꽂기.
- 가까운 좌표 = 가까운 학습 전이.
- 가장 강한 동형성: **Compose Snapshot ↔ SwiftUI AG ↔ InnoDB MVCC**.
- 이 좌표를 *손에 쥔 채* 다음 챕터로 들어간다.

### 다음 챕터 예고

[다음 챕터: 의존성 추적의 스펙트럼](../dependency-tracking-spectrum/01-explicit-notification.md)에서는 *축 1(추적 방식)* 을 깊게 파고든다. 명시적 통지(Redux)부터 시작해서, 자동 추적(Signal), 그래프 기반(SwiftUI), 컴파일러 기반(Compose)까지 *각 점을 확대*한다.

---

## 🤔 생각해볼 문제

### 문제 1
"5축으로 늘리면 더 정확하지 않나? 예를 들어 *언어 종속성*이나 *런타임 비용*을 추가하면?"

<details>
<summary>💡 해설</summary>

물론 가능하다. 그러나 *비교의 도구는 *최소 충분*해야 한다*. 5축, 6축이 되면 *모든 시스템이 *서로 다른 좌표*에 있어서 비교가 무의미*해진다. 4축은 다음 두 조건을 만족하는 *최소* 차원이다: (1) UI/DB 양쪽 시스템을 *동일 좌표계에서 비교 가능*, (2) 후속 챕터마다 *한 축씩 깊이 파고들 수 있는 분해 가능성*. 5번째 축은 *서브 축*으로 챕터 안에서 다룬다 — 예: 챕터 2에서 "*컴파일 타임 vs 런타임 추적*"을 축 1의 서브축으로. 이건 *추상화 계층 설계의 원리* 자체다 — *기본 축은 최소, 확장은 챕터별로*.

</details>

### 문제 2
Redux가 "manual + component + per-render + single-thread" 좌표라면, *모든 축의 정반대* 인 시스템은 무엇이 될까?

<details>
<summary>💡 해설</summary>

정반대는 "*compiler+runtime-auto + row + serializable + mvcc*"이다. 이런 시스템이 실제로 존재할까? **거의 존재한다**: *Materialize* 같은 *Streaming SQL* 시스템, *Differential Dataflow* 위에 얹힌 view 시스템이 그 좌표에 가깝다. *DB 행 단위 자동 추적 + 강한 일관성 + 다중 버전 동시성*. 흥미로운 점은, 이런 시스템들이 *반응형 UI의 알고리즘*을 *DB 내부에 통합* 한 것이라는 사실이다. UI와 DB가 만나는 *끝점*이 여기다. Redux와 Differential Dataflow는 *같은 본질 문제*를 *반대 끝의 좌표*에서 푸는 두 시스템이다.

</details>

### 문제 3
어떤 좌표가 *비어 있다(아무 시스템도 차지하지 않음)* 면 어떤 의미일까?

<details>
<summary>💡 해설</summary>

두 가지 가능성. **(1)** *이론적으로 불가능* — 예를 들어 "*manual + row 정밀도*"는 사람이 일일이 행 단위 통지를 거는 것이 *현실적이지 않다* (메가 보일러플레이트). **(2)** *역사적 우연으로 비어 있음* — 예를 들어 "*compiler-auto + per-render + concurrent*" 같은 좌표는 기술적으로 가능하지만 만들기 어려워 *아직 누구도 만들지 않았다*. 이 둘을 구별하는 방법은: *축들의 결합*을 보는 것. 추적 자동성이 낮을수록 정밀도를 높이기 *물리적으로 어려워진다*. 이 좌표 공간의 *비어 있는 영역* 은 종종 *다음 세대 프레임워크가 채우는 자리* 다. Signal이 한때 비어 있던 좌표(*runtime-auto + value + per-effect*)를 채워서 *Solid/Preact가 부상* 했듯이.

</details>

---

<div align="center">

**[⬅️ 이전: 추적 정밀도](./04-tracking-granularity.md)** | **[다음 챕터 ➡️](../dependency-tracking-spectrum/01-explicit-notification.md)**

</div>
