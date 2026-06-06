# 07. 나란히 — UI 스냅샷 ≅ DB MVCC 한 페이지

> **★ Chapter 4: 스냅샷 — UI와 DB의 동형성 — 7/7**
>
> *이 한 페이지가 이 챕터의, 이 레포의 결론이다.*

## 🎯 핵심 질문

1. 지금까지 1~6에서 본 모든 매핑을 *한 페이지에 응축* 하면 어떤 그림이 되는가?
2. *시간축 다이어그램* 으로 양쪽 시스템을 나란히 그렸을 때, 어느 시각에서 두 다이어그램의 *완전 일치* 를 가장 명료히 보여줄 수 있는가?
3. "이 한 장이 이 레포의 메시지" 라고 한다면, 그 메시지를 한 문단으로 어떻게 표현하는가?
4. 이 챕터의 발견(스냅샷 isomorphism)이 *다음 챕터(일관성 모델)* 로 어떻게 이어지는가?
5. 더 나아가 — 이 시각을 가지면 *분산 시스템* 의 일관성 모델까지 어떻게 새로 보이는가?

---

## 🔍 왜 이게 존재하는가

### 한 챕터의 결론

01에서 우리는 *질문* 을 세웠다 — "변경 중에도 일관된 한 버전을 본다" 는 아이디어가 UI와 DB 양쪽에서 *독립적으로 도달한* 답인 이유.

02–04에서 *각 시스템의 메커니즘* 을 봤다 — Compose Snapshot, SwiftUI AttributeGraph, InnoDB MVCC.

05에서 *동형성* 을 형식적으로 증명했다 — 5단계로.

06에서 *충돌 처리* 의 동형까지 확인했다 — Retry, merge, LWW, abort.

이제 모든 것을 한 페이지에 응축할 차례다. 이 문서는 *새로운 내용* 보다는 *모든 발견의 통합 시각화* 가 목적이다.

---

## 😱 잘못된 이해 (Before)

### 오해 1. "결론은 알았으니 다이어그램은 안 봐도 된다"

문장으로 "Compose Snapshot ≅ InnoDB MVCC" 라고 외울 수는 있다. 하지만 *시각화 없이는* 그 동형이 *시간상에서 어떻게 펼쳐지는지* , *어디서 정확히 대응되는지* 가 머릿속에 박히지 않는다. 다이어그램은 *기억* 의 한 형태다.

### 오해 2. "이걸 알아도 다음 챕터로 갈 길이 안 보인다"

스냅샷 동형성은 한 *닫힌 발견* 처럼 보일 수 있다. 사실 이건 *시작점* 이다. UI의 *한 컴포지션 = REPEATABLE READ* 라는 발견은 그 자체로 격리 수준(isolation level)의 스펙트럼 위에 한 점일 뿐. 다음 챕터는 그 스펙트럼 전체를 본다.

### 오해 3. "UI와 DB의 일치가 *어디까지* 가능한지는 모르겠다"

이 챕터의 발견을 *분산 시스템* 으로 확장할 때 어디서 깨지는가 — 직관이 안 선다. 답: *시간 동기화가 깨지는 지점* 에서. 단일 머신 안에서는 *전역 시계* 가 있어 read view 가 명확하지만, 분산에서는 *동시* 라는 개념 자체가 흔들린다. 그래서 등장하는 게 *eventual consistency, linearizability, causal consistency* 같은 분산 일관성 모델. 다음 챕터의 주제.

---

## ✨ 올바른 이해 (After)

### 한 문장으로

> **UI 스냅샷과 DB MVCC는 *시간 좌표 + 다중 버전 + 가시성 규칙* 이라는 한 추상의 두 인스턴스이며, 이 추상은 다음 단계 — 분산 일관성 모델 — 의 *진입점* 이다.**

---

## 🔬 내부 동작 원리 — 한 페이지로 응축

### 1. 시간축 다이어그램 — 좌측 Compose, 우측 MySQL

같은 시나리오:
> 카운터 0 → W1이 +1, W2가 +1 (동시) → 한 reader가 중간에 SELECT.

