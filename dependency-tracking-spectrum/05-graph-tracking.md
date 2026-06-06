# 05. 그래프 추적 — SwiftUI AttributeGraph

> "의존 관계는 그래프다. 그러면 *그래프를 실제로 만들고 다루자*."
> SwiftUI는 모든 의존성을 *명시적 그래프 자료구조*로 보관한다 — Apple의 비공개 엔진 AttributeGraph.

---

## 🎯 핵심 질문

1. `AGAttribute`와 `AGSubgraph`는 무엇이고, body 평가 시 어떻게 *자동으로 엣지가 그려지는가*?
2. SwiftUI 뷰가 *값 타입(struct)*인데 어떻게 "상태가 지속"되는가?
3. `@State`, `@Binding`, `@ObservedObject`는 같은 그래프의 *다른 종류 노드*인가?
4. invalidation propagation이 *부분 재평가*만 만들어내는 메커니즘은?
5. AttributeGraph가 DB의 *foreign key 그래프*와 어떻게 동형인가?

---

## 🔍 왜 이게 존재하는가

지금까지의 추적은 *부분적 그래프*를 만들었다.

- Proxy: `(obj, key) → reactions` (해시맵)
- Signal: `signal → effects` (Set)
- Compose: 슬롯 테이블 트리 + 변경 추적

SwiftUI는 한 발 더 나아간다.

> 모든 의존성을 *하나의 비순환 유향 그래프*로 명시적으로 보관하자.
> 노드는 평가 가능한 *attribute*, 엣지는 *읽음 관계*.
> 그러면 변경 전파는 *그래프 탐색 알고리즘*이 된다.

이게 AttributeGraph(약칭 `AG`)이다. Apple이 2019년 SwiftUI와 함께 도입한 비공개 C++/Swift 프레임워크이며, RealityKit, Catalyst 등도 사용한다.

```swift
struct Counter: View {
  @State var n = 0
  var body: some View {
    VStack {
      Text("\(n)")     // AGAttribute, n에 의존
      Button("증가") { n += 1 }
    }
  }
}
```

`body`는 *그래프의 한 노드*이고, `n`을 읽는 순간 그래프 엣지가 그어진다.

> AttributeGraph 자체의 메커니즘 — AGAttribute 메모리 레이아웃, ViewGraph 등 — 는
> `swiftui-internals-deep-dive` 레포의
> [AttributeGraph 해부](../swiftui-internals-deep-dive/03-attribute-graph.md) 챕터에서 다룬다.
> 이 문서는 *추적 스펙트럼의 한 점*으로 본다.

---

## 😱 잘못된 이해 (Before)

### 오해 1: "SwiftUI는 React Native의 Apple 버전이다"

표면만 닮았다. React는 *VDOM diff 알고리즘* + *재실행 모델*. SwiftUI는 *AttributeGraph로 의존성을 실체화*한 *부분 재평가 모델*. body 함수는 *변경된 attribute가 있을 때만* 호출된다 — Solid의 Signal 모델과 더 가깝다.

### 오해 2: "뷰가 struct니까 매번 다시 만들어지는 게 비용일 것"

struct는 *값 표현*일 뿐, *실제 노드는 AG 안의 attribute*다. 같은 위치의 같은 뷰 타입은 *같은 attribute*로 재사용된다. body가 반환하는 새 struct는 *입력 비교*에 쓰일 뿐 노드를 새로 만들지 않는다.

### 오해 3: "AttributeGraph는 그냥 캐시다"

캐시 + 의존성 그래프 + 무효화 전파기 + 우선순위 스케줄러. 노드는 *지연 평가*되고, 한 attribute의 변경이 *그래프 위상*을 따라 *후행 attribute들*에 invalidation을 전파한다.

---

## ✨ 올바른 이해 (After)

AttributeGraph의 정의:

> **모든 평가 가능한 단위(`@State` 값, body, modifier 평가 결과, child view 등)가 *attribute 노드*가 된다.**
> 한 노드가 다른 노드를 *읽으면* 엣지가 그어진다.
> 노드 값이 변하면 *해당 노드와 후행 노드 전부 invalid*가 되고, *다음 렌더 패스*에서 *invalid만 재평가*된다.

핵심 자료구조:

```
AGSubgraph: 하나의 뷰 계층의 attribute 묶음
AGAttribute: 한 평가 단위 (lazy하게 평가)
              ├─ value: 캐시된 결과
              ├─ valid: bool 비트
              ├─ inputs:  이 노드가 읽은 attribute들
              └─ outputs: 이 노드를 읽은 attribute들
```

흐름:

```
                @State n
                   │
                   ▼
              [AGAttribute n]
                   │  엣지: body가 n을 읽었음
                   ▼
              [AGAttribute Counter.body]
                   │
            ┌──────┴───────┐
            ▼              ▼
         [Text]         [Button]
```

`n` 변경 → AGAttribute n의 후행 노드(Text)에 invalid 마킹 → 다음 패스에서 Text만 재평가. **Button은 invalid가 아니므로 건너뛴다**.

