# 04. 위치 기억 — Jetpack Compose Slot Table

> 같은 함수를 두 번 호출했다. 어느 호출이 어느 상태에 속하는가?
> Compose의 답: **"호출 위치 그 자체가 정체성이다."**

---

## 🎯 핵심 질문

1. 함수형 UI에서 "이 컴포저블 호출의 *그 인스턴스*"를 어떻게 식별하는가?
2. `remember { ... }`는 마법인가, 슬롯 테이블의 한 줄인가?
3. 같은 `Text("Hi")`를 두 번 호출하면 슬롯이 두 개 만들어지는가?
4. Compose 컴파일러 플러그인은 *무엇*을 함수에 주입하는가? (`$composer`, `key`)
5. 위치 기반 정체성이 DB의 *primary key*와 동형이라는 의미는?

---

## 🔍 왜 이게 존재하는가

지금까지의 추적 방식은 *어떤 값을 어떤 옵저버가 읽었나*에 집중했다. 그런데 함수형 UI에는 더 근본적인 문제가 있다.

> 컴포저블은 *함수*다. 같은 함수가 여러 번 호출되어 여러 인스턴스의 UI를 만든다.
> 그런데 호출은 매번 새 *스택 프레임*이다. 그러면 "이 호출의 *지속되는 상태*"는 어디 사는가?

React는 hooks를 *호출 순서*로 인덱싱해서 컴포넌트 인스턴스에 묶었다. Compose는 더 나아가 *전체 트리*를 *호출 위치*로 키잉한다.

```kotlin
@Composable
fun Greeting(name: String) {
  val count = remember { mutableStateOf(0) }  // 어떤 인스턴스의 count?
  Text("Hello $name, count=${count.value}")
}

@Composable
fun App() {
  Greeting("A")  // 이 호출 위치에 슬롯 #1
  Greeting("B")  // 이 호출 위치에 슬롯 #2
}
```

두 `Greeting` 호출은 *서로 다른 슬롯*에 살고, 각자 자기 `count`를 가진다. 키는 *호출 지점*이다.

> Compose의 슬롯 테이블, group key, gap buffer 등 내부 구조는
> `jetpack-compose-internals-deep-dive` 레포의
> [Slot Table 자료구조](../jetpack-compose-internals-deep-dive/03-slot-table.md) 챕터에서 깊이 다룬다.
> 이 문서는 *추적 스펙트럼의 한 점*으로 자리매김한다.

---

## 😱 잘못된 이해 (Before)

### 오해 1: "Compose도 결국 컴포넌트 인스턴스로 추적한다"

Compose에는 *컴포넌트 객체가 없다*. 모든 컴포저블은 그저 함수다. 정체성은 *함수 객체*가 아니라 *그 함수가 호출된 슬롯 테이블 위치*에 산다. 인스턴스 객체를 찾지 마라.

### 오해 2: "`remember`는 React의 `useState`와 같다"

비슷하지만 키잉이 다르다. `useState`는 *컴포넌트의 hook 호출 순서*. `remember`는 *슬롯 테이블 안의 위치 + 그룹 키*. Compose는 if/for 같은 조건 안에서도 정상 작동한다 — 컴파일러가 *그룹*을 자동 삽입해 분기를 식별하기 때문.

### 오해 3: "같은 컴포저블을 루프로 N번 호출하면 N개 슬롯이 정확히 매칭된다"

순서 의존이다. 리스트 순서가 바뀌면 슬롯 매칭이 *어긋난다* — React의 list `key` prop과 같은 문제. Compose는 `key(itemId) { ... }`로 명시적 키를 줄 수 있고, 이것이 슬롯의 정체성을 안정화한다.

---

## ✨ 올바른 이해 (After)

Compose 위치 추적의 정의:

> **컴포저블이 *호출되는 위치*가 슬롯 테이블의 키다.**
> 같은 위치의 두 차례 재구성은 *같은 슬롯*에 대응한다.
> `remember`는 "이 슬롯에 묶인 값을 *재사용*하라"는 명령일 뿐이다.

이 모델의 키워드:

- **슬롯 테이블 (Slot Table)**: gap buffer 형태의 평면 배열, 컴포저블의 *호출 트리*를 깊이순으로 직렬화.
- **그룹 (Group)**: 한 컴포저블 호출의 시작/끝을 마킹. 키와 함께 저장.
- **그룹 키 (Group Key)**: 컴파일러가 *호출 사이트의 정수 해시*를 자동 부여, `key()` API로 덮어쓰기 가능.
- **`$composer`**: 컴파일러가 모든 컴포저블 함수의 첫 매개변수로 주입하는 객체. 슬롯 테이블에 대한 핸들.

### 다른 추적 방식과의 자리

| 추적 단위        | 답하는 질문                       |
| ---------------- | --------------------------------- |
| 명시적 통지      | "*무엇*이 바뀌었나?"              |
| Proxy            | "어떤 *객체의 어떤 키*가 바뀌었나?"|
| Signal           | "어떤 *값 노드*가 바뀌었나?"      |
| **Compose 위치** | **"어떤 *호출 지점*이 살아 있나?"**|

