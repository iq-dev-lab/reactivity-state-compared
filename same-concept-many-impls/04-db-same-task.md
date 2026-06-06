# 04 · DB로 같은 과제 — UI의 스냅샷과 InnoDB의 MVCC가 코드 모양마저 닮은 순간

> **Chapter 6: 같은 개념, 여러 구현 — 4/6**

---

## 🎯 핵심 질문

> **"MySQL `REPEATABLE READ` 트랜잭션으로 *UI와 똑같은 과제*(count + doubled + 동시 변경 + 일관 읽기)를 풀면, 코드의 모양이 Compose `withMutableSnapshot`과 얼마나 닮는가?"**

지금까지(02·03번) UI 시스템들이 *내부적으로 트랜잭션 모델*을 갖고 있다는 걸 봤다. 이번엔 *진짜 트랜잭션 시스템*인 데이터베이스에서 같은 과제를 풀어본다. 그리고 두 코드를 *문자 그대로 나란히* 놓는다.

---

## 🔍 왜 이게 존재하는가

### Ch4 동형성 주장의 코드 증명

Ch4(`snapshot-isomorphism`)에서 우리는 다음을 주장했다.

> "Compose Snapshot과 InnoDB MVCC는 본질적으로 같은 시스템이다 — 각자의 도메인에서 *읽기를 차단하지 않고 일관된 시점*을 제공한다."

주장은 강하지만 *추상적*이었다. 이 문서는 **두 시스템의 코드를 같은 페이지에** 놓고 *눈으로 확인*시킨다.

### "UI는 UI고 DB는 DB"라는 분리의 종언

많은 개발자가 다음 분리에 익숙하다.

- UI 상태 = 인메모리, 동기, 컴포넌트가 관리
- DB = 디스크, 비동기, ORM이 관리

이 분리는 *물리적*으로는 맞지만 *논리적*으로는 잘못된 선이다. 같은 추상(state cell + derived + transaction + observer)이 *둘 모두를* 설명한다.

### 트랜잭션의 *이식*

이 문서가 끝나면 06번 문서에서 우리는 *DB의 MVCC를 UI 라이브러리에 이식*한다. 미리 둘이 *같은 것*임을 확인해 두어야 그 이식이 자연스럽다.

---

## 😱 잘못된 이해 (Before)

### 오해 1: "데이터베이스 트랜잭션은 *지속성*을 위한 것이다"

**틀린 생각.** 트랜잭션의 ACID 중 D(Durability)는 *결과적 속성*이고, *본질*은 A(Atomicity)와 I(Isolation)다. 그리고 그 둘은:

- **Atomicity** = `withMutableSnapshot { ... }`의 "묶음 안의 변경은 전부 보이거나 전부 안 보임"
- **Isolation** = `getSnapshot()`의 "내 트랜잭션은 다른 트랜잭션의 *진행 중* 상태를 보지 않음"

지속성은 *디스크의 특수성* 때문에 추가된 차원이지, 트랜잭션 모델의 핵심이 아니다.

### 오해 2: "REPEATABLE READ는 그냥 잠금이다"

**오래된 오해.** MySQL InnoDB의 REPEATABLE READ는 **잠금이 아니라 MVCC**다.

- 같은 트랜잭션 안에서 두 번의 `SELECT`는 *같은 스냅샷*을 본다
- 다른 세션이 UPDATE해도 *내 SELECT는 봉인된 시점*에서 읽는다
- **잠금 없이 일관 읽기** — 이게 Compose가 자랑하는 것과 정확히 같다

### 오해 3: "Generated column은 트리거 같은 것"

`doubled INT AS (count * 2)`는 *트리거가 아니라 derived state의 DB 버전*이다. 트리거는 *명령적*(이벤트 → 동작), generated column은 *선언적*(불변식 = 식). `derivedStateOf { count.value * 2 }`와 정확히 같은 모델.

---

## ✨ 올바른 이해 (After)

다음 대응이 성립한다.