```
═══════════════════════════════════════════════════════════════════════════════
              ║                                ║
   COMPOSE    ║   ── TIME ──▶                  ║   INNODB MVCC
              ║                                ║
   t=0        ║   counter = StateRecord(0, s=10) ║   row = (counter=0, trx=10)
              ║                                ║   undo: ∅
              ║                                ║
   t=1: W1 takeMutableSnapshot()  → s=11        START TRANSACTION → trx=11
              ║                                ║
   t=2: W2 takeMutableSnapshot()  → s=12        START TRANSACTION → trx=12
              ║                                ║
   t=3: W1 reads counter (in s=11)            SELECT counter ... (in trx=11)
        readable(head, s=11) → R₀=0           가시성: trx=10 < 11, 보임 → 0
        W1: counter.value = 1                  UPDATE counter SET value=1
        새 R₁(value=1, s=11) push              row = (counter=1, trx=11)
        head ─▶ R₁ ─▶ R₀                       undo entry ─▶ (counter=0, trx=10)
              ║                                ║
   t=4: W2 reads counter (in s=12)            SELECT counter ... (in trx=12)
        readable(head, s=12) → R₀             가시성: trx=11 ∈ m_ids, 안 보임
        (s=12 sees R₀ from prior global)     undo 따라가 → counter=0
        → reads 0                              → reads 0
        W2: counter.value = 1                  UPDATE counter SET value=1
        새 R₂(value=1, s=12) push              row = (counter=1, trx=12)
        (W2의 local view에만)                   (W2의 트랜잭션 안에서만)
              ║                                ║
   t=5: W1 apply()                             W1 COMMIT
        check: head still matches start        check + 락 해제
        → success                              → success
        global head ─▶ R₁                      committed row = trx=11 version
              ║                                ║
   t=6: 외부 reader (new snap s=13)            새 트랜잭션 trx=13
        readable(head, s=13) → R₁            가시성: trx=11 < 13, 보임 → 1
        → reads 1                              → reads 1
              ║                                ║
   t=7: W2 apply()                             W2 COMMIT
        check: head was R₀, now R₁ → conflict  락 충돌 또는 SI conflict
        → SnapshotApplyConflictException       → ERROR / deadlock
        → W2의 R₂ 폐기                          → W2의 변경 폐기
              ║                                ║
   t=8: 외부 reader (snap s=14)                새 트랜잭션 trx=14
        → reads 1                              → reads 1
              ║                                ║
   t=9: (모든 옛 snapshot dispose됨)            (purge thread가 옛 undo 정리)
        R₀ → GC                                undo(trx=10) → purge
              ║                                ║
═══════════════════════════════════════════════════════════════════════════════
              ║                                ║
   결과:      ║   counter == 1                  ║   counter == 1
              ║   W2의 시도는 충돌로 실패        ║   W2의 시도는 충돌로 실패
              ║                                ║
═══════════════════════════════════════════════════════════════════════════════
```

*같은 시간축, 같은 사건, 같은 결과* . 두 시스템이 *나란히* 진행하며 매 시점이 일대일 대응.

이 다이어그램이 이 챕터의 메시지다.

### 2. 핵심 매핑 표 — 최종판

이제 *지금까지의 모든 매핑* 을 한 표에. (3-way: Compose / SwiftUI / InnoDB)

| 추상 개념 | Compose | SwiftUI | InnoDB |
|---|---|---|---|
| 데이터 셀 | `SnapshotMutableState<T>` | `@State` storage (graph node) | row + hidden cols |
| 버전 레코드 | `StateRecord` | node version | Undo Log entry |
| 버전 ID | `snapshotId` | per-node version int | `DB_TRX_ID` |
| 이전 버전 포인터 | `record.next` | (graph back-pointer) | `DB_ROLL_PTR` |
| 시간 좌표 | `Snapshot` | `Transaction` | trx + ReadView |
| 좌표 생성 | `takeMutableSnapshot()` | `withTransaction { }` | `START TRANSACTION` |
| 가시성 규칙 | `invalid` set | dirty / version compare | `m_ids`, `up_limit_id` |
| 격리된 쓰기 | snapshot 내부 | transaction 내부 | DML inside trx |
| 원자적 반영 | `apply()` | block end → render pass | `COMMIT` |
| 읽기 함수 | `readable(head, snap)` | node compute (with version check) | read view + ROLL_PTR traversal |
| 충돌 감지 | apply 시 head 비교 | (보통 메인 스레드 직렬) | 락 / SI conflict |
| 충돌 예외 | `SnapshotApplyConflictException` | (잘 없음) | deadlock, SI error |
| GC | JVM + reference counting | 그래프 mark-and-sweep | purge thread |
| 디폴트 격리 수준 | "한 컴포지션 = 한 스냅샷" | "한 transaction = 한 graph traversal" | `REPEATABLE READ` |
| 머지 정책 | `SnapshotMutationPolicy.merge` | (custom binding logic) | atomic ops, CRDT |