Compose의 질문은 *질적으로 다르다*. 다른 방식은 "변경 추적"인데, Compose 위치 추적은 *"정체성 추적"*이다. 그 위에 *변경 추적*은 별도 메커니즘(`MutableState`의 읽기 기록 — 이건 Signal과 비슷)으로 올라간다.

### DB primary key와의 동형성

```
SQL:      SELECT * FROM users WHERE id = 7
                                      └─ row identity
Compose:  Greeting("Alice")    호출 사이트 ID = #1
                                      └─ slot identity
```

DB가 *행을 키로 식별*해서 같은 행에 *여러 트랜잭션이 같은 의미로 접근*하도록 보장하듯, Compose는 *호출 위치를 키로 식별*해서 *여러 재구성이 같은 슬롯에 일관되게 접근*하도록 보장한다. **정체성은 키 — 같은 모양.**

---

## 🔬 내부 동작 원리

### 컴파일러가 주입하는 것

```kotlin
// 사용자가 쓰는 코드
@Composable
fun Greeting(name: String) {
  Text("Hi $name")
}

// 컴파일 후 (대략적으로)
fun Greeting(name: String, $composer: Composer, $changed: Int) {
  $composer.startRestartGroup(key = 0xABCD1234)   // ★ 그룹 시작 + 위치 키
  if (/* skip 가능 조건 */) {
    $composer.skipToGroupEnd()                    // 입력 안 변했으면 스킵
  } else {
    Text("Hi $name", $composer, ...)              // 자식도 같은 방식
  }
  $composer.endRestartGroup()?.updateScope { ... }// 변경 시 다시 실행할 람다
}
```

### Slot Table의 모양 (단순화)

```
인덱스  종류     키           값
─────────────────────────────────────────────────
  0   Group   App#0xA001    -
  1   Group   Greeting#0xB001 -
  2   Slot    remember      MutableState(0)
  3   Group   Text#0xC001   -
  4   Slot    text-cache    "Hello A"
  5   end
  6   end
  7   Group   Greeting#0xB002 -   ← 두 번째 호출, 같은 함수 다른 슬롯
  8   Slot    remember      MutableState(0)
  ...
```

핵심: **같은 함수의 두 호출이 *다른 그룹 키*를 가진다**. 호출 사이트가 다르기 때문이다.

### remember의 정체

```kotlin
inline fun <T> remember(calculation: () -> T): T {
  // 의사 코드
  return if ($composer.changed(/* 입력 */)) {
    val v = calculation()
    $composer.updateValue(v)   // 슬롯에 저장
    v
  } else {
    $composer.consumeValue()    // 슬롯에서 꺼냄
  }
}
```

`remember`는 *슬롯 테이블에 값 하나를 박아넣고 다음 재구성 때 그 자리에서 꺼내는* 것일 뿐이다. 마법이 아니다.

### key {} 로 정체성 안정화

```kotlin
items.forEach { item ->
  key(item.id) {              // ★ 슬롯 키를 item.id로 강제
    Row(item)
  }
}
```

리스트 순서가 바뀌어도 *id가 같으면 같은 슬롯* — React `<li key={id}>`와 정확히 같은 역할.

### 변경 추적과의 합주

`remember { mutableStateOf(0) }`의 `mutableStateOf`는 *Signal과 거의 같다*. 읽기 시 현재 RecomposeScope에 자기 등록, 쓰기 시 그 스코프에 invalidate 통보. 즉 Compose의 추적은 두 층이다:

```
정체성 추적: 슬롯 테이블의 위치 키       (이번 문서의 주제)
변경 추적:  MutableState의 읽기 등록    (Signal과 동형)
```

---

## 💻 실험으로 확인하기

```kotlin
@Composable
fun Counter() {
  val n = remember { mutableStateOf(0) }
  Column {
    Text("n = ${n.value}")
    Button(onClick = { n.value++ }) { Text("증가") }
  }
}

@Composable
fun App() {
  Counter()  // 인스턴스 1
  Counter()  // 인스턴스 2 — 독립된 상태
}
```

증가 버튼을 인스턴스 1에서 누르면 *그 슬롯의 MutableState*만 invalidate → 그 컴포저블 스코프만 재구성 → 인스턴스 2는 *건드리지도 않는다*. 갱신 범위가 *위치 단위*다.

### 안정성 (Stability) 보너스

```kotlin
@Composable
fun Item(data: ItemData) { Text(data.name) }
//          ↑ ItemData가 안정적이면, 같은 값 재전달 시 skip
```

Compose는 매개변수가 안정(stable)하고 *equals*가 동일하면 *컴포저블 전체를 스킵*한다. 슬롯 키는 그대로 두고 본문 실행만 건너뛴다 — *위치는 살리고 작업은 줄임*.

---

## 📊 측정/비교

