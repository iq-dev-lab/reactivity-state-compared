# 06. 나란히 — 다섯 추적 + 한 DB를 한 화면에

> 다섯 가지 방식이 *같은 미니 과제*를 어떻게 푸는가.
> 마지막에 InnoDB MVCC를 같은 표에 끼워, Chapter 4로 가는 다리를 놓는다.

---

## 🎯 핵심 질문

1. "카운터 + 그 두 배" — 가장 작은 파생 의존을 다섯 방식이 *어떻게 다르게* 표현하는가?
2. 같은 입력에 같은 출력을 만들지만, *갱신 범위*는 얼마나 다른가?
3. 추적 비용은 정말 *극단적으로* 다른가, 아니면 비슷한 자릿수인가?
4. 디버깅이 가장 쉬운 방식과 가장 어려운 방식의 *질적* 차이는?
5. InnoDB MVCC를 이 표에 넣으면 *어디에* 놓이는가, 그리고 그게 무슨 뜻인가?

---

## 🔍 왜 이게 존재하는가

다섯 개의 글을 읽었다. 각자 다른 자리에 살고, 각자 다른 트레이드오프를 가진다는 걸 봤다. 하지만 진짜 통찰은 *나란히 놓일 때* 온다.

```
"counter가 1 늘면 doubled도 1*2만큼 늘고, 화면이 갱신된다"
```

이 한 문장의 다섯 가지 *완전한 구현*을 한 페이지에 놓는다. 그러면 이런 게 보인다:

- 모든 방식이 *결국 같은 그래프*를 만든다 (암묵적이든 명시적이든).
- 갱신 범위의 차이는 *어떤 단위에 자기 등록을 하느냐*의 차이.
- 디버깅의 차이는 *그 그래프가 얼마나 보이느냐*의 차이.

---

## 😱 잘못된 이해 (Before)

### 오해 1: "프레임워크마다 다른 패러다임이라 비교 불가"

본 챕터의 다섯 글이 다 보였다: *추적의 단위, 등록의 시점, 통지의 경로* 세 변수만 정하면 모두 같은 형식으로 환원된다.

### 오해 2: "성능은 항상 Signal/SwiftUI 같은 세밀한 쪽이 이긴다"

추적 그 자체에 *그래프 유지 비용*이 든다. 작은 앱·낮은 빈도 업데이트에서는 Redux가 *체감상 가장 빠르다*. 세밀함의 우월성은 *상태 수와 업데이트 빈도가 임계점을 넘을 때* 나타난다.

### 오해 3: "DB의 MVCC는 UI 추적이랑 완전히 다른 분야"

다음 표를 보면, 그렇지 않다는 게 보인다.

---

## ✨ 올바른 이해 (After) — 같은 과제, 다섯 답

### 과제

> 변수 `counter`. 파생 `doubled = counter * 2`. 화면에 두 값을 보여주고, 버튼으로 counter를 늘린다.

### Redux + React (명시적)

```js
const reducer = (s = { counter: 0 }, a) =>
  a.type === 'INC' ? { counter: s.counter + 1 } : s;
const store = createStore(reducer);

function View() {
  const counter = useSelector(s => s.counter);
  const doubled = counter * 2;
  return <>
    <p>{counter}</p><p>{doubled}</p>
    <button onClick={() => store.dispatch({ type: 'INC' })}>+</button>
  </>;
}
```

추적: 컴포넌트가 store에 구독. dispatch 시 *모든* useSelector 셀렉터 재실행 → 결과 `===` 비교 → 변하면 View 함수 전체 재실행.

### MobX (Proxy)

```js
const s = observable({ counter: 0 });
const doubled = computed(() => s.counter * 2);

const View = observer(() => <>
  <p>{s.counter}</p><p>{doubled.get()}</p>
  <button onClick={() => s.counter++}>+</button>
</>);
```

추적: `s.counter` 읽기가 *get 트랩*에서 자동 등록. `computed`도 같은 메커니즘으로 `s.counter`에 구독. `s.counter++` → `(s,'counter')`의 reaction들 깨움 → computed 재계산 → observer 재렌더.

### SolidJS (Signal)

```jsx
function View() {
  const [counter, setCounter] = createSignal(0);
  const doubled = () => counter() * 2;     // 또는 createMemo
  return <>
    <p>{counter()}</p><p>{doubled()}</p>
    <button onClick={() => setCounter(counter() + 1)}>+</button>
  </>;
}
```

추적: `counter()` 호출이 텍스트 노드를 갱신하는 *미니 effect*에 자기 등록. setCounter 시 그 effect들만 실행 → 텍스트 노드만 바꿈. View 함수는 *마운트 후 재호출되지 않음*.

### Jetpack Compose (위치)

```kotlin
@Composable
fun View() {
  val counter = remember { mutableStateOf(0) }
  val doubled = counter.value * 2
  Column {
    Text("${counter.value}")
    Text("$doubled")
    Button(onClick = { counter.value++ }) { Text("+") }
  }
}
```

