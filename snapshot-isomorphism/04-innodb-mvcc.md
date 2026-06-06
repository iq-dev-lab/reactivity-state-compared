# 04. InnoDB MVCC — DB의 Snapshot

> **★ Chapter 4: 스냅샷 — UI와 DB의 동형성 — 4/7**

## 🎯 핵심 질문

1. `START TRANSACTION` 한 줄을 쳤을 때, InnoDB 안에서 *물리적으로* 어떤 일이 일어나는가?
2. 행에 숨어 있는 `DB_TRX_ID`, `DB_ROLL_PTR` 은 정확히 무엇이고, Compose의 `StateRecord` 와 *왜 같은 역할* 인가?
3. Undo Log는 *어떻게* 한 행의 여러 버전을 표현하는가? 메모리/디스크 비용은?
4. *Read View* 가 무엇이며, 왜 그것이 Compose Snapshot의 "invalid set" 과 동형인가?
5. REPEATABLE READ가 *반복 가능한 읽기* 인 진짜 이유 — 그리고 그게 UI의 "한 컴포지션 패스가 일관" 과 같은 약속인 이유.

---

## 🔍 왜 이게 존재하는가

### InnoDB가 직면한 문제 (= Compose가 직면한 문제)

OLTP 워크로드: 초당 수만 트랜잭션. 그중에는 한 행을 빠르게 UPDATE 하는 트랜잭션도 있고, 분석을 위해 1억 행을 SELECT 하는 긴 트랜잭션도 있다. *블로킹 모델* 이라면 SELECT 한 번이 모든 UPDATE를 멈춘다 — 비즈니스가 정지.

해결: **다중 버전 + 트랜잭션별 read view** . 1980년대부터의 답이다.

- **읽는 사람** 은 자기가 시작한 시점의 commit 상태를 본다 — 다른 사람이 동시에 새 버전을 만들어도 무관.
- **쓰는 사람** 은 새 버전을 추가한다 — 옛 버전은 *아직 누가 보고 있을지 모르니까* 그대로 둔다.
- 더 이상 *아무도 안 보는* 옛 버전은 *purge thread* 가 비동기로 회수한다.

이게 InnoDB MVCC다. 그리고 *이게 곧 Compose Snapshot이다* . 이 문서가 그 사실을 *구체 자료구조 차원에서* 확인한다.

> 선행 문서: InnoDB 내부 구조의 더 깊은 이야기는 [`database-internals`](../../database-internals) 레포에서. 여기서는 *UI와의 비교* 에 필요한 만큼만.

---

## 😱 잘못된 이해 (Before)

### 오해 1. "MVCC는 그냥 락 안 잡는 거"

"MVCC = lock-free read" 라는 한 줄 요약으로 끝낸다. 그러면 *어떻게* lock-free한지, *어디서* 일관성이 오는지가 빠진다.

실제 MVCC는 *여러 버전을 동시에 보관* 하는 게 핵심이다. lock-free는 *결과* 일 뿐. 락이 필요 없는 이유 = *각자 자기 시점의 버전을 보기 때문* 에 다른 사람의 변경을 막을 이유가 없음.

### 오해 2. "REPEATABLE READ = 모든 SELECT가 같은 값을 반환"

이름이 그렇게 들린다. 하지만 *왜* 그런지를 모르면 그저 외운 지식.

진짜 이유: 트랜잭션 시작 시 *read view* 가 박제되고, 그 안에서 모든 SELECT는 *같은 가시성 규칙* 으로 *같은 시점* 의 데이터를 본다. 다른 트랜잭션이 commit해도 *내 read view에는* 그 변경이 안 보인다.

이게 Compose의 "한 컴포지션 패스가 같은 스냅샷을 본다" 와 *완벽히 동형* .

### 오해 3. "Undo Log는 rollback에 쓰는 백업"

이름이 그렇게 들린다. 하지만 InnoDB에서 Undo Log는 *rollback 용도* 보다 *MVCC 용도* 가 훨씬 크다.