| 항목                    | Redux/React  | Proxy        | Signal           | **Compose 위치**     | SwiftUI (다음)  |
| ----------------------- | ------------ | ------------ | ---------------- | -------------------- | ---------------- |
| 1차 키잉                | 컴포넌트 트리 위치 | 객체 참조  | 신호 노드        | **슬롯 그룹 키**     | 뷰 ID (Identifier)|
| 정체성 안정화 도구       | `<li key>`   | 객체 동일성  | (없음 — 노드 자체)| `key() {}`           | `.id()`          |
| 같은 함수 N회 호출 처리  | 순서 + key   | 별개 reaction| 별개 신호         | 슬롯 N개            | 별개 뷰          |
| 변경 추적과의 분리      | 합쳐짐        | 합쳐짐       | 합쳐짐            | **분리** (slot+state)| 분리 (graph+state)|
| 디버깅                  | DevTools     | reaction 그래프| 신호 도구       | Compose Compiler 리포트| AGGraph 도구    |

Compose의 *추적 두 층 분리*는 SwiftUI(다음 글)와 묶어서 보면 흥미롭다 — 둘 다 *정체성 추적*과 *변경 추적*을 별도 메커니즘으로 둔다.

---

## 🤔 트레이드오프

**얻는 것**
- *제로 보일러플레이트 정체성*: 사용자는 그냥 함수를 호출. 정체성 키는 컴파일러가 부여.
- *조건/루프 안의 상태도 자연스럽게*: 그룹이 있어서 React의 "hook 순서" 제약이 없음.
- *컴파일러 스킵*: 안정한 매개변수면 *그 슬롯 통째로 건너뜀*.

**잃는 것**
- *컴파일러 의존*: 코틀린 컴파일러 플러그인 없이는 작동 불가 → 다른 언어로 이식 어려움.
- *학습 곡선*: "이 컴포저블이 왜 다시 안 돌지/돌지?"의 답이 *위치 + 안정성*에 분산.
- *순서 변동 비용*: 리스트 순서가 바뀌면 슬롯 매칭이 깨질 수 있어 `key()` 필요.

---

## 📌 핵심 정리

```
Compose 위치 추적 = 호출 사이트를 키로, 슬롯 테이블에 트리를 평면화
  ├ 컴파일러가 group key 주입 ($composer 매개변수)
  ├ remember = 그 슬롯에 값을 박고 꺼내는 두 줄 함수
  ├ 변경 추적은 MutableState (Signal과 동형)
  └ 위치 = DB의 primary key 모양 — "어떤 인스턴스인가"의 정체성

★ 추적 = 정체성 + 변경 / 둘을 분리한 첫 사례
```

다음 글 → **`05-graph-tracking.md`**: 정체성과 변경을 분리한다는 발상을 *완전한 그래프 자료구조*로 밀어붙인 게 SwiftUI의 AttributeGraph다.

---

## 🤔 생각해볼 문제

1. `if (flag) Counter() else Counter()` — 같은 함수를 두 분기에서 호출하면 슬롯은 *하나*인가, *둘*인가? `flag` 토글 시 상태는 보존되는가?
2. `remember`는 슬롯의 한 칸에 값을 두는데, *그 칸*은 다음 재구성에서 어떻게 같은 자리로 발견되는가? (gap buffer의 역할)
3. Compose의 group key와 RDBMS의 surrogate primary key (auto-increment id)는 같은 종류의 식별자인가, 다른가?

<details>
<summary>💡 해설</summary>

**1.** 컴파일러는 if/else 각 분기에 *서로 다른 group key*를 부여한다. 그래서 슬롯은 *둘*이고, `flag` 토글 시 한쪽이 비활성/다른 쪽이 새로 만들어진다 → **상태는 보존되지 않는다**. 보존하려면 `key(someStableId) { Counter() }`로 위치-기반 정체성을 *값-기반*으로 덮어써야 한다.

**2.** 슬롯 테이블은 *깊이 우선 순회 순서*로 평면화돼 있다. 다음 재구성 시 같은 순서로 그룹 시작/끝을 만나면 *그 위치 인덱스*가 그대로다. 트리 모양이 바뀌면 gap buffer가 *gap을 옮기며* 삽입/삭제를 처리한다. group key가 다음 슬롯의 키와 *일치하면* 재사용, *불일치하면* 슬롯을 폐기하고 새로 만든다.

**3.** *비슷*하지만 다르다. 둘 다 "이 인스턴스의 ID"를 부여하는 시스템 책임이다. 차이: surrogate PK는 *데이터에 영속*되어 외부에서 참조 가능. group key는 *런타임 트리 모양에 임시*이고 외부 노출이 의도되지 않음. `key()` API를 도메인 ID로 쓰면 *Compose가 surrogate를 자연 키로 바꿔주는* 모양이 된다.

</details>

---

<div align="center">

**[⬅️ 이전: Signal 세밀 추적](./03-signal-fine-grained.md)** | **[다음: 그래프 추적 ➡️](./05-graph-tracking.md)**

</div>