### 다른 추적 방식과의 자리

| 시스템           | 그래프의 위상              | 그래프의 *실체*    |
| ---------------- | -------------------------- | ------------------ |
| Redux            | 없음 (구독자 평면 리스트)  | 없음               |
| Proxy            | (obj,key)→reactions 해시맵 | 부분 그래프        |
| Signal           | signal→effects Set         | 부분 그래프        |
| Compose          | 슬롯 트리 + state→scope    | 트리 + 부분 그래프 |
| **SwiftUI (AG)** | **노드 + 엣지 비순환 그래프** | **완전한 DAG**  |

AG는 *그래프가 1차 자료구조*다. 다른 방식은 그래프를 "암묵적으로 만든다". AG는 *현실로* 만든다.

### DB의 FK 그래프와 동형성

```
SwiftUI:  Counter.body ─reads→ @State n
           │
           ▼ depends on
          Text node

DB:       order ─FK→ customer
           │
           ▼ FK
          customer_address
```

`@State n`이 변경 → 그래프 위상을 따라 전파 → 영향받는 노드만 재평가.
`customer.id` 변경(상상) → FK 그래프를 따라 전파 → 영향받는 행만 재계산(materialized view refresh).

DB의 *materialized view* 갱신은 정확히 AG의 *invalidation propagation*과 같은 알고리즘이다.

---

## 🔬 내부 동작 원리

### body 평가 시 그래프 그리기

```swift
struct Counter: View {
  @State var n = 0
  var body: some View {
    Text("\(n)")
  }
}
```

대략 이런 일이 일어난다 (의사 코드):

```
- Counter의 AGSubgraph 생성
- @State n에 대응하는 AGAttribute(n) 생성
- AGAttribute(body) 생성, evaluator = (read n; return Text("\(n)"))
- body 평가 시작
  - currentReader = AGAttribute(body)
  - n 접근 → AGAttribute(n).addOutput(currentReader)
                                   AGAttribute(body).addInput(n)
  - 평가 종료 → 결과 캐시
- body 결과인 Text도 AGAttribute로 등록, body의 output으로 추가
```

엣지가 *자동으로* 그려진다. Signal과 같은 원리지만 *그래프 자료구조*가 1차 시민으로 존재한다는 차이.

### 변경 전파

```
n.value = 1
  → AGAttribute(n).markChanged()
  → outputs를 BFS: body.invalidate(), 그 outputs도 invalidate
  → 다음 렌더 패스: invalid 노드만 evaluate() 재호출
  → evaluate 중 input 비교 후 *결과가 동일하면* 후행 전파 차단(skip)
```

`결과가 동일하면 차단`이 매우 중요하다. 입력은 바뀌었어도 *body가 같은 Text*를 만들면, 후행 invalidation이 멈춘다. → **부분 재평가가 더 좁아진다**.

### `@State`, `@Binding`, `@ObservedObject`의 자리

| Property Wrapper      | AG 노드 종류                       | 비유 (다른 시스템) |
| --------------------- | ---------------------------------- | ------------------ |
| `@State`              | leaf attribute (값 저장 + 소유)    | Signal             |
| `@Binding`            | reference attribute (다른 노드 향) | Signal의 read+write|
| `@ObservedObject`     | external publisher → attribute     | MobX observable    |
| `@Environment`        | inherited attribute (조상에서)     | React context      |

모두 *같은 그래프*에 다른 종류의 노드로 들어간다. SwiftUI의 통합성은 여기서 온다.

### Compose와의 결정적 차이

| 차원         | Compose                      | SwiftUI                          |
| ------------ | ---------------------------- | -------------------------------- |
| 정체성       | 슬롯 위치 (호출 사이트)      | 뷰 ID + 부모 위치                |
| 변경 추적    | MutableState (Signal과 유사) | AGAttribute 그래프               |
| 자료구조     | gap buffer 슬롯 테이블 (선형)| 비순환 그래프 (포인터 구조)      |
| 평가 호출    | recomposer가 스코프 단위 호출 | render가 invalid 노드 평가      |

둘 다 *정체성 추적 + 변경 추적의 분리*라는 큰 아이디어를 공유하지만, 자료구조의 모양이 정반대다(트리 vs 그래프). 같은 문제의 *다른 매력적인 답*.

---

## 💻 실험으로 확인하기

```swift
struct Demo: View {
  @State var a = 0
  @State var b = 0
  var body: some View {
    VStack {
      Text("a = \(a)")    // a에만 의존
      Text("b = \(b)")    // b에만 의존
      Button("a++") { a += 1 }
      Button("b++") { b += 1 }
    }
  }
}
```

`a` 변경 시: AGAttribute(a)의 outputs는 *첫 번째 Text뿐*. 두 번째 Text는 invalid가 아니므로 평가 안 됨. *어떻게 그렇게 정확한가?*

답: `Text("a = \(a)")`의 evaluator가 `a`만 읽었기 때문. 그래프 엣지가 자동으로 그 한 줄만 그려졌다.

