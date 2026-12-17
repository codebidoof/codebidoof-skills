---
name: speckit-parallelize-subagents
description: |
  Spec Kit Parallelize It (서브에이전트 + worktree 변형) — 병렬 서브에이전트로 Spec Kit tasks.md를 실행한다. 각 서브에이전트는 현재 Spec Kit 브랜치에서 분기된 자체 git worktree에 격리되며, 완료되면 그 브랜치로 곧바로 병합된다. 태스크 목록을 순서대로 훑으면서 [P]로 표시된 태스크를 병렬 묶음으로 배치해 N개의 서브에이전트(기본 3개)를 계속 바쁘게 유지하고, non-[P] 태스크는 리드에서 순차 장벽으로 실행한다. 각 태스크는 그 worktree가 깨끗하게 병합되는 즉시 tasks.md에서 [x]로 표시된다. 선택적인 페이즈 번호 인자로 어디까지 갈지 제한할 수 있다: 그 페이즈까지만 병렬화한 다음, 멈추고 제어를 돌려주어 새 세션이 이어서 할 수 있게 한다 — 그렇게 하지 않으면 15개 페이즈짜리 태스크 목록이 하나의 컨텍스트 창을 부풀리게 될 때 유용하다. 실험적 플래그가 필요 없다. /speckit-tasks가 tasks.md를 생성한 후 **그리고** 서브에이전트를 이용한 git worktree 격리를 원할 때 사용하라 (공유 트리 Agent Teams 엔진이 아니다 — 그것이 필요하면 speckit-parallelize-agent-teams를 사용하라). 다음에서 트리거된다: "/speckit-parallelize-subagents", "spec kit 태스크를 서브에이전트로 병렬화해 줘", "tasks.md를 병렬 worktree에서 실행해 줘", "phase N까지 서브에이전트로 병렬화해 줘".
argument-hint: "[agents=N] [phase=P] — both optional; defaults to 3 agents, all phases"
compatibility: "Spec Kit 프로젝트(.specify/ + 생성된 tasks.md)와 git 저장소가 필요하다"
metadata:
  author: "ai-coding-workflows"
user-invocable: true
disable-model-invocation: false
---

## 사용자 입력

```text
$ARGUMENTS
```

진행하기 전에 사용자 입력을 고려하라 (비어 있지 않다면).

이것은 **서브에이전트 + worktree** 변형이다. 각 병렬 태스크는 현재 Spec Kit 브랜치에서 분기된 자체 git worktree에서 실행되며 (Agent 도구의 `isolation: "worktree"`를 통해), 끝나면 네가 그것을 같은 브랜치로 다시 병합한다. 실험적 플래그가 필요 없다. 대신 모든 팀원이 병합 없이 하나의 작업 트리를 공유하기를 원한다면 (Claude Code Agent Teams), **speckit-parallelize-agent-teams**를 사용하라.

너는 **코디네이터**다. 태스크 목록을 파싱하고, worktree 서브에이전트를 디스패치하고, 그 브랜치들을 다시 병합하고, 그들을 바쁘게 유지하고, 단일 진실 공급원(single source of truth)으로서 `tasks.md`를 소유한다. 서브에이전트는 구현 작업을 한다. 너는 스케줄링하고, 병합하고, 관문으로 통제하고, 기록한다.

## Step 0: 호출 파싱

`$ARGUMENTS`에서 두 개의 선택적 값을 추출하라:

- **agents** — 동시에 실행되는 서브에이전트의 최대 수. `agents=N`, `workers=N`, `N agents`, 또는 그냥 "use N"을 찾아라. **기본값 3.** 이것은 엄격한 상한이다: 이보다 많은 서브에이전트를 동시에 실행하지 마라.
- **phase threshold** — 실행할 마지막 페이즈. `phase=P`, `through P`, `until phase P`, `up to phase P`를 찾아라. **기본값: 없음** → 모든 페이즈를 실행한다. 페이즈 번호가 주어지면 페이즈 `1..P`(포함)를 실행한 다음, 멈추고 제어를 돌려준다 (Step 7). 명시적으로 주어졌을 때만 임계값을 따르라. 그렇지 않으면 파일 전체를 실행하라.

그 밖의 텍스트는 자유 형식 지침이다 — 염두에 두어라.

## Step 1: 컨텍스트 탐색 및 로드

