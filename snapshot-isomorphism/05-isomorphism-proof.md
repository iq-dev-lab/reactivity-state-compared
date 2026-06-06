# 05. ★ 동형성 증명 — Compose Snapshot ≅ InnoDB MVCC

> **★ Chapter 4: 스냅샷 — UI와 DB의 동형성 — 5/7**
>
> *이 문서가 이 챕터의 — 그리고 이 레포의 — 결정적 한 장이다.*

## 🎯 핵심 질문

1. "Compose Snapshot 과 InnoDB MVCC가 비슷하다" 는 **비유** 인가, **동형(isomorphism)** 인가?
2. 동형이라면 — *어느 단계에서, 어느 자료구조가, 어느 함수에 정확히 대응* 되는가?
3. 같은 입력을 양쪽에 주면 *같은 출력* 이 나오는가? 같은 충돌 시나리오는 *같은 결과* 를 만드는가?
4. 이 동형은 *우연* 인가, *같은 문제에 대한 같은 답* 인가, 둘 다인가?
5. 이걸 한 다이어그램으로 그릴 수 있다면 그 다이어그램은 어떤 모양인가?

---

## 🔍 왜 이게 존재하는가

이 문서가 존재하는 이유는 단순하다 — *지금까지의 모든 매핑이 우연이 아님을 증명* 하기 위해서다.

01–04를 통해 우리는 흩어진 매핑을 확인했다:
- "변경 중에도 일관된 한 버전을 본다" 는 같은 아이디어 (01).
- `mutableStateOf` 의 record chain (02).
- AttributeGraph의 transaction (03).
- InnoDB의 행 + Undo Log (04).

이제 이 흩어진 점들을 *하나의 형식적 매핑* 으로 묶을 차례다.

### 동형이란 무엇인가

수학에서 두 구조 A와 B가 **동형(isomorphic)** 이라는 건:
1. A의 모든 원소에 B의 원소로의 *일대일 대응* 이 존재한다.
2. 그 대응이 *연산을 보존* 한다 — A의 연산을 적용한 뒤 매핑한 결과가, 매핑한 뒤 B의 연산을 적용한 결과와 같다.

이를 우리 맥락으로:
1. Compose의 모든 핵심 객체(State, Snapshot, apply, …) 에 InnoDB의 객체(row, transaction, COMMIT, …)가 일대일 대응한다.
2. 그 대응이 *동작을 보존* 한다 — 같은 시나리오에 대해 같은 결과가 나온다.

이 두 명제를 차례로 증명한다. 5단계로.

---

## 😱 잘못된 이해 (Before)

### 오해 1. "그건 그냥 비유 아닌가"

"Snapshot이랑 MVCC가 *느낌상* 비슷한 거지, *같은 것* 까지는 아니지" 라는 입장. 비유와 동형의 차이를 모호하게 두면 통찰이 멈춘다.

차이: 비유는 *몇 가지 측면이 비슷* 함. 동형은 *모든 구조가 같음* . 이 문서는 *동형* 임을 보인다.

### 오해 2. "UI는 단일 스레드 중심이고, DB는 다중 스레드, 그러니 다르다"

표면적으로는 그렇게 보인다. 하지만 다중 버전 메커니즘 자체는 *스레드 모델과 독립* 이다. Compose는 단일 스레드 UI에서도 *백그라운드 + 컴포저 스레드* 가 동시에 State에 접근하고, 그 순간 *완전히 같은 동시성 문제* 가 발생한다.

### 오해 3. "어차피 사용 목적이 다르니 *같은 도구* 가 답일 리 없다"

목적은 다르지만 — UI는 *프레임* 일관성, DB는 *쿼리* 일관성 — *추상화된 문제* 가 같다. "다중 reader, 다중 writer, 일관성 보장" . 그러니 같은 자료구조 + 같은 알고리즘이 답인 것은 *반대로 자연스럽다* .

---

## ✨ 올바른 이해 (After)

### 한 문장으로

> **Compose Snapshot과 InnoDB MVCC는 *같은 추상 구조* (4연산 + 다중 버전 + 가시성 규칙)에 *다른 이름* 을 붙인 것이며, 그 추상의 한 인스턴스를 다른 인스턴스로 변환하는 *완전한 매핑* 이 존재한다 — 즉 둘은 동형이다.**

