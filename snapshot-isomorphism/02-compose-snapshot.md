# 02. Compose Snapshot State — UI의 MVCC

> **★ Chapter 4: 스냅샷 — UI와 DB의 동형성 — 2/7**

## 🎯 핵심 질문

1. `mutableStateOf(0)` 를 호출하면 *실제로* 어떤 자료구조가 만들어지는가? 거기 *버전* 이라는 개념이 어떻게 숨어 있는가?
2. `Snapshot.takeMutableSnapshot()` 가 만드는 "격리된 변경 공간" 은 *물리적으로* 어디에 존재하는가?
3. `apply()` 는 무엇을 하는가? 왜 실패할 수 있는가?
4. 한 컴포지션 패스가 보는 "글로벌 스냅샷" 과 사용자가 명시적으로 만드는 `takeSnapshot()` 은 같은 종류인가?
5. Compose는 왜 *2019년에* 이 메커니즘에 도달했고, 왜 *지금까지의 UI 프레임워크* 는 이걸 안 했는가?

---

## 🔍 왜 이게 존재하는가

### Compose가 풀어야 했던 문제

Jetpack Compose 이전의 Android UI는 명령형이었다 (`textView.setText(...)`). 상태는 *위젯 자체* 에 살았고, 화면 갱신은 *개발자가 직접* 명령했다. 이 모델의 한계는 명백했다.

- 화면 한 곳의 변경이 다른 곳에 미치는 영향을 *수동으로* 추적해야 함.
- 멀티스레드 환경에서 상태 갱신과 렌더링이 동시에 일어나면 시각 깨짐.
- 거대한 화면(예: 채팅 앱)에서 *어느 위젯이* 어느 데이터에 의존하는지 추적 불가.

Compose의 해답: *상태를 데이터로* 분리하고, *컴포저블 함수* 가 그 상태를 읽으면 자동으로 의존성이 등록되도록 한다. 이때 등장한 자료구조가 `mutableStateOf` 다.

하지만 여기 또 다른 문제가 따라온다 — **그럼 컴포저블이 그리는 도중에 상태가 바뀌면?** 한 프레임이 "절반은 옛 값, 절반은 새 값" 으로 그려질 위험. 이걸 막기 위한 메커니즘이 **Snapshot** 이다.

> 선행 문서: 더 깊은 내부 구조는 별도 레포 [`jetpack-compose-internals-deep-dive`](../../jetpack-compose-internals-deep-dive) 에서 다룬다. 여기서는 *DB와의 비교* 에 필요한 만큼만.

---

## 😱 잘못된 이해 (Before)

### 오해 1. "`mutableStateOf` 는 그냥 옵저버블한 변수"

겉으로는 그렇게 보인다. `state.value = 5` 하면 자동으로 화면이 갱신되니까. 그래서 Vue의 `ref` 나 Svelte의 `$:` 와 같은 것이라고 생각하기 쉽다.

하지만 `mutableStateOf` 의 진짜 정체는 **`SnapshotMutableState`** — 즉, *내부에 버전 체인을 가진 MVCC 셀* 이다. `.value` 한 번 읽을 때마다 *현재 스냅샷* 에 맞는 버전을 *찾아* 반환한다. 이는 InnoDB가 `SELECT` 한 번 할 때마다 *현재 트랜잭션의 read view* 에 맞는 행 버전을 찾아 반환하는 것과 *문자 그대로* 같다.

### 오해 2. "스냅샷은 비싸니까 자주 안 만들어진다"

"매 컴포지션마다 스냅샷을 새로 만들면 1만 개 state를 다 복사하는 거 아닌가?" 하는 의문. 그래서 "Compose가 *실제로는* 스냅샷을 거의 안 만들고 그냥 현재 값을 읽는 거겠지" 라고 생각한다.

사실은 매 컴포지션마다 *글로벌 스냅샷이 갱신* 된다. 다만 비용이 거의 0인 이유는 — *변경된 State만* 새 레코드를 갖기 때문이다. 1만 개 State 중 3개만 바뀌면, 3개 새 `StateRecord` 만 추가. 나머지는 그대로 참조. 이는 InnoDB의 Undo Log가 *변경된 행만* 기록하는 것과 같다.

### 오해 3. "`apply()` 는 항상 성공한다"

가벼운 예제에서는 항상 성공해 보인다. 그래서 `SnapshotApplyConflictException` 의 존재를 모르는 개발자도 많다.