1. 저장소 루트에서 `.specify/scripts/bash/check-prerequisites.sh --json --require-tasks --include-tasks`를 실행하라. 없거나 0이 아닌 값을 반환하면, 멈추고(STOP) 보고하라.
2. JSON을 파싱해 `FEATURE_DIR`을 얻어라.
3. 다음을 너의 컨텍스트로 읽어라 — 서브에이전트가 직접 읽을 일이 없도록 관련 부분을 서브에이전트 프롬프트에 **인라인으로** 넣을 것이다:
   - `FEATURE_DIR/tasks.md` (필수)
   - `FEATURE_DIR/spec.md` (필수)
   - `FEATURE_DIR/plan.md` (필수)
   - `.specify/memory/constitution.md` (있으면)

   필수 파일이 하나라도 없으면, 멈춰라(STOP).
4. `plan.md`에서 `build_command`와 `test_command`를 추출하라. 둘 중 하나라도 없으면, 진행하기 전에 사용자에게 물어라.

## Step 2: tasks.md를 스케줄 가능한 그래프로 파싱

`tasks.md`를 위에서 아래로 훑어라. 각 태스크 줄 `- [ ] TNNN ...`에 대해 다음을 기록하라:

- **id** (`T044`), **status** (`[ ]` 대기 / `[x]` 완료), 그리고 **제거된** 태스크(취소선, `~~T052~~`, 또는 `[REMOVED]` 표시)는 모두 건너뛰어라.
- **parallelizable** — id 바로 뒤에 `[P]`가 있음. Spec Kit의 계약: `[P]` 태스크는 *서로 다른 파일*을 건드리고 *미완료 태스크에 대한 의존성이 없다*. 이 보장이 독립적인 worktree들이 충돌 없이 다시 병합될 수 있게 한다.
- **phase** — 감싸고 있는 `## Phase N:` 헤더와 그 종류 (Setup / Foundational / User Story / Polish-or-Cross-Cutting).
- **명시적 의존성** — `(Depends on T0xx)` 메모에 명시된 id. `[P]` 태스크도 자기 그룹 안의 이전 태스크에 의존할 수 있다 (예: `T024 [P] (Depends on T023)`). 그것을 따르라 — 아래의 "배치 내 의존성"을 참고하라.
- **has tests** — 페이즈에 테스트 태스크가 하나라도 포함되어 있는지 여부 (체크포인트에서 `test_command`를 실행할지 결정하는 데 쓰인다).

파싱 결과를 보고하라:

```
Parsed tasks.md — engine: sub-agents + worktrees, agents: {N}, threshold: {phase P | none}
- Phase 1 Setup: {n} tasks ({p} parallel)
- Phase 2 Foundational: {n} tasks ({p} parallel)
- Phase 3 US1: {n} tasks ({p} parallel)
  ...
Executing phases 1..{P or last}.
```

임계값 안에 대기 중인 태스크가 없으면, 멈추고(STOP) 할 일이 없다고 보고하라.

## Step 3: Spec Kit 브랜치 준비

모든 worktree가 이 브랜치에서 분기되고 이 브랜치로 다시 병합되므로, 이 브랜치는 존재해야 하고 깨끗해야 한다.

- `git rev-parse --abbrev-ref HEAD`. `main`/`master`/`trunk`에 있으면 `git checkout -b speckit/<feature-slug>`를 만들어라. 그렇지 않으면 그대로 둔다. 이것을 **베이스 브랜치**로 기억하라 — 모든 worktree는 여기서 생성되고 모든 병합은 여기에 들어간다.
- `git status --porcelain`. 더러운 상태이면, 멈추고(STOP) 커밋되지 않은 변경을 보고하라.
- `.gitignore`에 `.worktrees/`가 없으면, 추가하고 커밋하라 (Agent 도구가 worktree를 거기에 저장한다).

## Step 4: 페이즈별로 실행하며 N개의 서브에이전트를 바쁘게 유지

페이즈를 **순서대로**, `1`부터 임계값(또는 마지막 페이즈)까지 처리하라. 각 페이즈에 대해 그 태스크들을 작은 의존성 그래프로 스케줄링하고, 실행 가능한 `[P]` 작업이 있는 동안에는 항상 최대 `agents`개의 worktree 서브에이전트가 실행 중이도록 유지하라.

### 준비 규칙 (매 병합 후 다시 계산)

