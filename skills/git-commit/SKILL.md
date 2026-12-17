---
name: git-commit
description: |
  현재 git 저장소의 커밋되지 않은 모든 변경을 하나 이상의 원자적인
  Conventional Commits로 커밋한다. 사용자가 "/git-commit", "내 변경 사항 커밋해 줘",
  "작업 커밋해 줘", "내가 한 작업 커밋으로 만들어 줘"라고 말하거나, 그 밖에 Claude에게
  보류 중인 작업을 커밋하라고 요청할 때 사용하라. 관련 없는 변경은 별도 커밋으로 나누고,
  Conventional Commit 메시지를 작성하며, 로컬 커밋에서 멈춘다 — 브랜치를 만들거나 push하지 않는다.
argument-hint: "[변경된 내용에 대한 선택적 컨텍스트]"
---

# Git Commit

## 개요

현재 저장소의 커밋되지 않은 모든 변경(staged, unstaged, untracked)을 살펴보고 하나 이상의 원자적인 Conventional Commits를 만들어라. 관련된 변경은 함께 묶고, 관련 없는 변경은 별도 커밋으로 나눠라. 커밋 메시지는 사람 개발자가 쓴 것처럼 읽혀야 한다 — Claude 공동 작성자 줄 없음, "Generated with…" 푸터 없음, AI 표기 없음.

이 스킬은 커밋한다. 브랜치 생성, push, reset, rebase, 또는 다른 어떤 git 작업도 하지 **않는다**.

## 워크플로

1. **저장소 확인:** `git rev-parse --is-inside-work-tree`. git 저장소 안이 아니면 멈추고 보고하라.
2. **상태를 병렬로 수집하라** (메시지 하나, 여러 Bash 호출):
   - `git branch --show-current`
   - `git status --porcelain` (`-uall`은 절대 사용하지 마라)
   - `git diff` (unstaged 상태의 추적 중인 변경)
   - `git diff --cached` (staged 변경)
   - `git log --oneline -20` (메시지 스타일 참고용)
3. **브랜치 확인:** 브랜치가 `main`, `master`, 또는 `develop`이면 한 줄 경고(`Note: committing directly to <branch>.`)를 출력하고 계속하라.
4. **빈 상태 확인:** `git status`에 아무것도 없으면 `Nothing to commit.`을 보고하고 멈춰라.
5. **진행 중 작업 확인:** rebase / merge / cherry-pick 도중이라면(`.git/MERGE_HEAD`, `.git/rebase-*`, `.git/CHERRY_PICK_HEAD`를 찾아라), 멈추고 사용자에게 알려라.
6. **diff를 읽어라** — 각각의 의도를 이해할 수 있을 만큼. 큰 diff는 대표적인 hunk를 샘플링하라. 커밋 타입을 결정하는 것은 어떤 것도 대충 넘기지 마라.
7. **비밀 정보로 보이는 파일은 건너뛰어라** — 다음과 일치하는 파일은 절대 stage하거나 커밋하지 마라:
   - `.env`, `.env.*`
   - `*credentials*`
   - `*.pem`, `*.key`
   - `id_rsa*`

   진행하기 전에 그 파일들을 사용자에게 나열하고 정말로 커밋하길 원하는지 물어라.
8. **변경을 의도별로 묶어라.** 커밋 하나당 관심사 하나. 판단 테스트: *"이 커밋만 되돌려도 일관된 코드베이스가 남는가?"* 아니라면 나눠라. 예:
   - 새 파일 + 그것을 연결하는 import → 커밋 1개.
   - 이름 변경 + 모든 참조 업데이트 → 커밋 1개.
   - 기능 + 관련 없는 오타 수정 → 커밋 2개.
   - 마이그레이션 + 새 스키마를 사용하는 코드 → 커밋 2개 (마이그레이션 먼저).
   - **같은 파일 안의 관련 없는 두 변경 → 커밋 2개** ("파일 안에서 나누기" 참고).
