# 06. 충돌 해결 — Snapshot Apply ≅ MVCC Write Conflict

> **★ Chapter 4: 스냅샷 — UI와 DB의 동형성 — 6/7**

## 🎯 핵심 질문

1. `SnapshotApplyConflictException` 과 InnoDB의 deadlock / write-write conflict는 *왜 같은 종류의 사건* 인가?
2. 두 시스템 모두 충돌이 *발생할 수 있다* 는 사실은 *낙관적 동시성 제어(OCC)* 의 본질적 한계인가, 아니면 우연한 일치인가?
3. 충돌이 일어났을 때 해결 전략은 — *retry, manual merge, last-write-wins, abort* — 무엇이고 어떻게 선택하는가?
4. Compose의 `MergeConflictException` (specifically `mergePolicy` 가 있을 때)과 DB의 *application-level merge* (예: counter += 1을 atomic하게)가 *어떻게* 같은 발상인가?
5. 충돌이 흔할 때 — *Pessimistic Locking* 으로 돌아가는 게 답인가, 더 영리한 *CRDT 같은 머지* 가 답인가?

---

## 🔍 왜 이게 존재하는가

### 다중 버전의 그림자

01–05에서 우리는 다중 버전 (스냅샷/MVCC) 가 락 기반 모델보다 우월한 이유를 봤다. 하지만 모든 트레이드오프에는 *대가* 가 있다 — 다중 버전의 대가가 *지연된 충돌 감지* 다.

락 기반: 충돌 가능성 = *즉시* 대기/실패. 충돌은 *없음* (대신 데드락 가능).
다중 버전: 충돌 가능성 = *그대로 진행* . 충돌은 *나중에* (apply / commit 시) 감지.

이 "나중에 감지된 충돌" 을 어떻게 처리하느냐가 *낙관적 동시성 제어(Optimistic Concurrency Control, OCC)* 의 핵심이다. Compose와 InnoDB 모두 OCC의 한 형태를 채택했고, *그래서* 충돌 처리 메커니즘도 동형이다.

---

## 😱 잘못된 이해 (Before)

### 오해 1. "MVCC면 충돌이 없는 거 아닌가?"

"읽기-쓰기는 안 막힌다" 와 "쓰기-쓰기는 충돌 없다" 를 혼동한다.

MVCC가 막는 건 *읽기-쓰기 블로킹* 이다. *쓰기-쓰기* 는 여전히 충돌 가능. 두 트랜잭션이 *같은 행을 동시에* 변경하면 어떤 형태로든 *둘 중 하나는 실패* 해야 한다 — 그게 directly conflict exception이든, lost update이든, deadlock이든.

### 오해 2. "그래서 항상 retry하면 되나?"

`catch (SnapshotApplyConflictException) { retry() }` 한 줄로 해결된다고 생각하기 쉽다.

하지만:
- 두 워커가 *계속* 같은 state를 만지면 retry는 *무한 반복* 한다 (livelock).
- retry 비용이 크면 (예: 무거운 비즈니스 로직) 충돌율이 올라갈수록 *throughput이 붕괴* .
- *논리적 정합성* 을 깨는 retry도 있다 (예: idempotent 하지 않은 작업).

retry는 *기본 도구* 일 뿐, 만능 답이 아니다.

### 오해 3. "충돌 처리는 DB의 문제, UI에선 잘 안 일어난다"

옛 안드로이드 View 시대에는 UI 변경이 *메인 스레드 직렬* 이라 충돌이 없었다. Compose에서도 *대부분의 변경* 은 메인 스레드라 충돌이 드물다.

하지만 Compose는 *백그라운드 코루틴* 에서 State 변경을 *허용* 한다. ViewModel + Flow + StateFlow의 조합에서 *백그라운드 스레드가 State.value를 set* 하는 일이 흔하다. 이 순간 *바로 그 멀티스레드 충돌* 가능성이 열린다. 안드로이드 개발자들이 *겪고도 모르는* 이슈일 가능성이 높다.

---

## ✨ 올바른 이해 (After)

### 한 문장으로