이 표는 *Chapter 4 전체의 결과* 다. 한 행씩 짚어가며 *문장으로* 읽으면 — Compose / SwiftUI / InnoDB가 같은 일을 한다는 사실이 *명료* 해진다.

### 3. "이 한 장의 메시지"

지금까지의 모든 발견을 한 문단으로:

> **사용자 인터페이스와 데이터베이스는 *서로 다른 도메인* 이 아니다. 둘 다 "여러 reader, 여러 writer, 일관된 한 버전" 이라는 한 문제를 풀고 있고, 둘 다 *시간 좌표 + 다중 버전 + 가시성 규칙* 이라는 한 답에 도달했다. Compose Snapshot, SwiftUI AttributeGraph, InnoDB MVCC는 같은 추상 구조의 *세 인스턴스* 다. 이건 비유가 아니라 동형이다. 한쪽을 이해하면 자동으로 다른 쪽을 이해한 것이다. 그리고 이 통찰은 *분산 시스템* 의 일관성 모델로 곧장 이어진다 — 그게 다음 챕터다.**

---

## 💻 실험으로 확인하기 — 마지막 한 번

지금까지의 모든 실험을 *하나의 비교* 로:

### 동일 시나리오, 양쪽 구현, 같은 결과

```kotlin
// Compose
val counter = mutableStateOf(0)

val w1 = Snapshot.takeMutableSnapshot()
val w2 = Snapshot.takeMutableSnapshot()
w1.enter { counter.value = counter.value + 1 }
w2.enter { counter.value = counter.value + 1 }

val r = Snapshot.takeSnapshot()
r.enter { println("Compose mid: ${counter.value}") }  // 0

val res1 = w1.apply()  // Success
val res2 = w2.apply()  // Failure

println("Compose final: ${counter.value}")  // 1
// W2의 +1은 충돌로 인해 사라짐
```

```sql
-- MySQL (multi-session)
-- Session base
CREATE TABLE counter (id INT PRIMARY KEY, value INT);
INSERT INTO counter VALUES (1, 0);

-- Session W1
START TRANSACTION;
UPDATE counter SET value = value + 1 WHERE id = 1;
-- 아직 COMMIT 안 함

-- Session W2
START TRANSACTION;
UPDATE counter SET value = value + 1 WHERE id = 1;
-- → W1 락에 의해 대기

-- Session R (REPEATABLE READ, 시점 W1, W2 시작 전이라 가정)
START TRANSACTION;
SELECT value FROM counter WHERE id = 1;
-- 0  (자기 read view 시점)

-- Session W1
COMMIT;
-- W2 락 해제, 자기 UPDATE 수행 → value = 2 (만약 RC) 또는 충돌 (만약 SI)

-- Session W2
COMMIT;

-- Session base
SELECT value FROM counter WHERE id = 1;
-- 결과는 isolation level과 설정에 따라:
--   RC/RR (InnoDB 기본) : 2 (lost update 가능 위험)
--   PostgreSQL SI       : ERROR — W2 충돌
```

핵심: *Compose는 SI에 가까운 동작* , *InnoDB RR은 락 기반* 이지만 — *추상 차원* 에서 "동시 두 writer + 한 reader" 문제를 *같은 패턴으로* 처리한다. 충돌 처리 세부는 isolation level의 선택에 따라 다르고, 그 선택이 곧 다음 챕터의 주제.

