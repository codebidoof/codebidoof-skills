---
name: react-unit-testing
description: |
  React/TypeScript SPA를 위한 단위 테스트 - 먼저 적대적인 "이걸 어떻게 깨뜨릴까?" 방법론, 그다음 Vitest, it.each, 고정된 시스템 시간과 시간대를 사용하는 페이크(fake) 타이머, 프로젝트 자체 모듈에 대한 vi.mock 금지, 그리고 선택적인 Stryker 뮤테이션 테스트 단계(명시적으로 요청될 때만). 모든 스위트는 파괴 벡터(break vector)를 열거하는 것으로 시작한다 - UTF-16 문자열 길이와 이모지, locale에 민감한 대소문자와 정렬, Number('') === 0, 부동소수점과 안전하지 않은 정수, Date 파싱과 시간대, falsy인 0과 '', 입력을 변경하는 sort 같은 JavaScript 특유의 것들에 더해 경계, 불가능한 상태 전이, 잘못된 형식의 API 데이터 - 그리고 서로 구별되고 겹치지 않는 테스트 각도만 남긴다. 단위 테스트는 아무것도 렌더링하지 않고 I/O를 하지 않는다 - DOM 렌더링, 네트워크, MSW, 스토리지, 실제 시계 모두 없다. reducer, mapper, Zod 스키마, search param 스키마, validator, formatter, util, 오류 매핑, 또는 모든 순수 함수에 대한 테스트를 작성하거나 리뷰할 때마다 이 스킬을 사용하라. "단위 테스트", "리듀서 테스트해 줘", "매퍼 테스트해 줘", "스키마 테스트해 줘", "이 함수 테스트해 줘", "이 로직 테스트해 줘", "Vitest", "it.each", "페이크 타이머", "vi.useFakeTimers", "setSystemTime", "엣지 케이스", "이거 깨뜨려 봐", "뮤테이션 테스트", "Stryker", "테스트 작성해 줘" 같은 문구에서 트리거하라.
---

# React 단위 테스트

## 핵심 방법론 — 코드를 깨뜨리고 싶은 사람으로서 테스트하라

**이 스킬의 다른 어떤 것보다 먼저 이것을 읽어라. 이것은 네가 작성하는 모든 테스트에 적용되며, 설정, 라이브러리, 문법에 관한 어떤 질문보다도 앞선다.**

한 단위에 대해 테스트를 하나라도 작성하기 전에 역할을 바꿔라. 너는 코드가 작동함을 보여주는 작성자가 아니다. 너는 이 코드를 건네받고, 그것이 잘못된 답을 내거나, 잘못된 것을 보여주거나, 거부해야 할 입력을 받아들이게 만들라는 대가를 받은 적대자다. 버그가 그 안에 있다고 가정하라. 네 일은 그것을 드러내는 입력, 순서, 상태를 찾는 것이다.

아래의 모든 것은 세 가지 규칙이 지배한다:

1. **적대자 먼저.** 테스트 코드를 작성하기 전에 파괴 벡터를 *글로* 열거하라. 정상 경로(happy path)는 목록의 한 항목일 뿐, 출발점이 아니다.
2. **창의적으로 끝까지 파고들기.** 뻔한 엣지 케이스는 작성자가 이미 처리한 것들이다. 버그는 아무도 상상하지 못한 경우에 산다: 제목 길이 제한 속의 이모지, DST 변경에 걸리는 날짜, 타입은 `string`이라는데 `null`을 보내는 API, 두 번 디스패치된 같은 action. 그런 것들을 의도적으로 사냥하라.
3. **테스트당 하나의 각도.** 모든 테스트는 다른 어떤 테스트도 다루지 않는 각도에서 단위를 공격해야 한다. 모두 같은 이유로 실패하는 스무 개의 테스트는 사본이 열아홉 개 딸린 하나의 테스트다.

### 1단계 — 공격 표면을 파악하라

명시적으로 나열하라:

- 모든 export된 함수와 그것이 받는 모든 파라미터.
- 모든 결과: 각 반환 형태, 각 throw되는 오류, reducer가 도달할 수 있는 각 상태.
- 코드 바깥에서 오는 모든 입력: API JSON, URL search param, 폼 입력, `navigator.languages`.
- 모든 암묵적 입력: 현재 시간, 시간대, 활성 언어, 기본 파라미터 값.