```
        UI (Compose)                          DB (MySQL InnoDB)
        ────────────                          ─────────────────
   mutableStateOf(0)              ←→     CREATE TABLE ... count INT
   derivedStateOf { c.v * 2 }     ←→     ... doubled INT AS (count*2)
   Snapshot.withMutableSnapshot   ←→     START TRANSACTION
   read state.value               ←→     SELECT count, doubled
   state.value = x                ←→     UPDATE ... SET count = x
   apply()                        ←→     COMMIT
   SnapshotApplyConflictException ←→     ER_LOCK_DEADLOCK / serialization fail
```

*UI와 DB의 두 줄을 바꿔도 동작 모델이 같다*. 이게 이 문서가 증명할 것이다.

---

## 🔬 내부 동작 원리

### InnoDB MVCC (요약)

```
- 모든 row는 *내부적으로* 여러 버전의 record를 가진다 (undo log + row header)
- 각 record는 trx_id(만든 트랜잭션 ID)를 가진다
- 트랜잭션이 시작될 때 ReadView(= "이 시점에 활성 트랜잭션 목록")를 캡처
- SELECT 시 ReadView로 *어느 버전*을 읽을지 결정
  → 자기 트랜잭션이 만든 버전 OR ReadView 이전에 commit된 버전만 가시
- UPDATE 시 새 record를 추가 (이전 버전은 undo log에 살아 있음)
- COMMIT 시 record의 trx_id가 *commit으로 마킹*되어 이후 ReadView에 가시
```

Compose의 *state record 리스트*와 *스냅샷의 invalid bit*가 정확히 이걸 한다.

### 스키마 설계

```sql
-- counter 테이블, doubled는 generated column (= derived state)
CREATE TABLE counter (
  id      INT PRIMARY KEY,
  count   INT NOT NULL DEFAULT 0,
  doubled INT GENERATED ALWAYS AS (count * 2) VIRTUAL
) ENGINE=InnoDB;

INSERT INTO counter (id, count) VALUES (1, 0);

-- REPEATABLE READ 활성화 (InnoDB 기본값)
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
```

`VIRTUAL` generated column은 저장하지 않고 *읽을 때 계산*된다 (= Compose의 `derivedStateOf`와 같이 lazy).

---

## 💻 실험으로 확인하기

### 실험 1 — 단일 트랜잭션의 일관성

세션 1, 2가 동시에 동작한다고 가정 (CLI 두 개).

```sql
-- 세션 1
START TRANSACTION;
SELECT count, doubled FROM counter WHERE id = 1;
-- → count=0, doubled=0
```

```sql
-- 세션 2 (병행)
START TRANSACTION;
UPDATE counter SET count = 10 WHERE id = 1;
COMMIT;
```

```sql
-- 세션 1 (계속)
SELECT count, doubled FROM counter WHERE id = 1;
-- → count=0, doubled=0   (여전히!)
-- 내 트랜잭션의 ReadView는 시작 시점에 캡처됨
COMMIT;

START TRANSACTION;
SELECT count, doubled FROM counter WHERE id = 1;
-- → count=10, doubled=20   (이제 새 ReadView)
```

이게 *Compose의 다른 스냅샷이 다른 record를 본다*와 같다.

### 실험 2 — 트랜잭션 원자성 (= withMutableSnapshot)

```sql
-- 세션 1
START TRANSACTION;
UPDATE counter SET count = 10 WHERE id = 1;
UPDATE counter SET count = 20 WHERE id = 1;
-- 아직 COMMIT 안 함
```

```sql
-- 세션 2 (병행)
SELECT count, doubled FROM counter WHERE id = 1;
-- → count=0, doubled=0   (세션 1의 변경은 안 보임)
```

```sql
-- 세션 1
COMMIT;
```

```sql
-- 세션 2 (새 트랜잭션 또는 autocommit)
SELECT count, doubled FROM counter WHERE id = 1;
-- → count=20, doubled=40   (중간값 10은 절대 보이지 않음)
```

**중간 상태 (count=10, doubled=20)은 외부에서 절대 안 보인다.** 이게 Compose `withMutableSnapshot { count.value = 10; count.value = 20 }`의 약속과 *동일*하다.

### 실험 3 — 동시 변경과 충돌

```sql
-- 세션 A
START TRANSACTION;
SELECT count FROM counter WHERE id = 1 FOR UPDATE;
-- → count=0 (row lock 획득)
UPDATE counter SET count = count + 1 WHERE id = 1;
-- 잠시 대기
```

