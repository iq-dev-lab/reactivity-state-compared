# 01. 스냅샷 아이디어 — "변경 중에도 일관된 한 버전을 본다"

> **★ Chapter 4: 스냅샷 — UI와 DB의 동형성 — 1/7**
> *이 챕터는 이 레포 전체의 하이라이트이자 Lab 전체의 지적 정점이다.*

## 🎯 핵심 질문

1. "누군가가 읽는 동안 누군가가 쓴다" — 이 한 문장이 UI·DB·분산 시스템에서 *왜 동시에* 발생하는가?
2. 직관적 해법인 **락(lock)** 이 거의 모든 시스템에서 결국 *버려진* 이유는 무엇인가?
3. **다중 버전(multi-versioning)** 이라는 해법은 왜 1970년대 DB와 2019년 Compose에서 *독립적으로* 도달한 결론인가?
4. "스냅샷"이라는 단어가 UI와 DB에서 *문자 그대로 같은 약속*을 의미하는 이유는 무엇인가?
5. 이 한 아이디어가 *어떻게* 한 챕터 전체(이 7개 문서)를 지탱하는가?

---

## 🔍 왜 이게 존재하는가

### 같은 문제, 두 무대

세상의 거의 모든 *상태 시스템* 은 다음 한 문장으로 무너진다.

> **누군가가 읽는 동안, 누군가가 쓴다.**

이 문장은 UI 프레임워크에서도, 데이터베이스에서도, 분산 캐시에서도 정확히 같은 모양으로 나타난다.

**UI 무대:**
- 컴포저(composer) 스레드가 화면을 그리기 위해 100개의 `MutableState`를 읽는 중.
- 동시에 백그라운드 코루틴이 그중 3개를 업데이트한다.
- 만약 컴포저가 *중간에* 새 값을 보면? 화면 절반은 옛 데이터, 절반은 새 데이터 — UI 깨짐.

**DB 무대:**
- 트랜잭션 T1이 `SELECT * FROM orders WHERE user_id = 42` 를 1만 행 읽는 중.
- 동시에 트랜잭션 T2가 그중 100행을 `UPDATE` 한다.
- 만약 T1이 중간에 새 값을 보면? 집계 결과 = 옛 데이터 + 새 데이터 — 회계 불일치.

두 무대는 *전혀 다른 영역* 처럼 보이지만, 문제의 **수학적 구조** 가 동일하다.

```
   읽기 R = R(t₀, t₁) : 시간 구간 [t₀, t₁] 동안 상태를 본다
   쓰기 W = W(τ)     : 시간 τ 에 상태를 바꾼다

   t₀ < τ < t₁ 일 때:
   ─────────────────────────────────────
    R 는 (t₀ 시점의 상태) 를 봐야 하나?
    R 는 (τ 이후의 상태) 를 봐야 하나?
    R 는 *반반 섞인* 상태를 봐야 하나? ← 절대 금지
   ─────────────────────────────────────
```

세 번째 선택지("반반")는 항상 *금지* 다. UI에서는 시각적 깨짐(visual tearing), DB에서는 비일관 읽기(inconsistent read)다. 둘 다 같은 이름을 갖는다 — **torn read**.

---

### 직관적 해법: 락(Lock)

가장 먼저 떠오르는 해법은 **블로킹(blocking)** 이다.

- DB의 옛 해법: `SELECT ... LOCK IN SHARE MODE` — T1이 읽는 동안 T2의 쓰기를 막는다.
- UI의 옛 해법: synchronized renderer — 렌더 스레드가 그리는 동안 다른 스레드의 상태 변경을 막는다.

이 해법은 *옳다* . 일관성은 보장된다. 하지만 *느리다* .

**락의 비용:**

| 문제 | 결과 |
|---|---|
| 읽기가 쓰기를 막는다 | 한 화면을 그리는 동안 사용자 입력 처리가 멈춤 |
| 쓰기가 읽기를 막는다 | 백그라운드 동기화 1초 → 화면 1초 프리즈 |
| 다중 락 보유 | 데드락(deadlock) 가능 |
| 락 경합 증가 | 동시성이 올라갈수록 성능이 *떨어진다* |

UI에서는 60fps(16ms per frame) 안에 처리해야 하는데, 락이 잡힌 16ms = 한 프레임 드랍. DB에서는 OLTP 워크로드(초당 만 단위 트랜잭션)에서 락 경합이 곧 throughput 붕괴를 의미한다.

> 결국 양쪽 무대 모두에서 *블로킹은 답이 아니다* 라는 결론에 도달한다.

---

### 똑똑한 해법: 다중 버전(Multi-Versioning)

블로킹 대신, *데이터의 여러 버전을 동시에 보관* 하는 방법을 떠올린다.

