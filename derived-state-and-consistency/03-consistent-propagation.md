# 03. 일관된 전파 — `batch`·트랜잭션·schedule

> 여러 변경을 묶어 *한 번에* 알린다. 중간 상태는 *어디에도 노출되지 않는다*. UI의 batch와 DB의 트랜잭션은 같은 패턴이다.

## 🎯 핵심 질문

1. *한 변경 안의 순서*(글리치)와 *여러 변경의 묶음*은 어떻게 다른가?
2. React 18 automatic batching은 무엇을 자동화했고, 무엇은 자동화하지 *못했는가*?
3. MobX `runInAction`, Solid `batch`, Compose `Snapshot.withMutableSnapshot`은 같은 도구인가?
4. DB 트랜잭션의 `BEGIN`/`COMMIT`/`ROLLBACK`은 batch의 일반화인가?
5. 부분 실패 시 *되돌릴 수 있는* batch가 가능한가?

## 🔍 왜 이게 존재하는가

### UI 쪽 출발점

이벤트 핸들러에서 상태 셋을 *연속으로 여러 번* 바꾼다고 하자.

```js
function onSubmit() {
  setFirstName(form.first);
  setLastName(form.last);
  setEmail(form.email);
}
```

각 set마다 즉시 리렌더하면 *세 번 렌더*된다. 첫 set 직후 화면은 *이름만 새, 성과 이메일은 옛*인 중간 상태다. 사용자에게 보이지 않더라도 *side effect* (네트워크 호출, 분석 로그)가 중간 상태에서 발화하면 잘못된다.

`batch`는 "이 블록이 끝날 때까지 알림을 미루어라"라고 시스템에 말한다. 블록 끝에서 한 번만 전파가 일어나고, 외부 관찰자는 *세 변경이 한꺼번에 일어난 것처럼* 본다.

### DB 쪽 출발점

DB는 같은 발상을 *훨씬 오래 전에* 발명했다. 트랜잭션은 "이 안의 변경들은 atomic이다 — 다 보이거나, 다 안 보이거나"를 보장한다. 다른 트랜잭션에게 *중간 상태가 안 보인다*. batch ↔ 트랜잭션은 *언어가 다른 같은 발명*이다.

## 😱 잘못된 이해 (Before)

**오해 1 — "React는 옛날부터 batch했다."**
React 17까지는 *React 이벤트 핸들러 안에서만* batch했다. setTimeout, fetch.then, native 이벤트 핸들러에서는 set 호출마다 렌더가 일어났다. React 18 *automatic batching*이 이 경계를 없앴다.

**오해 2 — "`batch`는 성능 최적화일 뿐이다."**
성능도 있지만 *주 목적은 일관성*이다. side effect가 중간 상태를 *보지 않게* 한다. 글리치를 사용자가 볼 수 없는 형태로도 보장한다.

**오해 3 — "트랜잭션은 DB만의 것이고, UI batch와는 다른 종류다."**
구조적으로는 같다. 둘 다 (1) 변경 누적, (2) 외부 가시성 차단, (3) 끝에서 일괄 공개. 차이는 *지속성·실패 처리·격리 수준*이지 개념이 아니다.

## ✨ 올바른 이해 (After)

일관된 전파 = **"변경 묶기 + 외부 차단 + 끝에서 한 번 공개"**의 세 부분.

| 부분 | UI | DB |
|---|---|---|
| 묶기 | `batch(() => { ... })` | `BEGIN ... COMMIT` |
| 외부 차단 | 알림 큐 보류 | 격리 수준 (MVCC) |
| 끝에서 공개 | flush, 한 번 렌더 | commit 후 read view 갱신 |
| 부분 실패 | (대부분 없음) | `ROLLBACK` |

여기서 *부분 실패*는 큰 차이다. DB는 실패 시 자동 롤백을 보장하지만, UI batch는 대부분 *그냥 부분 적용*된다. (Compose Snapshot은 예외 — *명시적 롤백 가능*. 4장 참고.)

## 🔬 내부 동작 원리

### 동형 매핑