여러 스레드가 동시에 *같은 State* 를 mutable snapshot 안에서 변경한 뒤 둘 다 `apply()` 하면, 두 번째는 실패한다. 이게 정확히 InnoDB의 *write-write conflict* 와 동형이며, 이 챕터 06에서 자세히 다룬다.

---

## ✨ 올바른 이해 (After)

### 한 문장으로

> **`mutableStateOf` 는 MVCC 셀이고, `Snapshot` 은 read view이며, `apply()` 는 COMMIT이다. 이름만 다를 뿐, 구조는 InnoDB와 같다.**

### 핵심 5개 객체

| 객체 | 역할 | DB 대응 |
|---|---|---|
| `SnapshotMutableState<T>` | MVCC 셀 (값 + 버전 체인) | 테이블의 행 |
| `StateRecord` | 한 버전의 값 + 만든 스냅샷 ID | 행의 한 버전 (Undo record) |
| `Snapshot` | 시간 좌표 + 가시성 규칙 | Transaction + Read View |
| `MutableSnapshot` | 격리된 쓰기 가능한 작업 공간 | 활성 트랜잭션 |
| `GlobalSnapshot` | 현재 "전역" 상태의 시간 좌표 | 마지막 commit된 상태 |

---

## 🔬 내부 동작 원리

### 1. `mutableStateOf` 의 진짜 구조

```kotlin
// 의사 코드 (실제 androidx.compose.runtime.SnapshotMutableStateImpl 단순화)
class SnapshotMutableStateImpl<T>(initial: T) : MutableState<T> {
    // 버전 체인의 head — 가장 최근 record
    private var firstRecord: StateRecord = StateStateRecord(initial)

    override var value: T
        get() {
            // 현재 스냅샷이 *볼 수 있는* record를 찾아 반환
            val snapshot = Snapshot.current
            return readable(firstRecord, snapshot).value
        }
        set(newValue) {
            // 현재 스냅샷에 대한 *쓰기 가능한* record를 얻고 거기 기록
            val snapshot = Snapshot.current
            val record = writable(firstRecord, snapshot)
            record.value = newValue
        }
}

class StateStateRecord(var value: T) : StateRecord() {
    // 부모 StateRecord가 갖는 필드:
    //   snapshotId: Int        — 이 record를 만든 스냅샷 ID
    //   next: StateRecord?     — 더 오래된 record로의 포인터
}
```

이 구조의 핵심:

```
   SnapshotMutableState
        │
        ▼
   ┌──────────────────┐  next   ┌──────────────────┐  next   ┌────────┐
   │ StateRecord      │────────▶│ StateRecord      │────────▶│  null  │
   │ snapshotId = 42  │         │ snapshotId = 38  │         └────────┘
   │ value = "new"    │         │ value = "old"    │
   └──────────────────┘         └──────────────────┘
```

이게 *그대로* InnoDB의 행 + Undo Log 체인이다.

### 2. `Snapshot.takeMutableSnapshot()` 의 의미

```kotlin
val snap = Snapshot.takeMutableSnapshot(
    readObserver = { state -> println("읽음: $state") },
    writeObserver = { state -> println("씀: $state") }
)
```

이 한 줄에 일어나는 일:

1. **새 snapshot ID 할당** — 전역 카운터에서 새 정수.
2. **invalid set 결정** — "이 스냅샷에서는 *이런 ID의 record는 무시* 한다" 라는 비트셋.
3. **격리된 작업 공간 생성** — 이 스냅샷 안에서의 모든 변경은 *이 스냅샷에만 보이는* `StateRecord` 로 저장.

이건 InnoDB의 `START TRANSACTION` 이 하는 일과 같다:

| Compose 동작 | InnoDB 동작 |
|---|---|
| 새 snapshot ID 할당 | 새 `trx_id` 할당 |
| invalid set 결정 | read view 생성 (`m_ids`) |
| 격리된 쓰기 공간 | Undo Log entry 예약 |

### 3. `apply()` 의 동작

```kotlin
val result = snap.apply()
when (result) {
    is SnapshotApplyResult.Success -> { /* 전역에 반영됨 */ }
    is SnapshotApplyResult.Failure -> {
        // 충돌 — 다른 스냅샷이 *같은 state를* 먼저 apply했음
        snap.dispose()
        throw SnapshotApplyConflictException(result.snapshot)
    }
}
```

`apply()` 가 하는 일:

1. **이 스냅샷이 변경한 모든 State 목록** 을 본다.
2. **각 State에 대해, 글로벌 스냅샷이 본 record가 *내가 시작했을 때* 본 record와 같은지** 확인.
   - 같으면 → 충돌 없음. 내 변경을 전역으로 승격.
   - 다르면 → 충돌. 누군가 먼저 commit함. 실패 반환.