---

## 🔬 내부 동작 원리 — 5단계 동형성 증명

### Step 1. 같은 문제 정의

**Compose 측 문제 진술:**
> 여러 *스레드/코루틴* 이 동시에 `MutableState` 의 값을 읽거나 쓸 때, 한 컴포지션 패스가 *시각적으로 일관된* 한 버전의 상태를 보아야 한다. 동시 쓰기가 충돌하면 *감지* 되어야 한다.

**InnoDB 측 문제 진술:**
> 여러 *세션* 이 동시에 행을 읽거나 쓸 때, 한 트랜잭션이 *논리적으로 일관된* 한 버전의 데이터를 보아야 한다. 동시 쓰기가 충돌하면 *감지* 되어야 한다.

두 문장은 *명사 한 개* 만 다르다 — "스레드" ↔ "세션" , "컴포지션 패스" ↔ "트랜잭션" . 그 외 *모든 술어* 가 같다.

문제가 같다. 답이 같을 수밖에.

---

### Step 2. 양쪽 해법 코드 — 좌우 비교

같은 시나리오 — *카운터 +1 + 이름 변경 을 한 단위로 일관되게 적용* .

```
┌────────────────────────────────────────┬────────────────────────────────────────┐
│  Compose Snapshot                      │  InnoDB MVCC                            │
├────────────────────────────────────────┼────────────────────────────────────────┤
│ val counter = mutableStateOf(0)        │ -- 테이블 정의                          │
│ val name    = mutableStateOf("A")      │ CREATE TABLE state (                   │
│                                        │   id INT PRIMARY KEY,                  │
│                                        │   counter INT, name VARCHAR(10));      │
│                                        │ INSERT INTO state VALUES (1, 0, 'A');  │
│                                        │                                        │
│ // 1. OPEN                             │ -- 1. OPEN                             │
│ val snap = Snapshot                    │ START TRANSACTION;                     │
│   .takeMutableSnapshot()               │                                        │
│                                        │                                        │
│ snap.enter {                           │                                        │
│   // 2. READ                           │   -- 2. READ                           │
│   val n = counter.value                │   SELECT counter, name                 │
│   val s = name.value                   │     FROM state WHERE id = 1;           │
│                                        │                                        │
│   // 3. WRITE (격리)                   │   -- 3. WRITE (격리)                   │
│   counter.value = n + 1                │   UPDATE state                         │
│   name.value    = s + "*"              │     SET counter = counter + 1,         │
│                                        │         name    = CONCAT(name, '*')   │
│                                        │     WHERE id = 1;                      │
│ }                                      │                                        │
│                                        │                                        │
│ // 4. APPLY                            │ -- 4. APPLY                            │
│ val result = snap.apply()              │ COMMIT;                                │
│ when (result) {                        │ -- (오류 시 ROLLBACK)                  │
│   Success -> snap.dispose()            │                                        │
│   Failure -> /* retry */               │                                        │
│ }                                      │                                        │
└────────────────────────────────────────┴────────────────────────────────────────┘
```

*같은 4 단계.* 같은 결과. 어휘만 다르다.

코드만 봐도 동형의 윤곽이 보인다. 이제 각 객체 단위로 매핑하자.

---

### Step 3. 개념 매핑 표 (완전판)