---

## 📊 측정/비교 — 챕터 전체 합본 표

| 측면 | Compose | SwiftUI | InnoDB |
|---|---|---|---|
| 첫 도입 시점 | 2019 | 2019 | 1996 (InnoDB) |
| 시간 좌표 단위 | Snapshot ID | Transaction | trx_id + ReadView |
| 격리 수준 (디폴트) | 스냅샷 격리 (SI) | 트랜잭션 격리 | REPEATABLE READ |
| 충돌 처리 | apply 실패 + 예외 | 메인 스레드 직렬 | 락 + 데드락 감지 |
| 머지 가능성 | mergePolicy 지원 | 커스텀 binding | atomic ops, CRDT |
| 다중 reader 동시성 | ✓ (lock-free) | ✓ | ✓ (MVCC) |
| 다중 writer 동시성 | ✓ (lock-free) | △ (보통 직렬) | ✓ (행 락) |
| 메모리 비용 | record chain | node version | Undo Log |
| GC | JVM | mark-and-sweep | purge thread |

---

## 🤔 트레이드오프 — 통합 관점

### 동형이라는 사실의 *함의*

세 시스템이 동형이라는 사실은 *실용적 가치* 가 크다.

1. **하나를 배우면 나머지가 쉽다.** Android 개발자가 MVCC를 이해하면 InnoDB와 PostgreSQL이 쉽다. DB 엔지니어가 Compose Snapshot을 보면 *바로 와닿는다* .

2. **공통 디버깅 직관.** "왜 갱신이 사라졌지?" "lost update / write-write conflict" 라는 진단이 양쪽에서 같다.

3. **공통 설계 패턴.** mergePolicy ≡ atomic increment ≡ CRDT G-counter. 한 번 설계하면 양쪽에 적용.

4. **분산 시스템으로의 확장.** 다음 챕터가 이를 직접 사용한다.

### 동형의 *한계*

- 표면적 차이 (락 정책, GC 방식) 는 무시할 수 있지만, *현실의 한계* 는 다르다 — UI는 60fps 제약, DB는 수십 GB 디스크. 같은 추상이지만 *튜닝 영역* 은 다르다.
- 분산으로 확장하면 *전역 시계* 가 사라져 추상 자체가 *부분적으로* 깨진다 (다음 챕터에서 상세).

---

## 📌 핵심 정리

- 7개 문서를 통해 *Compose Snapshot ≅ SwiftUI Transaction ≅ InnoDB MVCC* 임을 증명했다.
- 한 페이지 다이어그램은 *시간축 + 양쪽 시스템의 평행 사건* 으로 동형을 시각화한다.
- 핵심 메시지: "UI와 DB는 같은 문제(다중 reader/writer + 일관성)에 같은 답(시간 좌표 + 다중 버전 + 가시성 규칙)을 했다."
- 동형은 학습 효율, 디버깅, 설계, 그리고 *분산 일관성의 진입로* 라는 실용적 가치를 가진다.
- 이 한 페이지가 이 레포의 결론이며, *다음 챕터의 출발점* 이다.

### 다음 챕터 — 일관성 스펙트럼

이 챕터에서 우리는 *한 머신 안* (UI 프로세스 또는 DB 인스턴스) 에서의 스냅샷 동형을 봤다. 다음 챕터 [`consistency-models`](../consistency-models) 는 이 통찰을 *스펙트럼* 위에 올린다:

```
            ┌─────────────────────────────────────┐
            │   STRICT  ◀──────────────▶  LOOSE   │
            ├─────────────────────────────────────┤
            │   Linearizable                       │
            │   Serializable                       │
            │   Snapshot Isolation ← 이 챕터의 위치  │
            │   Repeatable Read                    │
            │   Read Committed                     │
            │   Read Uncommitted                   │
            │   Causal                             │
            │   Eventual                           │
            └─────────────────────────────────────┘
```

UI 프레임워크들의 일관성도 이 스펙트럼 위 어딘가에 있다. Compose의 "한 컴포지션 = 한 스냅샷" 이 *어디에 위치* 하는지, *왜* 거기에 있는지, 그리고 *분산 환경* 에서는 어떻게 변형되는지를 본다.