3. 성공이면 글로벌 스냅샷 ID를 새로 올림.

이게 정확히 InnoDB의 *write-set 충돌 검사* (혹은 SI에서의 first-committer-wins) 다. 02 ↔ 04 ↔ 05 의 핵심 연결고리.

### 4. 글로벌 스냅샷 (Global Snapshot)

명시적으로 `takeMutableSnapshot()` 을 부르지 않아도 모든 `mutableStateOf` 읽기/쓰기는 *어떤 스냅샷 안에서* 일어난다 — 기본값이 *글로벌 스냅샷* 이다.

```kotlin
val counter = mutableStateOf(0)
counter.value = 1  // ← 글로벌 스냅샷 안에서 일어남
```

UI 렌더는 정확히 이 글로벌 스냅샷의 *한 시점* 을 본다. Compose의 recomposer가 한 컴포지션 패스를 시작할 때 *현재 글로벌 스냅샷 ID* 를 박제하고, 그 패스가 끝날 때까지 *그 시점의 값* 들을 읽는다. 그 결과 한 프레임은 *반드시 일관* 된다.

> *동형 매핑:* Compose의 글로벌 스냅샷 = InnoDB의 *마지막 commit된 전역 상태* . 한 컴포지션 패스 = 한 `START TRANSACTION ... COMMIT` 구간의 read view.

---

## 💻 실험으로 확인하기

### 실험 A: 격리 확인

```kotlin
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.snapshots.Snapshot

fun main() {
    val counter = mutableStateOf(0)

    val snap = Snapshot.takeMutableSnapshot()
    snap.enter {
        counter.value = 100
        println("스냅샷 안: ${counter.value}")    // 100
    }
    // 스냅샷 밖에서는 아직 안 보임
    println("apply 전 글로벌: ${counter.value}")  // 0

    snap.apply()
    snap.dispose()
    println("apply 후 글로벌: ${counter.value}")  // 100
}
```

출력:
```
스냅샷 안: 100
apply 전 글로벌: 0
apply 후 글로벌: 100
```

이 동작이 정확히 MySQL과 같다.

```sql
-- Session 1
START TRANSACTION;
UPDATE counter SET value = 100 WHERE id = 1;
SELECT value FROM counter WHERE id = 1;  -- 100 (자기 트랜잭션 안에서)

-- Session 2 (다른 connection)
SELECT value FROM counter WHERE id = 1;  -- 0 (commit 전이므로)

-- Session 1
COMMIT;

-- Session 2
SELECT value FROM counter WHERE id = 1;  -- 100 (이제 보임)
```

### 실험 B: 충돌 재현

```kotlin
val counter = mutableStateOf(0)

val snap1 = Snapshot.takeMutableSnapshot()
val snap2 = Snapshot.takeMutableSnapshot()

snap1.enter { counter.value = 10 }
snap2.enter { counter.value = 20 }

val r1 = snap1.apply()
val r2 = snap2.apply()  // ← 충돌!

println(r1)  // Success
println(r2)  // Failure(snapshot=...)
```

MySQL 대응:
```sql
-- Session A
START TRANSACTION;
UPDATE counter SET value = 10 WHERE id = 1;

-- Session B
START TRANSACTION;
UPDATE counter SET value = 20 WHERE id = 1;  -- ← Session A의 락 대기

-- Session A
COMMIT;

-- Session B
-- 락 해제 시: 갱신 손실(lost update) 또는 RC/SI에서 충돌 감지
COMMIT;  -- 환경에 따라 에러 또는 lost update
```

충돌 처리의 세부는 06에서.

---

## 📊 측정/비교

### Compose Snapshot의 비용

| 작업 | 비용 | 비고 |
|---|---|---|
| `mutableStateOf` 생성 | O(1) — record 하나 | 일반 객체와 거의 동일 |
| `.value` 읽기 | O(체인 길이) | 보통 1~2 hop |
| `.value` 쓰기 | O(체인 길이) + 새 record | 변경된 것만 |
| `takeMutableSnapshot()` | O(1) — ID 할당 + invalid set | 매우 가벼움 |
| `apply()` | O(변경된 state 수) | write-set 크기에 비례 |

InnoDB MVCC 비용 표 (04 문서)와 *항목이 그대로 대응* 된다.

---

## 🤔 트레이드오프

### 장점