대기 중이고 제거되지 않은 태스크 **T**는 다음일 때 *준비*된 것이다:

1. T의 페이즈 이전의 모든 페이즈가 완전히 끝났다 (페이즈는 장벽이다 — Spec Kit의 "no user-story work until Foundational completes" 등), **그리고**
2. T의 `(Depends on …)` 메모에 있는 모든 id가 완료되었고 **베이스 브랜치에 병합되었다**, **그리고**
3. *같은 페이즈* 안의 모든 이전 **non-`[P]`** 태스크가 완료되었다 (순차 태스크는 그 뒤의 모든 것을 막는다).

준비된 태스크들 중에서:

- **`[P]` 태스크는 각자의 worktree에서 동시에 실행된다.** 준비된 `[P]` 태스크를 `agents` 상한까지 서브에이전트에 디스패치하라. 각 서브에이전트가 끝날 때마다 병합하고 (아래), 태스크를 표시하고, 즉시 다음 준비된 `[P]` 태스크를 디스패치하라 — 이 "완료 시 보충" 루프가 모든 에이전트를 최대한 바쁘게 유지한다.
- **non-`[P]` 태스크는 장벽이다.** 실행 중인 것이 아무것도 없을 때만 시작할 수 있으며 (먼저 모든 worktree를 병합하라), 그것이 끝날 때까지 다른 것은 시작하지 않는다. 장벽 태스크는 메인 작업 트리의 **베이스 브랜치에서, 네가 직접** 실행하라 — worktree도, 병합도 없다. (Setup과 Foundational 페이즈는 흔히 전부 순차적이다. 그런 페이즈는 베이스 브랜치에서 직접 실행해도 된다.)

**배치 내 의존성(Intra-batch dependencies):** 준비된 `[P]` 태스크가 *같은* 배치의 다른 태스크에 의존하면 (예: `T024`가 `T023`에 의존), 두 개의 별도 worktree에서 동시에 실행하지 **마라** — 두 번째 worktree에는 첫 번째의 변경이 들어 있지 않다. 둘 다 하나의 worktree에서 순서가 정해진 묶음으로 **하나의** 서브에이전트에게 주거나, 의존 대상을 먼저 실행하고 의존하는 태스크는 다음 라운드에서야 (의존 대상이 병합된 후) 준비된 것으로 표시하라.

**Agent 도구로 에이전트를 바쁘게 유지하기:** 각 worktree 서브에이전트를 `isolation: "worktree"`와 `run_in_background: true`로 디스패치하라. 그러면 각각이 완료될 때마다 네가 다시 호출되어, 배치 전체를 기다리는 대신 개별적으로 병합 + 보충할 수 있다. 단순함을 선호한다면, 배치 후 대기 루프(최대 N개 디스패치, 모두 대기, 모두 병합, 보충)도 허용된다 — 다만 빠른 에이전트가 배치 동료들이 끝날 때까지 놀게 된다.

### worktree 서브에이전트에 태스크 디스패치

`isolation: "worktree"`로 Agent 도구를 사용하라. 각 서브에이전트에게 **독립적인** 프롬프트를 주어라 — 서브에이전트는 너의 대화를 공유하지 않으므로, 필요한 모든 것을 인라인으로 넣어라:

```
Implement Spec Kit task {id}: {full task line text}.

You are running inside a git worktree branched from the Spec Kit branch; your working
directory is the worktree root and all paths are relative to it. Touch ONLY the file
path(s) named in this task. Do not edit tasks.md. Commit your work in this worktree.

## Story / feature context
{paste the relevant User Story section from spec.md, or the phase's goal for Setup/Foundational/Polish}

## Technical context
{paste tech stack, project structure, paths, and conventions from plan.md}

## Constitution
{paste constitution.md, or omit this heading if there is none}

## Build command
{build_command}

## Rules
- Do exactly this task (and the minimal wiring it requires: imports, DI, nav, build files).
- If the task list pairs a test with the code it covers and both are in your chunk, write the test first.
- Run the build command for the parts you touched if feasible. Then commit with: feat({id}): {short summary}.
- Report "DONE {id}" with your branch name and a one-line summary, or "BLOCKED {id}: {what you need}". After 3 failed build attempts, report BLOCKED rather than thrash.
- If the inlined context is insufficient, report BLOCKED naming exactly what's missing. Do NOT read spec.md, plan.md, constitution.md, or tasks.md, and do not touch files outside this task.
```