> **Compose의 `apply()` 실패와 InnoDB의 write conflict는 *같은 OCC 메커니즘의 동일한 분기점* 이며, 해결 전략도 — retry, manual merge, last-write-wins, abort — *같은 4가지* 다.**

### 충돌 해결 전략 4가지 (양쪽 공통)

| 전략 | Compose 예 | InnoDB 예 | 적합한 경우 |
|---|---|---|---|
| **Retry** | `apply()` 실패 → 다시 takeMutableSnapshot | deadlock → 재시도 | 충돌 드물고 작업 가벼움 |
| **Manual merge** | `mergePolicy` 로 mutableState 정의 | application-side merge (counter += 1 atomic) | 의미적으로 mergeable |
| **Last-write-wins** | 그냥 덮어쓰기 (다음 setState가 이김) | UPSERT 또는 force update | 일관성 < 가용성 |
| **Abort + 사용자에게** | 예외 표시, 사용자가 결정 | 트랜잭션 실패 → 클라이언트에 보고 | 인적 판단 필요한 영역 |

---

## 🔬 내부 동작 원리

### 1. 충돌 감지 알고리즘

**Compose:**
```kotlin
// apply()의 핵심 (단순화)
fun apply(snap: MutableSnapshot): Result {
    val modified = snap.modified  // 이 스냅샷이 변경한 모든 State 집합
    for (state in modified) {
        val current = state.firstRecord  // 글로벌의 현재 head
        val mySnapStart = snap.startRecord(state)  // 내가 시작할 때 본 head

        if (current != mySnapStart) {
            // 다른 누군가가 이 사이에 apply 함 → 충돌
            return Failure(state, current, mySnapStart)
        }
    }
    // 모두 통과 → 글로벌 head를 내 새 record로 교체
    for (state in modified) state.firstRecord = snap.record(state)
    return Success
}
```

**InnoDB (개념적):**
```sql
-- 단순화: COMMIT의 핵심 로직
COMMIT:
  for each row in writeSet:
    if row.DB_TRX_ID != my_view.expected_DB_TRX_ID:
       -- 다른 트랜잭션이 commit함
       conflict_detected()
    -- (실제 InnoDB는 락 기반이라 이 시점엔 이미 락 보유 → 이 경로는 SI 모드)
  if any conflict: ROLLBACK
  else:           apply
```

알고리즘 *구조* 가 같다 — *내가 시작했을 때 본 head와 지금 head가 같은가* 를 확인.

### 2. 충돌의 *결과* 도 같다

```
   Two writers W1, W2 on cell C
   ─────────────────────────────────
   W1 starts (sees C = v₀)
   W2 starts (sees C = v₀)
   W1 writes C = v₁ (locally)
   W2 writes C = v₂ (locally)
   W1 apply/COMMIT → success, C = v₁
   W2 apply/COMMIT → conflict
                     ↳ W2의 v₂ 변경은 *증발* (롤백)
                     ↳ 사용자(애플리케이션)에게 결정 요청
```

이 모양은 Compose에서나 InnoDB에서나 *문자 그대로 동일* . 코드를 보면.

#### Compose 충돌 재현
```kotlin
val cell = mutableStateOf(0)

val w1 = Snapshot.takeMutableSnapshot()
val w2 = Snapshot.takeMutableSnapshot()

w1.enter { cell.value = 1 }
w2.enter { cell.value = 2 }

val r1 = w1.apply()  // SnapshotApplyResult.Success
val r2 = w2.apply()  // SnapshotApplyResult.Failure

println(cell.value)  // 1 (W1이 이김, W2의 2는 사라짐)
```

#### InnoDB 충돌 재현 (Snapshot Isolation 시뮬레이션)
```sql
-- Session 1
SET SESSION TRANSACTION ISOLATION LEVEL REPEATABLE READ;
START TRANSACTION;
UPDATE cell SET value = 1 WHERE id = 1;

-- Session 2
SET SESSION TRANSACTION ISOLATION LEVEL REPEATABLE READ;
START TRANSACTION;
UPDATE cell SET value = 2 WHERE id = 1;
-- ↳ InnoDB는 락 기반이므로 Session 1 끝까지 대기

-- Session 1
COMMIT;

-- Session 2 (락 해제 후)
COMMIT;  -- 그대로 commit되어 *lost update* 발생 (RR의 위험)

-- 또는 PostgreSQL의 *진짜* SI 모드에선:
ERROR: could not serialize access due to concurrent update
```

