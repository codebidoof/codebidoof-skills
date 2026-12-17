# Write Handoff — 전체 지침

새 Claude Code 세션이 맥락을 잃거나, 실수를 반복하거나, 결정을 다시 발견하지 않고 이 작업을 이어가는 데 필요한 모든 것을 보존하는 구조화된 핸드오프 문서를 생성하라.

## 1단계: 컨텍스트 자동 수집

모든 데이터를 자동으로 수집하라 — 사용자를 인터뷰하지 **마라**. 가능하면 다음을 병렬로 실행하라:

### Git 상태
```bash
git branch --show-current
git status
git log --oneline -20
git log --oneline main..HEAD  # commits on this branch (adjust base branch if needed)
git diff --stat main..HEAD    # files changed on this branch
```

### 빌드 & 테스트 상태
- 프로젝트의 빌드 명령을 실행하라(빌드 파일에서 감지: `./gradlew build`, `npm run build`, `cargo build` 등)
- 프로젝트의 테스트 스위트를 실행하라(감지: `./gradlew test`, `npm test`, `cargo test` 등)
- 통과/실패 개수와 모든 오류 출력을 기록하라

### 세션 컨텍스트 (대화 기록에서)
대화 전체를 검토하여 다음을 추출하라:
- **목표:** 사용자가 무엇을 달성하라고 요청했고 왜인지
- **완료된 작업:** 무엇을 했는지, 어떤 순서로
- **효과가 있었던 것:** 성공한 접근 방식, 패턴, 라이브러리
- **실패한 것:** 시도했다가 포기한 접근 방식 — **정확한 오류 메시지**를 포함하여 왜 실패했는지 기록하라(예: "HTTP 호출이 실패했다"가 아니라 `HttpException: 401 Unauthorized at AuthApi.kt:20`)
- **내린 결정:** 대안들 사이의 모든 선택과 그 근거
- **블로커:** 해결되지 않았거나 진행을 막는 모든 것

### 파일 스캔
- `git diff --stat`과 대화 맥락에서 수정된 파일의 전체 목록을 작성하라
- 수정된 파일에서 `TODO`, `FIXME`, `HACK`, `XXX` 마커를 grep하라

### 핵심 인터페이스 & 함수 시그니처
- 대화와 수정된 파일에서 다음 세션이 알아야 할 중요한 인터페이스, 타입 정의, 함수 시그니처, 또는 계약을 식별하라
- 이것들은 실제 소스 코드에서 읽어라 — 기억에 의존해 바꿔 쓰지 마라
- 다음 세션이 호출하거나 수정해야 할 모든 함수의 함수 시그니처(이름, 매개변수, 반환 타입)를 포함하되 — **함수 본문은 절대 포함하지 마라**
- 목표: 다음 에이전트가 모든 파일을 읽지 않고도 API 표면을 볼 수 있게 하는 것

## 2단계: 파일 이름 결정

- **디렉터리:** 프로젝트 루트의 `handoffs/`. 존재하지 않으면 생성하라.
- **패턴:** `HANDOFF-<task-slug>-<YYYY-MM-DD>.md`
- **작업 슬러그:** 사용자의 설명에서 도출하라(예: "create handoff for sync" → `sync`). 명시적인 이름이 없으면 브랜치 이름에서 추론하라. kebab-case를 사용하고 짧게 유지하라(1-3단어).
- **충돌:** `HANDOFF-<slug>-<date>.md`가 이미 존재하면 `-02`, `-03` 등을 덧붙여라.

## 3단계: 문서 작성

이 템플릿을 정확히 사용하라. 모든 섹션은 필수다 — 섹션이 정말로 비어 있다면 "Nothing notable."이라고 써라.