추적: 슬롯 테이블에 `counter` 슬롯이 위치 키로 저장. `counter.value` 읽기가 현재 RecomposeScope에 등록(Signal과 동형). 증가 시 *그 스코프만* 재구성, 슬롯 키 매칭으로 같은 슬롯 재사용.

### SwiftUI (그래프)

```swift
struct CounterView: View {
  @State var counter = 0
  var doubled: Int { counter * 2 }
  var body: some View {
    VStack {
      Text("\(counter)")
      Text("\(doubled)")
      Button("+") { counter += 1 }
    }
  }
}
```

추적: AGAttribute(counter) → body → 두 Text. counter 변경 시 outputs 따라 invalidation 전파. body 재평가, *결과가 다른 attribute*(두 Text)만 다시 그려짐.

---

## 🔬 한 화면 비교표

### 의존성 그래프의 *실체*

```
Redux:    [counter] ── dispatch ──► [View 컴포넌트 전체]
                                       (셀렉터 비교)

MobX:     (s,'counter') ──► [computed doubled] ──► [observer]
            (Proxy 그래프, 자동 그어짐)

Signal:   counter ──► doubled ──► textNode1
                  └─► textNode2
            (값 노드 그래프)

Compose:  slot[counter] ──► RecomposeScope
            └─ scope 내에서 두 Text가 같이 무효화

SwiftUI:  AGAttr(counter) ──► AGAttr(body) ──► AGAttr(Text1), AGAttr(Text2)
            (완전한 DAG)
```

### 갱신 범위 (counter++ 시 다시 평가되는 단위)

| 방식       | 다시 평가되는 단위                        | 노드 수 |
| ---------- | ----------------------------------------- | ------- |
| Redux      | View 함수 전체 (+ memo 없으면 자손)        | 1+      |
| MobX       | computed + observer 함수 전체              | 2       |
| Signal     | 텍스트 노드 갱신 effect 두 개             | 2 (값만) |
| Compose    | counter를 읽은 RecomposeScope (보통 Column)| 1       |
| SwiftUI    | body + 두 Text attribute                  | 3 (그래프 노드) |

### 추적 비용 (counter 한 번 읽을 때)

| 방식       | read 비용         | write 비용              |
| ---------- | ----------------- | ----------------------- |
| Redux      | 0                 | 모든 셀렉터 재실행      |
| MobX       | get 트랩 + Set.add| (s,'counter')의 reaction 호출 |
| Signal     | Set.add 한 번     | 등록 effect 호출         |
| Compose    | MutableState read | scope.invalidate()       |
| SwiftUI    | AG 엣지 등록      | outputs BFS              |

### 디버깅 용이성

| 방식       | "왜 다시 그려졌나?" 추적                          |
| ---------- | ------------------------------------------------- |
| Redux      | 매우 쉬움 (action 로그 → reducer 호출 시점)       |
| MobX       | 중간 (MobX devtools에 reaction tree 시각화)        |
| Signal     | 중간 (Solid devtools, 신호별 의존도)               |
| Compose    | 보통 (Compose Compiler 리포트, recomposer 로그)    |
| SwiftUI    | 어려움 (AG 비공개, `_printChanges()` 같은 트릭만)  |

---

## 💻 실험으로 확인하기 — InnoDB MVCC를 같은 표에

이제 **DB의 한 추적 방식**을 같은 좌표에 놓는다.

> 한 트랜잭션이 `SELECT counter FROM ...`을 했고, 다른 트랜잭션이 `UPDATE counter = counter + 1`을 했다.
> 첫 트랜잭션이 다시 `SELECT`하면 *어떤 값*을 봐야 하는가?

InnoDB MVCC의 답:

```
- 트랜잭션 시작 시 read view 생성 (어떤 trx의 commit을 볼지 결정)
- SELECT 시 행의 *여러 버전 중 read view에 맞는 것* 선택
- UPDATE는 새 버전을 *undo log*에 쌓고 다른 트랜잭션엔 보이지 않음
```

이걸 다섯 추적과 같은 좌표에 놓으면:

| 시스템        | 추적 단위          | 자동 등록?           | 갱신 알림       | 일관성 보장        |
| ------------- | ------------------ | -------------------- | --------------- | ------------------ |
| Redux         | 컴포넌트            | ✗ (수동 셀렉터)      | 일괄 통지       | 단일 store 직렬화   |
| MobX (Proxy)  | 객체 키            | ✓ (트랩)             | (obj,key) 매칭  | 트랜잭션 (action)   |
| Signal        | 값 노드            | ✓ (getter)           | Set 순회        | 배칭으로 glitch 방지|
| Compose       | 슬롯 + state read  | ✓ (state read)       | scope invalidate| Snapshot 모델       |
| SwiftUI (AG)  | attribute          | ✓ (read)             | outputs BFS     | render pass 일관성  |
| **InnoDB**    | **행 + read view** | **✓ (SELECT 기록)**  | **버전 가시성** | **MVCC 스냅샷**     |