| 추상 개념 | Compose Snapshot | InnoDB MVCC | 동등 근거 |
|---|---|---|---|
| 데이터 셀 | `SnapshotMutableState<T>` | row (with hidden cols) | 둘 다 *현재 값 + 버전 체인의 head* |
| 한 버전 레코드 | `StateRecord` | Undo Log entry | 둘 다 *(값, 생성자 ID, prev pointer)* |
| 버전 식별자 | `record.snapshotId: Int` | `DB_TRX_ID` | 둘 다 *생성한 트랜잭션 / 스냅샷의 ID* |
| 이전 버전 포인터 | `record.next: StateRecord?` | `DB_ROLL_PTR` | 둘 다 *체인 traversal에 사용* |
| 시간 좌표 단위 | `Snapshot` 인스턴스 | `Transaction` 인스턴스 | 둘 다 *시작 시점 박제* |
| 새 좌표 생성 | `takeMutableSnapshot()` | `START TRANSACTION` | 둘 다 *새 ID 할당 + read view 생성* |
| 가시성 규칙 | `invalid: Set<SnapshotId>` | `m_ids`, `up_limit_id` | 둘 다 *어느 ID는 안 보임* 을 정의 |
| 읽기 시 가시성 함수 | `readable(record, snapshot)` | read view + ROLL_PTR traversal | 둘 다 *체인을 따라 보이는 버전 찾기* |
| 격리된 작업 | `snap.enter { }` 블록 | `BEGIN ... COMMIT` 사이 | 둘 다 *그 안의 변경은 외부에 안 보임* |
| 원자적 반영 | `apply()` | `COMMIT` | 둘 다 *충돌 검사 + 전역 승격* |
| 실패 처리 | `SnapshotApplyConflictException` | deadlock / first-committer-wins error | 둘 다 *재시도 권장 예외* |
| 전역 상태 | Global Snapshot | last committed state | 둘 다 *현재 모두에게 보이는 상태* |
| GC | `Snapshot.openSnapshotCount` + JVM GC | `purge thread` | 둘 다 *최소 활성 ID 기준으로 옛 버전 회수* |
| 일관성 보장 단위 | 한 컴포지션 패스 | 한 트랜잭션 | 둘 다 *그 범위 안에서 일관* |
| 디폴트 격리 | "한 패스 = 한 스냅샷" | `REPEATABLE READ` | 둘 다 *시작 시 read view 박제 + 끝까지 재사용* |

이 표가 *15줄짜리 동형성 증명서* 다. 각 행이 양쪽 시스템에서 *같은 구조적 역할* 을 한다.

---

### Step 4. 시나리오 일치 — 같은 입력, 같은 결과

증명의 *연산 보존* 부분. 같은 시나리오를 양쪽에서 시뮬레이션하면 *결과가 같은지* 확인.

#### 시나리오 A: 순차 갱신

```
   t=0: state.counter = 0
   t=1: txn1: counter+=1, COMMIT/apply
   t=2: txn2: counter+=1, COMMIT/apply
   t=3: 다른 reader가 SELECT/read
```

**Compose 결과:**
```kotlin
val counter = mutableStateOf(0)
Snapshot.withMutableSnapshot { counter.value += 1 }  // 1
Snapshot.withMutableSnapshot { counter.value += 1 }  // 2
println(counter.value)  // 2
```

**InnoDB 결과:**
```sql
START TRANSACTION; UPDATE state SET counter = counter + 1 WHERE id=1; COMMIT;
START TRANSACTION; UPDATE state SET counter = counter + 1 WHERE id=1; COMMIT;
SELECT counter FROM state WHERE id = 1;
-- 결과: 2
```

같은 결과. *예상대로* . 이건 trivial case.

#### 시나리오 B: 동시 읽기 + 늦은 commit (스냅샷 격리)

```
   t=0: state.counter = 0
   t=1: reader1 시작 (스냅샷/트랜잭션 열림)
   t=2: writer1: counter = 10, COMMIT/apply
   t=3: reader1이 counter를 읽음 ← 무엇을 보는가?
   t=4: reader2가 새로 시작해서 counter를 읽음 ← 무엇을 보는가?
```

**Compose:**
```kotlin
val counter = mutableStateOf(0)
val r1 = Snapshot.takeSnapshot()
counter.value = 10  // 글로벌에서 변경
r1.enter { println(counter.value) }   // → 0 (r1은 자기 시점 본다)
println(counter.value)                // → 10 (글로벌)
val r2 = Snapshot.takeSnapshot()
r2.enter { println(counter.value) }   // → 10 (r2는 그 후 시점)
```

**InnoDB:**
```sql
-- Session R1
SET SESSION TRANSACTION ISOLATION LEVEL REPEATABLE READ;
START TRANSACTION;
SELECT counter FROM state WHERE id = 1;  -- 0

-- Session W1
UPDATE state SET counter = 10 WHERE id = 1;  -- autocommit

-- Session R1 (계속)
SELECT counter FROM state WHERE id = 1;  -- *여전히* 0

-- Session R2 (새 트랜잭션)
START TRANSACTION;
SELECT counter FROM state WHERE id = 1;  -- 10
```