| 시스템 | API | 큐잉 방식 | 외부에 보이는 단위 |
|---|---|---|---|
| MobX | `runInAction(() => ...)` / `action` | reaction queue | 액션 끝 |
| Vue | `nextTick` (암묵) | flush job queue | microtask 끝 |
| Solid | `batch(() => ...)` | dirty set | batch 끝 |
| Compose | `Snapshot.withMutableSnapshot { ... }` | snapshot diff | apply 시 |
| React 18 | (암묵, 모든 set) | sync lane / transition lane | render 끝 |
| React `startTransition` | 우선순위 분리 | concurrent lane | 별도 우선순위 |
| MySQL | `BEGIN; ... COMMIT;` | undo/redo log | COMMIT |
| PostgreSQL | 동상 | WAL | COMMIT |

핵심: **"큐에 모으고, 끝에서 한 번 공개"**.

### React 18 automatic batching의 *경계*

React 18은 promise 콜백, setTimeout, native 이벤트에서도 batch한다. 그런데 *외부 store*(zustand, redux, 자체 EventEmitter)는 자기 알림 메커니즘으로 동작하므로 React가 batch할 수 없다. 외부 store가 렌더 *도중* 변하면 → ch04(tearing).

### MobX `action`이 보장하는 것

```js
import { makeAutoObservable, runInAction, autorun } from "mobx";

class Form {
  first = ""; last = ""; email = "";
  constructor() { makeAutoObservable(this); }
  get summary() { return `${this.first} ${this.last} <${this.email}>`; }
}
const f = new Form();
autorun(() => console.log("summary:", f.summary));
// summary:   <>

runInAction(() => {
  f.first = "Ada";
  f.last = "Lovelace";
  f.email = "ada@example.com";
});
// summary: Ada Lovelace <ada@example.com>   ← 단 한 번
```

`runInAction` 없이 세 줄을 그냥 쓰면 `autorun`이 세 번 실행되고 *중간 상태*가 두 번 노출된다. action 안에서는 변경이 누적되고 끝에서 한 번만 reaction이 돈다.

### Compose Snapshot의 batch

```kotlin
Snapshot.withMutableSnapshot {
    first.value = "Ada"
    last.value = "Lovelace"
    email.value = "ada@example.com"
}  // apply: 다른 스냅샷/관찰자에게 한 번에 보임
```

여기서 Compose는 한 걸음 더 나아간다 — `withMutableSnapshot`은 *분기된 스냅샷*을 만들어 변경을 그 안에서 누적한다. apply 시 충돌 검사 후 합쳐진다. **이것이 DB MVCC의 트랜잭션과 거의 정확히 같은 구조** (다음 챕터의 ★).

### DB 트랜잭션과의 정렬

```sql
BEGIN;
  UPDATE users SET first_name = 'Ada'      WHERE id = 1;
  UPDATE users SET last_name  = 'Lovelace' WHERE id = 1;
  UPDATE users SET email      = 'ada@...'  WHERE id = 1;
COMMIT;
```

다른 세션(READ COMMITTED 이상)에서는 *세 컬럼이 동시에 새 값으로 정착*되는 것으로 보인다. UI에서 `runInAction`이 외부에 한 번만 공개하는 것과 같다.

## 💻 실험으로 확인하기

### React 17 vs 18 — non-React 이벤트

```jsx
// React 17
setTimeout(() => {
  setA(1); // render 1
  setB(2); // render 2  ← 중간 상태 노출
}, 0);

// React 18: 같은 코드가 render 1번. 자동 batch.
```

### 강제 flush로 batch 깨기

```jsx
import { flushSync } from "react-dom";
flushSync(() => setA(1));  // 여기서 즉시 렌더
setB(2);                   // 다음 batch
```

`flushSync`는 *batch를 명시적으로 깨야 할 때*만 (예: DOM 측정 후 다음 set) 쓴다. 글리치 위험을 다시 들여놓는 의미.

### Solid `batch`

```js
import { batch, createSignal, createEffect } from "solid-js";
const [a, setA] = createSignal(0);
const [b, setB] = createSignal(0);
createEffect(() => console.log("ab=", a() + b()));
// ab= 0
batch(() => { setA(1); setB(2); });
// ab= 3   ← 한 번만
```

### DB 트랜잭션 + 격리 수준 비교

```sql
-- 세션 1
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
-- (commit 전)

-- 세션 2
SELECT balance FROM accounts WHERE id = 1;
-- READ COMMITTED: 옛 값 보임 (트랜잭션 중간 차단)
-- READ UNCOMMITTED: 중간 값 보임 (글리치, dirty read)
```