여기서 InnoDB의 *기본* RR은 락 기반이라 "둘이 동시 진행 후 충돌" 시나리오가 조금 다르게 펼쳐진다. 하지만 *결과 의미상* — 두 쓰기가 *그대로* 적용되지는 *못한다* . 동형의 핵심 약속은 깨지지 않는다.

### 3. Manual merge — 의미적 머지

가장 흥미로운 경우. 단순 retry가 *답이 아닌* 시나리오.

#### 예: 카운터 증가 (counter += 1)

W1, W2 모두 `counter += 1` 을 하려고 한다. 시작 시 0, 둘 다 끝나면 *2가 되어야* 한다. 그런데 last-write-wins이면 결과는 1 — 한 번의 증가가 사라짐.

**Compose의 mergePolicy:**
```kotlin
// counter 같은 monotonic state에 mergePolicy 적용
val counter = mutableStateOf(0, policy = object : SnapshotMutationPolicy<Int> {
    override fun equivalent(a: Int, b: Int) = a == b
    override fun merge(previous: Int, current: Int, applied: Int): Int? {
        // previous = W2가 시작할 때 본 값 (0)
        // current  = 글로벌의 현재 값 (1, W1이 apply 후)
        // applied  = W2가 만든 값 (1, 자기 안에선 0+1)
        // delta = applied - previous = 1
        // merged = current + delta = 2
        return current + (applied - previous)
    }
})
```

이걸로 무장하면 W2의 apply가 *충돌이 아니라 merge* 로 처리된다. 결과: 카운터 = 2. *진짜 의도* 가 보존됨.

**DB의 application-side equivalent:**
```sql
-- 단순한 SELECT-then-UPDATE는 lost update 위험
SELECT value FROM counter WHERE id = 1;  -- 0
UPDATE counter SET value = 1 WHERE id = 1;  -- W2가 0을 기억한 채 덮어씀

-- atomic increment를 쓰면 머지가 *DB 안에서* 일어남
UPDATE counter SET value = value + 1 WHERE id = 1;
-- ↳ 두 W가 동시 실행되어도 둘 다 +1 적용됨 (락이 행 단위로 직렬화)
```

또는 PostgreSQL의 `RETURNING` , Redis의 `INCR` , CRDT의 G-counter — 모두 *같은 발상* . *변경의 의미가 mergeable* 하면 충돌은 *수학적으로 해결* 된다.

이 발상이 *분산 시스템 / CRDT* 전체를 지탱한다 (다음 챕터에서.)

### 4. 최후 수단 — Pessimistic Locking으로 회귀

충돌이 매우 잦으면 (예: 실시간 경매의 *가장 인기 있는 한 상품* ), OCC는 *재시도의 폭풍* 으로 무너진다.

이때는 차라리 *명시적 직렬화* 로 돌아간다:
- DB: `SELECT ... FOR UPDATE` (행 락) , 또는 비즈니스 큐로 한 워커만 처리.
- UI: 백그라운드 작업을 *한 워커 큐* 로 직렬화. State 변경을 *한 곳* 에서만.

OCC vs Pessimistic의 선택은 *경합 확률(contention probability)* 에 달려 있다. 양쪽 도메인에서 같은 결정.

---

## 💻 실험으로 확인하기

### 실험 A: 충돌 → 재시도 패턴

```kotlin
val counter = mutableStateOf(0)

suspend fun increment() {
    var attempts = 0
    while (true) {
        val snap = Snapshot.takeMutableSnapshot()
        snap.enter { counter.value += 1 }
        val result = snap.apply()
        snap.dispose()
        when (result) {
            is SnapshotApplyResult.Success -> return
            is SnapshotApplyResult.Failure -> {
                attempts++
                if (attempts > 5) throw IllegalStateException("too contended")
                delay(2L.shl(attempts))  // exponential backoff
            }
        }
    }
}
```