```sql
-- 세션 B (병행)
START TRANSACTION;
SELECT count FROM counter WHERE id = 1 FOR UPDATE;
-- ⏳ 세션 A가 row lock 해제할 때까지 *블록*
```

```sql
-- 세션 A
COMMIT;
-- row lock 해제
```

```sql
-- 세션 B (이제 진행)
-- → count=1
UPDATE counter SET count = count + 1 WHERE id = 1;
COMMIT;
-- 최종: count=2, doubled=4
```

**두 트랜잭션 모두 보존됨** (= count=2). 이게 Solid의 *last-write-wins*와 다른 결과. InnoDB는 명시적 lock으로 *직렬화*했다.

### 실험 4 — 데드락 (= Snapshot conflict)

```sql
-- 세션 A
START TRANSACTION;
UPDATE counter SET count = count + 1 WHERE id = 1;
-- row 1 lock 획득
```

```sql
-- 세션 B
START TRANSACTION;
UPDATE counter SET count = count + 1 WHERE id = 2;
-- row 2 lock 획득
```

```sql
-- 세션 A
UPDATE counter SET count = count + 1 WHERE id = 2;
-- ⏳ 세션 B 대기
```

```sql
-- 세션 B
UPDATE counter SET count = count + 1 WHERE id = 1;
-- 🔥 ERROR 1213: Deadlock found when trying to get lock
-- → 세션 B는 자동 롤백
```

InnoDB가 *데드락을 감지*하고 한쪽을 패배자로 만든다. **이게 Compose의 `SnapshotApplyConflictException`과 같은 자리**다. 패배자가 *retry*해야 한다는 책임도 같다.

### Python 클라이언트로 동시 시뮬레이션

```python
# db_race.py
import threading
import time
import mysql.connector

def writer(name: str, increments: int = 5):
    conn = mysql.connector.connect(
        host="localhost", user="root", password="...", database="test"
    )
    conn.start_transaction(isolation_level='REPEATABLE READ')
    cur = conn.cursor()

    for _ in range(increments):
        while True:
            try:
                # 락 획득 → 증가 → 커밋
                cur.execute("SELECT count FROM counter WHERE id=1 FOR UPDATE")
                (c,) = cur.fetchone()
                cur.execute("UPDATE counter SET count=%s WHERE id=1", (c+1,))
                conn.commit()
                break
            except mysql.connector.errors.DatabaseError as e:
                if "Deadlock" in str(e):
                    conn.rollback()
                    time.sleep(0.01)
                    conn.start_transaction(isolation_level='REPEATABLE READ')
                    continue
                raise
    conn.close()
    print(f"{name} done")

def observer():
    conn = mysql.connector.connect(
        host="localhost", user="root", password="...", database="test"
    )
    cur = conn.cursor()
    for _ in range(20):
        conn.start_transaction(isolation_level='REPEATABLE READ')
        cur.execute("SELECT count, doubled FROM counter WHERE id=1")
        c, d = cur.fetchone()
        assert d == c * 2, f"TORN! count={c} doubled={d}"
        conn.commit()
        print(f"[obs] count={c} doubled={d} OK")
        time.sleep(0.05)
    conn.close()

# 두 writer가 동시에, observer는 일관성을 검사
t1 = threading.Thread(target=writer, args=("A",))
t2 = threading.Thread(target=writer, args=("B",))
to = threading.Thread(target=observer)

t1.start(); t2.start(); to.start()
t1.join(); t2.join(); to.join()
```

`assert d == c * 2`가 **절대 깨지지 않는다** — 그게 InnoDB의 약속이다. UI 코드의 *불변식 검증*과 정확히 같은 코드 모양이다.

### Node.js로 같은 시나리오

