---
name: architecture-decision-record
description: >
  docs/decisions 아래에 MADR 형식의 아키텍처 결정 기록(Architectural Decision Record, ADR)을 만든다.
  프로젝트에서 아키텍처 결정이 내려지고 있거나 방금 내려졌을 때마다 이 스킬을 사용하라 —
  데이터베이스, 프레임워크, 라이브러리, 언어, 통신 프로토콜, 인증 방식, 아키텍처 패턴/스타일,
  빌드 또는 배포 전략, API 형태, 또는 그 밖에 되돌리기 어렵고 프로젝트의 모양을 결정하는 기술적 선택을
  고르는 경우 — 사용자가 "ADR"이라고 말하지 않더라도 사용하라.
  "ADR 만들어 줘", "결정 기록 작성해 줘", "이 결정 문서화해 줘", "이걸 MADR로 기록해 줘",
  "X에 대한 ADR 추가해 줘" 같은 명시적 요청에도 사용하라. 대화 중에 결정이 드러나면 기록되지 않은 채
  지나가게 두지 말고 이 스킬로 기록하자고 먼저 제안하라. 일상적인 코드 변경, 버그 수정,
  아키텍처와 무관한 선택에는 사용하지 마라.
---

# 아키텍처 결정 기록 (MADR)

이 스킬은 **MADR**(Markdown Any Decision Records) 템플릿을 사용해 아키텍처 결정 기록을 만들고,
번호가 매겨지고 승인된 뒤에는 변경되지 않는 markdown 파일로 저장한다. ADR은 *하나의* 아키텍처 결정을
담는다: 문제, 검토한 옵션, 선택한 옵션, 그리고 결과 — 그래서 미래의 유지보수자가 시스템이 *왜* 지금
모습인지 이해할 수 있게 한다.

ADR의 핵심은 형식이 아니라 추론이다. 정직하고 간결하게 유지하라. 사용자가 언급하지 않은 동인, 옵션,
결과를 지어내지 마라 — 물어보거나, 선택 섹션을 빼라.

## 언제 개입하는가

대화에서 아키텍처 결정이 내려지고 있거나 방금 확정되었을 때, 또는 사용자가 명시적으로 결정 기록을
요청할 때 개입하라. 결정은 되돌리는 비용이 크고 시스템의 구조, 품질 특성, 제약을 형성할 때 "아키텍처적"이다
(예시는 description 참고). 작고, 쉽게 되돌릴 수 있거나, 구조와 무관한 선택에는 ADR이 대개
과하다 — 노이즈를 만들지 말고 그렇다고 말하라.

**절대 말없이 파일을 쓰지 마라.** 항상 먼저 확인하라 (1단계).

## 워크플로

### 1. 의도와 상세 수준 확인

무엇이든 쓰기 전에 사용자에게 확인하라:

- 이 결정에 대한 기록을 실제로 원하는지 **여부**.
- **어느 수준의 상세도로.** 두 가지 수준을 제시하라:
  - **최소 (MADR light)** — Title, Context & Problem Statement, Considered Options, Decision
    Outcome, Consequences. (여기서도 Decision Drivers는 강력히 권장한다.) 대부분의
    일상적인 결정에 가장 적합하다.
  - **전체** — 위의 모든 것에 더해 선택 섹션: Metadata, Decision Drivers,
    Confirmation/Validation, Pros & Cons of the Options, More Information. 위험도가 높거나
    논쟁이 있어 대안들을 글로 비교할 가치가 있는 결정에 가장 적합하다.

사용자가 이미 수준을 암시했다면("just a quick record" → 최소; "document this thoroughly"
→ 전체) 그대로 따르고 간단히 확인하라.

### 2. 위치 결정

ADR은 사용자가 다른 디렉터리를 지정하지 않는 한 프로젝트 루트 기준 **`docs/decisions/`** 아래에 둔다.
사용자가 경로를 주면 그 경로를 사용하라.

### 3. 인덱스를 먼저 읽고 중복 확인

**`docs/decisions/index.md`**(또는 선택한 디렉터리의 `index.md`)를 찾아라.

- **존재하면 다른 무엇보다 먼저 읽어라.** 인덱스(와 기존 `NNNN-*.md`
  ADR 파일들)를 훑어 이제 기록하려는 결정과 **동일하거나 정면으로 모순되는** 결정이 있는지 찾아라 —
  같은 주제, 같거나 반대인 선택. 찾으면 **멈추고 사용자에게 알려라**:
  기존 ADR의 이름을 대고 다음 중 무엇을 원하는지 물어라:
  - **그래도 진행** (새 ADR 생성 — 예: 예전 결정을 재검토하는 경우),
  - 기존 ADR을 **대체(Supersede)** (새 ADR을 만들고 예전 것을
    `superseded by NNNN`으로 표시하며, 새 것에서 "Supersedes NNNN"으로 다시 링크), 또는
  - **취소**.
