# 04. 최종 일관성 UI — local-first, CRDT, 그리고 분산 DB의 닮음꼴

> 03에서 낙관적 업데이트의 진화 끝이 CRDT임을 봤다. 이제 그 CRDT를 *디폴트 아키텍처*로 채택한 흐름 — **local-first 운동**과 거기서 자라난 UI 패턴을 본다. 이건 DB의 *비동기 복제*와 정확히 같은 모양의 트레이드오프다.

---

## 🎯 핵심 질문

1. "local-first"라는 말은 그저 오프라인 지원과 무엇이 다른가?
2. Yjs/Automerge 같은 CRDT 라이브러리는 UI 위에서 어떤 보장을 주는가?
3. Figma·Linear·Notion 같은 협업 도구는 어떤 일관성 모델을 택했고 왜 그것인가?
4. MySQL 비동기 복제와 local-first UI는 어떤 면에서 같은 문제를 푸는가?
5. 최종 일관성을 택하는 순간 *무엇을 영원히 포기해야 하는가*?

---

## 🔍 왜 이게 존재하는가

웹의 초기 설계 가정 — "서버가 진실, 브라우저는 단말" — 은 모바일·오프라인·실시간 협업의 현실과 충돌한다. 지하철에서도 메모를 쓰고 싶고, 두 사람이 동시에 같은 도형을 옮기고 싶고, 비행기에서도 작업이 멈추지 않아야 한다.

2019년 Ink & Switch는 **"Local-first software"** 논문에서 일곱 가지 이상(理想)을 제시했다:
1. No spinners — 즉시 반응
2. Your work is not trapped on one device
3. The network is optional
4. Seamless collaboration
5. The Long Now — 데이터는 오래간다
6. Security and privacy by default
7. You retain ultimate ownership and control

이 일곱 가지를 동시에 만족시키려면 **데이터의 진실이 로컬에 있어야 하고, 서버는 동기화의 수단**이 되어야 한다. 그러면 일관성은 자동으로 *eventual*이 된다 — 강한 일관성은 동기 통신을 요구하지만, local-first는 그걸 거부하기 때문이다.

---

## 😱 잘못된 이해 (Before)

### 오해 1: "local-first = 오프라인 지원"

> "Service Worker로 캐시해두면 local-first다."

부족하다. 오프라인 캐시는 *읽기*만 보장한다. local-first는 *쓰기도 로컬에서 우선* 한다 — 그리고 그 쓰기가 *충돌 없이 다른 디바이스/사용자와 합쳐진다*. 이를 위해 보통 CRDT가 필요하다.

### 오해 2: "최종 일관성은 그냥 약속을 깬 일관성"

> "결국 같아지긴 하지만 그 사이 어떤 일이 일어날지 모르는 거잖아."

맞기는 한데 부정적인 프레이밍이다. 최종 일관성은 *가용성을 위해 의도적으로 선택*한 모델이다. CAP의 AP. 사용자가 "지금 즉시 반응"을 더 원하는 도메인에서는, 잠깐의 불일치를 감수하는 게 *합리적 거래*다.

### 오해 3: "CRDT는 오버엔지니어링"

> "그냥 Last-Write-Wins로 처리하면 안 되나?"

LWW도 CRDT의 한 종류다. 그리고 단순한 도메인(키-값, 카운트)에는 충분하다. 하지만 *공동 편집되는 텍스트*나 *동시에 이동하는 도형*은 LWW로 못 푼다 — 한 쪽 편집이 통째로 사라지는 게 보인다. 도메인의 동시성 패턴이 복잡할수록 정교한 CRDT가 정당화된다.

---

## ✨ 올바른 이해 (After)

최종 일관성 UI의 정의:

> **"로컬 상태가 진실이며, 원격은 *언젠가* 수렴한다."**

이 모델은 두 가지를 *항상* 요구한다:
1. **저장**: 로컬 디스크에 쓰기 가능한 데이터 구조(IndexedDB, SQLite, OPFS).
2. **병합**: 두 디바이스의 변경을 충돌 없이 합치는 알고리즘(CRDT / OT).

그리고 두 가지를 *영원히 포기*해야 한다:
1. **글로벌 invariant**: "총합이 100 이하" 같은 제약을 *로컬만 보고* 보장 불가.
2. **즉시적 합의**: "지금 모두가 같은 값을 본다"는 보장 불가.

---

## 🔬 내부 동작 원리

### Yjs / Automerge: CRDT의 표준 구현

**Yjs**는 텍스트·맵·배열을 CRDT로 제공하는 라이브러리. 내부적으로 각 연산에 *Lamport timestamp*와 *client ID*를 붙여, 어떤 순서로 합쳐도 같은 결과를 보장한다.