Undo Log = **이전 버전들의 저장소** . 행이 바뀌면 옛 값이 Undo Log에 기록되고, 현재 행에는 새 값이 박힌다. 이전 트랜잭션이 *옛 값* 을 보고 싶으면 Undo Log를 거슬러 올라가 재구성한다. 정확히 Compose `StateRecord.next` 체인을 거슬러 올라가는 것과 같다.

---

## ✨ 올바른 이해 (After)

### 한 문장으로

> **InnoDB의 한 행 = `(현재 값, DB_TRX_ID, DB_ROLL_PTR)` + Undo Log 체인. 트랜잭션의 read view가 "어느 버전이 내게 보이는가" 를 결정한다. 이게 Compose의 `MutableState` + record chain + Snapshot과 같은 자료구조다.**

### 핵심 4개 객체

| 객체 | 역할 | Compose 대응 |
|---|---|---|
| 행 (row) + 숨은 컬럼 | MVCC 셀 | `SnapshotMutableState` 의 head record |
| Undo Log 엔트리 | 이전 버전 | `StateRecord` 의 next |
| `DB_TRX_ID` / `DB_ROLL_PTR` | 버전 식별 + 이전 버전 포인터 | record의 `snapshotId` + `next` |
| Read View (`m_ids`, `up_limit_id`, `low_limit_id`) | 가시성 규칙 | Snapshot의 invalid set |

---

## 🔬 내부 동작 원리

### 1. 행의 진짜 구조

내가 만든 테이블:
```sql
CREATE TABLE counter (id INT PRIMARY KEY, value INT);
INSERT INTO counter VALUES (1, 0);
```

내가 *보는* 행: `(1, 0)` .
InnoDB가 *저장하는* 행:

```
   ┌──────┬───────┬──────────┬──────────────┐
   │  id  │ value │ DB_TRX_ID│  DB_ROLL_PTR │
   ├──────┼───────┼──────────┼──────────────┤
   │  1   │   0   │    95    │  → Undo Log  │
   └──────┴───────┴──────────┴──────────────┘
```

- `DB_TRX_ID` — *이 버전을 commit한* 트랜잭션 ID (혹은 *마지막으로 변경한* 트랜잭션 ID).
- `DB_ROLL_PTR` — Undo Log의 *이전 버전* 으로의 포인터. 첫 INSERT면 null.

이 두 필드가 정확히 Compose `StateRecord` 의 `snapshotId` 와 `next` 다.

### 2. 변경 시 무슨 일이 일어나는가

```sql
START TRANSACTION;  -- 새 trx_id = 100 할당
UPDATE counter SET value = 5 WHERE id = 1;
COMMIT;
```

물리적 동작:

```
   Before:
   ┌──────┬───────┬──────────┬──────────────┐
   │  id  │ value │ DB_TRX_ID│  DB_ROLL_PTR │
   │  1   │   0   │    95    │  null        │
   └──────┴───────┴──────────┴──────────────┘

   UPDATE 직후 (still uncommitted):
   ┌──────┬───────┬──────────┬──────────────┐
   │  1   │   5   │   100    │  → undo #X   │
   └──────┴───────┴──────────┴──────────────┘

   Undo Log #X:
   ┌──────┬───────┬──────────┬──────────────┐
   │  1   │   0   │    95    │  null        │   ← 옛 버전이 여기 살아 있음
   └──────┴───────┴──────────┴──────────────┘
```

핵심: *현재 행은 새 값* , *Undo Log는 옛 값* . 옛 값은 *아직 다른 트랜잭션이 볼 수 있으므로* 버려지지 않는다.

같은 사건의 Compose 버전:

```
   Before:
   counter ─▶ StateRecord(value=0, snapshotId=95, next=null)

   counter.value = 5 (in snapshot 100):
   counter ─▶ StateRecord(value=5, snapshotId=100, next= ─┐
                                                          ▼
                              StateRecord(value=0, snapshotId=95, next=null)
```

*같은 그림* . 이름만 다를 뿐.

### 3. Read View — 가시성 규칙

트랜잭션이 시작하면 InnoDB는 `ReadView` 를 만든다:

```
   ReadView {
     m_ids:        [97, 102, 104]   // 현재 활성 트랜잭션 ID들
     up_limit_id:  97              // = min(m_ids)
     low_limit_id: 105             // = 다음에 할당될 trx_id
     creator_trx_id: 103          // 이 read view를 만든 트랜잭션 ID
   }
```

이 ReadView가 "어느 버전이 내게 보이는가" 를 결정한다. 규칙:

> 행의 `DB_TRX_ID` 가 `trx_id` 일 때:
> 1. `trx_id == creator_trx_id` → 자기가 만든 거, 보임.
> 2. `trx_id < up_limit_id` → 내가 시작하기 *전에 이미 commit된 것* , 보임.
> 3. `trx_id >= low_limit_id` → 내가 시작한 *후에 시작된 트랜잭션* , 안 보임.
> 4. `trx_id ∈ m_ids` → 내가 시작할 *때 아직 활성* 이던 트랜잭션, 안 보임.
> 5. 그 외 → 보임.

안 보이는 경우엔 `DB_ROLL_PTR` 을 따라 *이전 버전* 으로 가서 다시 규칙 적용. 보이는 버전이 나올 때까지 반복.

이게 Compose의 `readable(firstRecord, snapshot)` 함수와 *알고리즘적으로 동일* 하다:

```kotlin
// 의사 코드
fun readable(head: StateRecord, snapshot: Snapshot): StateRecord {
    var current = head
    while (current != null) {
        if (!snapshot.invalid.contains(current.snapshotId)
            && current.snapshotId <= snapshot.id) {
            return current  // 이 record가 이 스냅샷에 보임
        }
        current = current.next  // 더 오래된 record로
    }
    error("no readable record")
}
```

`snapshot.invalid` ≈ ReadView의 `m_ids` . `snapshot.id` ≈ ReadView의 `creator_trx_id` . *같은 함수* .

### 4. REPEATABLE READ 의 진짜 의미

```sql
SET SESSION TRANSACTION ISOLATION LEVEL REPEATABLE READ;
START TRANSACTION;
SELECT value FROM counter WHERE id = 1;  -- 10
-- (다른 세션에서 UPDATE + COMMIT)
SELECT value FROM counter WHERE id = 1;  -- *여전히* 10
COMMIT;
```

왜 같은 값? *Read view는 트랜잭션 시작 시 한 번* 만들고 *끝까지 재사용* 하기 때문. 다른 세션의 commit은 *내 read view의 가시성 집합을 바꾸지 않음* . 그래서 같은 SELECT는 *반복 가능* 하게 같은 값을 반환.

비교: `READ COMMITTED` 는 *매 SELECT마다 새 read view* 를 만든다. 그래서 같은 SELECT가 다른 값을 반환할 수 있다 (non-repeatable read).

UI 대응:

| DB isolation level | UI 대응 |
|---|---|
| `READ UNCOMMITTED` | (UI 안 함, 데이터 깨짐) |
| `READ COMMITTED` | 매 read마다 글로벌 스냅샷 다시 보기 — 잘 안 함 |
| `REPEATABLE READ` | **한 컴포지션 패스 = 한 스냅샷** ← Compose의 기본 |
| `SERIALIZABLE` | 추가로 phantom도 차단 — UI에선 잘 안 함 |

Compose의 컴포지션 패스 = `REPEATABLE READ` 트랜잭션. 정확히.

### 5. Purge — 옛 버전 GC

Undo Log는 무한히 쌓이면 디스크/메모리 폭발. 그래서 InnoDB는 *더 이상 어떤 활성 트랜잭션도 볼 필요가 없는* Undo entry를 *purge thread* 가 회수한다.

기준: 가장 오래된 활성 트랜잭션의 read view보다 *더 옛날* 버전은 purge 대상.

Compose 대응: 어떤 *열려 있는 Snapshot* 도 더 이상 참조하지 않는 `StateRecord` 는 GC가 회수. 같은 원리.

---

## 💻 실험으로 확인하기

### 실험 A: REPEATABLE READ가 일관됨을 확인

