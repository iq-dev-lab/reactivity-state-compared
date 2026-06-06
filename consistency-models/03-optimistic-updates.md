# 03. 낙관적 업데이트 — UI·DB·CRDT가 같은 패턴

> 02에서 강한 일관성을 봤다. 이제 *지연을 숨기기 위해 일관성을 잠깐 비튼* 다음, 서버 응답으로 확정하는 패턴을 본다. 놀랍게도 이 패턴은 **TanStack Query의 `onMutate`, DB의 낙관적 동시성 제어(OCC), CRDT의 commutative merge**가 *같은 가족*이다.

---

## 🎯 핵심 질문

1. "낙관적"이라는 말은 무엇을 낙관하는가?
2. TanStack Query, Apollo, RTK Query의 낙관적 업데이트는 내부적으로 같은 알고리즘인가?
3. DB의 낙관적 동시성 제어(`UPDATE ... WHERE version = N`)와 UI 낙관적 업데이트는 무엇이 같고 무엇이 다른가?
4. 실패 시 롤백 전략은 몇 가지이고, 각각 언제 쓰는가?
5. CRDT는 왜 *롤백조차 필요 없는* 가장 진화한 형태인가?

---

## 🔍 왜 이게 존재하는가

네트워크는 느리다. 좋아요 버튼을 누르고 200ms를 기다리면 사용자는 "눌렸나?"를 의심한다. 그래서 *서버 확정 전에* UI를 먼저 바꿔버리고, 서버 응답이 오면 확정(또는 롤백)하는 패턴이 보편화됐다.

이건 단순한 UI 트릭이 아니다. **동시 수정이 드물다는 통계적 가정**에 기반해, 비싼 잠금을 피하고 *충돌이 나면 그때 처리*하는 전략이다. 이 패턴이 동일한 모양으로 DB(OCC), 분산 시스템(CRDT, Operational Transform), VCS(Git) 어디에나 있다.

---

## 😱 잘못된 이해 (Before)

### 오해 1: "낙관적 업데이트는 그냥 UI를 미리 바꾸는 것"

> "버튼 누르면 카운트 +1 하고, 그다음에 API 호출. 끝."

부분적으로만 맞다. 진짜 낙관적 업데이트는 (1) 변경 전 *이전 값을 보존*, (2) UI 즉시 반영, (3) 서버 호출, (4) 성공 시 서버 값으로 확정, (5) 실패 시 *이전 값으로 정확히 롤백*, (6) *동시 변경*과의 충돌 처리까지 포함한다. 보존과 롤백을 빼먹으면 실패 케이스에서 UI가 망가진다.

### 오해 2: "DB의 OCC는 UI랑 무관한 백엔드 기법"

> "옵티미스틱 락은 DBA가 신경 쓰는 거고, 프론트 개발자가 알 필요 없다."

틀렸다. 둘은 **정확히 같은 알고리즘**이다.

- UI: "이전 값 = X로 기억" → "UI를 Y로" → "서버 응답 보고 확정/롤백"
- DB: "version = N으로 기억" → "UPDATE SET value=Y WHERE version=N" → "0 rows면 충돌, 재시도"

같은 패턴, 다른 도메인.

### 오해 3: "낙관적 업데이트는 항상 좋다"

틀렸다. 결제·송금처럼 *실패 비용*이 큰 작업에는 쓰면 안 된다. 사용자가 "송금됨"을 봤는데 실패로 롤백되면 신뢰가 깨진다. 낙관적 업데이트의 전제는 *성공이 압도적으로 흔하고, 실패해도 사용자가 납득 가능*해야 한다.

---

## ✨ 올바른 이해 (After)

낙관적 업데이트의 본질은:

> **"성공이 흔하다고 가정하고, 잠금 없이 진행한 뒤, 충돌이 감지되면 그때 처리한다."**

이건 *concurrency control*의 한 분류다. 반대는 비관적(pessimistic): "충돌이 흔할 수 있으니 먼저 잠금을 잡는다." (예: DB의 `SELECT FOR UPDATE`, UI의 "로딩 중 버튼 비활성화"). 낙관적이 더 좋다기보다 *가정에 맞게* 골라야 한다.

진화의 끝은 **CRDT**다. 동시 수정이 일어나도 *수학적으로 항상 같은 결과로 수렴*하도록 자료구조를 설계한 것. 충돌 자체가 발생하지 않으므로 롤백도 필요 없다. Figma, Linear, Notion이 이 위에 서 있다.

---

## 🔬 내부 동작 원리

### TanStack Query의 `onMutate`