### 2단계 — 각 항목에 대해 물어라: "이걸 어떻게 깨뜨릴까?"

먼저 파괴 벡터를 평범한 목록으로, 산문으로 적어라. 목록이 더 이상 늘어나지 않을 때까지 계속 물어라. 그런 다음에야 살아남은 벡터마다 하나씩 `it(...)` 블록을 작성하라.

유용한 적대자 질문:

- 어떤 입력이 이 함수의 인자에 대한 가정을 거짓으로 만드는가?
- 어떤 값이 TypeScript 타입으로는 합법이지만 도메인에서는 불법인가?
- API가 타입이 허용하지 않는 무엇을 보내는가(`null`, 누락된 key, 알 수 없는 enum 값)?
- 정확히 경계에서, 그리고 경계를 한 단계 넘어서 무슨 일이 일어나는가?
- 이 action이 두 번 도착하면? 그것이 말이 안 되는 상태에서 도착하면?
- 이 필드에 입력하는 사용자나, 이 URL을 손으로 편집하는 사용자는 무엇을 보낼까?

### 3단계 — 파괴 벡터 카탈로그

매번 이것을 훑어라. 모든 범주가 모든 단위에 적용되는 것은 아니지만, 각 범주를 반드시 *고려*하고 의식적으로 건너뛰어야 한다. 잊어버려서는 안 된다.

**텍스트와 문자열 입력**

- 빈 문자열, 공백만 있는 문자열, 앞뒤 공백. 검증 전에 *그리고* 전송 전에 trim되는가?
- **길이는 UTF-16 단위다.** `'👍🏽'.length === 4`, `'👨‍👩‍👧‍👦'.length === 11`. 모든 최대 길이, 자르기, "남은 글자 수" 카운터는 파괴 벡터다. 백엔드가 세는 방식과 일치하는가? 사용자가 한 글자로 보는 것은 grapheme이다(`Intl.Segmenter`).
- `slice`로 자르면 이모지나 surrogate pair가 반으로 잘릴 수 있다.
- 라틴 문자가 아닌 문자 체계, 오른쪽에서 왼쪽으로 쓰는 텍스트, 결합 문자(하나의 코드 포인트인 `'é'` 대 `e` + U+0301; 동등성이나 검색이 중요한 곳에서는 어디든 `normalize('NFC')`).
- **대소문자는 locale에 민감하다.** `'I'.toLocaleLowerCase('tr') === 'ı'`, `'ß'.toUpperCase() === 'SS'`. 대소문자를 구분하지 않는 비교는 `sensitivity: 'accent'`를 쓴 `localeCompare`나 양쪽에 고정된 방식을 사용한다.
- `<`나 기본 `sort()`로 **텍스트를 정렬**하면 코드 단위 순서가 된다(`'Z' < 'a'`, `'é'`가 `'z'` 뒤). 사용자에게 보이는 정렬은 `Intl.Collator`를 사용한다.
- `trim()`이 제거하지 않는 공백: zero-width space(U+200B). Bidi override(U+202E).
- URL에 들어가게 되는 문자열: `/`, `?`, `#`, `%`, 공백.

**숫자**

- `Number('') === 0`, `Number(' ') === 0`, `Number(null) === 0`, `parseInt('12abc') === 12`, `Number('1e3') === 1000`. 사용자 입력이나 search param을 파싱하는 모든 곳.
- `NaN`은 `typeof x === 'number'`를 통과하고 모든 비교에서 실패한다.
- 부동소수점: `0.1 + 0.2 !== 0.3`. 금액과 백분율은 파괴 벡터다.
- `Number.MAX_SAFE_INTEGER`(2^53 − 1)보다 큰 정수는 정밀도를 잃는다. 그만큼 클 수 있는 API의 ID는 문자열로 유지되어야 한다.
- `0`과 `-0`, 0으로 나눈 `Infinity`, 양수만 의미가 있는 곳의 음수 값.

**Truthiness와 nullish 값**

- `0`, `''`, `false`는 falsy다. `0`이나 `''`가 유효한 값일 때 `if (count)`와 `value || fallback`은 버그다. `??`와 명시적 검사를 사용하라.
- `null` 대 `undefined` 대 누락된 key: API에서 오는 세 가지 서로 다른 것인데, 종종 하나로 처리된다.