> **"읽는 사람은 자기가 시작했을 때의 버전을 본다.**
> **쓰는 사람은 새 버전을 만든다.**
> **둘은 서로를 막지 않는다."**

이 한 줄이 *스냅샷 아이디어* 의 본질이다. 그리고 이 아이디어는 양쪽 무대에서 *독립적으로* , 그리고 *수십 년의 시차를 두고* 발견되었다.

| 발견 시점 | 시스템 | 이름 |
|---|---|---|
| **1981** | InnoDB(원형) / System R 후속 | **MVCC** (Multi-Version Concurrency Control) |
| **1987** | PostgreSQL의 전신 POSTGRES | 다중 버전 저장소 |
| **2003** | Oracle | Read Consistency (MVCC 변형) |
| **2019** | Jetpack Compose | **Snapshot State** |
| **2019** | SwiftUI AttributeGraph | Transaction-based update |

DB 진영은 1980년대에 답을 찾았고, UI 진영은 2010년대에 *같은 답에 다시 도달했다* . 이게 우연이 아닌 이유 — *같은 문제* 였기 때문이다.

---

## 😱 잘못된 이해 (Before)

### 오해 1. "UI 스냅샷은 단지 메모리 이미지를 복사한 것"

많은 UI 개발자는 "스냅샷"이라는 단어를 *전체 상태의 깊은 복사(deep copy)* 처럼 이해한다. 1만 개 `State`를 가진 화면에서 매 프레임 1만 개를 복사한다고 생각하면, "그건 너무 느리지 않나?" 라는 정당한 의문이 생긴다.

실제 구현은 그렇지 않다. **불변 버전 체인(immutable version chain)** 으로 변경된 필드의 *새 레코드만* 추가한다. 1만 개 중 3개가 바뀌면, 새 레코드는 3개뿐이다. (Compose의 `StateRecord`, InnoDB의 Undo Log가 정확히 이 구조다.)

### 오해 2. "DB MVCC는 DB만의 트릭이다"

"MVCC는 InnoDB나 PostgreSQL 같은 DB 엔진의 *내부 최적화* 일 뿐, 애플리케이션 개발과는 무관하다"고 보는 시각. 그래서 MVCC를 *백엔드 개발자가 외워야 할 잡지식* 정도로 취급한다.

이 챕터 전체가 그 시각을 무너뜨린다 — **Compose Snapshot이 곧 MVCC** 다. Android UI 개발자가 매일 쓰는 `mutableStateOf` 안에 InnoDB와 *같은 메커니즘* 이 들어 있다.

### 오해 3. "스냅샷이면 무한히 메모리가 늘어나지 않나"

다중 버전을 보관한다 = 메모리가 증식한다 = 결국 OOM. 이렇게 추론하기 쉽다.

핵심은 **가비지 컬렉션(GC) / 퍼지(purge)** 다. 더 이상 어떤 활성 스냅샷/트랜잭션도 *이전 버전* 을 참조하지 않으면, 그 버전은 회수된다. Compose의 `Snapshot.openSnapshotCount`, InnoDB의 `purge thread` 가 정확히 그 역할을 한다. 양쪽 모두 *활성 스냅샷의 최소 버전* 까지만 살아남는다.

---

## ✨ 올바른 이해 (After)

### 한 문장으로

> **스냅샷이란 "이 시점 이전의 상태를, 이 시점 이후의 변경에 영향받지 않고, 끝까지 일관되게 보겠다"는 *시간 좌표에 대한 약속* 이다.**

이 약속은 UI 프레임워크에서도, DB 트랜잭션에서도 *문자 그대로 같은 약속* 이다.

### 한 표로

| 항목 | UI 스냅샷 (Compose) | DB 스냅샷 (InnoDB) |
|---|---|---|
| **격리 단위** | `Snapshot` (보통 컴포지션 1회) | `Transaction` (보통 BEGIN~COMMIT) |
| **시간 좌표** | 스냅샷 생성 시각 | `read view` 생성 시각 |
| **약속 대상** | 한 composition pass | 한 transaction |
| **보이는 것** | 그 시각의 모든 `State` 값 | 그 시각에 commit된 모든 행 |
| **안 보이는 것** | 그 이후의 변경 | 그 이후의 다른 트랜잭션 commit |
| **충돌 감지** | `apply()` 시점 | `COMMIT` 시점 (혹은 락) |

이 표가 이 챕터(02–07) 전체의 골격이다.

---

## 🔬 내부 동작 원리 — 추상 구조

### 4가지 핵심 연산

스냅샷 시스템은 어디서 구현되든 4가지 연산을 가진다.

```
   1. OPEN   — 새 스냅샷/트랜잭션을 연다 (시간 좌표 t₀ 고정)
   2. READ   — t₀ 시점의 일관된 값을 읽는다
   3. WRITE  — 격리된 로컬 변경 (다른 스냅샷엔 안 보임)
   4. APPLY  — 변경을 전역에 반영 (= COMMIT)
              ↳ 충돌 시 실패 → 재시도 or 예외
```