```javascript
// db_race.js
const mysql = require('mysql2/promise');

async function writer(name, increments = 5) {
  const conn = await mysql.createConnection({ /* ... */ });
  for (let i = 0; i < increments; i++) {
    while (true) {
      try {
        await conn.beginTransaction();
        const [[row]] = await conn.query(
          "SELECT count FROM counter WHERE id=1 FOR UPDATE"
        );
        await conn.query(
          "UPDATE counter SET count=? WHERE id=1",
          [row.count + 1]
        );
        await conn.commit();
        break;
      } catch (e) {
        await conn.rollback();
        if (e.code === 'ER_LOCK_DEADLOCK') {
          await new Promise(r => setTimeout(r, 10));
          continue;
        }
        throw e;
      }
    }
  }
  await conn.end();
  console.log(`${name} done`);
}

async function observer() {
  const conn = await mysql.createConnection({ /* ... */ });
  for (let i = 0; i < 20; i++) {
    await conn.beginTransaction();
    const [[row]] = await conn.query(
      "SELECT count, doubled FROM counter WHERE id=1"
    );
    if (row.doubled !== row.count * 2) {
      throw new Error(`TORN: ${JSON.stringify(row)}`);
    }
    await conn.commit();
    console.log(`[obs] count=${row.count} doubled=${row.doubled} OK`);
    await new Promise(r => setTimeout(r, 50));
  }
  await conn.end();
}

Promise.all([writer('A'), writer('B'), observer()]);
```

### UI 코드와 *시각적으로 비교*

```text
┌──────────────────────────────────┬──────────────────────────────────┐
│ Compose (Kotlin)                 │ MySQL (SQL)                      │
├──────────────────────────────────┼──────────────────────────────────┤
│ val count = mutableStateOf(0)    │ CREATE TABLE counter (           │
│ val doubled = derivedStateOf {   │   id INT PRIMARY KEY,            │
│   count.value * 2                │   count INT NOT NULL,            │
│ }                                │   doubled INT GENERATED ALWAYS   │
│                                  │     AS (count * 2) VIRTUAL       │
│                                  │ );                               │
│                                  │                                  │
│ // 트랜잭션                       │ -- 트랜잭션                       │
│ Snapshot.withMutableSnapshot {   │ START TRANSACTION;               │
│   count.value = 10               │   UPDATE counter SET count=10    │
│   count.value = 20               │     WHERE id=1;                  │
│ }                                │   UPDATE counter SET count=20    │
│                                  │     WHERE id=1;                  │
│                                  │ COMMIT;                          │
│                                  │                                  │
│ // 일관 읽기                      │ -- 일관 읽기                      │
│ Snapshot.withSnapshot {          │ START TRANSACTION;               │
│   val c = count.value            │   SELECT count, doubled          │
│   val d = doubled.value          │     FROM counter WHERE id=1;     │
│   assert(d == c * 2)             │   -- d == c*2 is guaranteed      │
│ }                                │ COMMIT;                          │
│                                  │                                  │
│ // 충돌                          │ -- 충돌                          │
│ try { snap.apply() }             │ -- ERROR 1213: Deadlock          │
│ catch (e: SnapshotApply...)      │ -- → auto rollback               │
│                                  │ -- → application retries         │
└──────────────────────────────────┴──────────────────────────────────┘
```

**각 줄의 의미가 1:1로 대응한다.** 이게 동형성의 코드 증명이다.

---

## 📊 측정/비교

### Compose ↔ InnoDB 대응표

| 개념 | Compose | InnoDB MySQL |
|---|---|---|
| 상태 단위 | `MutableState<T>` | row |
| 파생 | `derivedStateOf { ... }` | `GENERATED ALWAYS AS (...) VIRTUAL` |
| 다중 버전 | StateRecord linked list | undo log + row header trx_id |
| 트랜잭션 시작 | `Snapshot.takeMutableSnapshot()` | `START TRANSACTION` |
| 트랜잭션 종료 | `snapshot.apply()` | `COMMIT` |
| 트랜잭션 폐기 | `snapshot.dispose()` | `ROLLBACK` |
| 가시성 결정 | 스냅샷 ID 비교 | ReadView (활성 trx 목록) |
| 충돌 감지 | apply 시 modified set 검사 | row lock + deadlock detection |
| 충돌 결과 | `SnapshotApplyConflictException` | `ER_LOCK_DEADLOCK` 후 rollback |
| 격리 수준 | 항상 snapshot isolation | 설정 가능 (RR이 기본) |
| 읽기 동시성 | 다른 스냅샷과 비차단 | MVCC 비차단 |
| 쓰기 동시성 | 같은 record 충돌 시 둘 중 하나 실패 | row lock 또는 deadlock |