UI에서 `batch` 없이 set을 흘리는 것은 *READ UNCOMMITTED* 수준의 일관성과 같다. `batch`는 *READ COMMITTED*에 해당한다.

## 📊 측정/비교

| 항목 | React 18 batch | MobX `action` | Solid `batch` | Compose `withMutableSnapshot` | SQL 트랜잭션 |
|---|---|---|---|---|---|
| 묶음 단위 | 콜스택 동기 + microtask | 함수 호출 | 함수 호출 | 람다 블록 | BEGIN..COMMIT |
| 중간 상태 노출 | 차단 | 차단 | 차단 | 차단 (자기 스냅샷에만 보임) | 차단 (격리 수준) |
| 부분 실패 | 부분 적용 | 부분 적용 | 부분 적용 | apply 안 하면 폐기 | ROLLBACK |
| 중첩 | OK | OK (가장 바깥에서 flush) | OK | OK (자식 스냅샷) | savepoint |
| 비동기 가로지름 | ✅ 18에서 자동 | `action` 안에 `await` 시 주의 | ✅ | ✅ | 트랜잭션이 비동기 안에서 계속됨 |

## 🤔 트레이드오프

- **batch 안의 비동기:** `await` 이후는 *다른 task*다. MobX는 `flow` 또는 `runInAction` 재호출이 필요. React는 promise 콜백을 자동 batch하지만 *논리적 트랜잭션*은 사용자가 관리해야 한다.
- **명시 vs 암묵 batch:** React/Vue는 암묵, MobX/Solid는 명시 함수. 암묵은 직관적이지만 *언제 flush되는지* 추적이 어려울 때 디버그가 까다롭다.
- **부분 실패 처리의 빈자리:** UI batch에 진짜 롤백이 없다. 예외가 나면 *이미 적용된 변경*이 남는다. → Compose Snapshot의 명시 `apply`/`dispose`는 이를 메운다 → 4장.
- **batch가 일관성의 전부는 아니다:** batch는 *쓰기 쪽*의 일관성. *읽기 쪽*의 일관성(렌더 중에 다른 스냅샷을 보지 않기)은 별개 — ch04 tearing.

## 📌 핵심 정리

- batch = 묶기 + 외부 차단 + 끝에서 한 번 공개.
- 글리치(02) 방지는 *순서*, batch(03)는 *원자성*. 둘이 합쳐져야 *일관된 전파*가 완성된다.
- DB 트랜잭션은 UI batch의 *더 엄격한 형제* — 부분 실패까지 다룬다.

**다음 문서 예고 →** 쓰기를 잘 묶어도, *읽는 쪽*에서 한 화면이 두 시점을 섞어 본다면? React 동시 렌더의 **tearing**이 바로 그 문제.

## 🤔 생각해볼 문제

1. `runInAction` 안에서 `await fetch(...)`를 하면 그 *뒤*의 set이 같은 action에 속하는가?
2. React 18이 batch를 promise 콜백까지 확장했음에도 `useSyncExternalStore`가 여전히 필요한 이유는?
3. SQL의 `SAVEPOINT`는 UI의 어떤 패턴에 대응하는가? (또는 UI에 진짜로 대응이 없을까?)

<details>
<summary>💡 해설</summary>

1. **아니다.** `await` 이후는 별도의 microtask 시점이고 MobX는 그 set들을 *batch 밖*으로 본다. 해결: `flow`/`flowResult` 또는 `await` 뒤에 다시 `runInAction(() => { ... })` 감싸기.

2. batch는 *React가 일으킨 변경*에만 적용된다. 외부 store가 *렌더 중* 스스로 변하면 batch와 무관 — 다른 컴포넌트가 다른 시점을 본다 (tearing). `useSyncExternalStore`는 *읽기 쪽* 일관성을 책임진다.

3. `SAVEPOINT`는 *부분 롤백*. UI에서 가장 가까운 것은 Compose의 *중첩 스냅샷* — 자식 스냅샷을 폐기하면 부모는 영향 없음. 일반 React/MobX에는 대응이 없다 — 부분 실패 시 *수동 복원* 책임.
</details>

---

<div align="center">

**[⬅️ 이전: 글리치](./02-glitches.md)** | **[다음: UI tearing ➡️](./04-ui-tearing.md)**

</div>