**날짜와 시간**

- `new Date('2026-03-29')`는 UTC 자정이고, `new Date('2026-03-29T00:00')`는 로컬 자정이다. UTC 서쪽 시간대에서는 첫 번째가 전날이다.
- DST 변경: 23시간이나 25시간인 날, 존재하지 않는 로컬 시간(봄 변경 시의 02:30).
- `new Date('garbage')`는 throw하지 않는다. `getTime()`이 `NaN`인 Invalid Date를 반환한다.
- `new Date(y, m, d)`에서 월은 0부터 시작한다.
- "오늘", "어제", 상대 시간: 정확히 자정, 그 1밀리초 전과 후. 연도 경계.
- 포맷팅은 활성 언어에 의존한다. 머신의 언어가 아니라 테스트가 설정한 언어로 테스트하라.

**컬렉션**

- 비어 있음, 원소 하나, 정확히 한도, 한도 + 1.
- 중복, 대소문자나 정규화만 다른 중복도 포함.
- `sort()`, `reverse()`, `splice()`는 입력을 변경한다. 단위가 호출자의 배열(또는 Query 캐시)을 방금 바꿔버렸는가? `toSorted`, `toReversed`, `toSpliced`를 사용하라.
- 목록에 존재하지 않는 ID, 존재하는 ID와 없는 ID의 혼합.
- 재정렬(drag & drop): 첫 번째와 마지막 위치로 이동, 같은 위치로 이동, 목록 간 이동, 끝을 넘어선 인덱스.

**Reducer와 상태 머신**

- 모든 action을 그것이 도착할 수 있는 모든 상태에서, 말이 안 되는 상태도 포함하여(보류 중인 삭제가 없을 때 삭제 확인).
- 같은 action을 연달아 두 번.
- 입력 상태는 변경되지 않는다. 그것을 동결하고(`Object.freeze`, 중첩 값에 대해서는 깊게) 그 위에서 reducer를 실행하라.
- 불가능해야 하는 전이.

**외부에서 온 데이터 (스키마, mapper, search param)**

- 누락된 필수 필드, nullable이 아닌 곳의 `null`, 잘못된 타입(`5` 대신 `"5"`).
- 알 수 없는 enum 값: 의도대로 fallback되는가, 아니면 `serialization`으로 실패하는가?
- 추가 필드: 통과되지 않고 제거된다.
- offset 없는 날짜, 다른 offset을 가진 날짜, 유효하지 않은 날짜.
- 손으로 편집된 search param: 알 수 없는 값, 잘못된 타입, 두 번 반복된 값. 각각은 기본값으로 fallback된다.

**보안 관련 헬퍼**

- 리다이렉트와 URL 검사: `//host`, `/\host`, `https://host`, `javascript:`, 대소문자 혼합(`JaVaScRiPt:`), 앞쪽 공백과 제어 문자, 인코딩된 형태(`%2F%2F`).

### 4단계 — 구별되는 각도만

> **프로덕션 코드의 단일 변경이 두 테스트를 같은 이유로 실패하게 만든다면, 두 테스트는 중복이다.**

테스트를 확정하기 전에, 이 테스트가 — 그리고 오직 이 테스트만이 — 지키는 구체적인 동작, 분기, 줄을 이름으로 말하라. 말할 수 없다면, 그 테스트는 자리를 차지할 자격이 없다.

| 중복 | 구별됨 |
|---|---|
| 하나의 `trim().min(1)`을 거치는 `rejects an empty title` + `rejects a whitespace title` | `rejects a whitespace-only title` + `counts an emoji title by what the backend counts` |
| 같은 `return 'unknown'`에 걸리는 세 가지 알 수 없는 status에 대한 세 테스트 | 알 수 없는 4xx에 대한 테스트 하나 + 나열된 것 외의 5xx에 대한 테스트 하나 |
| `maps a note` + `maps a note and returns it` | `maps a null archivedAt to null` + `parses an offset date to the same instant` |

**여러 데이터 포인트에 걸친 하나의 각도**가 있을 때 **`it.each`**를 사용하라(같은 fallback에 걸리는 잘못된 형식의 search 값 열두 개). 여러 다른 각도를 하나의 테스트에 몰래 끼워 넣는 데 사용하지 마라. 그것들은 각자의 이름을 가질 자격이 있다. 테스트 이름이 파괴 벡터를 문서화하기 때문이다.