- 인덱스가 없으면, 계속하기 전에 디렉터리의 기존 `NNNN-*.md` 파일에서 명백한 중복이 있는지
  훑어보라.

### 4. 다음 고정 ID 계산

ID는 0으로 채운 **4자리** 숫자이며, 증가하고 절대 재사용하지 않는다.

- 디렉터리에서 `NNNN-*.md` 이름의 파일 중 가장 큰 `NNNN`을 찾아라
  (**`index.md`는 제외** — 번호가 붙지 않는다). 다음 ID = 최댓값 + 1.
- 아직 ADR이 없으면 **`0001`**부터 시작하라.
- 파일 이름 = `NNNN-<kebab-case-title>.md`, 예: `0001-use-postgresql-for-primary-storage.md`.

### 5. 빠진 정보만 수집

세션에서 이미 확정된 것은 모두 재사용하라 — 이미 가진 사실을 다시 묻지 **마라**.
그런 다음 선택한 상세 수준에서 아직 빠진 필드만 물어라. 사용자가 선택 부분을 건너뛸 수 있도록
무엇이 필수이고 무엇이 선택인지 명확히 밝혀라:

| 섹션 | 필수? |
|---|---|
| Title | **필수** |
| Metadata (status, date, deciders / consulted / informed) | 선택 |
| Context and Problem Statement | **필수** |
| Decision Drivers | 선택 (권장) |
| Considered Options | **필수** |
| Decision Outcome (근거 포함) | **필수** |
| Consequences (Good / Bad) | **필수** |
| Confirmation / Validation | 선택 |
| Pros and Cons of the Options | 선택 |
| More Information | 선택 |

각 섹션의 의미, 의도, 작성 예시는
[`references/madr-sections.md`](references/madr-sections.md)를 읽어라.

### 6. ADR 작성

[`assets/adr-template.md`](assets/adr-template.md)의 템플릿을 복사해서 채워라:

- 선택한 상세 수준을 사용하라 — **최소**의 경우 빈 플레이스홀더를 남기지 말고 선택 섹션을
  삭제하라.
- `date`는 `YYYY-MM-DD` 형식의 **오늘 실제 날짜**로 설정하라.
- 사용자가 아직 `proposed`(또는 `rejected`, `deprecated` 등)라고 말하지 않는 한 `status`의 기본값은
  `accepted`로 하라.
- 결과에는 `Good, because …` / `Bad, because …` 문구를 유지하라 — 정직한 트레이드오프
  사고를 강제한다.
- 파일을 `docs/decisions/NNNN-<kebab-title>.md`에 써라.

### 7. 인덱스 갱신 또는 생성

ADR 파일을 쓴 뒤:

- **`index.md`가 존재하면** → 최신 상태로 유지하라: 새 ADR의 행(ID, 제목, 상태,
  날짜, 링크)을 추가하고, 이 ADR이 다른 ADR을 대체한다면 대체된 항목의 상태도 갱신하라.
- **`index.md`가 존재하지 않으면:**
  - 이것이 프로젝트의 **첫 ADR**이라면(이번 것 이전에 다른 ADR 파일이 없었다면) →
    **인덱스를 만들지 사용자에게 물어라**. 그렇다고 하면
    [`assets/index-template.md`](assets/index-template.md)로 골격을 만들고 첫 행을 추가하라.
  - **다른 ADR이 이미 인덱스 없이 존재한다면** → 인덱스가 없는 것을 **의도적인 것**으로 간주하고
    만들지 **마라** (그리고 그것에 대해 잔소리하지 마라).

### 8. 보고

사용자에게 새 ADR의 경로, ID와 상태, 그리고 인덱스가 생성/갱신되었는지 알려라.

## 참고

- ADR 하나에 결정 하나. 대화에서 여러 개의 별개 결정이 확정되었다면 각각 ADR을 하나씩 만들어라
  (각각 증가하는 고유 ID를 받는다).
- 승인된 ADR은 역사적 기록이다 — 새 결정을 반영하려고 예전에 승인된 ADR을 다시 쓰지 마라.
  대신 그것을 대체하는 새 ADR을 만들어라.