```js
const mutation = useMutation({
  mutationFn: likePost,
  onMutate: async (postId) => {
    // 1. 진행 중인 refetch 취소
    await queryClient.cancelQueries({ queryKey: ['post', postId] });
    // 2. 이전 값 보존
    const previous = queryClient.getQueryData(['post', postId]);
    // 3. 낙관적으로 캐시 업데이트
    queryClient.setQueryData(['post', postId], (old) => ({
      ...old,
      likes: old.likes + 1,
      liked: true,
    }));
    // 4. 롤백용 context 반환
    return { previous };
  },
  onError: (err, postId, context) => {
    // 5. 실패 시 이전 값으로 정확히 복원
    queryClient.setQueryData(['post', postId], context.previous);
  },
  onSettled: (data, err, postId) => {
    // 6. 서버 값으로 최종 동기화
    queryClient.invalidateQueries({ queryKey: ['post', postId] });
  },
});
```

핵심 단계가 *DB의 OCC와 1:1 대응*된다.

### Apollo의 `optimisticResponse`

```js
client.mutate({
  mutation: LIKE_POST,
  variables: { id },
  optimisticResponse: {
    likePost: { __typename: 'Post', id, likes: post.likes + 1 },
  },
  update: (cache, { data }) => {
    cache.modify({
      id: cache.identify({ __typename: 'Post', id }),
      fields: { likes: () => data.likePost.likes },
    });
  },
});
```

Apollo는 *cache에 가짜 응답을 미리 넣고*, 실제 응답이 오면 *대체*한다. 실패 시 가짜 응답을 *자동으로* 제거. 같은 패턴, 다른 API.

### DB의 낙관적 동시성 제어

```sql
-- 1. 현재 버전 읽기
SELECT id, likes, version FROM posts WHERE id = 42;
-- 결과: likes=10, version=5

-- 2. (앱이 계산) likes를 11로 만들고 싶음

-- 3. 버전 일치할 때만 업데이트
UPDATE posts
SET likes = 11, version = 6
WHERE id = 42 AND version = 5;

-- 4. affected rows == 0 이면 *누군가 먼저 바꿈* → 재시도
```

이게 **OCC**다. JPA의 `@Version`, MongoDB의 conditional update, etcd의 `compare-and-swap`, DynamoDB의 `ConditionExpression`이 다 같은 것.

### 셋의 동형성

| 단계 | UI (TanStack Query) | DB (OCC) | CRDT |
|---|---|---|---|
| 1. 현재 상태 기억 | `getQueryData` | `SELECT ... version` | 없음 (필요 없음) |
| 2. 낙관적 변경 | `setQueryData(new)` | 앱 메모리에서 계산 | 로컬에 적용 |
| 3. 원격 시도 | API 호출 | `UPDATE ... WHERE version` | 변경 op 브로드캐스트 |
| 4. 충돌 감지 | HTTP 4xx/5xx | affected = 0 | *발생하지 않음* |
| 5. 처리 | 롤백 + 재시도 / 에러 | 재시도 / 에러 | 자동 merge |
| 6. 확정 | `invalidateQueries` | 다음 트랜잭션 | 수렴 보장 |

### CRDT — 가장 진화한 형태

```js
// Yjs를 사용한 카운터 (G-Counter는 단순화)
const ydoc = new Y.Doc();
const counter = ydoc.getMap('stats');

// 사용자 A의 디바이스
counter.set('likes', (counter.get('likes') ?? 0) + 1);
// 사용자 B의 디바이스 (동시에, 다른 네트워크)
counter.set('likes', (counter.get('likes') ?? 0) + 1);
// 두 디바이스가 동기화되면 → 자동으로 +2가 된다 (CRDT 정의에 의해)
```

CRDT는 *수학적 구조*(가환 반군, semilattice)를 이용해 동시 수정이 *어떤 순서로 합쳐져도 같은 결과*가 되도록 한다. 충돌 자체가 발생하지 않는다. 그래서 "낙관적"이라는 말도 무색해진다 — 비관할 이유가 없다.

대표 라이브러리: **Yjs**, **Automerge**. 사용처: Figma, Linear, Notion(부분), Replit Multiplayer.

---

## 💻 실험으로 확인하기

### UI: 좋아요 버튼

```jsx
function LikeButton({ post }) {
  const [optimistic, setOptimistic] = useState(post.liked);
  const queryClient = useQueryClient();

  const { mutate } = useMutation({
    mutationFn: () => api.like(post.id, !optimistic),
    onMutate: () => {
      const prev = optimistic;
      setOptimistic(!prev);
      return { prev };
    },
    onError: (_, __, ctx) => setOptimistic(ctx.prev),
    onSettled: () => queryClient.invalidateQueries(['post', post.id]),
  });

  return <button onClick={mutate}>{optimistic ? '♥' : '♡'}</button>;
}
```

### DB: 동일 패턴 SQL

```sql
DO $$
DECLARE current_version INT;
BEGIN
  SELECT version INTO current_version FROM posts WHERE id = 42;
  UPDATE posts
    SET liked = NOT liked, version = current_version + 1
    WHERE id = 42 AND version = current_version;
  IF NOT FOUND THEN
    RAISE EXCEPTION 'concurrent update — retry';
  END IF;
END $$;
```

같은 정신: *읽고 → 변경하고 → 조건부 쓰기 → 실패면 재시도*.

---

## 📊 측정/비교