```markdown
# Handoff: <Task Name>
> Generated: <YYYY-MM-DD HH:MM> | Branch: `<branch>` | Status: <in-progress|blocked|ready-for-review>

## Goal
What we're trying to accomplish and why. 1-3 sentences.

## Progress Summary
High-level status: what phase of work is done, overall shape of what remains.

## Completed Work
- [Logical chunk of work] — files: `path/to/file.kt`, `path/to/other.kt`
- [Another chunk] — files: `...`

## What Worked
- [Approach/pattern/tool that succeeded and should be reused]
- [Another success]

## What Failed
- [Approach tried and abandoned] — **Why it failed:** [exact error message with file:line if applicable]
- [Another failed approach] — **Why it failed:** [exact error message with file:line if applicable]

## Decision Log
| Decision | Options Considered | Choice | Rationale |
|----------|-------------------|--------|-----------|
| [What was decided] | [Option A, Option B, ...] | [What we chose] | [Why] |

## Key Interfaces & Function Signatures
Paste actual signatures/contracts/type definitions from source code.
NO full code dumps and NO function bodies — just the minimal API surface the next session needs to call into or match.

Example:
\`\`\`kotlin
// SyncRepository.kt
suspend fun syncAll(force: Boolean = false): Result<SyncReport, SyncError>
suspend fun syncSince(lastSync: Instant): Result<SyncReport, SyncError>

// SyncError.kt
sealed interface SyncError {
    data class Network(val code: Int, val message: String): SyncError
    data object Unauthorized: SyncError
}
\`\`\`

## Files Modified
**Feature code:**
- `path/to/file.kt` — [brief description of change]

**Tests:**
- `path/to/test.kt` — [brief description]

**Config/Build:**
- `build.gradle.kts` — [brief description]

## Git State
- **Branch:** `<branch-name>`
- **Ahead/behind:** X ahead of main, Y behind
- **Uncommitted changes:** [list files or "Working tree clean"]
- **Recent commits on branch:**
  - `abc1234` — commit message
  - `def5678` — commit message

## Build & Test State
- **Build:** [passes | fails — paste exact error message with file:line]
- **Tests:** [X passing, Y failing]
  - Failing: `TestClass.testMethod` — exact assertion/error message, e.g. `expected 200 but was 401 at AuthApiTest.kt:45`

## Known Issues & Blockers
- [Issue or blocker, with context]

## Next Steps
1. **[Task description]** — files: `path/to/file.kt`, `other/file.kt` — [gotchas/dependencies]
2. **[Task description]** — files: `...` — [gotchas/dependencies]
3. **[Task description]** — files: `...` — [gotchas/dependencies]
```

## 품질 규칙

- **정보를 절대 지어내지 마라.** 대화 기록에 있거나 git/빌드/코드에서 발견할 수 있는 것만 포함하라.
- **2분 안에 훑어볼 수 있게.** 간결하게 — 문단보다 글머리 기호를 써라.
- **"What Failed"는 필수다.** 이것이 가장 가치가 높은 섹션이다. 네가 경고하지 않으면 다음 세션은 **반드시** 같은 것을 시도할 것이다.
- **Decision Log는 모든 행에 근거가 필요하다.** 근거 없는 결정은 쓸모없다.
- **Key Interfaces는 실제 코드에서.** 소스를 읽고, 실제 함수 시그니처(이름, 매개변수, 반환 타입)를 붙여 넣어라. 함수 본문은 절대 포함하지 마라 — 계약만. 다음 에이전트는 구현 방식이 아니라 호출 방법을 알아야 한다.
- **항상 정확한 오류 메시지.** "오류가 발생했다"나 "HTTP 호출이 실패했다"라고 절대 쓰지 마라. `HttpException: 401 Unauthorized at AuthApi.kt:20`이나 `Unresolved reference: syncAll at SyncRepository.kt:34`라고 써라. 파일, 줄 번호, 실제 메시지를 포함하라. 이것은 협상의 여지가 없다.
- **Next Steps는 구체적인 파일을 참조한다.** "기능을 마무리하라" 같은 모호한 단계는 가치가 없다.
- **디스크에만 써라.** 핸드오프 파일을 자동 커밋하지 **마라**.

## 작성 후

사용자에게 알려라:
- 생성된 핸드오프 파일의 경로
- 그 안에 무엇이 있는지 2-3문장 요약
- 다음과 같이 재개할 수 있음을 상기시켜라: "resume from the <task-slug> handoff"
