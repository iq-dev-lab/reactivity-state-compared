# 01. 공통 질문 — "상태가 변하면 누구를 갱신해야 하나"

> **Chapter 1: 반응성의 근본 구조 — 1/5**

## 🎯 핵심 질문

1. React의 리렌더 결정, Signal의 effect 알림, Compose의 재구성, MySQL의 트랜잭션 격리, 분산 캐시의 invalidation은 *왜* 본질적으로 같은 문제인가?
2. "반응성(reactivity)"과 "일관성(consistency)"은 어디서 갈라지고 어디서 만나는가?
3. UI 프레임워크는 왜 "상태 → 화면"을 *자동으로* 다시 그리려 하는가? 그 자동성의 대가는 무엇인가?
4. DB의 "이 트랜잭션은 무엇을 봐야 하나"라는 질문은, UI의 "어떤 컴포넌트를 다시 그릴까"와 어떻게 같은 모양인가?
5. 이 한 질문을 가진 채 모든 챕터를 읽는다는 것은 어떤 의미인가?

---

## 🔍 왜 이게 존재하는가

세상의 거의 모든 소프트웨어는 결국 **"무언가가 바뀌었을 때, 그 변화를 누구에게/어떻게 반영할 것인가"** 라는 한 문제로 수렴한다.

**프론트엔드** 에서는 카운터를 +1 했을 때 어떤 DOM을 다시 그릴지가 문제다.
**모바일** 에서는 사용자 이름이 바뀌었을 때 어떤 `@Composable` / `body`를 다시 호출할지가 문제다.
**DB** 에서는 T1이 행을 수정하는 동안 T2가 그 행을 읽으면 *무엇을* 봐야 하는지가 문제다.
**분산 시스템** 에서는 캐시 한 노드가 갱신됐을 때 다른 노드의 캐시를 *언제* 무효화할지가 문제다.

표현은 다르지만, 모두 동일한 형태의 질문이다.

```
   상태(S)가 S'로 변했다.
   ─────────────────────
    누가
    언제
    어디까지
    어떻게 일관되게
   이 변화를 보아야 하는가?
```

이 질문이 *반응성(reactivity)* 의 본질이며, 동시에 *일관성(consistency)* 의 본질이기도 하다. 우리는 보통 "반응성"은 UI 용어로, "일관성"은 DB 용어로 분리해서 부르지만, 둘은 **같은 문제의 두 얼굴**이다.

---

## 😱 잘못된 이해 (Before)

한 프레임워크 안에서만 반응성을 본 결과 생기는 오해들.

### 오해 1. "반응성은 UI 프레임워크의 기능이다"

React의 `useState`, Vue의 `ref`, Signal의 `createSignal` — 반응성은 UI를 다시 그리기 위한 *특수한 메커니즘* 처럼 보인다. 그래서 "DB의 트랜잭션은 반응성과 무관하다"고 생각하기 쉽다.

하지만 InnoDB의 MVCC는 **"내가 시작한 시점의 일관된 세상을 본다"** 는 약속을 한다. 이는 React의 `useSyncExternalStore`가 **"한 렌더 안에서 일관된 스냅샷을 본다"** 고 약속하는 것과 *문자 그대로 같은 약속*이다.

### 오해 2. "리렌더 최적화 = 반응성"

"불필요한 리렌더를 막는 것"이 반응성 학습의 전부라고 오해한다. 그래서 `memo`, `useMemo`, `useCallback`을 외우는 것이 곧 반응성을 아는 것이라고 생각한다.

실제로는 그 반대다. 리렌더 최적화는 **"갱신 범위를 정밀하게 만드는 일"** 이고, 이건 DB가 **행 락 vs 페이지 락 vs 테이블 락**을 선택하는 일과 동형이다. "어디까지 다시 계산할지"의 *입자(granularity)* 문제일 뿐, 본질은 같다.

### 오해 3. "각 프레임워크는 고유한 반응성 모델을 가진다"

Vue는 Proxy, React는 immutable + diff, Compose는 Slot Table, SwiftUI는 AttributeGraph — 다 달라 보인다. 그래서 "각각을 따로 배워야 한다"고 결론짓는다.