**Session A:**
```sql
SET SESSION TRANSACTION ISOLATION LEVEL REPEATABLE READ;
START TRANSACTION;
SELECT value FROM counter WHERE id = 1;  -- 0
```

**Session B:**
```sql
START TRANSACTION;
UPDATE counter SET value = 100 WHERE id = 1;
COMMIT;
```

**Session A (계속):**
```sql
SELECT value FROM counter WHERE id = 1;  -- *여전히* 0
COMMIT;
SELECT value FROM counter WHERE id = 1;  -- 100 (새 트랜잭션은 새 read view)
```

### Compose 평행 실험

```kotlin
val counter = mutableStateOf(0)

val snap = Snapshot.takeSnapshot()  // ← read-only snapshot
snap.enter {
    println(counter.value)  // 0
}

// 다른 코드에서:
counter.value = 100  // 글로벌에서 갱신

snap.enter {
    println(counter.value)  // *여전히* 0  ← REPEATABLE READ와 같은 의미
}

snap.dispose()

println(counter.value)  // 100 (스냅샷 밖)
```

세 코드 모두 *같은 의미* 의 *같은 결과* 를 만든다.

### 실험 B: Undo Log 체인 확인

```sql
-- 여러 번 UPDATE
START TRANSACTION;  -- trx 100
UPDATE counter SET value = 1 WHERE id = 1;
COMMIT;

START TRANSACTION;  -- trx 101
UPDATE counter SET value = 2 WHERE id = 1;
COMMIT;

START TRANSACTION;  -- trx 102
UPDATE counter SET value = 3 WHERE id = 1;
-- COMMIT 안 함

-- 다른 세션에서 (구버전 트랜잭션 가정):
SELECT value FROM counter WHERE id = 1;
-- 자기 read view에 따라 0, 1, 또는 2 (3은 아직 uncommitted라 못 봄)
```

체인 모양:
```
  현재행(value=3, trx=102) ─▶ undo(value=2, trx=101) ─▶ undo(value=1, trx=100) ─▶ undo(value=0, trx=95)
```

Compose의 `StateRecord` 체인과 *글자 그대로 같은 그림* .

---

## 📊 측정/비교

| 비용 | InnoDB MVCC | Compose Snapshot |
|---|---|---|
| 셀당 메모리 | 행 + Undo entry × 활성 버전 수 | record × 활성 버전 수 |
| 읽기 비용 | 보통 head 1 hop, 충돌 시 체인 traversal | 같음 |
| 쓰기 비용 | 새 row 버전 + Undo entry 작성 | 새 StateRecord 작성 |
| 충돌 감지 | commit 시 락 + deadlock detection | apply 시 ID 비교 |
| GC | purge thread (비동기) | JVM GC + record reuse |

---

## 🤔 트레이드오프

### MVCC의 비용

- **Undo Log 크기** — 긴 트랜잭션이 있으면 purge가 막혀 *Undo가 폭발* . PostgreSQL의 유명한 "long transaction starvation". InnoDB의 `history list length` 가 폭발적으로 증가하면 위험 신호.
- **체인 traversal** — 활성 버전이 많으면 한 SELECT가 *여러 hop* 을 거쳐 자기 버전 찾아야 함. 워크로드에 따라 비용 차이 큼.
- **Phantom read** — REPEATABLE READ는 *기존 행* 의 일관성은 보장하지만 *새 행이 추가된 사실* 은 InnoDB가 next-key lock으로 추가 처리. 순수 SI는 phantom을 못 막음.

### Compose에서 같은 종류의 문제

- 매우 긴 라이프타임의 `Snapshot` 을 열어두고 안 닫으면 *record 체인이 길어짐* . purge 막힘과 동형.
- 같은 State를 *매우 자주* 변경하면 체인이 길어짐 → 읽기 hop 증가.
- "한 컴포지션이 도중에 새 State를 추가" 도 phantom과 비슷한 모양.

*같은 문제, 같은 트레이드오프* .

---

## 📌 핵심 정리