---

## 🤔 생각해볼 문제

1. **한 장의 다이어그램 다시 그리기:** 위의 시간축 다이어그램을 *당신의 손으로* 다시 그려보라. SwiftUI 컬럼도 추가해서 3-way로. 각 시점에서 *세 시스템이 모두 같은 추상 상태* 를 갖는지 검증하라. 어디서 가장 어려운가?

2. **분산으로의 확장:** 동일한 시나리오 (W1, W2의 동시 +1) 를 *두 머신* 으로 분리하면 — 즉 W1과 W2가 *다른 노드* 에서 일어나면 — 어떤 일이 일어나는가? "전역 시계" 가 없으면 *t=3* 과 *t=4* 의 순서를 어떻게 정의하는가? (힌트: Lamport timestamp, vector clock.)

3. **이 챕터의 *적용 사례* 발굴:** 당신이 알고 있는 시스템 중 (UI든 DB든) *이 챕터의 동형이 명시적으로 드러나는* 사례를 하나 떠올려보라. 그 사례에서 *명시적으로 활용* 되는 매핑은 무엇인가? 활용되지 않은 매핑은? 그 비활용이 *기회* 인가 *불필요* 인가?

> 💡 **해설**
>
> **1.** 가장 어려운 부분은 SwiftUI의 *그래프 측 버전* 을 Compose/InnoDB의 *데이터 측 버전 체인* 과 매핑할 때. SwiftUI 노드는 *attribute 묶음* 으로 버전을 가져 — 각 attribute를 *분해* 해야 데이터 측 비교가 가능. 분해 후에는 셋이 일치. 어렵다는 사실 자체가 "추상은 같지만 *구현 단위* 가 다름" 을 보여줌. 동형의 정확한 의미를 *체험* 하는 좋은 연습.
>
> **2.** 분산에서는 *동시성(simultaneity)* 이 정의되지 않는다. W1@nodeA와 W2@nodeB가 *"같은 시각" * 에 일어났다는 진술이 *물리적으로 무의미* . 해결 두 방향: (a) **물리 시계 동기화** (NTP, TrueTime — Google Spanner) — 정밀도 한계 안에서 *전역 시계 흉내* . (b) **논리 시계** (Lamport, vector clock) — *인과 순서만* 정의하고 *동시성* 은 "비교 불가" 로 남김. (b)를 채택하면 *Causal Consistency* 같은 약한 일관성 모델이 자연스러움. 다음 챕터의 주제.
>
> **3.** 예시: (a) **Notion, Figma** 의 실시간 협업 — CRDT + UI reactive state = *Compose mergePolicy의 분산 버전* . 매핑 활용. (b) **Redux Toolkit + Immer** — immutable update + diff = *snapshot 아이디어의 명시적 사용* . 매핑 부분 활용. (c) **Android Room + Compose** — DB가 변하면 UI가 자동 갱신, 그러나 *MVCC의 read view* 와 *Compose snapshot* 이 *별도* 시스템 — 통합되지 않음. 통합되면 *동형* 을 명시적으로 활용한 *한 일관 시스템* 이 만들어질 수 있는 큰 기회.

---

## 📚 챕터 마무리 노트

이 챕터의 7개 문서를 끝까지 읽었다면, 당신은 이제:

- `mutableStateOf` 를 볼 때 *MVCC 셀* 이 떠오를 것이고,
- `START TRANSACTION` 을 볼 때 *컴포지션 시작* 이 떠오를 것이고,
- 한 쪽의 트레이드오프를 보면 *다른 쪽에서* 같은 트레이드오프를 찾을 수 있을 것이다.

이 시각은 다음 챕터에서 *분산 시스템의 일관성 모델* 로 자연스럽게 확장된다. UI 일관성 → DB 격리 수준 → 분산 일관성. *한 길* 이다.

---

<div align="center">

**[⬅️ 이전: 충돌 해결](./06-conflict-resolution.md)** | **[다음 챕터 ➡️](../consistency-models/01-consistency-spectrum.md)**

</div>