하지만 모두 **"읽기를 추적 → 변경을 감지 → 의존자에게 알림"** 이라는 똑같은 뼈대를 공유한다 (자세히는 다음 문서 [`02-three-step-skeleton.md`](./02-three-step-skeleton.md)). 다른 건 *어느 단계를 자동화하고 어디에 비용을 두느냐* 뿐이다.

---

## ✨ 올바른 이해와 패턴 (After)

### 한 문장으로

> **모든 반응성·일관성 시스템은 "S → S' 변화의 가시성(visibility)을 누가·언제·어디까지 관리하는가"라는 한 질문에 *다른 답*을 내놓을 뿐이다.**

이 시각을 갖고 나면, 다섯 시스템이 한 표에 들어온다.

### "같은 질문, 다른 답" 표

| 시스템 | "누가 갱신을 결정하나" | "언제 일관성이 보장되나" | "어디까지 갱신하나" |
|---|---|---|---|
| **Redux** | 개발자가 `dispatch` 수동 호출 | 한 reducer 실행 동안 | `connect`된 컴포넌트 전부 |
| **React (`useState`)** | 개발자가 `setState` 호출 | 한 렌더 패스 동안 | 트리의 해당 노드 아래 전부 |
| **Signal (Solid/Preact)** | 런타임이 getter 추적, setter 통지 | effect 한 번 실행 동안 | 의존성으로 등록된 effect만 |
| **Compose Snapshot** | `MutableState`가 자동 통지 | 한 snapshot 안에서 | 그 state를 읽은 composable 위치만 |
| **SwiftUI AttributeGraph** | 그래프가 의존 노드 자동 무효화 | 한 transaction 동안 | 그래프상 reachable한 노드만 |
| **InnoDB MVCC** | commit이 다른 read view를 무효화 | 한 트랜잭션 read view 동안 | 그 트랜잭션이 *다음에* 읽을 때 |

마지막 행을 주목하라. **MVCC를 위 표에 자연스럽게 끼워 넣을 수 있다는 것 자체가 핵심 통찰이다.** Signal과 MVCC는 *같은 종류의 문제*를 푼다.

### Signal ↔ MVCC 동형성

```
[Signal]                        [InnoDB MVCC]
─────────                        ─────────────
createSignal(0)  ───────────►   행 R0 생성
effect(()=>{                     트랜잭션 T1 BEGIN
   read s()                ←──   SELECT R0 (read view 생성)
})                               ...
                                 (T1은 일관된 R0를 본다)
s.set(1)                         T2: UPDATE R0 → R1, COMMIT
   │                                 │
   ▼                                 ▼
구독 effect 재실행               T1은 여전히 R0를 보지만
(새 값 1을 다시 읽음)            *다음* T3는 R1을 본다
```

둘 다 **"읽은 시점의 세상은 일관되어야 하고, 쓴 시점부터 새 세상이 시작된다"**. UI는 이걸 *프레임 단위*로, DB는 *트랜잭션 단위*로 할 뿐이다.

---

## 🔬 내부 동작 원리

### 모든 반응성의 뼈대 (다음 문서에서 자세히)

```
   ┌──────────────────┐
   │  1. 읽기 추적     │  "누가 무엇을 보고 있는지"
   │  (subscribe)     │  기록한다
   └────────┬─────────┘
            │
   ┌────────▼─────────┐
   │  2. 변경 감지     │  "S → S' 가 일어났음을"
   │  (mutate)        │  감지한다
   └────────┬─────────┘
            │
   ┌────────▼─────────┐
   │  3. 의존자 알림   │  "1에서 기록한 구독자에게만"
   │  (notify)        │  변화를 전달한다
   └──────────────────┘
```

다섯 시스템이 모두 이 골격을 가진다. 차이는 *어느 단계를 자동/수동으로 하느냐*와 *추적 단위가 얼마나 세밀하냐* 뿐. (각각 [`03-manual-vs-automatic.md`](./03-manual-vs-automatic.md), [`04-tracking-granularity.md`](./04-tracking-granularity.md)에서 다룬다.)