이걸 두 무대로 번역하면:

**Compose Snapshot:**
```kotlin
val snap = Snapshot.takeMutableSnapshot()  // 1. OPEN
snap.enter {
    val n = counter.value                  // 2. READ
    counter.value = n + 1                  // 3. WRITE (격리)
}
snap.apply()                               // 4. APPLY (전역 반영)
```

**InnoDB MVCC:**
```sql
START TRANSACTION;                         -- 1. OPEN
SELECT value FROM counter WHERE id = 1;    -- 2. READ
UPDATE counter SET value = value + 1       -- 3. WRITE (격리)
       WHERE id = 1;
COMMIT;                                    -- 4. APPLY
```

*같은 구조* 다. 우연이 아니다. 이게 이 챕터의 핵심 주장이다.

---

### 다중 버전 체인의 구조

UI든 DB든, "여러 버전을 보관" 한다고 했을 때 실제 자료구조는 **연결 리스트(linked list)** 다.

```
   현재 (전역 가시)
        │
        ▼
   ┌─────────┐    ┌─────────┐    ┌─────────┐
   │ V₃      │───▶│ V₂      │───▶│ V₁      │  (오래된 → 더 오래된)
   │ value=7 │    │ value=5 │    │ value=3 │
   │ txn=103 │    │ txn=100 │    │ txn=95  │
   └─────────┘    └─────────┘    └─────────┘
        ▲             ▲             ▲
        │             │             │
   active txn=104  active txn=102 active txn=97
   (V₃ 봄)         (V₂ 봄)        (V₁ 봄)
```

각 활성 트랜잭션/스냅샷은 자기의 시간 좌표에 *맞는* 버전을 찾아 따라간다. 가장 오래된 활성 트랜잭션이 끝나면, 그 아래 버전은 *purge* 대상이 된다.

이 그림은 [`05-isomorphism-proof.md`](./05-isomorphism-proof.md) 에서 UI와 DB 양쪽으로 *한 다이어그램에* 합쳐진다.

---

## 💻 실험으로 확인하기

본격적인 코드는 02–04에서, 동형성 증명은 05에서. 여기서는 *동기 부여* 만.

### "락이 답이 아니다" 를 체감하기

**Compose에서 락만 쓰면 어떻게 되는가:**
```kotlin
// 안티 패턴 — 절대 이렇게 쓰지 말 것
val lock = Mutex()
@Composable
fun Counter() {
    // 컴포저가 lock을 잡고 렌더 → 다른 스레드 setState 대기
    val value = runBlocking { lock.withLock { state.value } }
    Text("$value")
}
```
결과: 60fps 절대 불가능. ANR(Application Not Responding).

**MySQL에서 락만 쓰면 어떻게 되는가:**
```sql
-- 안티 패턴
SET SESSION TRANSACTION ISOLATION LEVEL SERIALIZABLE;
START TRANSACTION;
SELECT SUM(amount) FROM orders;  -- 1만 행 — 그동안 모든 UPDATE 블록
-- ... 10초 후 ...
COMMIT;
```
결과: 10초 동안 OLTP 전체 정지. throughput → 0.

**다중 버전이 답인 이유:**
- Compose: `mutableStateOf` 는 자동으로 다중 버전을 만든다. 사용자가 신경 쓸 필요 없음.
- InnoDB: 기본 isolation level인 `REPEATABLE READ` 가 자동으로 다중 버전을 쓴다.

*양쪽 모두에서, 다중 버전이 default다.* 이게 답이다.

---

## 📊 측정/비교

| 항목 | 락 (블로킹) | 다중 버전 (스냅샷) |
|---|---|---|
| 읽기-쓰기 동시성 | ✗ (한쪽이 대기) | ✓ (서로 안 막음) |
| 데드락 위험 | 높음 | 낮음 (충돌만 발생) |
| 메모리 비용 | 낮음 | 높음 (버전 체인) |
| 충돌 처리 시점 | 락 획득 시 | apply / commit 시 |
| 일관성 보장 | 강함 (직렬화 가능) | 강함 (스냅샷 격리) |
| UI 적용 사례 | 옛 안드로이드 View(메인 스레드 락) | Compose, SwiftUI |
| DB 적용 사례 | 옛 isolation level (Serializable + 2PL) | InnoDB, PostgreSQL, Oracle |

---

## 🤔 트레이드오프

### 다중 버전의 비용