```js
import * as Y from 'yjs';
import { WebsocketProvider } from 'y-websocket';

const doc = new Y.Doc();
const provider = new WebsocketProvider('wss://sync.example.com', 'room-42', doc);

const yText = doc.getText('content');
yText.observe((evt) => render(yText.toString()));

// 사용자 입력 — 로컬 즉시 반영, 동시에 원격으로 전파
yText.insert(0, 'Hello');
```

핵심 보장:
- *로컬 변경은 즉시 반영* — 네트워크 대기 없음
- *원격 변경 도착 시 자동 merge* — 충돌 없음
- *최종적으로 모든 디바이스가 같은 상태로 수렴*

**Automerge**도 같은 패러다임이지만 JSON-like 문서 모델에 더 집중하고, *change history*를 모두 보존(git처럼).

### UI 레이어와의 연결

```jsx
function Editor({ doc }) {
  const [text, setText] = useState(doc.getText('content').toString());
  useEffect(() => {
    const yText = doc.getText('content');
    const observer = () => setText(yText.toString());
    yText.observe(observer);
    return () => yText.unobserve(observer);
  }, [doc]);
  return (
    <textarea
      value={text}
      onChange={(e) => {
        const yText = doc.getText('content');
        yText.delete(0, yText.length);
        yText.insert(0, e.target.value);
      }}
    />
  );
}
```

React 입장에서는 일반 state와 차이가 없다. CRDT가 알아서 *원격 변경*을 흡수하고, observer가 React를 다시 trigger한다. UI는 항상 "로컬 진실"을 본다.

### 실제 사용 사례

| 도구 | 모델 | 비고 |
|---|---|---|
| Figma | OT (Operational Transform) | 내부적으로 server-authoritative + transform |
| Linear | local-first + sync engine | Replicache 기반의 자체 CRDT-ish 동기화 |
| Notion | 부분 CRDT + 서버 권위 | 협업 텍스트에 CRDT, 권한/구조는 서버 |
| Figjam | CRDT | Figma 위에 별도 CRDT |
| Replit Multiplayer | OT | Google Docs와 유사 |
| Apple Notes | CRDT-like | iCloud 동기화에 사용 |

### DB의 비동기 복제와 닮음

```
[Writer] → [Master DB] ──비동기 복제──→ [Replica 1, 2, 3...]
                                              ↑
                                          [Reader]
```

MySQL의 비동기 replication, MongoDB의 secondary read, DynamoDB의 default read는 *최종 일관성*이다. Reader는 마스터보다 *약간 뒤처진* 데이터를 본다. 그 차이가 보통은 ms 단위, 가끔은 초 단위.

local-first UI의 모양은:

```
[로컬 디스크 진실] ←→ [Yjs sync] ←→ [서버] ←→ [Yjs sync] ←→ [다른 디바이스]
        ↑
       [UI]
```

방향은 다르지만 *원리는 같다*: 한쪽이 변경을 만들고, *비동기적으로* 다른 쪽으로 흘려보내고, 모든 쪽이 *최종적으로 수렴*한다. 그 사이의 불일치는 받아들인다.

---

## 💻 실험으로 확인하기

### UI: Yjs로 카운터 협업

```js
import * as Y from 'yjs';

// 사용자 A
const docA = new Y.Doc();
const counterA = docA.getMap('stats');
counterA.set('count', 0);

// 사용자 B (다른 디바이스, 동시)
const docB = new Y.Doc();
const counterB = docB.getMap('stats');
counterB.set('count', 0);

// 동시 변경
counterA.set('count', 5);
counterB.set('count', 7);

// 네트워크 통해 update를 주고받음 (수동 시뮬레이션)
Y.applyUpdate(docB, Y.encodeStateAsUpdate(docA));
Y.applyUpdate(docA, Y.encodeStateAsUpdate(docB));

// 결과는 LWW로 한쪽으로 수렴 (둘 다 같은 값)
console.log(counterA.get('count') === counterB.get('count')); // true
```

### DB: 비동기 read replica

```sql
-- 마스터에 쓰기
INSERT INTO posts(title) VALUES ('hello');

-- 곧바로 리플리카에서 읽기
SELECT * FROM posts WHERE title = 'hello';
-- 결과: 빈 row set일 수 있음 (replication lag)

-- 잠시 후
-- 결과: 보임
```

같은 모양: *언젠가는 수렴, 그 사이는 보장 없음*.

---

## 📊 측정/비교

| 축 | local-first UI (Yjs) | 비동기 복제 DB | 강한 일관성 시스템 |
|---|---|---|---|
| 쓰기 응답 시간 | ~0ms (로컬) | ~5ms (마스터) | ~100ms+ (합의) |
| 읽기 응답 시간 | ~0ms (로컬) | ~5ms (리플리카) | ~50ms (마스터 또는 합의) |
| 오프라인 | 완전 동작 | 완전 불가 | 완전 불가 |
| 동시 수정 | 자동 merge | 마스터 권위 | 직렬화 |
| 글로벌 invariant | 보장 불가 | 보장 가능 | 보장 |
| 사용자 경험 | 즉각적 | 거의 즉각적 | 느림 가능 |
| 구현 복잡도 | 매우 높음 | 중 | 매우 높음 |