| 시점 | Compose | InnoDB |
|---|---|---|
| t=3 (reader1) | 0 | 0 |
| t=4 (reader2) | 10 | 10 |

*완전히 같은 결과* . 동형성의 직접 증거.

#### 시나리오 C: 동시 쓰기 (write-write conflict)

```
   t=0: counter = 0
   t=1: txn1 시작, counter += 1 (격리됨, 1 안에서 1)
   t=2: txn2 시작, counter += 1 (격리됨, 2 안에서 1)
   t=3: txn1 apply/COMMIT — 성공, 글로벌 = 1
   t=4: txn2 apply/COMMIT — ???
```

**Compose:**
```kotlin
val counter = mutableStateOf(0)
val s1 = Snapshot.takeMutableSnapshot()
val s2 = Snapshot.takeMutableSnapshot()
s1.enter { counter.value = counter.value + 1 }
s2.enter { counter.value = counter.value + 1 }
s1.apply()  // Success → 글로벌 = 1
s2.apply()  // Failure — write-write conflict
```

**InnoDB:**
```sql
-- Session A
START TRANSACTION;
UPDATE state SET counter = counter + 1 WHERE id = 1;  -- 락 획득

-- Session B
START TRANSACTION;
UPDATE state SET counter = counter + 1 WHERE id = 1;  -- A의 락 대기

-- Session A
COMMIT;  -- 락 해제

-- Session B
-- B는 깨어나 자기 변경 시도, RC/SI에서 충돌 감지 or 단순 갱신
COMMIT;
```

세부는 약간 다르지만(InnoDB는 락+wait가 디폴트, Compose는 lock-free + late conflict) — 결과적으로 *둘 다 두 번째 쓰기를 *그대로 통과시키지 않는다* . 이게 06에서 더 깊이 다룬다.

핵심: *충돌이 발생한다는 사실 자체* 가 양쪽 시스템에 *대응 메커니즘으로 존재* 한다는 점. *없는 시스템* 은 silent lost update를 만들어 무너진다.

---

### Step 5. 한 다이어그램 — 동형성의 시각화

```
                        TIME ─────▶
   ┌───────────────────────────────────────────────────────────────────┐
   │  ── COMPOSE SNAPSHOT ───────────────  ── INNODB MVCC ─────────── │
   │                                                                   │
   │   t=0:                                                            │
   │   counter ──▶ R₀(value=0, snap=10)    row ──▶ Undo(v=0,trx=10)   │
   │                                                                   │
   │   t=1:  takeMutableSnapshot() → s=11   START TRANSACTION → trx=11│
   │                                                                   │
   │   t=2:  s.enter { counter.value=5 }    UPDATE counter=5;          │
   │   counter ──▶ R₁(value=5, snap=11)     row ──▶ Undo(v=5,trx=11)  │
   │              └▶ R₀(value=0, snap=10)      └▶ Undo(v=0,trx=10)    │
   │                                                                   │
   │   t=3:  apply() → 충돌 검사 → 성공      COMMIT → log + 성공       │
   │         글로벌 head = R₁                전역 head = (v=5)         │
   │                                                                   │
   │   t=4:  새 reader: takeSnapshot()=12    START TRANSACTION → trx=12│
   │         readable(head, snap=12) = R₁   가시성 검사 + traversal=5  │
   │         → counter.value == 5            → counter == 5            │
   │                                                                   │
   │   t=5:  옛 reader r₀(snap=9):           옛 reader r₀(trx=9):     │
   │         readable(head, snap=9) → R₀    가시성: trx=11 안 보임     │
   │           (R₁는 invalid + snap=11>9)    → Undo 따라가 v=0          │
   │         → counter.value == 0            → counter == 0            │
   │                                                                   │
   │   t=6:  옛 reader 끝 → R₀ GC 대상       옛 reader 끝 → Undo purge│
   └───────────────────────────────────────────────────────────────────┘

                       ↑
              *같은 자료구조, 같은 함수, 같은 결과*
                       ↓

   ┌───────────────────────────────────────────────────────────────────┐
   │   본질 추상 (양쪽이 같이 도달한 구조):                              │
   │                                                                   │
   │     Cell { head: VersionRecord }                                  │
   │     VersionRecord { value, creatorId, prev: VersionRecord? }      │
   │     Snapshot { id, invalidSet }                                   │
   │     readable(cell, snap) = 체인을 prev로 따라가며                  │
   │                           snap.invalidSet과 id를 보고 첫 match    │
   │     write(cell, snap, v) = 새 record를 head로 push (격리)         │
   │     apply(snap) = head의 creatorId가 *내 시작 시점의 head ID와*    │
   │                  같으면 승격, 아니면 충돌                          │
   └───────────────────────────────────────────────────────────────────┘
```