### 결과 매트릭스

| 시나리오 | Compose | InnoDB |
|---|---|---|
| 단일 변경 일관성 | ✅ | ✅ |
| 트랜잭션 원자성 | ✅ | ✅ |
| 중간 상태 은닉 | ✅ | ✅ |
| 동시 변경 → 충돌 감지 | ✅ (예외) | ✅ (deadlock) |
| 충돌 후 재시도 책임 | 호출자 | 애플리케이션 |
| 읽기-쓰기 비차단 | ✅ | ✅ |

**모든 칸이 일치한다.** 같은 시스템이라 봐도 무리가 없다.

---

## 🤔 트레이드오프

### 어디까지 같은가

✅ 추상 모델: 100% 일치
✅ 트랜잭션 API: 1:1 대응
✅ 충돌 정책: 같은 자리
✅ 읽기 비차단: 같은 메커니즘 (다중 버전)

### 어디서 다른가

❌ **지속성(Durability)**: InnoDB는 디스크/WAL/체크포인트로 *crash 후에도* 트랜잭션 보존. Compose는 프로세스 종료와 함께 소실.
❌ **분산**: InnoDB는 replication/cluster까지 일반화. Compose는 단일 프로세스.
❌ **격리 수준 선택**: InnoDB는 READ UNCOMMITTED / READ COMMITTED / REPEATABLE READ / SERIALIZABLE 선택 가능. Compose는 항상 snapshot isolation.
❌ **참여 비용**: SQL은 *언어*다. 옵저버가 같은 트랜잭션에 참여하려면 명시적 연결과 구문 필요. Compose는 *프로세스 내 함수 호출*.

### 같은 모델, 다른 비용

이 둘이 같은 *모델*인데 비용이 다른 이유:

- DB는 *프로세스 경계*, *네트워크*, *디스크*를 가로지른다 → 트랜잭션 비용 높음
- UI는 *같은 프로세스, 같은 메모리* → 거의 무료

그래서 Compose에서는 *모든 변경을 트랜잭션으로* 감싸는 게 자연스럽고, DB에서는 *짧고 명시적인 트랜잭션*을 권장. 모델의 차이가 아니라 *물리적 비용의 차이*다.

### "DB를 UI에 이식"의 의미

06번 문서에서 우리는 *작은 라이브러리에 MVCC를 구현*한다. 그게 가능한 이유:

- DB의 *모델*은 UI 비용으로 충분히 감당 가능
- *지속성·분산을 빼면* 매우 가벼움
- 사실 Compose가 이미 그렇게 하고 있다 — Compose는 *지속성 없는 In-Memory DB*에 가깝다

이 사실이 *UI 프레임워크의 미래*를 시사한다.

---

## 📌 핵심 정리

- Compose Snapshot과 InnoDB MVCC는 **같은 시스템의 두 인스턴스**
- 상태 / 파생 / 트랜잭션 / 일관성 / 충돌의 모든 칸이 1:1로 대응
- 코드 모양도 *나란히 놓고 비교 가능*할 만큼 닮음
- 차이는 *추상*이 아니라 *물리적 비용*(지속성, 분산, 프로세스 경계)
- 이 닮음이 *우연이 아니라 구조적*임이 동형성의 본질
- 06번에서 *이 모델을 UI 라이브러리에 이식*하는 게 자연스러워진다

> **다음 문서 예고:** `05-code-structure-compare.md` — 5구현(Solid·Compose·SwiftUI·React·MySQL)을 한 페이지에 한꺼번에 놓는다. 표 하나로 *모든 닮음과 차이*를 본다.

---

## 🤔 생각해볼 문제

### 문제 1

InnoDB는 *READ COMMITTED*도 지원한다. 이 격리 수준에서 우리 과제(count + doubled)를 풀면 어떤 일이 벌어지는가? 그게 *어떤 UI 시스템의 동작*과 닮았는가?

<details>
<summary>💡 해설</summary>