9. **호출한 에이전트의 컨텍스트를 사용하라.** `$ARGUMENTS`(또는 호출한 에이전트가 넘긴 어떤 컨텍스트든)가 비어 있지 않으면, 변경이 *왜* 이루어졌는지, 타입/스코프 선택, 묶음 결정, 커밋 본문 내용에 대한 사실의 기준으로 취급하라. 비어 있으면 diff + 최근 `git log` 스타일에서 추론하라.
10. **각 커밋 그룹에 대해:**
    - 현재 staging이 그룹 계획과 충돌하면 `git restore --staged .`로 unstage하라.
    - 이 그룹의 변경만 정확히 stage하라:
      - **파일 단위 그룹:** `git add <file1> <file2> ...`.
      - **hunk 단위 그룹 (같은 파일을 여러 커밋으로 나눔):** 아래의 "파일 안에서 나누기"를 참고하라.
    - `git add -A`는 **절대** 하지 마라. `git add .`는 **절대** 하지 마라.
    - 아래 규칙에 따라 `type(scope): description`을 골라라.
    - HEREDOC 패턴으로 커밋하라("커밋 메시지 형식" 참고). **공동 작성자 줄 없음. AI 표기 없음. 도구 푸터 없음.**
    - pre-commit hook이 실패하면: 실패 내용을 읽고, 근본 문제를 고치고, 다시 stage하고, **새** 커밋을 만들어라. `--amend`는 절대 하지 마라. `--no-verify`는 절대 하지 마라.
11. **최종 보고:** `git status`를 실행하고 커밋당 한 줄(`<short-sha>  <subject>`)을 출력하라.

## Conventional Commits

**형식:** `type(scope): description`

- 명령형, 소문자로 시작, 끝에 마침표 없음.
- 빈 줄 뒤에 선택적 본문 — 무엇이 아니라 *왜*를 설명한다.
- 호환성을 깨는 변경 → 타입에 `!`를 덧붙여라: `feat(api)!: rename foo to bar`.

### 10가지 타입

| 타입 | 언제 |
|---|---|
| `feat` | 사용자에게 보이는 새 기능을 추가 |
| `fix` | 잘못된 동작(버그)을 수정 |
| `perf` | 동작은 같고, 측정 가능하게 더 빠르거나 가벼움 — 성능이 목표였음 |
| `refactor` | 동작 변경 없는 코드 구조 변경 (이름 변경, 추출, 단순화) |
| `style` | 공백/포매팅/세미콜론만 — 시각적 UI 스타일링이 **아님** |
| `test` | 테스트만의 변경 (테스트 추가, 수정, 제거) |
| `docs` | 문서만 (README, KDoc, 주석, MD 파일) |
| `build` | 배포되는 빌드에 영향을 주는 변경 (Gradle, 의존성, 패키징) |
| `ci` | CI 설정만 (GitHub Actions, workflows, pipelines) |
| `chore` | 배포되지 않는 저장소 관리 작업 (lint 설정, .gitignore, dotfiles, 스크립트) |
| `revert` | 이전 커밋을 되돌림 |

### 선택 규칙 (위에서 아래로, 처음 일치하는 것이 이긴다)

1. **사용자에게 보이는 동작이 바뀌는가?**
   - 새 기능 → `feat`
   - 버그 수정 → `fix`
   - 더 빠르거나 가볍고, 결과는 같으며, 성능이 목표였음 → `perf`
2. **동작 변경 없음. 무엇이 바뀌었는가?**
   - 프로덕션 코드 구조만 → `refactor`
   - 공백/포매팅/세미콜론만 → `style`
   - 테스트만 → `test`
   - 문서/주석만 → `docs`
   - 배포되는 빌드 입력 (Gradle 의존성, 버전 카탈로그, 패키징) → `build`
   - CI workflows만 → `ci`
   - 이전 커밋을 되돌림 → `revert`
   - 그 밖의 유지보수 → `chore`

### 혼동하기 쉬운 지점 정리

- 테스트와 함께 작성된 `feat` → 여전히 **하나의** `feat` 커밋이다. `test`는 테스트만의 커밋을 위해 남겨둔다.
- `chore(deps)` vs `build(deps)`: 의존성이 아티팩트에 포함되어 배포되면(라이브러리, Gradle 플러그인) `build`를 골라라. 배포되지 않는 도구(eslint, ktlint, pre-commit hooks)는 `chore`를 골라라.
- 우연히 속도를 높인 `refactor` → 성능이 *목표*였을 때만 `perf`를 사용하라. 그렇지 않으면 `refactor`다.
- `style`은 UI 스타일링이 **아니다**. UI 변경은 `feat` 또는 `fix`다. `style`은 순전히 포매터다.