좌측 시간축과 우측 시간축이 *완벽히 평행* 하다. 그 위의 *본질 추상* 한 박스 — 이게 Compose와 InnoDB가 모두 *구현한* 추상이다.

이 다이어그램이 *이 레포의 결정적 한 장* 이다. 07에서 한 번 더 정리한다.

---

## 💻 실험으로 확인하기

### 실험: 양쪽에서 같은 시나리오 — 같은 결과 확인

위 시나리오 B를 양쪽에서 *동시에* 돌려보고 출력이 같음을 확인한다. (위 코드 그대로.) 이를 본 적이 없다면 *직접 한번 돌려본 다음* 이 문서로 돌아오기를 권한다 — 깨달음이 다르다.

### 실험: 추상 구조를 *공통 코드* 로 표현

양쪽이 동형이라는 건 *공통 인터페이스* 로 추상화할 수 있다는 뜻이기도 하다.

```kotlin
// 양쪽이 구현하는 추상
interface MvccCell<T> {
    fun read(snap: VersionedView): T
    fun write(snap: VersionedView, value: T)
}
interface VersionedView {
    val id: Long
    val invalidSet: Set<Long>
    fun apply(): Result
}

// Compose 구현
class ComposeCell<T>(initial: T) : MvccCell<T> {
    private var head = Record(initial, snapshotId = 0)
    override fun read(snap: VersionedView) = traverseFor(snap)
    override fun write(snap: VersionedView, value: T) { /* push new record */ }
}

// MySQL 구현 (개념적)
class InnoDbCell<T>(initial: T) : MvccCell<T> {
    // 실제로는 InnoDB 내부 구현이지만, 추상 인터페이스는 같다
    override fun read(snap: VersionedView) = readViewLookup(snap)
    override fun write(snap: VersionedView, value: T) { undoLogAndUpdate() }
}
```

같은 인터페이스를 둘 다 구현할 수 있다 = 동형의 또 다른 증거.

---

## 📊 측정/비교 — 동형성 체크리스트

| 동형성 요소 | 충족 여부 | 근거 |
|---|---|---|
| 객체 일대일 대응 | ✅ | Step 3 표의 15개 항목 |
| 연산 보존 (commute) | ✅ | Step 4의 동일 결과 |
| 형식 명세 가능 | ✅ | Step 5 본질 추상 박스 |
| 양쪽 모두 동일 코드로 사용 가능 | ✅ | 실험의 공통 인터페이스 |

네 항목 모두 ✅ 이면 *수학적 의미의 동형* 이라고 부를 수 있다.

---

## 🤔 트레이드오프 — 동형의 한계

### 동형이지만 *완전히 같지는 않다*

세부 차이가 분명히 있다. 예:
- InnoDB의 락 + wait 메커니즘은 Compose에 *직접* 대응이 없음 (Compose는 lock-free + late conflict).
- InnoDB의 phantom 처리(next-key lock)는 Compose에 없음.
- Compose는 GC가 JVM, InnoDB는 명시적 purge thread.

이런 차이는 *동형성을 깨지 않는다* . 같은 추상의 *다른 구현 선택* 일 뿐. 동형이란 *추상이 같다* 는 의미지 *구현이 같다* 는 의미가 아니다.

### 트레이드오프의 동형성

심지어 *트레이드오프 구조* 도 동형이다:

| 트레이드오프 | Compose | InnoDB |
|---|---|---|
| 메모리 vs 동시성 | record chain ↔ 60fps | Undo Log ↔ throughput |
| 충돌 빈도 ↔ 재시도 비용 | apply 실패 → retry | deadlock → retry |
| 옛 버전 보존 vs GC | open snapshot count | history list length |