```ts
it.each(['', '  ', 'abc', '-1', '1.5', 'NaN', 'Infinity'])(
  'falls back to page 1 for page=%j',
  (page) => {
    expect(noteListSearchSchema.parse({ page }).page).toBe(1)
  },
)
```

### 5단계 — 종료 조건

스위트는 **단위의 공개 계약을 바꾸지 않고는 단위를 깨뜨릴 또 다른 방법을 말할 수 없을 때** 완성된다. 파괴 벡터가 export를 통해 관찰될 수 없다면, 보통 필요한 것은 더 적은 테스트가 아니라 단위를 쪼개거나 더 많은 정보를 반환하게 하는 것이다.

---

## 여기서 단위 테스트란 무엇인가

단위 테스트는:

- 함수를 import하고 호출한다. 아무것도 렌더링하지 않는다.
- **I/O를 하지 않는다**: `fetch` 없음, MSW 없음, `localStorage` 없음, 실제 타이머 없음, 실제 시계 읽기 없음.
- 그 경계를 넘지 않는 한, 여러 실제 모듈을 함께 사용할 수 있다(스키마를 호출하는 mapper).

| 테스트 | 종류 |
|---|---|
| Reducer, mapper, status-to-kind 매핑, 필터, search param 스키마, 폼 스키마 | ✅ 단위 (이 스킬) |
| prop과 함께 렌더링된 Screen, MSW를 쓴 Root나 라우트 | ❌ 컴포넌트 테스트 (**react-integration-testing**) |
| MSW를 대상으로 한 API 함수나 HTTP 클라이언트 | ❌ 통합 테스트 (**react-integration-testing**) |
| `renderHook`을 통한 view-model 훅 | ❌ 컴포넌트 테스트. 그것의 Root를 통해 테스트하는 것을 선호하라 |

단위 테스트가 보여줄 **수 없고**, 대신 통합 테스트가 다뤄야 하는 것: 올바른 요청이 전송되는지, 캐시가 무효화되는지, UI가 오류를 보여주는지, 폼이 올바른 값을 제출하는지.

---

## 스택

| 관심사 | 도구 |
|---|---|
| 러너, assertion | Vitest (`describe`, `it`, `expect`) |
| 여러 데이터 포인트, 하나의 각도 | `it.each` |
| 시간 | `vi.useFakeTimers()` + `vi.setSystemTime(...)` |
| 시간대 | Vitest 설정에서 고정 (`test.env.TZ`) |
| 단위에 전달되는 콜백 | `vi.fn()`, 호출된 인자를 assert |

- **프로젝트 자체 모듈을 `vi.mock`하지 마라.** 단위에 모듈 교체가 필요하다면, 그것은 I/O를 하는 것이며 MSW를 쓴 통합 테스트에 속하거나, I/O를 파라미터로 전달받아야 한다.
- **실제 시간이 아니라 항상 가짜 시간.** 테스트 대상 코드는 `Date.now()`나 `new Date()`를 자유롭게 호출한다. 테스트는 `vi.setSystemTime(new Date('2026-01-15T10:00:00Z'))`로 그것을 고정하고 `afterEach`에서 `vi.useRealTimers()`로 복원한다.
- Vitest 설정에서 **시간대를 UTC가 아닌 것으로 고정하라**(예를 들어 `Europe/Berlin`). 그래야 UTC에서만 작동하는 코드가 사용자 앞이 아니라 테스트에서 실패한다.
- 순수 테스트는 jsdom 없이 실행할 수 있다(`.test.ts` 파일을 위한 별도의 Vitest 프로젝트, 또는 파일 맨 위의 `// @vitest-environment node`). 더 빠르게 실행된다.
- 로직에 대해 스냅샷 테스트를 쓰지 마라. 중요한 값을 assert하라.

---

## 단위 테스트의 위치