| 비교 축 | 낙관적 UI | DB OCC | CRDT |
|---|---|---|---|
| 충돌 가정 | 드물다 | 드물다 | 흔해도 OK |
| 잠금 | 없음 | 없음 | 없음 |
| 충돌 시 | 롤백 + 재시도/에러 | 재시도 | 자동 merge |
| 일관성 강도 | causal (롤백 후) | snapshot | eventual |
| 사용자 체감 지연 | 0ms (즉시) | 해당 없음 | 0ms |
| 구현 복잡도 | 낮음 | 낮음 | 매우 높음 |
| 적합한 경우 | 좋아요, 토글, 폼 자동 저장 | row 수정 | 협업 편집 |

---

## 🤔 트레이드오프

**낙관적 UI 잘 됨:**
- 성공률 99%+, 실패 비용이 낮음 (좋아요, 댓글, 라벨링)
- 사용자가 *즉각 피드백*을 강하게 기대

**낙관적 UI 안 됨:**
- 결제, 송금, 회원가입 (실패 비용 큼)
- 외부 효과(이메일 발송)가 있는 액션
- 동시 수정이 흔해서 충돌 빈번 (이 경우 CRDT로 가야 함)

**OCC vs 비관적 락:**
- 충돌 빈도 < 5%면 OCC 승. 그 이상이면 비관적 락이 빠를 수 있다.

**CRDT의 비용:**
- 메타데이터 오버헤드(특히 텍스트 CRDT는 문자당 ID 필요).
- 디버깅 난도 급상승.
- 일부 의미론(예: "최종 가격은 X 이상이어야 함")은 CRDT로 표현 불가.

---

## 📌 핵심 정리

- 낙관적 업데이트는 *지연 숨기기*가 아니라 *동시성 제어 전략*이다.
- UI의 `onMutate`, DB의 OCC, VCS의 conditional push는 **같은 알고리즘**.
- 진화의 끝은 CRDT — 충돌이 *발생할 수 없도록* 자료구조를 설계.
- 트레이드오프: 실패 비용이 크면 낙관적 금지. 동시 수정이 본질이면 CRDT.

**다음 문서 예고:** 04에서는 *최종 일관성 UI*를 본다. local-first 운동, CRDT 기반 UI, "로컬 즉시 + 서버 수렴" 패턴이 어떻게 DB의 비동기 복제와 같은 모양인지를 본다.

---

## 🤔 생각해볼 문제

**Q1.** 낙관적 업데이트의 `onError`에서 *이전 값으로 정확히* 롤백하려면, 그 사이에 들어온 다른 변경은 어떻게 처리해야 하는가?

<details>
<summary>💡 해설</summary>

핵심 함정이다. 단순히 "5초 전 값"으로 덮어쓰면 그 사이 다른 사용자가 한 변경을 *날린다*. 안전한 패턴은: (1) 롤백 후 즉시 `invalidateQueries`로 서버 진실을 재요청, (2) 또는 *변경 op*만 되돌리고(예: liked toggle을 한 번 더), 동시 변경은 보존. 후자는 본질적으로 CRDT 쪽으로 가는 길이다.

</details>

**Q2.** Apollo의 `optimisticResponse`와 TanStack Query의 `onMutate` 중 어느 게 "더 낙관적"인가? 무엇을 기준으로 답할 수 있나?

<details>
<summary>💡 해설</summary>

낙관성의 강도는 *어디까지 가정하느냐*로 잰다. Apollo는 응답 모양 전체를 미리 만들어 cache에 넣으므로 "서버가 줄 응답을 정확히 예측"한다. TanStack Query는 캐시 transform만 적용하므로 "최종 모양은 invalidate 후 서버에 맡긴다". 즉 Apollo가 더 낙관적이고, 그래서 모양이 빗나갔을 때 더 큰 보정이 필요하다. 단순한 작업(좋아요)은 Apollo, 복잡한 응답은 TanStack 패턴이 일반적으로 안전.

</details>

**Q3.** CRDT가 "롤백 필요 없음"이라면, 왜 모든 협업 도구가 CRDT를 쓰지 않는가?

<details>
<summary>💡 해설</summary>

(1) 모든 도메인이 CRDT로 표현되지는 않는다 — "유일성 제약", "합계 한도" 같은 글로벌 invariant는 CRDT가 보장 못 함. (2) 메타데이터 비용이 크다 — 텍스트 CRDT는 문자당 수십 바이트 추가. (3) 구현·디버깅이 매우 어렵다. (4) 보안/감사 로그가 복잡해진다(누가 언제 무엇을 바꿨는지의 인과 추적). 그래서 "협업 본질 + 충돌 잦음 + 도메인이 CRDT 친화적"인 곳에서만 비용을 정당화할 수 있다.

</details>

---

<div align="center">

**[⬅️ 이전: UI의 일관성](./02-ui-consistency.md)** | **[다음: 최종 일관성 UI ➡️](./04-eventually-consistent-ui.md)**

</div>