*같은 트레이드오프, 같은 이름* . 이게 동형성이 깊다는 또 하나의 증거.

---

## 📌 핵심 정리

- Compose Snapshot ≅ InnoDB MVCC 는 **수학적 의미의 동형** 이다.
- 증명: 5단계 — 같은 문제 / 같은 해법 코드 / 객체 매핑 / 시나리오 일치 / 한 다이어그램.
- 핵심 추상: `Cell + VersionRecord + Snapshot + readable + write + apply` .
- 표면적 차이(락 사용 여부, GC 방식)는 *구현의 자유* 일 뿐, 추상은 같다.
- 이로써 *UI 프레임워크와 DB 엔진이 같은 문제에 같은 답을 도달했다* 는 사실이 *형식적으로* 증명된다.

### 다음 문서 예고

다음 문서 [`06-conflict-resolution.md`](./06-conflict-resolution.md) 에서는 동형의 가장 흥미로운 부분 — *충돌 발생 시* 양쪽 시스템의 대응 메커니즘 — 을 깊이 다룬다. `SnapshotApplyConflictException` 과 InnoDB deadlock이 *같은 구조* 임을 코드로 재현하고, 해결 전략 (retry, merge, last-write-wins) 의 트레이드오프를 비교한다.

---

## 🤔 생각해볼 문제

1. **동형의 일방향성:** 만약 Compose가 *InnoDB와 같은 락 기반 충돌 방지* 를 도입하면, 그건 *동형* 을 깨는가, *유지* 하는가? 동형은 *추상이 같음* 인가 *구현이 같음* 인가를 다시 정의해보라.

2. **DB가 UI를 위해 진화한다면:** 만약 UI가 DB 인터페이스를 *직접* 사용한다면 — 즉 모든 `mutableStateOf` 가 실제로 SQLite 행으로 매핑된다면 — 어떤 시스템이 만들어지는가? 그 시스템의 장단점은? (힌트: Local-first software, SQLite + reactivity, SQL.js + signals 같은 실제 시도들.)

3. **반례 사냥:** 동형성을 *깨는* 시나리오를 만들어 보라. 즉 Compose에서는 가능하지만 InnoDB에서는 불가능한 동작, 혹은 그 역. 그것이 진짜 *동형 깨짐* 인지, 아니면 *구현 차이* 인지 어떻게 판단할 수 있는가?

> 💡 **해설**
>
> **1.** *동형은 추상이 같음* 이다. Compose가 락을 도입해도 *동일한 외부 API* 와 *동일한 시나리오 결과* 를 유지한다면 동형은 유지된다. 사실 InnoDB도 *내부적으로* 락을 쓰는 RR(REPEATABLE READ)이지만 *외부에서는 MVCC* 처럼 보인다. *내부 구현* 과 *외부 추상* 이 다를 수 있다는 사실 자체가 동형이 *추상 수준* 의 진술임을 보여준다.
>
> **2.** SQLite-backed reactive state 시스템. 장점: 디스크 영속성 무료, 쿼리 가능한 UI 상태, 분산 동기화 자연스러움. 단점: 매 read에 SQLite 호출 → 인메모리 대비 느림 + JIT-compile 어려움. 실제 시도: Cr-SQLite + CRDT, Local-first ink&switch 그룹 연구. *Compose가 곧 MVCC라면* , 그 둘을 *합치는 것* 도 자연스러운 다음 단계.
>
> **3.** 시도해 볼 만한 후보: (a) Compose에서 *snapshot 외부에서 직접 record 체인을 조작* 할 수 있는가 — 안 됨, 캡슐화. (b) InnoDB에서 *purge를 임의 시점에 트리거* 할 수 있는가 — 사용자 API 없음. 둘 다 *구현 캡슐화의 차이* . 진짜 동형 깨짐을 찾으려면 *외부에서 관찰 가능한 행동 차이* 를 찾아야 함 — 그게 어렵다는 사실 자체가 동형이 강함을 시사.

---

<div align="center">

**[⬅️ 이전: InnoDB MVCC](./04-innodb-mvcc.md)** | **[다음: 충돌 해결 ➡️](./06-conflict-resolution.md)**

</div>