- 테스트 대상 파일 옆: `noteMapper.ts` → `noteMapper.test.ts`.
- `describe`는 단위의 이름을 붙인다. `it`은 동작을 설명하는 문장이다: `it('keeps the selection when a note is deleted that was not selected')`.
- 공유 테스트 데이터 빌더(`aNote({ title: 'x' })`)는 기능 안에 둔다. 예를 들어 `src/features/<feature>/testing/`. core 타입을 위한 공유 빌더는 `src/core/testing/`에 둔다.

---

## 예시

### Reducer

```ts
describe('noteListReducer', () => {
  const frozen = (state: NoteListReducerState) =>
    Object.freeze({ ...state, selectedIds: new Set(state.selectedIds) })

  it('ignores a delete confirmation when no delete is pending', () => {
    const state = frozen(initialNoteListState)

    const next = noteListReducer(state, { type: 'deleteConfirm', noteId: 'n1' })

    expect(next).toEqual(initialNoteListState)
  })

  it('leaves selection mode when the last selected note is toggled off', () => {
    const state = frozen({ ...initialNoteListState, isSelecting: true, selectedIds: new Set(['n1']) })

    const next = noteListReducer(state, { type: 'selectionToggle', noteId: 'n1' })

    expect(next.isSelecting).toBe(false)
    expect(state.selectedIds).toEqual(new Set(['n1']))
  })
})
```

### Mapper와 스키마

```ts
describe('toNote', () => {
  it('keeps the instant of a date with a non-UTC offset', () => {
    const dto = noteDtoSchema.parse(aNoteDto({ updatedAt: '2026-03-29T01:30:00+02:00' }))

    expect(toNote(dto).updatedAt.toISOString()).toBe('2026-03-28T23:30:00.000Z')
  })

  it('maps a null archivedAt to null instead of the epoch', () => {
    const dto = noteDtoSchema.parse(aNoteDto({ archivedAt: null }))

    expect(toNote(dto).archivedAt).toBeNull()
  })
})
```

fixture를 생성된 스키마를 통해 파싱하라. 그래야 mapper가 프로덕션에서 받는 것과 정확히 같은 것을 받는다. 생성된 스키마 자체를 단위 테스트하지 마라. 프로젝트가 작성하거나 확장한 스키마만 테스트하라(enum fallback 같은).

---

## 선택적 검증 — 뮤테이션 테스트

스위트가 green이 되면, Stryker(Vitest 러너를 쓴 `@stryker-mutator/core`)로 하는 뮤테이션 테스트 단계가 스위트가 완전한지에 대한 가장 강력한 검사다. **사용자가 요청할 때만** 실행하라. 뮤턴트가 살아남으면, 그것을 잡았어야 할 테스트를 고치거나, 놓친 파괴 벡터에 대한 테스트를 추가하라. 동작이 관찰 불가능해서 살아남은 뮤턴트는 보통 단위에 새로운 관찰 지점이 필요하다는 뜻이다.

- Tailwind 클래스 문자열(`className`, `cn()`, `cva()` 인자) 안의 뮤턴트는 동작에 대해 아무것도 말해주지 않는다. 그것들을 위해 테스트를 작성하지 말고 설정에서 무시하라.
- 반복 실행에는 incremental 모드를 사용하여, 변경된 코드와 테스트만 다시 테스트되게 하라.

---

## 안티패턴

| 안티패턴 | 대신 할 일 |
|---|---|
| `vi.mock('../api/notesApi')` | 통합 테스트에서 MSW를 쓰거나, 의존성을 전달받아라 |
| 테스트 안의 `Date.now()`, 또는 머신의 시간대에 의존 | `vi.setSystemTime`과 고정된 `TZ` |
| 정상 경로만 assert | 먼저 파괴 벡터 카탈로그를 훑어라 |
| ASCII만, 양수만, 중간 범위 값만 | 모든 텍스트 입력은 이모지/유니코드 케이스를, 모든 숫자는 경계 케이스를 받는다 |
| reducer 출력의 스냅샷 | 바뀐 필드와 바뀌면 안 되는 필드를 assert하라 |
| Root가 같은 동작을 보여주는데 `renderHook`으로 훅을 테스트 | Root의 컴포넌트 테스트 |
| 같은 한 줄 변경으로 실패하는 여러 테스트 | 하나만 남기고, 나머지는 새로운 각도에 써라 |
| 방금 읽은 구현을 보고 테스트 작성 | 먼저 계약에서 파괴 벡터를 열거하라 |