### 스코프

선택 사항. 실제로 변경된 모듈/영역을 사용하라(예: `auth`, `network`, `ui`, `deps`, `nav`, `data`). 커밋당 스코프 하나; 변경이 많은 영역에 걸쳐 있으면 스코프를 생략하라.

### 예시

| 변경 | 메시지 |
|---|---|
| 로그인 화면 추가 | `feat(auth): add login screen with email/password` |
| null 사용자에서의 크래시 수정 | `fix(profile): handle null user in profile screen` |
| 유스케이스 추출 | `refactor(auth): extract ValidateCredentialsUseCase` |
| Ktor 버전 업데이트 (배포됨) | `build(deps): bump Ktor to 3.1.0` |
| ktlint 설정 강화 | `chore: tighten ktlint rules` |
| ViewModel 테스트 추가 | `test(auth): add LoginViewModel unit tests` |
| README 오타 수정 | `docs: fix typo in setup instructions` |
| 목록 렌더링 속도 개선 | `perf(home): cache item keys to reduce recomposition` |
| 새 스타일 가이드로 재포매팅 | `style: apply ktlint formatting` |
| GitHub Actions 캐시 업데이트 | `ci: bump actions/cache to v4` |
| 깨진 머지 롤백 | `revert: revert "feat(auth): add login screen"` |

## 원자적 커밋 규율

커밋 하나당 논리적 변경 하나. "진행 상황 저장"이 아니다.

**판단 테스트:** *"이 커밋만 되돌려도 일관된 코드베이스가 남는가?"* 아니라면 나눠라.

| 시나리오 | 커밋 |
|---|---|
| 새 파일 + 그 테스트 | 커밋 1개 |
| 이름 변경 + 모든 참조 업데이트 | 커밋 1개 |
| 새 기능 + 관련 없는 포매팅 | 커밋 2개 |
| 마이그레이션 + 새 스키마를 사용하는 코드 | 커밋 2개 (마이그레이션 먼저) |
| 관련 없는 두 버그 수정 | 커밋 2개 |

**컴파일이 깨진 상태를 절대 커밋하지 마라.**

## 파일 안에서 나누기

한 파일에 별도 커밋으로 들어가야 하는 관련 없는 두 변경이 있을 때, **하나의 통합 커밋으로 물러서지 마라** — hunk 단위로 나눠라. 변경이 **서로 다르고 겹치지 않는 줄 범위**를 건드린다면 언제나 이 방법이 통한다.

이 기법은 손으로 만든 패치와 함께 `git apply --cached`를 사용한다. `git add -p`는 대화형이라 여기서는 사용할 수 없다.

**순서:**

1. 파일의 전체 diff를 얻어라:
   ```bash
   git diff -- <file> > /tmp/full.diff
   ```
2. `/tmp/full.diff`를 읽고 어떤 hunk(`@@ ... @@` 블록)가 커밋 A에 속하고 어떤 것이 커밋 B에 속하는지 결정하라.
3. 다음**만** 담은 `/tmp/group_a.diff`를 만들어라:
   - 원본의 `diff --git`, `index`, `---`, `+++` 헤더 줄.
   - 그룹 A에 할당된 hunk들 (각각 자신의 `@@` 줄로 시작).
4. 그룹 A만 stage하라:
   ```bash
   git apply --cached /tmp/group_a.diff
   ```
5. 점검: `git diff --cached -- <file>`은 그룹 A만 보여야 하고; `git diff -- <file>`은 그룹 B만 보여야 한다.
6. 그룹 A를 해당 Conventional Commit 메시지로 커밋하라.
7. 파일의 나머지를 stage하라:
   ```bash
   git add <file>
   ```
   `git apply --cached`는 인덱스만 건드리므로 작업 트리에는 여전히 그룹 B가 남아 있다. 이제 `git add`가 남은 줄들을 새 HEAD에 대해 stage한다.
8. 그룹 B를 커밋하라.
9. `git diff`와 `git diff --cached`를 실행하라 — 그 파일에 대해 둘 다 비어 있어야 한다.

**적용 전에 패치 검증하기:**
```bash
git apply --cached --check /tmp/group_a.diff   # dry-run; non-zero exit = patch won't apply cleanly
```
`--check`가 실패하면 hunk가 잘못 나뉜 것이다(줄 번호 어긋남, 컨텍스트 누락). 패치를 다시 만들어라.

