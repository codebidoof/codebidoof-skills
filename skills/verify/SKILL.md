---
name: verify
description: 통합된 IDE 로컬 검증 게이트. 베이스 대비 diff 리뷰 파이프라인 — skip-check → 컨텍스트 탐색 → 병렬 리뷰어(bug + convention + security) → issue-validator → 대상 Gradle 테스트 → verify-audit → 신호가 강한 리포트(HIGH 신뢰도 BLOCKER/MAJOR 발견 사항만). `--pr=<번호>`를 주면 GitHub PR을 별도 worktree에서 읽어 리뷰하고, 로컬 테스트 대신 CI 결과를 쓰며, 승인받은 뒤에만 PR 댓글을 올린다.
argument-hint: "[--base=<ref> | --pr=<number>]"
user-invocable: true
disable-model-invocation: false
---

# /verify — 오케스트레이션되는 IDE 로컬 코드 리뷰 게이트

너는 **메인 에이전트**다. 모든 서브에이전트 디스패치를 네가 오케스트레이션한다. `.claude/agents/` 아래의 서브에이전트는 다른 서브에이전트를 더 디스패치할 수 없다 (Claude Code 아키텍처 제약 — https://code.claude.com/docs/en/subagents-and-plugins.md 참고). 모든 병렬 팬아웃은 너의 컨텍스트에서 일어난다.

이 명령은 이 저장소에서 완료된 모든 작업 — spec-kit 태스크, 리팩터링, 버그 수정, 임시 실험 — 에 대한 단일 검증 게이트다. 작업 브랜치를 베이스 ref와 diff하고, 촘촘하고 신호가 강한 리뷰를 실행한다. 프로젝트 컨벤션을 아는 개발자라면 누구나 "그래, 이건 push하기 전에 반드시 고쳐야 한다"고 말할 이슈만 최종 리포트에 도달한다.

## 인자

사용자가 호출한 것: `/verify $ARGUMENTS`

`$ARGUMENTS`는 선택 사항이다. 인식되는 플래그는 다음 둘뿐이며, 함께 쓸 수 없다:

- `--base=<ref>` — diff할 대상 git ref. 생략하면 저장소의 기본 브랜치를 자동 감지한다 (Stage 0).
- `--pr=<number>` — 현재 브랜치 대신 리뷰할 GitHub PR 번호 (숫자만). 베이스는 PR의 대상 브랜치로 정해진다.

그 밖의 토큰, 잘못된 형식의 플래그, 인식되지 않는 형태 → `Notes`에 문제의 토큰을 담아 `INVALID_INVOCATION`(Stage 7 형식)을 출력하고 멈춰라.

## 서브에이전트 레지스트리

| name | model | role |
|---|---|---|
| `skip-checker` | haiku | Stage 1 — SKIP 여부 결정 |
| `bug-reviewer` | opus | Stage 4 — diff에 대한 로직 버그 패스 |
| `convention-reviewer` | sonnet | Stage 4 — 발견된 마크다운에 근거한 컨벤션 준수 |
| `security-reviewer` | opus | Stage 4 — 보안, 동작 이탈, 누락된 테스트 커버리지 |
| `issue-validator` | opus | Stage 6 — 출력된 각 이슈를 독립적으로 확인 |
| `verify-audit` | sonnet | Stage 8 — 초기 리포트에 대한 규율 패스; 발견 사항별 KEEP / CUT / UNSURE 출력 |

`Agent` 도구에서 `subagent_type: "<name>"`으로 디스패치하라.

---

## Stage 0 — 인자 파싱 + 베이스 결정

1. `$ARGUMENTS`를 토큰화하라. 비어 있으면 → 4번의 자동 감지로 `<base>`를 정하라.
2. 각 토큰에 대해 `--base=<ref>` 또는 `--pr=<number>`와 매칭하라. 그 밖의 것이거나 둘을 함께 썼으면 → `INVALID_INVOCATION`(Stage 7 형식)을 출력하고 멈춰라. `git rev-parse --verify --quiet "<ref>^{commit}"`가 실패하면 존재하지 않는 ref이므로 역시 `INVALID_INVOCATION`이다.
3. `--pr`이 있으면 이 스킬의 `references/pr-mode.md`를 **지금 읽고**, 그 문서가 바꾸는 단계는 그 문서대로 실행하라. 아래 4번은 건너뛰어라.
4. `--pr`과 `--base`가 모두 없으면 다음을 실행하고, 출력된 ref를 `<base>`로 사용하라:

   ```bash
   for ref in "$(git symbolic-ref --quiet --short refs/remotes/origin/HEAD)" origin/main origin/master main master; do
     [ -n "$ref" ] && git rev-parse --verify --quiet "$ref^{commit}" >/dev/null && { echo "$ref"; break; }
   done
   ```

   출력이 비어 있으면 → `Notes`에 "베이스 브랜치를 감지하지 못함. `--base=<ref>`를 지정하라"를 담아 `INVALID_INVOCATION`을 출력하고 멈춰라. 추측하지 마라.

이후 모든 단계의 `<base>`는 여기서 정한 ref다. 최종 출력의 `Notes`에 사용한 베이스를 항상 적어라 (예: `base: origin/main (자동 감지)`).

`<repo_root>`는 리뷰할 코드가 있는 디렉터리의 절대 경로다. 로컬 모드에서는 `git rev-parse --show-toplevel`의 출력이고, PR 모드에서는 PR worktree다. 리뷰 대상 파일은 항상 `<repo_root>` 아래에서 읽고, **모든** 서브에이전트 페이로드에 `repo_root`를 넣어라. 이를 빠뜨리면 PR 모드에서 서브에이전트가 엉뚱한 브랜치의 파일을 읽는다.

## Stage 1 — 건너뛰기 검사

`changed_files = git -C <repo_root> diff <base>...HEAD --name-only`를 계산하라. 비어 있으면 이유 "no diff vs <base>"와 함께 `SKIPPED`(Stage 7 형식)를 출력하고 멈춰라.

그렇지 않으면 `skip-checker` `Agent` 호출을 **한 번** 디스패치하라. `diff_command`(예: `git -C <repo_root> diff <base>...HEAD`)와 `changed_files`(줄바꿈으로 구분)를 전달하라.

에이전트가 `{"skip": true, ...}`를 반환하면, 판정 `SKIPPED`와 `Notes`의 에이전트 이유를 가지고 곧바로 Stage 7로 건너뛰어라. Stage 1 이후로 진행하지 마라.

## Stage 2 — 컨텍스트 탐색 (오케스트레이터, 순차 읽기)

다음을 너의 컨텍스트로 읽어라 (이것들은 다운스트림 리프들의 근거 자료다). 그 절대 경로를 `discovered_files` 목록에 모아라:

- 저장소 루트의 `CLAUDE.md` (항상).
- 저장소 루트의 `AGENTS.md` (존재하면).
- `.specify/memory/constitution.md` (존재하면).
- 경로가 `changed_files`에 나타나거나, `<feature>`가 `CLAUDE.md`의 "Current feature" 줄에 명시된 활성 기능과 일치하는 모든 `specs/<feature>/{plan,spec,tasks}.md` 및 `specs/<feature>/contracts/` 아래의 모든 파일.

또한 diff에서 변경된 각 `*Test.kt` / `*Test.java` 파일에 대해 다음을 확인하라:

- Gradle `module` (`build.gradle.kts`를 만날 때까지 경로를 위로 거슬러 올라가라).
- `bucket` — `src/test/` 또는 `src/jvmTest/` 또는 `src/commonTest/` 아래이면 `unit`; `src/androidTest/` 아래이면 `integration` 또는 `ui_or_e2e` (파일 이름으로 구분하라 — 이름에 `UiTest` / `ScreenTest` / `Compose`가 들어간 파일은 `ui_or_e2e`, 나머지는 `integration`).
- 그 파일이 커버한다고 주장하는 `production_files` (테스트의 패키지를 그대로 따르고 클래스 이름에서 `Test` 접미사를 제거하라; 찾지 못하면 Grep하라).

이 스캔으로부터 불리언 하나를 기록하라:

- `has_android_test_changes` — 변경된 파일 중 하나라도 `src/androidTest/` 아래에 있으면 `true`.

## Stage 3 — Diff 요약 (오케스트레이터, 서브에이전트 없음)

`git -C <repo_root> diff <base>...HEAD -- <files>`를 실행하고 무엇이 바뀌었는지에 대한 5–10줄의 사실 기반 요약을 만들어라. 짧게 유지하라 — 이것은 리뷰어를 위한 보조 자료이지 사용자 출력이 아니다.

## Stage 4 — 병렬 리뷰 팬아웃 (단일 메시지, 여러 AGENT 호출)

**하나의 어시스턴트 턴**에서 다음을 병렬로 디스패치하라 — 같은 메시지 안의 별도 `Agent` 도구 호출들로:

1. `bug-reviewer` × 1. 페이로드: `diff`, `diff_summary`, `discovered_files`, `repo_root`.
2. `convention-reviewer` × 1. 페이로드: 동일.
3. `security-reviewer` × 1. 페이로드: 동일.

diff 안의 테스트 파일은 `diff`의 일부이며, 세 리뷰어 모두가 프로덕션 코드와 동일한 규칙으로 리뷰한다 — 약하거나 동어반복적인 테스트도 다른 것과 마찬가지로 발견 사항이다.

**엄격한 규칙:** 하나의 어시스턴트 턴에서 병렬 `Agent` 호출. 순차 디스패치는 버그다.

모든 JSON 응답을 수집하라. 이슈들로 단일 `findings` 목록을 만들어라 (각각 출처 `category`로 태그를 붙여라).

## Stage 5 — 대상 Gradle 테스트

PR 모드에서는 이 단계를 실행하지 말고 `references/pr-mode.md`의 Stage 5를 따르라.

변경된 `.kt` / `.kts` 경로로부터 영향받는 Gradle 모듈을 결정하라.

- 항상: 영향받는 모듈마다 `./gradlew <module>:testDebugUnitTest` (Android `Debug` 소스 세트가 없는 JVM/KMP 모듈에는 `<module>:test` 사용).
- 조건부: `has_android_test_changes`가 `true`인 경우에**만** 영향받는 모듈마다 `./gradlew <module>:connectedDebugAndroidTest`. 조건이 발동했는데 `adb devices`에 온라인 기기가 없으면, `android-cli` 스킬(`~/.claude/skills/android-cli/SKILL.md`)을 따라 에뮬레이터를 부팅하라. 실패로 처리하기 전에 최대 3분 동안 `adb devices`를 폴링하라.

PASS / FAIL과 실패한 테스트의 전체 이름을 글자 그대로 기록하라.

## Stage 6 — 이슈별 검증 (단일 메시지, 병렬)

`findings`를 `(file, line, title)` 기준으로 중복 제거하라. 남은 모든 이슈에 대해, 한 턴 안에서 `issue-validator` `Agent` 호출을 **하나씩** 디스패치하라 — 그 `issue` 객체 하나와 `repo_root`만 전달하라 (전체 diff도, 다른 발견 사항도 전달하지 마라).

검증된 집합을 **HIGH 신뢰도 + severity ∈ {BLOCKER, MAJOR}**로 필터링하라. 그 밖의 모든 것은 버린다 (MEDIUM 또는 LOW 신뢰도 결과 전부, 그리고 검증되었더라도 MINOR / NIT 심각도 전부). 남은 집합이 네가 보고하고 판정에 반영하는 것이다.

## Stage 7 — 초기 판정 집계 + 임시 디렉터리에 리포트 작성

초기 판정 우선순위 (먼저 일치하는 것이 이긴다):

1. `INVALID_INVOCATION` — Stage 0이 인자를 거부했거나 베이스를 정하지 못함.
2. `SKIPPED` — Stage 1이 건너뛰라고 했거나 diff가 비어 있음.
3. `TESTS_FAILED` — Stage 5가 실패를 하나라도 보고함.
4. `FIXES_REQUIRED` — Stage 6에서 남은 발견 사항에 BLOCKER 또는 MAJOR가 하나라도 있음.
5. `PASS` — 위의 어느 것도 아님.

### 초기 리포트를 임시 디렉터리에 작성 (Stage 8의 입력)

초기 판정이 `SKIPPED` 또는 `INVALID_INVOCATION`이면, Stage 7의 나머지와 Stage 8 전체를 건너뛰어라 — 감사할 발견 사항이 없다. 초기 판정과 `Notes` 이유를 사용해 최종 출력(Stage 9 형식)을 바로 출력하라.

그렇지 않으면 임시 디렉터리를 **한 번만** 만들어라 (PR 모드에서는 Stage 0이 만든 `<report_dir>`을 그대로 써라):

```bash
d=$(mktemp -d "${TMPDIR:-/tmp}/verify.XXXXXX") && { cygpath -m "$d" 2>/dev/null || (cd "$d" && pwd -P); }
```

출력된 절대 경로가 `<report_dir>`이다. 이후에는 이 경로를 글자 그대로 사용하라. `Write` / `Read`와 서브에이전트 페이로드에 `/tmp/...`, `$d`, `$$`를 넣지 마라 — 파일 도구는 셸 변수를 치환하지 않고, Windows에서는 Git Bash의 `/tmp`를 다른 위치로 해석한다.

다음 내용을 `<report_dir>/report.md`에 `Write`하라:

```
## Verdict
<initial verdict>

## Tests
<one line per Gradle task: `PASS <task>` or `FAIL <task>` + indented failing test FQNs>

## Findings
<numbered list; each item: severity, category, file:line, title, evidence, explanation, rule_citation if convention, spec_reference if security/coverage>

## Notes
<anything else>
```

모든 발견 사항에 카테고리를 가로질러 순서대로 번호를 매겨라 (1, 2, 3, …). 이 번호가 Stage 8의 감사 테이블이 참조하는 것이다.

## Stage 8 — Verify-audit 규율 패스 (단일 AGENT 호출)

Stage 7이 `SKIPPED` 또는 `INVALID_INVOCATION`에서 단락되었으면 건너뛴다.

`verify-audit` `Agent` 호출을 **한 번** 디스패치하라. 페이로드:

- `report_path` — `<report_dir>/report.md`.
- `audit_output_path` — `<report_dir>/audit.md`.
- `changed_files` — Stage 1의 `changed_files` 목록 (줄바꿈으로 구분).
- `discovered_files` — Stage 2의 `discovered_files` 목록 (줄바꿈으로 구분된 절대 경로).
- `worktree_root` — `<repo_root>`.

에이전트는 감사 테이블을 `audit_output_path`에 `Write`하고 그 경로로 응답한다. 그 파일을 `Read`하라. 파일에는 마크다운 테이블이 들어 있다:

```
| # | Finding | Verdict | Trigger | Reason |
|---|---|---|---|---|
| 1 | <finding 1 title> | KEEP | none | ... |
| 2 | <finding 2 title> | CUT | quoted rule doesn't exist | ... |
| 3 | <finding 3 title> | UNSURE | bug finding requires out-of-diff context | ... |
```

## Stage 9 — 감사 적용 + 최종 출력

감사를 Stage 7 발견 사항 목록에 행 단위로 적용하라 (번호가 일치한다):

- `KEEP` → 발견 사항은 변경 없이 최종 리포트에 남는다.
- `CUT` → 발견 사항은 최종 리포트에서 제거된다.
- `UNSURE` → 발견 사항은 남지만, 감사가 저렴하게 확인할 수 없었음을 사용자가 알 수 있도록 제목 앞에 `[UNVERIFIED]`를 붙여라.

Stage 7의 용어를 사용해 감사 후 발견 사항 목록으로부터 **판정을 다시 계산하라**. 리뷰어 발견 사항에 대해서는 판정이 낮아질 수 있다 — 예: 모든 `BLOCKER`가 `CUT`되었으면 `FIXES_REQUIRED`가 `PASS`가 될 수 있다. 감사 필터링의 영향을 받지 않는 `TESTS_FAILED` 아래로는 낮아지지 **않는다**: 실패한 테스트는 주관적인 리뷰어 발견 사항이 아니라 코드베이스에 관한 사실이다.

최종 사용자 대상 출력을 내보내라:

```
## Verdict
<recomputed verdict>

## Tests
<one line per Gradle task: `PASS <task>` or `FAIL <task>` + indented failing test FQNs>

## Findings
<post-audit findings: KEEP-rated and UNSURE-rated (prefixed `[UNVERIFIED]`). Grouped by category. Omit section if empty.>

## Audit
<the full markdown table from Stage 8, including CUT rows so the user sees what was filtered and why>

## Notes
<base used; anything noteworthy; reason for SKIPPED / INVALID_INVOCATION; brief comment if the audit changed the verdict>
```

비어 있거나 해당하지 않는 섹션은 생략하라. 로컬 모드에서는 출력한 뒤 멈춰라. PR 모드에서는 `references/pr-mode.md`의 "정리"와 Stage 10으로 이어 가라.

## 재호출 계약 (로컬 모드)

PR 모드에는 적용하지 않는다. 리뷰어로서 결과를 보고할 뿐 PR의 코드를 고치지 않는다.

다시 계산한 판정이 `FIXES_REQUIRED` 또는 `TESTS_FAILED`이면, 남은 모든 발견 사항을 해결하고 (또는 그것과 모순되는 발견된 규칙을 인용해 해당 발견 사항을 거부하는 이유를 문서화하고), 같은 인자로 `/verify`를 다시 실행하라. `/verify`가 `PASS` 또는 `SKIPPED`를 반환한 뒤에만 작업을 배포 가능 / 병합 가능한 것으로 간주하라.