- READ COMMITTED: 매 SELECT마다 *새 ReadView*. 같은 트랜잭션 안에서도 다른 SELECT가 다른 commit된 값을 볼 수 있다 (non-repeatable read).
- 그러나 **각 SELECT 내부의 한 row**는 일관 — `SELECT count, doubled FROM counter WHERE id=1`은 항상 `doubled == count * 2`.
- 즉 *single statement consistency*는 있지만 *transaction consistency*는 없음.
- 이게 **React + 외부 스토어의 기본 동작**과 닮았다. 매 렌더가 새 snapshot을 잡지만, *같은 렌더 안에서는 일관*. 두 렌더 사이에는 다를 수 있음.
- Solid의 `batch` 바깥도 비슷 — 매 효과 실행이 *새 시점*.
- 결론: 격리 수준은 *UI에도 존재하지만 명시적이지 않은* 결정. DB는 그걸 *언어 차원에서 선택*하게 해준다.

</details>

### 문제 2

MySQL의 `GENERATED ALWAYS AS (...) VIRTUAL` vs `STORED`의 차이는 무엇이고, 이게 Compose의 `derivedStateOf` vs *수동으로 캐싱한 derived*와 어떻게 대응하는가?

<details>
<summary>💡 해설</summary>

- `VIRTUAL`: 저장 안 함, 매 SELECT마다 계산. *Lazy*. Compose `derivedStateOf`는 lazy + 캐시 무효화 추적.
- `STORED`: 저장함, INSERT/UPDATE 시 계산. *Eager*. Compose에서 수동으로 `count` 변경 시 `doubled` 변수도 같이 업데이트하는 패턴.
- VIRTUAL의 장점: 디스크 절약, count만 바뀌면 update 비용 작음. 단점: SELECT마다 계산.
- STORED의 장점: SELECT 빠름, 인덱스 가능. 단점: count 바뀌면 doubled도 다시 써야 함.
- 이게 *push vs pull*의 DB 버전. Compose `derivedStateOf`는 *pull + 캐시 무효화*로 둘의 중간을 노린다.
- Solid `createMemo`는 *pull + 캐시 + 동기 갱신*이라 약간 더 eager 쪽.
- 결론: 모든 derived 시스템이 *언제 계산할 것인가*라는 같은 결정을 한다. 이름이 다를 뿐.

</details>

### 문제 3

DB에서 *옵저버*는 어떻게 모델링되는가? "count가 바뀌면 알림 받기"를 SQL로 어떻게 푸는가? 그게 UI의 `effect`와 어떻게 다른가?

<details>
<summary>💡 해설</summary>

- 정통 SQL에 *반응성*은 없다. 옵저버는 *폴링*(주기적 SELECT) 또는 *트리거*로 구현.
- 현대적 접근:
  - **트리거**: 행 변경 시 다른 테이블/큐에 INSERT. 일종의 *effect*. 하지만 같은 트랜잭션 안에서만 동작.
  - **LISTEN/NOTIFY** (Postgres): 트랜잭션 COMMIT 후 알림 메시지. 클라이언트가 구독. *진짜 옵저버 패턴*.
  - **Change Data Capture (CDC)** (binlog 기반): 트랜잭션 로그를 외부에서 읽어 알림. Kafka 등으로 펌프.
  - **Materialized View + refresh**: 파생 결과를 미리 저장, 주기적으로 갱신. *Compose의 캐싱과 닮음*.
- UI effect와의 차이:
  - UI: *같은 프로세스의 함수*가 즉시 실행됨
  - DB: *다른 프로세스*가 알림을 받아야 함 → 비동기, 추가 인프라
- 그래서 *반응형 DB* (Materialize, RisingWave, Differential Dataflow)가 떠오르는 영역. 이들은 *Compose 같은 derived 추적을 DB 레벨에 직접* 구현.
- 결론: 옵저버는 *UI에서 자연스럽고 DB에서 비싸다*. 그래서 *반응성 시스템의 미래는 DB+UI 사이*에 있다.

</details>

---

<div align="center">

**[⬅️ 이전: SwiftUI & React](./03-swiftui-and-react.md)** | **[다음: 코드/구조 비교 ➡️](./05-code-structure-compare.md)**

</div>