### 한 줄 매핑

| 단계 | React | Signal | Compose | SwiftUI | InnoDB MVCC |
|---|---|---|---|---|---|
| 1. 추적 | 컴포넌트가 `useState` 호출 | getter 읽기 시점 자동 | composable 호출 시 Slot Table 기록 | View body 호출 시 AttributeGraph 노드 연결 | T 시작 시 read view 생성 |
| 2. 감지 | `setState` 호출 | setter 호출 | `state.value = ...` | `@State` 변경 | UPDATE/COMMIT |
| 3. 알림 | 트리 diff 후 리렌더 | 등록된 effect만 재실행 | 해당 슬롯만 재구성 | 그래프 invalidate 후 재계산 | 새 트랜잭션이 새 버전을 읽음 |

---

## 💻 실험으로 확인하기

같은 *논리적 과제* 를 UI와 DB에서 풀어보자.

**과제**: "T1이 카운터를 읽는 *동안* T2가 카운터를 +1 했다. T1은 무엇을 봐야 하나?"

### UI 버전 (Compose Snapshot 의사 코드)

```kotlin
val counter = mutableStateOf(0)

// "트랜잭션 T1" = 한 번의 composition
@Composable
fun T1Display() {
    val snapshot = Snapshot.takeSnapshot()
    snapshot.enter {
        val first = counter.value   // 0
        delay(100)
        // T2가 이 사이에 counter.value = 1 했다고 가정
        val second = counter.value  // 여전히 0 (snapshot은 일관)
        check(first == second)      // ✅ 통과
    }
}
```

### DB 버전 (MySQL REPEATABLE READ)

```sql
-- T1
BEGIN;
SELECT cnt FROM counter WHERE id=1;   -- 0

-- (이 사이에 T2: UPDATE counter SET cnt=cnt+1; COMMIT;)

SELECT cnt FROM counter WHERE id=1;   -- 여전히 0
COMMIT;
```

두 코드가 **완전히 같은 보장**을 한다. "트랜잭션이 시작된 시점의 일관된 세상을 본다." 이 보장이 없으면 UI에는 *tearing(같은 프레임 안에서 두 값이 섞이는 현상)* 이, DB에는 *non-repeatable read* 가 발생한다.

**같은 문제 = 같은 해법**. 이름만 다르다.

---

## 📊 측정/비교

"누가 갱신을 결정하는가"에 따라 시스템을 분류해 보자.

| 시스템 | 추적 자동성 | 일관성 단위 | 갱신 단위 | 누가 비용을 내나 |
|---|---|---|---|---|
| Redux | 수동 | 단일 `dispatch` | 구독자 전부 | 개발자(보일러플레이트) |
| `useState` | 반자동 | 한 렌더 | 서브트리 | React(diff) |
| Signal | 자동 | 한 effect | effect 하나 | 런타임(추적 비용) |
| Compose | 자동 | 한 snapshot | 슬롯 위치 | 컴파일러+런타임 |
| SwiftUI | 자동 | 한 transaction | 그래프 노드 | 런타임(그래프 유지) |
| InnoDB MVCC | 자동 | 한 트랜잭션 | 새 버전을 읽는 트랜잭션 | 스토리지(버전 체인) |

오른쪽으로 갈수록 **개발자 부담은 줄고 런타임 비용은 커진다**. 이 트레이드오프는 모든 챕터에서 반복된다.

---

## 🤔 트레이드오프

- **수동 갱신(Redux, SQL UPDATE)**: 명시적·예측 가능, 그러나 누락 시 버그.
- **자동 갱신(Signal, MVCC)**: 누락 없음, 그러나 *추적 비용*과 *디버깅 난이도*.
- **세밀한 추적(Signal, 행 락)**: 갱신 최소화, 그러나 메타데이터 오버헤드.
- **거친 추적(React 서브트리, 테이블 락)**: 메타데이터 적음, 그러나 과도 갱신.