> 보라. **InnoDB MVCC는 Compose Snapshot, SwiftUI AttributeGraph와 *같은 행*에 들어간다.**
> "*자동으로 읽기를 추적하고, 트랜잭션 단위로 일관된 뷰를 보장한다*" 라는 한 줄에서 셋이 동형이다.

이 동형성이 Chapter 4의 핵심 주장이다.

---

## 📊 측정/비교 (한 표로)

| 차원                      | Redux | MobX | Signal | Compose | SwiftUI | InnoDB |
| ------------------------- | ----- | ---- | ------ | ------- | ------- | ------ |
| **그래프 실체화**         | ✗     | 부분 | 부분   | 트리+부분| 완전    | 부분 (read view)|
| **자동 의존성 추적**      | ✗     | ✓    | ✓      | ✓       | ✓       | ✓      |
| **갱신 단위**             | 컴포넌트| 키 | 값      | 스코프   | attribute| 행     |
| **일관성 메커니즘**       | 단일 store| 트랜잭션| 배칭| Snapshot| render pass| MVCC|
| **수동 명시 필요?**       | ✓     | ✗   | ✗      | ✗       | ✗       | ✗      |
| **디버깅 도구 성숙도**    | 최고  | 높음 | 중간   | 보통    | 낮음    | 높음   |
| **언어/플랫폼 의존**      | 없음  | 거의 없음 | 거의 없음 | 컴파일러| Apple| RDB|

---

## 🤔 트레이드오프 — 한 그림으로

```
   거침 ◄────────────────────────────────────► 세밀함
   Redux ─── Compose 스코프 ── MobX ── Signal/AG/InnoDB(row)

   수동 ◄────────────────────────────────────► 자동
   Redux ─── (없음) ── 나머지 전부

   불투명 ◄──────────────────────────────────► 투명한 그래프
   SwiftUI ── MobX ── Signal ── Compose ── Redux

   학습곡선 ◄────────────────────────────────► 직관적
   SwiftUI ── Compose ── MobX ── Signal ── Redux
```

선택의 핵심은 *어느 축을 우선하느냐*이지 *어느 게 우월하냐*가 아니다.

---

## 📌 핵심 정리

```
다섯 가지 추적은 한 변수의 세 값으로 환원된다:
  · 추적 단위 (컴포넌트 → 키 → 값 → 위치 → attribute)
  · 등록 시점 (수동 vs 자동 — read 가로채기)
  · 통지 경로 (일괄 → 해시 매칭 → Set → BFS)

★ 그리고 InnoDB MVCC도 같은 변수의 한 값일 뿐이다:
  · 단위 = 행
  · 자동 등록 = SELECT 기록
  · 통지 = 버전 가시성

같은 본질의 다른 얼굴.
```

다음 챕터 → **Chapter 3: 파생 상태와 일관성**. computed/memo/derivedState/MVCC consistent read가 같은 문제를 *다섯 모양으로* 푼다는 이야기를 시작한다.

---

## 🤔 생각해볼 문제

1. 같은 과제를 *추적이 전혀 없는* 순수 함수형 갱신(예: jQuery로 매번 DOM 재구성)으로 풀면, 이 표의 어느 행이 어떻게 채워질까?
2. 만약 SQL DB가 *attribute graph 모델*을 도입한다면, materialized view 외에 또 어떤 기능이 변할까?
3. 다섯 시스템 중 *완전히 새로운 추적 방식*을 발명한다면, 어떤 단위가 후보가 될 수 있을까? (힌트: 객체보다 작고, 값보다 크고, 행과 다른 무엇)

<details>
<summary>💡 해설</summary>

**1.** 추적 단위 = "DOM 전체", 자동 등록 = ✗, 통지 = "변경 시 전체 재렌더", 일관성 = 자동 (다시 그리므로). 모든 칸이 *극단의 한쪽*에 가게 된다. Redux보다도 거친 자리. **다시 그리는 비용이 작은 환경에선 이게 충분히 합리적**이라는 점이 흥미롭다 — React가 한때 그 자리를 차지했다.

**2.** 자동 인덱스 추천이 더 정밀해질 수 있다 (어떤 attribute가 자주 무효화되는지로 인덱스 우선순위). 쿼리 캐시도 attribute 그래프 기반으로 *부분* 무효화 가능. 트리거가 attribute 노드의 evaluator가 되어 *지연 평가 + 결과 캐시*를 얻는다 — 사실상 streaming materialized view에 가깝다.

**3.** *역할(role)* 단위 — "이 데이터를 *어떤 역할로* 읽었는가"를 키로 사용하는 방식. 또는 *시간 윈도* 단위 — Rx의 시간 구간이 노드가 되는 방식. Solid의 owner 모델, RxDB의 reactive query가 이런 발상의 초기 형태로 볼 수 있다.

</details>

---

<div align="center">

**[⬅️ 이전: 그래프 추적](./05-graph-tracking.md)** | **[다음 챕터: 파생 상태 ➡️](../derived-state-and-consistency/01-derived-state.md)**

</div>