- **읽기-쓰기 동시성** — 컴포저 스레드가 그리는 동안 백그라운드가 setState 가능.
- **시각적 일관성** — 한 컴포지션 패스 안에서는 절대 torn read 없음.
- **API의 단순성** — 일반 사용자는 `mutableStateOf` 만 쓰면 됨. 스냅샷은 *밑에서 자동* .

### 단점

- **충돌 가능성** — 멀티스레드에서 같은 State를 동시 변경하면 `SnapshotApplyConflictException`. 사용자 코드에서 대처 필요한 경우 발생.
- **메모리** — 활성 스냅샷이 많으면 record 체인이 길어짐. 보통은 GC가 빠르게 정리.
- **학습 곡선** — `mutableStateOf` 가 *그냥 변수* 가 아니라 MVCC 셀이라는 사실을 모르면 멀티스레드 디버깅이 어려움.

---

## 📌 핵심 정리

- `mutableStateOf` = **SnapshotMutableState** = 버전 체인을 가진 MVCC 셀.
- `Snapshot.takeMutableSnapshot()` = 새 read view + 격리된 쓰기 공간 = InnoDB의 `START TRANSACTION` .
- `apply()` = 충돌 검사 + 전역 반영 = InnoDB의 `COMMIT` .
- `SnapshotApplyConflictException` = write-write conflict.
- 컴포지션 한 패스는 *일관된 글로벌 스냅샷* 을 본다. 이 보장이 곧 Compose가 멀티스레드에서도 안전한 이유.

### 다음 문서 예고

다음 문서 [`03-attribute-graph.md`](./03-attribute-graph.md) 에서는 SwiftUI의 같은 문제 해결 방식인 **AttributeGraph + Transaction** 을 본다. Compose가 *데이터 측* (state record)에 버전을 둔다면, SwiftUI는 *그래프 측* (node + transaction)에 시간 좌표를 둔다. 같은 원리, 다른 데이터 구조.

---

## 🤔 생각해볼 문제

1. **재시도 정책:** 백그라운드 워커가 `takeMutableSnapshot()` 으로 작업하고 `apply()` 가 실패했다. 단순히 재시도하면 되는가? *재시도가 무한 반복될 가능성* 은 언제 생기는가? (힌트: contended state에서 여러 워커가 동시 작업.)

2. **DB 평행 사고:** Compose `apply()` 의 충돌 감지는 InnoDB의 어떤 isolation level과 가장 가까운가 — `READ COMMITTED`, `REPEATABLE READ`, `SERIALIZABLE` 중? 그렇게 판단한 이유는?

3. **반례:** `mutableStateOf` 가 MVCC 셀이라면, *왜 우리는 그것을 잘 못 느끼는가* ? 일반 코드에서 버전 체인의 존재가 *드러나는* 순간은 언제인가? (힌트: snapshot을 명시적으로 만들 때, 멀티스레드, ⇒ `snapshotFlow` 의 동작 등.)

> 💡 **해설**
>
> **1.** 재시도는 *진행성(progress) 보장* 이 없다. 두 워커가 같은 State를 계속 동시 수정하면 첫 commit이 항상 한쪽만 성공하고 나머지는 실패 → 무한 재시도. 해결: 백오프(exponential backoff), 또는 충돌 비율이 높으면 *명시적 직렬화* (단일 워커 큐). 이는 DB에서 high-contention row에 *조회수 카운터를 따로 둔다* 거나 *atomic increment* 를 쓰는 패턴과 같다.
>
> **2.** **Snapshot Isolation (SI)** 에 가장 가깝다. InnoDB의 default인 `REPEATABLE READ` 가 SI에 가까운 동작을 한다. Compose는 스냅샷 시작 시점의 일관된 뷰를 보여주고(= SI), apply 시점에 write-write conflict를 검사(= SI의 first-committer-wins). `SERIALIZABLE` 은 추가로 phantom/write-skew도 막아야 하는데 Compose는 거기까진 안 감.
>
> **3.** 단일 스레드 + 짧은 라이프사이클에서는 버전 체인이 즉시 GC되어 *그냥 변수* 처럼 보인다. 드러나는 순간: (a) `snapshotFlow` — 명시적 스냅샷 관찰. (b) `withFrameNanos` 안에서의 batch 변경 후 한 번에 반영. (c) 멀티스레드 변경 후 `SnapshotApplyConflictException`. (d) 디버거로 `SnapshotMutableStateImpl.firstRecord` 까보면 체인 보임.

---

<div align="center">

**[⬅️ 이전: 스냅샷 아이디어](./01-snapshot-idea.md)** | **[다음: SwiftUI AttributeGraph ➡️](./03-attribute-graph.md)**

</div>