- 행 = `(현재 값, DB_TRX_ID, DB_ROLL_PTR)` + Undo Log 체인 = **MVCC 셀** .
- Read View = 트랜잭션 시작 시 만든 *가시성 규칙* = Compose의 invalid set.
- REPEATABLE READ = 트랜잭션 동안 *read view 고정* = Compose의 *한 스냅샷 동안 일관* .
- Undo Log 체인 = Compose의 StateRecord 체인 (자료구조가 같다).
- 알고리즘 (가시성 검사 + 체인 traversal + GC) 이 *세 시스템 모두 같다* .

### 다음 문서 예고

다음 문서 [`05-isomorphism-proof.md`](./05-isomorphism-proof.md) 에서는 지금까지 본 모든 매핑을 *한 곳에 모아* 동형성을 **단계적으로 증명** 한다. 이 챕터의 핵심 문서. *같은 문제 → 같은 코드 → 같은 매핑 → 같은 시나리오 → 한 다이어그램* 의 5단계로.

---

## 🤔 생각해볼 문제

1. **시간상의 데드라인:** InnoDB의 *Undo* 와 PostgreSQL의 *MVCC tuple* 은 작동 방식이 비슷한데 *purge/vacuum 전략* 이 다르다. 만약 Compose가 *purge가 잘 안 되는* 환경(예: 매우 긴 lifetime의 ViewModel)에 들어가면 어떤 메모리 문제가 발생할 수 있는가?

2. **REPEATABLE READ의 거짓말:** Session A가 REPEATABLE READ로 `SELECT x` 를 두 번 했더니 두 번 같은 값이 나왔다. *진짜로* 그 사이에 다른 세션이 x를 안 바꿨는지는 어떻게 *확인* 할 수 있는가? 그 확인이 *왜 SELECT 결과만으로는 불가능* 한가?

3. **UI로의 거꾸로 매핑:** InnoDB의 `READ UNCOMMITTED` (dirty read) 에 해당하는 UI 동작이 있다면? — 즉, *아직 apply되지 않은 다른 스냅샷의 값을 본다* 면 어떤 사용자 경험이 만들어지는가? 그게 *유용한 케이스* 는 어디인가?

> 💡 **해설**
>
> **1.** Compose의 `Snapshot` 이 *수동으로 열린 후 dispose 안 됨* 이면 그 시점의 모든 변경된 State 가 record를 잡고 안 놓음 → 메모리 누수. 또한 *그 스냅샷이 아직 살아 있다는 사실* 때문에 GC가 옛 record를 못 회수. PostgreSQL의 *long-running transaction* 이 vacuum을 막아 *table bloat* 일으키는 것과 같은 문제. 해결: ViewModel `onCleared` 에서 명시적 dispose, 또는 `withSnapshot { }` 처럼 *블록 범위* 로 자동 회수.
>
> **2.** SELECT 결과만으로는 불가. 두 번의 SELECT가 같은 read view를 봤기 때문에 *그 사이의 외부 변경은 *내 SELECT 결과에는 보이지 않을 뿐* . 다른 세션이 정말 변경했는지 확인하려면: `SHOW ENGINE INNODB STATUS` , `information_schema.innodb_trx` , binlog 등 *MVCC를 우회한 메타 정보* 가 필요. 이건 UI 대응으로 — Compose에서 한 스냅샷 안에서 보이는 값이 "정말 외부에서 안 바뀐 것" 인지는 *Snapshot 시스템 안에서는 알 수 없다* . `withTransaction` 같은 외부 관찰 메커니즘이 필요.
>
> **3.** UI의 dirty read = *진행 중인 typing 보여주기* . 예: Drive 협업 문서에서 "OO님이 입력 중…" 표시는 *아직 commit 안 된 다른 클라이언트의 작업 중 상태* 를 보여주는 것 = dirty read의 의도된 사용. 또 예: 결제 중 *예상 잔액* 표시. 유용한 케이스가 있다는 사실은 *dirty read가 잘못된 게 아니라 *맥락에 따라 선택* 임을 보여준다.

---

<div align="center">

**[⬅️ 이전: SwiftUI AttributeGraph](./03-attribute-graph.md)** | **[다음: ★ 동형성 증명 ➡️](./05-isomorphism-proof.md)**

</div>