같은 의미의 DB 코드:
```sql
-- 트랜잭션 + retry on deadlock (application-side loop)
DELIMITER //
CREATE PROCEDURE try_increment()
BEGIN
  DECLARE attempts INT DEFAULT 0;
  retry_loop: LOOP
    DECLARE EXIT HANDLER FOR SQLEXCEPTION BEGIN
      SET attempts = attempts + 1;
      IF attempts > 5 THEN RESIGNAL; END IF;
      DO SLEEP(POW(2, attempts) * 0.001);
      ITERATE retry_loop;
    END;
    START TRANSACTION;
      UPDATE counter SET value = value + 1 WHERE id = 1;
    COMMIT;
    LEAVE retry_loop;
  END LOOP;
END//
```

(실무에선 atomic UPDATE 한 줄로 끝나지만, *충돌 → retry 루프 자체의 모양* 을 보기 위한 예.)

### 실험 B: Manual merge로 lost update 회피

```kotlin
// G-counter 형태의 mergePolicy
val gCounter = mutableStateOf(0, policy = mergeableCounterPolicy())

// 두 워커가 동시에 += 1 해도 둘 다 살아남음
parallel {
    Snapshot.withMutableSnapshot { gCounter.value += 1 }
    Snapshot.withMutableSnapshot { gCounter.value += 1 }
}
println(gCounter.value)  // 2 (merge 정책이 살림)
```

같은 의미의 DB:
```sql
-- atomic increment는 *DB 안에서* merge
UPDATE counter SET value = value + 1 WHERE id = 1;
UPDATE counter SET value = value + 1 WHERE id = 1;
-- 결과: 2 (행 락이 직렬화)

-- 또는 분산 시스템에서 G-counter CRDT (Riak, Redis CRDB)
INCR mycounter   -- Redis
-- 노드 간 머지가 *math로* 보장됨
```

---

## 📊 측정/비교

| 항목 | Retry | Manual merge | Last-write-wins | Abort |
|---|---|---|---|---|
| 사용자 코드 복잡도 | 중 | 높음 | 낮음 | 중 (UX 설계 필요) |
| 의도 보존 | ✓ (재실행 시) | ✓ (정의된 의미로) | ✗ (한 쪽 사라짐) | ✓ (사람이 결정) |
| Livelock 위험 | 높음 | 없음 | 없음 | 없음 |
| 적합 시나리오 | 충돌 드묾 | 의미 mergeable | 가용성 > 정합성 | 인적 결정 영역 |
| Compose 예 | 단순 setState | `SnapshotMutationPolicy` | 그냥 `=` 덮어쓰기 | 사용자에게 다이얼로그 |
| DB 예 | retry on deadlock | atomic ops, CRDT | UPSERT | 트랜잭션 ABORT |

---

## 🤔 트레이드오프

### 같은 트레이드오프, 같은 그래프

충돌율 P, 재시도 비용 C, 작업당 시간 T 라고 하면:

- Retry: 평균 시간 ≈ T / (1 - P) + C × P × … (high contention에서 발산)
- Manual merge: 평균 시간 = T + ε (merge 비용), contention 무관
- LWW: 평균 시간 = T, *데이터 손실* 비용 발생
- Abort: 평균 시간 = T, *UX 비용* 발생

이 그래프는 *Compose와 InnoDB가 똑같이 그린다* . 동형은 *성능 트레이드오프* 까지 동형.

### 언제 무엇을 선택?

```
                  충돌이 잦은가?
                      │
            ┌─────────┴─────────┐
           아니오                예
            │                    │
       Retry (간단)         Manual merge 가능?
                                 │
                       ┌─────────┴─────────┐
                      예                  아니오
                       │                    │
                  CRDT / atomic ops    Pessimistic Lock
                                       (또는 큐 직렬화)
```

이 결정 트리는 *Compose와 InnoDB에 똑같이 적용* 된다.

---

## 📌 핵심 정리