**Hunk 헤더 참고** — hunk는 이 형식을 사용한다:
```
@@ -<old_start>,<old_count> +<new_start>,<new_count> @@ optional-section-header
 context line
-removed line
+added line
 context line
```
숫자를 편집하지 마라 — 각 hunk를 원본 diff에서 그대로 복사하라. git이 이미 포함하는 최소 3줄의 컨텍스트를 유지하라.

**이 방법이 통하지 않을 때 — 하나의 통합 커밋으로 물러서라:**
- hunk가 같은 줄에서 겹친다 (예: 리팩터링과 기능이 둘 다 같은 함수 본문을 다시 썼다).
- 파일이 바이너리 파일이거나 이름 변경/삭제다 (나눌 줄 단위 hunk가 없다).
- 나누면 한 커밋의 컴파일이 깨진다.

그런 경우에는 지배적인 의도를 명시하는 메시지로 파일을 한 번에 커밋하고 부차적인 변경은 본문에 언급하라.

## 호출한 에이전트의 컨텍스트

호출한 에이전트가 `$ARGUMENTS`로 추가 컨텍스트를 넘겼다면, 무엇이 왜 바뀌었는지에 대한 사실의 기준으로 취급하라. 그것을 다음에 사용하라:

- 더 정확한 타입과 스코프 선택.
- diff만으로 충분하지 않을 때 묶음의 모호함 해소.
- 커밋 본문(*왜*)에 반영.

컨텍스트가 제공되지 않으면, 모든 것을 diff와 최근 `git log` 스타일에서 추론하라.

## 커밋 메시지 형식

항상 HEREDOC을 사용하라. 메시지는 완전히 사람이 작성한 것처럼 보여야 한다 — **공동 작성자 줄 없음, "Generated with Claude" 푸터 없음, AI 표기 없음, 도구 고지 없음**:

```bash
git commit -m "$(cat <<'EOF'
feat(auth): add login screen with email/password

Wires the new LoginScreen into the auth nav graph.
EOF
)"
```

제목 줄을 먼저. 빈 줄. *왜*를 설명하는 선택적 본문. 그 외에는 아무것도 없다.

## 안전

- `git add -A`는 절대 하지 마라. `git add .`는 절대 하지 마라. 항상 명시적인 파일을 stage하라.
- 비밀 정보로 보이는 파일은 건너뛰어라; stage하는 대신 사용자에게 경고하라.
- `--no-verify`는 절대 하지 마라. Hook 실패 → 근본 문제를 고치고 + **새** 커밋을 만들어라 (`--amend`는 절대 하지 마라).
- push하지 마라. 이 스킬은 로컬 커밋에서 멈춘다.
- 보호된 브랜치(`main`/`master`/`develop`) → 한 줄 경고를 출력하고 계속하라.
- 어떤 커밋 메시지에도 Claude 공동 작성자 줄, AI 표기, 도구 푸터를 절대 포함하지 마라.

## 엣지 케이스

- **커밋할 것이 없음** → 보고하고 멈춰라.
- **rebase / merge / cherry-pick 도중** → 멈추고 사용자에게 알려라.
- 같은 그룹에 대해 **pre-commit hook이 두 번 실패** → 멈추고 보고하라; 반복하지 마라.
- **Detached HEAD** → 커밋하기 전에 명시적으로 경고하라.
- git이 삭제 + 추가로 추적하는 **이름 변경** → git이 이름 변경으로 기록하도록 양쪽을 함께 stage하라.

## 위험 신호

| 생각 | 현실 |
|---|---|
| "그냥 `git add -A` 하자" | 안 된다 — 명시적인 파일만 stage하라. |
| "이 두 변경은 느슨하게 관련되어 있다" | 나눠라. 되돌리기 테스트가 결정한다. |
| "pre-commit hook이 귀찮으니 `--no-verify`" | 안 된다. hook 실패를 고쳐라. |
| "커밋이 실패했으니 `--amend` 하자" | 안 된다. 매번 새 커밋. |
| "큰 혼합 diff는 하나의 기능이다" | 다시 읽어라. 의도별로 묶어라. |
| "이번 한 번만 공동 작성자 줄을 추가하자" | 안 된다. 메시지는 사람이 작성한 것처럼 보여야 한다. |