### 비교 — 같은 작업을 Redux로 하면

Redux+useSelector라면 `state.a` 변경이 useSelector 셀렉터 비교를 통해 *해당 컴포넌트만* 리렌더하게 만들 *수* 있지만, 그러려면 *셀렉터를 분리해서 명시*해야 한다. SwiftUI는 *그 명시가 자동*이다.

---

## 📊 측정/비교

| 항목                | Redux       | Proxy        | Signal          | Compose         | **SwiftUI (AG)**    |
| ------------------- | ----------- | ------------ | --------------- | --------------- | -------------------- |
| 그래프 실체화       | ✗           | 부분 (해시)  | 부분 (Set)      | 트리 + 부분     | **완전 DAG**         |
| 자동 엣지 그리기    | ✗           | ✓ (read 트랩)| ✓ (getter)       | ✓ (state read)  | ✓ (attribute read)   |
| 부분 재평가         | 컴포넌트 단위| reaction 단위| effect 단위     | 스코프 단위     | **attribute 단위**   |
| 그래프 가시화 도구  | DevTools    | reaction 그래프| Solid devtools| Compiler 리포트 | (비공개, 외부엔 일부)|
| 학습 곡선           | 낮음        | 중간          | 중간            | 높음            | **매우 높음 (블랙박스)** |

---

## 🤔 트레이드오프

**얻는 것**
- *가장 정밀한 부분 재평가*: attribute 단위.
- *통합된 멘탈 모델*: 모든 property wrapper가 그래프에 들어옴.
- *Apple 플랫폼 통합*: 애니메이션, transition, identity 시스템이 모두 그래프 위에서.

**잃는 것**
- *블랙박스*: AG가 비공개라 디버깅이 *추론*에 의존.
- *오버헤드*: 노드 수만큼 메모리, 그래프 유지비.
- *플랫폼 종속*: Apple 외에는 못 씀, 이식 불가.

---

## 📌 핵심 정리

```
SwiftUI AttributeGraph = 의존성을 완전한 DAG로 실체화
  ├ 노드: 평가 가능한 attribute (state, body, modifier, view)
  ├ 엣지: read 관계 (자동 그어짐)
  ├ 변경 전파: outputs BFS, 결과 동일 시 차단
  └ DB 비유: foreign key 그래프 + materialized view 무효화

★ 그래프가 1차 시민 — "의존 추적"의 가장 명시적 형태
★ 정체성 + 변경 추적 통합, 그러나 비공개 / Apple 한정
```

다음 글 → **`06-side-by-side.md`**: 다섯 가지 추적 방식을 *같은 미니 과제*로 나란히 구현하고, 갱신 범위·추적 비용·디버깅 용이성을 한 화면에 모은다. 그리고 마지막에 *InnoDB MVCC의 read view*를 같은 표에 끼워넣어 Chapter 4로 가는 다리를 놓는다.

---

## 🤔 생각해볼 문제

1. AGAttribute의 *evaluator가 같은 값을 반환*하면 후행 invalidation이 차단된다고 했다. 이게 동작하려면 결과 타입에 어떤 성질이 필요할까?
2. `@ObservedObject viewModel`이 `objectWillChange`를 보낼 때, AG는 어떻게 그것을 *그래프 위의 한 변경*으로 흡수하는가?
3. AttributeGraph와 DB의 materialized view는 같은 추상의 다른 구현이다. 둘 사이의 *가장 결정적인 차이*는 무엇일까? (힌트: 일관성/지연/관찰자 수)

<details>
<summary>💡 해설</summary>

**1.** `==`(또는 본질적으로 동등성 비교 가능) 성질. SwiftUI는 일부 타입에 대해 자동 비교, 그렇지 않으면 *입력 attribute의 변경 비트*만 보고 결정한다. 그래서 `Equatable` 채택이나 `EquatableView` modifier가 권장된다. *동등성 = 전파 차단*이라는 한 줄로 부분 재평가가 더 좁아진다.

**2.** `@ObservedObject`는 AG 안에 *external publisher 어댑터 노드*를 만든다. `objectWillChange` 신호가 오면 그 노드를 "*변경됨*"으로 마킹 → 후행 attribute들이 invalidation 전파를 받는다. 즉 *외부 신호도 결국 한 attribute의 변경으로 환원된다*.

**3.** 시간성과 관찰자 다중성이다. AG는 *단일 프로세스* 안의 *동기 그래프*이며, 다음 frame에 즉시 일관된 결과를 만든다. 머터리얼라이즈드 뷰는 *다중 동시 트랜잭션*, *복제 지연*, *이종 일관성 레벨*을 다뤄야 한다. 그래서 DB는 MVCC 같은 추가 메커니즘이 필요하고, 그것이 Chapter 4의 주제다.

</details>

---

<div align="center">

**[⬅️ 이전: 위치 기억](./04-position-memory.md)** | **[다음: 나란히 ➡️](./06-side-by-side.md)**

</div>