- `SnapshotApplyConflictException` ≅ InnoDB write-write conflict (둘 다 OCC 충돌 분기).
- 충돌 해결 4가지 — Retry, Manual merge, LWW, Abort — 양쪽 도메인에서 동일.
- Compose의 `SnapshotMutationPolicy.merge` ≅ DB의 atomic increment / CRDT — *변경의 의미가 mergeable하면 충돌은 해소* .
- 충돌이 매우 잦으면 OCC를 버리고 *명시적 직렬화* 로 — 양쪽 동일한 선택.
- 동형은 *성능 트레이드오프* 까지도 동형이라는 강력한 시사.

### 다음 문서 예고

마지막 문서 [`07-side-by-side.md`](./07-side-by-side.md) 에서는 *이 챕터의 모든 발견을 한 페이지에 응축* 한다. UI 스냅샷과 DB MVCC를 *같은 다이어그램으로* — 이 레포의 대표 한 장. 그리고 다음 챕터(일관성 모델)로 가는 다리를 놓는다.

---

## 🤔 생각해볼 문제

1. **CRDT와의 만남:** Compose의 `SnapshotMutationPolicy.merge` 가 G-counter CRDT와 *수학적으로 같은 구조* 라면, *전체 분산 시스템* 의 일관성 모델이 Compose에서 그대로 구현될 수 있는가? Local-first 앱이 이런 식으로 만들어진다는 게 이론적으로 가능한가?

2. **인간이 결정하는 충돌:** Notion, Google Docs 같은 협업 도구는 *충돌이 발생할 때* OT/CRDT로 자동 머지하지만, *진짜 의미 충돌* (같은 문단을 두 사람이 완전히 다르게 씀)에는 인간 개입이 필요하다. UI에서 "Abort + 사용자에게" 전략이 *언제 필수* 인가?

3. **트레이드오프 사고:** 카운터처럼 mergeable 한 데이터와 "사용자 이름" 처럼 mergeable 하지 않은 데이터를 *같은 화면* 에서 다룰 때, 두 종류의 충돌 처리를 *어떻게 구분* 해서 적용할 것인가? Compose 코드 구조를 어떻게 짤 것인가?

> 💡 **해설**
>
> **1.** 이론적으로 가능. 실제로 Yjs, Automerge 같은 라이브러리가 *JavaScript의 reactive state* 위에서 CRDT를 제공한다. Compose에서 `mutableStateOf` 의 mergePolicy를 CRDT 라이브러리 (Automerge-Swift / Y-CRDT) 와 연결하면 *로컬 reactive UI + 자동 동기화* 가 가능. 한계: 데이터 모델 전체가 CRDT 친화적이어야 함 (텍스트, 카운터, 셋 잘됨 / 그래프 어려움). 그래서 *어디까지를 CRDT로* 하느냐가 설계의 핵심.
>
> **2.** 의미 충돌은 *데이터로 표현되지 않는 의도의 충돌* 이다. 자동 머지는 *데이터 차원* 의 충돌만 해결. 그래서 (a) 결제, 의료 기록, 법적 문서 등 *오류가 회복 불가능* 한 영역, (b) 동일 영역에 *상충하는 의도* 가 명백한 경우, (c) 비즈니스 규칙으로 명시된 영역 — *반드시* 사람에게 위임해야 함. UI는 그 의사 결정을 명확히 제시하는 *UX 패턴* (충돌 다이얼로그, 버전 비교 화면) 으로 책임을 사람에게.
>
> **3.** *데이터 모델 차원에서 분리* . 카운터는 `mutableStateOf(0, policy = mergeableCounterPolicy())` 로 자동 머지. 사용자 이름은 `mutableStateOf("", policy = throwOnConflictPolicy())` 로 충돌 시 예외 → UI 다이얼로그. 더 일반적으로 — *데이터 종류별 mergePolicy를 명시적으로 정의* 하고, *충돌 처리도 정책별로 분기* . 이렇게 *정책을 데이터에 첨부* 하는 패턴은 DB의 *컬럼별 conflict resolver* (예: PostgreSQL BDR, CockroachDB) 와 같은 구조.

---

<div align="center">

**[⬅️ 이전: ★ 동형성 증명](./05-isomorphism-proof.md)** | **[다음: 나란히 ➡️](./07-side-by-side.md)**

</div>