- **메모리:** 버전 체인을 유지해야 함. 활성 트랜잭션이 길어지면 *purge가 막혀* 메모리 폭발 가능 (PostgreSQL의 유명한 "long-running transaction" 문제, InnoDB의 `history list length` 경고).
- **충돌 가능성:** 락이 없으니 *충돌이 늦게 감지* 됨. apply/commit 시점에야 충돌을 알 수 있고, 그러면 처음부터 다시 해야 함 (optimistic concurrency).
- **GC 복잡성:** 누가 어느 버전을 더 이상 안 보는지 추적해야 함.

### 그래도 다중 버전을 쓰는 이유

- **읽기가 절대로 안 막힌다.** UI 렌더, DB 분석 쿼리 모두 이게 *생존 조건* 이다.
- **충돌은 *드물다* 고 베팅한다.** 대부분의 트랜잭션은 서로 다른 행을, 대부분의 스냅샷은 서로 다른 State를 만진다. 충돌이 흔하면 다른 모델이 필요하지만(예: pessimistic locking), 그렇지 않으면 optimistic이 압도적으로 빠르다.

---

## 📌 핵심 정리

- "누군가가 읽는 동안 누군가가 쓴다" 는 UI와 DB가 공유하는 *근본 문제* 다.
- 직관적 해법 = 락(블로킹). 빠르지만 *느리다* . 결국 양쪽 모두 버렸다.
- 똑똑한 해법 = **다중 버전 + 충돌 감지** . InnoDB가 1980년대, Compose가 2019년에 *독립적으로* 도달.
- 다중 버전 시스템은 4연산(OPEN/READ/WRITE/APPLY)을 공유한다 — 이게 *동형성* 의 뼈대.
- 이 챕터 이후 6개 문서는 이 한 아이디어의 *증명* 이다.

### 다음 문서 예고

다음 문서 [`02-compose-snapshot.md`](./02-compose-snapshot.md) 에서는 Compose의 `Snapshot` API를 코드로 파헤친다. `takeMutableSnapshot()`, `apply()`, `SnapshotApplyConflictException` 가 어떻게 위의 4연산을 구현하는지 본다. 이게 03(SwiftUI)·04(MVCC)·05(동형성 증명)로 가는 첫 발판이다.

---

## 🤔 생각해볼 문제

1. **현실 시나리오:** Android 앱에서 사용자가 "구매" 버튼을 누르면 (a) 화면에 즉시 로딩 표시, (b) 서버에 결제 요청, (c) 응답 후 화면 갱신을 한다. 이 동안 사용자가 화면을 스크롤한다. *Compose Snapshot 없이* 락만으로 구현하면 어떤 일이 생기는가? 다중 버전이 어떤 식으로 이를 해결하는가?

2. **DB로 평행이동:** 위 시나리오를 DB로 옮긴다 — "결제 트랜잭션이 진행 중인데, 다른 트랜잭션이 사용자 잔액을 읽는다." InnoDB의 `REPEATABLE READ` 가 이를 어떻게 처리하는가? Compose의 `takeSnapshot()` 과 *어느 부분이 정확히 대응* 되는가?

3. **반례 탐색:** 다중 버전이 *답이 아닌* 경우는? (힌트: 충돌이 매우 잦거나, 메모리가 극도로 제한되거나, 강한 직렬화 가능성 — strict serializability — 가 필요한 경우.) UI와 DB 각각에서 그런 경우의 예를 생각해보라.

> 💡 **해설**
>
> **1.** 락 기반이면 결제 요청(I/O) 동안 메인 스레드가 락을 잡고 있다 → 스크롤이 멈춘다 → ANR. 다중 버전이면 결제 트랜잭션은 자기 스냅샷 안에서 진행, 동시에 사용자 입력은 *현재 스냅샷* 에서 처리. 둘이 서로를 막지 않는다.
>
> **2.** InnoDB는 결제 트랜잭션 시작 시점의 `read view` 를 고정해, *그 시점에 commit된 버전* 만 본다. 다른 트랜잭션이 잔액을 읽으면 *자기 read view 시점* 의 잔액을 본다. Compose의 `takeSnapshot()` 도 정확히 같다 — 그 시점 이후의 변경은 그 스냅샷에 안 보인다. 양쪽 모두 *시간 좌표를 박제* 하는 행위.
>
> **3.** 다중 버전이 답이 아닌 경우: (a) 은행 계좌 이체처럼 *강한 직렬화* 가 필요하면 SERIALIZABLE이나 명시적 락이 필요. (b) IoT 기기처럼 메모리가 KB 단위면 버전 체인 비용이 부담. (c) 실시간 경매처럼 *충돌이 거의 항상 발생* 하면 optimistic 모델은 끝없는 재시도로 무너진다. 이때는 pessimistic locking 또는 큐 기반 직렬화가 답이다.

---

<div align="center">

**[⬅️ 이전 챕터](../derived-state-and-consistency/05-bridge-to-db.md)** | **[다음: Compose Snapshot State ➡️](./02-compose-snapshot.md)**

</div>