---

## 🤔 트레이드오프

**최종 일관성 UI가 만드는 가치:**
- 즉각적 반응(네트워크 무관)
- 오프라인 동작
- 협업의 자연스러움(서로의 변경이 충돌 없이 흐름)
- 서버 비용 절감(상태 보관 위주, 처리 최소)

**대가:**
- *수학적 글로벌 제약 불가능*: "한 user당 최대 5개" 같은 hard limit은 *서버 권위*가 따로 필요.
- *역사 검증 어려움*: 누가 진짜 먼저 했는지, "현재" 시점이 무엇인지 정의가 흐릿.
- *디버깅 폭발*: 디바이스 N개, 네트워크 분할 M가지 = N×M 시나리오.
- *데이터 크기*: CRDT 메타데이터가 텍스트의 수 배.
- *지우기가 어렵다*: tombstone이 영원히 남음(보안/규제 이슈).

**그래서 현실의 답은 보통 *하이브리드*다:**
- 협업 본질 데이터(텍스트, 도형, 셀 값) → CRDT/local-first
- 권한, 결제, 글로벌 카운터 → 강한 일관성 서버 권위
- 둘을 잘 *분리*하는 것이 아키텍처의 핵심

---

## 📌 핵심 정리

- local-first는 "오프라인 지원"이 아니라 *진실의 위치를 클라이언트로 옮기는 아키텍처 결정*이다.
- 그 비용은 영원히 갚는다 — 글로벌 invariant 포기, 디버깅 비용 폭증.
- 대가로 얻는 것은 즉각성과 가용성, 그리고 *진정한 협업*.
- DB의 비동기 복제와 *방향 반대일 뿐 같은 트레이드오프*.

**다음 문서 예고:** 05에서는 지금까지의 세 가지 영역 — UI·DB·분산 — 의 일관성 모델을 *한 표*로 정리하고, 다음 챕터(같은 과제를 5가지 시스템으로 구현)로 다리를 놓는다.

---

## 🤔 생각해볼 문제

**Q1.** local-first 앱이 "오프라인에서 결제"를 허용한다면 어떻게 설계해야 하는가? 단순히 큐에 쌓아두면 무엇이 문제인가?

<details>
<summary>💡 해설</summary>

큐만 두면 두 디바이스에서 *둘 다* 결제가 쌓이고 온라인 복귀 시 *둘 다* 청구된다. 글로벌 invariant("잔액 0 이하 불가")는 CRDT로 표현 불가. 현실적 답: (1) 결제는 *반드시* 서버 권위 동기 처리로 분리하고, 오프라인에서는 "결제 신청"만 받음. (2) UI는 "대기 중" 상태로 정직하게 표시. (3) 진정으로 local-first가 필요한 부분(메모, 도형)과 *서버 권위가 필요한 부분*(결제, 권한)을 *데이터 모델 단계*에서 가른다.

</details>

**Q2.** Yjs와 Automerge 중 어떤 도메인에 어느 것이 맞는가? 핵심 결정 기준은?

<details>
<summary>💡 해설</summary>

(1) *성능과 메타데이터 크기*가 중요하면 Yjs — 압축이 더 공격적, 텍스트 편집 최적화. Figjam·Linear·Notion이 Yjs 진영. (2) *변경 이력*과 *함수형 immutability*가 중요하면 Automerge — Git처럼 모든 변경을 보존, 시간 여행과 머지가 자연스러움. 연구·문서 도구 쪽에서 선호. 즉 Yjs는 *지금 상태 중심*, Automerge는 *역사 중심*. 둘 다 같은 CRDT 가족이지만 *최적화 목적함수*가 다르다.

</details>

**Q3.** 최종 일관성을 택한 시스템에서 사용자에게 "당신이 본 상태는 ~초 지연된 것"이라고 표시할 가치가 있는가?

<details>
<summary>💡 해설</summary>

도메인에 따라 다르다. *협업 도구*는 보통 숨긴다 — 너무 자주 보여주면 신뢰가 무너진다. 대신 *presence 표시*("다른 사람이 편집 중")로 우회. *금융 정보*는 반드시 표시("15분 지연된 시세"). 일반 원칙: 사용자의 *의사결정*이 그 지연에 민감하면 표시, 그렇지 않으면 숨김. 가장 나쁜 선택은 "가끔 표시" — 사용자가 *언제 신뢰할지* 모르게 되는 것.

</details>

---

<div align="center">

**[⬅️ 이전: 낙관적 업데이트](./03-optimistic-updates.md)** | **[다음: 나란히 ➡️](./05-side-by-side.md)**

</div>