### 완료된 worktree 병합 (베이스 브랜치와 tasks.md는 네가 소유한다)

서브에이전트가 브랜치와 함께 **DONE {id}**를 보고하면, 베이스 브랜치에서 다음을 실행하라:

```bash
git merge <agent-branch> --no-edit
```

- 깨끗한 병합 → `tasks.md`에서 `- [ ] {id}`를 `- [x] {id}`로 바꿔라. 리드가 `tasks.md`를 소유하고 서브에이전트는 절대 건드리지 않으므로, 권위 있는 기록은 하나다.
- `tasks.md`에서만 충돌 (서브에이전트가 건드리면 안 되지만, 방어적으로): `git checkout --ours tasks.md`, `git add tasks.md`, 병합을 계속하라.
- **코드** 파일에서 충돌: `[P]`/파일 분리였어야 할 두 태스크가 겹쳤다는 뜻이다. 멈추고(STOP) 어떤 태스크 id와 파일이 충돌하는지 보고하라 — 해결 방법을 추측하지 마라.

**BLOCKED**인 경우, 병합하지 마라. 태스크를 `[ ]`로 두고, 이유를 기록하고, 나머지를 계속 스케줄링하라. 차단된 태스크에 의존하는 태스크들은 그냥 준비 상태가 되지 않는다. 서브에이전트의 브랜치는 검사를 위해 남아 있다.

각각의 새 worktree는 *갱신된* 베이스 브랜치에서 생성되므로, 이후 태스크들은 자기보다 먼저 병합된 모든 것을 자동으로 보게 된다.

### 페이즈 체크포인트

한 페이즈의 태스크가 모두 완료되고 병합된 후 (그리고 실행 중인 것이 없을 때):

1. 베이스 브랜치에서 `build_command`를 실행하라. 실패하면, 멈추고(STOP) 어떤 페이즈/태스크/병합이 관련되어 있는지 보고하라.
2. 그 페이즈에 테스트 태스크가 있었다면 `test_command`를 실행하라. 실패하면, 멈추고(STOP) 보고하라.
3. 스테이징된 것이 있으면 페이즈 체크포인트를 커밋하라: `git commit -am "chore(phase {N}): checkpoint"` (병합은 이미 커밋되어 있다. 이것은 리드가 실행한 장벽 작업을 담을 뿐이다).

그런 다음 다음 페이즈로 이동하라.

## Step 5: 임계값 도달 또는 모든 페이즈 완료 — 제어를 돌려주기

임계값 안의 마지막 페이즈(또는 파일 전체)를 끝내면:

1. 아직 실행 중인 worktree가 없는지, 그리고 병합된 모든 태스크가 `tasks.md`에서 `[x]`인지 확인하라.
2. 보고하라:

```
Done through Phase {P or last}.
- Tasks completed/merged: {done}/{attempted}   (blocked: {list ids + reasons, or "none"})
- Build: PASS    Tests: PASS (or "n/a")
- Branch: speckit/<slug>   Last commit: {hash}
{If a threshold stopped you early:}
- Stopped at the Phase {P} threshold. Remaining: Phases {P+1}..{last}.
  Resume in a FRESH session with: /speckit-parallelize-subagents phase={next milestone}
  (a new session keeps the next chunk's context clean — that's the point of the threshold).
```

임계값 때문에 일찍 멈췄다면, 다음 페이즈를 시작하지 마라 — 사용자가 새로 이어서 할 수 있도록 제어를 돌려줘라.

## 실패 처리 (모든 단계)

- 체크포인트에서 빌드/테스트 실패 → 멈추고(STOP), 페이즈, 태스크, 그리고 문제를 들여온 병합을 명시하라. 작업은 이전에 통과한 체크포인트까지 커밋된 상태로 두어라.
- 두 "병렬" 태스크 사이의 코드 병합 충돌 → 멈추고(STOP) id/파일을 보고하라. 그것들은 실제로는 파일 분리가 아니었다.
- 서브에이전트가 응답하지 않거나 BLOCKED → 그 태스크를 `[ ]`로 두고, 그것에 의존하지 않는 모든 것을 계속 스케줄링하라. 차단된 태스크를 절대 병합하거나 완료로 표시하지 마라. 그 브랜치는 사용자가 검사할 수 있도록 남는다.