> 다섯 시스템 모두 *어딘가에는 비용을 낸다*. "공짜 반응성"은 없다.

---

## 📌 핵심 정리

> **이 레포의 모든 챕터는 단 하나의 질문을 변주한다: "S → S'의 가시성을 누가·언제·어디까지·어떻게 일관되게 관리하는가."**

- React, Signal, Compose, SwiftUI, MVCC는 *같은 질문*에 다른 답을 내놓는 시스템이다.
- 반응성과 일관성은 같은 문제의 두 얼굴이다.
- "리렌더 최적화"는 본질이 아니라 *입자 선택*의 결과다.
- 다음 문서에서 모두가 공유하는 **3단계 뼈대**를 본다.

### 다음 문서 예고

[`02-three-step-skeleton.md`](./02-three-step-skeleton.md): *읽기 추적 → 변경 감지 → 의존자 알림*. 이 세 단계가 다섯 시스템에서 어떻게 동일하게 나타나는지 표 하나로 정리한다.

---

## 🤔 생각해볼 문제

### 문제 1
React의 `useEffect(() => { ... }, [dep])`와 InnoDB의 `REPEATABLE READ`는 "의존성이 바뀌면 다시 실행한다"는 같은 약속을 한다. 그렇다면 React의 *stale closure* 버그는 DB로 치면 어떤 현상에 해당하는가?

<details>
<summary>💡 해설</summary>

stale closure는 "effect가 *예전 시점의 상태*를 캡처해서 그 시점 기준으로 동작하는 현상"이다. DB로 치면 **트랜잭션이 commit되기 전 read view로 결정을 내리고, 그 사이 변경된 세상을 모른 채 쓰기를 시도하는 상황** — 즉 *write skew* 나 *lost update* 의 한 패턴이다. 둘 다 본질적으로 "내가 본 세상은 이미 낡았다"는 동일한 일관성 문제이며, 해결책도 닮았다: *최신 의존성을 다시 읽거나(refetch / re-read)*, *충돌 시점에 거부하거나(version check / optimistic concurrency)*.

</details>

### 문제 2
"모든 컴포넌트를 매번 리렌더한다"는 React의 기본 전략은 DB의 어떤 격리 수준과 가장 비슷한가? 왜 그런가?

<details>
<summary>💡 해설</summary>

가장 가까운 것은 **`SERIALIZABLE` + 매번 전체 재계산** 같은 무차별 보수 전략이다. React는 "어떤 prop이 실제로 영향을 줬는지" 추적하지 않고 *부모가 다시 렌더되면 자식도 일단 다시 렌더* 한다. 이는 DB가 "어떤 행이 정확히 바뀌었는지 추적하지 않고 *그냥 다시 일관성을 강하게 보장*" 하는 것과 닮았다. 안전하지만 비싸다. Signal·Compose·MVCC는 모두 **"누가 무엇을 보았는지"를 기록해 갱신 범위를 좁히는 방향**으로 이 비용을 줄인다.

</details>

### 문제 3
분산 캐시에서 "한 노드의 값이 바뀌면 다른 노드의 캐시를 무효화한다"는 패턴은, UI의 어떤 메커니즘과 가장 동형인가?

<details>
<summary>💡 해설</summary>

가장 가까운 것은 **Signal/MobX의 dependency notification**이다. 각 캐시 노드를 *구독자(observer)*, 원본 값을 *signal*로 보면, "원본 변경 → 구독 노드 무효화"는 정확히 동일한 그림이다. 차이는 *네트워크 지연*과 *부분 실패* 라는 분산 특유의 비용일 뿐, 뼈대는 같다. 그래서 분산 시스템의 **cache invalidation strategy**(write-through, write-back, TTL)는 UI의 **reactivity strategy**(synchronous effect, batched update, polling)와 거의 일대일로 대응한다. 둘 다 "*가시성 전파의 시점·범위·강도*"를 고른다는 같은 결정을 내릴 뿐이다.

</details>

---

<div align="center">

**[🏠 홈](../README.md)** | **[다음: 세 단계 뼈대 ➡️](./02-three-step-skeleton.md)**

</div>
