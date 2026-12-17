---
name: speckit-parallelize-agent-teams
description: |
  Spec Kit Parallelize It (Agent Teams 변형) — 하나의 작업 트리를 공유하는 Claude Code Agent Team으로 Spec Kit tasks.md를 실행한다. 태스크 목록을 팀의 공유 태스크 목록으로 옮기면서 [P](병렬, 파일 분리) 대 non-[P](순차 장벽) 및 페이즈 경계를 태스크 의존성으로 인코딩한 다음, 준비된 작업을 스스로 가져가는 N명의 팀원(기본 3명)을 생성해 모든 에이전트가 최대한 바쁘게 유지되도록 한다. 각 태스크는 완료되는 즉시 tasks.md에서 [x]로 표시된다. 선택적인 페이즈 번호 인자로 어디까지 갈지 제한할 수 있다: 그 페이즈까지만 병렬화한 다음, 멈추고 제어를 돌려주어 새 세션이 이어서 할 수 있게 한다 — 그렇게 하지 않으면 15개 페이즈짜리 태스크 목록이 하나의 컨텍스트 창을 부풀리게 될 때 유용하다. /speckit-tasks가 tasks.md를 생성한 후 **그리고** Agent Teams 엔진(공유 트리, worktree 없음, 병합 없음 — 서브에이전트를 이용한 worktree 격리가 필요하면 speckit-parallelize-subagents를 사용하라)을 원할 때 사용하라. 다음에서 트리거된다: "/speckit-parallelize-agent-teams", "spec kit 태스크를 에이전트 팀으로 병렬화해 줘", "tasks.md를 팀으로 실행해 줘", "phase N까지 에이전트 팀으로 병렬화해 줘".
argument-hint: "[agents=N] [phase=P] — both optional; defaults to 3 agents, all phases"
compatibility: "Spec Kit 프로젝트(.specify/ + 생성된 tasks.md)와 활성화된 Claude Code Agent Teams(CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1)가 필요하다"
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

이것은 **Agent Teams** 변형이다: 모든 팀원이 하나의 작업 트리를 공유하며, Spec Kit의 `[P]` 계약(서로 다른 파일)에 의존해 동시 작업이 충돌하지 않도록 한다 — worktree도, 병합도 없다. 대신 태스크별 git worktree 격리와 병합(merge-back)이 필요하면 **speckit-parallelize-subagents**를 사용하라.

너는 **팀 리드**다. 공유 태스크 목록을 만들고, 팀원을 생성하고, 단일 진실 공급원(single source of truth)으로서 `tasks.md`를 소유한다. 팀원은 스스로 태스크를 가져가 구현한다. 너는 일정을 인코딩하고, 페이즈를 관문으로 통제하고, 완료를 기록한다.

## Step 0: 호출 파싱

`$ARGUMENTS`에서 두 개의 선택적 값을 추출하라:

- **agents** — 팀원 수 (따라서 엄격한 동시성 상한이다. 이 수만큼의 팀원만 존재하므로, 그 이상이 동시에 실행될 수는 결코 없다). `agents=N`, `workers=N`, `N agents`를 찾아라. **기본값 3.**
- **phase threshold** — 실행할 마지막 페이즈. `phase=P`, `through P`, `until phase P`, `up to phase P`를 찾아라. **기본값: 없음** → 모든 페이즈. 주어지면 페이즈 `1..P`(포함)를 실행한 다음, 멈추고 제어를 돌려준다 (Step 7). 명시적으로 주어졌을 때만 임계값을 따르라.

그 밖의 텍스트는 자유 형식 지침이다 — 염두에 두어라.

## Step 1: 사전 점검 — Agent Teams 사용 가능 여부 확인

Agent Teams는 실험적 기능이며 **기본적으로 꺼져 있다**. 활성화되어 있는지(`echo $CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS`, 또는 `~/.claude/settings.json`의 `env`), 그리고 `TeamCreate`/`SendMessage` 및 `TaskCreate`/`TaskUpdate`/`TaskList` 도구를 사용할 수 있는지 확인하라.

- **활성화되어 있으면** 계속하라.
- **그렇지 않으면**, 이 환경 변수는 시작 시 읽히므로 세션 도중에 켤 수 없다. 멈추고(STOP) 사용자에게 `~/.claude/settings.json`에 다음을 추가하고 Claude Code를 재시작하라고 말하라:

  ```json
  { "env": { "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1" } }
  ```

  그런 다음 제안하라: "If you'd rather not restart, **speckit-parallelize-subagents** does the same batching with worktree sub-agents and needs no flag."

## Step 2: 컨텍스트 탐색 및 로드

1. 저장소 루트에서 `.specify/scripts/bash/check-prerequisites.sh --json --require-tasks --include-tasks`를 실행하라. 없거나 0이 아닌 값을 반환하면, 멈추고(STOP) 보고하라.
2. JSON을 파싱해 `FEATURE_DIR`을 얻어라.
3. 다음을 컨텍스트로 읽어라 — 팀원이 직접 읽을 일이 없도록 팀원 생성 브리프에 **인라인으로** 넣을 것이다:
   - `FEATURE_DIR/tasks.md`, `FEATURE_DIR/spec.md`, `FEATURE_DIR/plan.md` (모두 필수)
   - `.specify/memory/constitution.md` (있으면)

   필수 파일이 하나라도 없으면, 멈춰라(STOP).
4. `plan.md`에서 `build_command`와 `test_command`를 추출하라. 둘 중 하나라도 없으면, 진행하기 전에 사용자에게 물어라.

## Step 3: tasks.md를 스케줄 가능한 그래프로 파싱

`tasks.md`를 위에서 아래로 훑어라. 각 태스크 줄 `- [ ] TNNN ...`에 대해 다음을 기록하라:

- **id** (`T044`), **status** (`[ ]` / `[x]`), 그리고 **제거된** 태스크(`~~T052~~` 또는 `[REMOVED]`)는 건너뛰어라.
- **parallelizable** — id 바로 뒤의 `[P]`. Spec Kit의 계약: `[P]` 태스크는 *미완료 태스크에 대한 의존성 없이* *서로 다른 파일*을 건드린다 — 이것이 바로 `[P]` 태스크들이 하나의 공유 트리에서 동시에 실행될 수 있게 하는 것이다.
- **phase** — 감싸고 있는 `## Phase N:` 헤더.
- **명시적 의존성** — `(Depends on T0xx)` 메모 안의 id (`[P]` 태스크도 더 이전의 `[P]` 태스크에 의존할 수 있다. 예: `T024 (Depends on T023)`).
- **has tests** — 페이즈에 테스트 태스크가 포함되어 있는지 여부 (체크포인트에서 `test_command`를 실행할지 결정한다).

보고하라:

```
Parsed tasks.md — engine: Agent Teams, agents: {N}, threshold: {phase P | none}
- Phase 1 Setup: {n} tasks ({p} parallel)
- Phase 2 Foundational: {n} tasks ({p} parallel)
  ...
Executing phases 1..{P or last}.
```

임계값 안에 대기 중인 태스크가 없으면, 멈춰라(STOP) — 할 일이 없다.

## Step 4: 브랜치 준비

팀원들은 **하나의** 작업 트리를 공유하므로, 모든 작업은 현재 브랜치에 들어간다 — 병합은 없지만, 깨끗한 상태여야 한다.

- `git rev-parse --abbrev-ref HEAD`. `main`/`master`/`trunk`에 있으면 `git checkout -b speckit/<feature-slug>`. 그렇지 않으면 그대로 둔다.
- `git status --porcelain`. 더러운 상태이면, 멈추고(STOP) 보고하라.

## Step 5: 팀과 공유 태스크 목록 만들기

공유 태스크 목록이 스케줄링을 대신해 준다: 팀원은 모든 차단 요소가 해결된 태스크만 가져가므로, `[P]`/장벽/페이즈 구조를 `blockedBy` 간선으로 인코딩하면 팀이 스스로 올바르게 스케줄링하고 바쁘게 유지된다.

1. `team_name: "speckit-<slug>"`와 짧은 `description`으로 `TeamCreate`.
2. **임계값 안의 대기 중인 각 태스크를 팀 목록으로 옮겨라.** 파일 순서대로 `TaskCreate`를 사용한다. description에는 태스크의 전체 줄 텍스트와 Spec Kit id(예: "T044"), 그리고 그것이 속한 사용자 스토리 / 페이즈를 넣어라 — 팀원은 *무엇을* 할지 알기 위해 이것을 읽는다. 공유 컨텍스트는 생성 브리프(Step 6)에서 온다. 그런 다음 `TaskUpdate addBlockedBy`로 의존성을 연결하라. 이때 페이즈별로 지금까지 본 id들과 가장 최근의 **장벽**(non-`[P]`) 태스크를 추적하라:
   - **명시적 의존성** → 그 `(Depends on …)`의 팀 태스크 id들에 대해 차단한다.
   - **`[P]` 태스크** → 그 페이즈에서 가장 최근의 이전 **장벽** 태스크(있다면)에 대해서도 차단한다. 형제 `[P]` 태스크에 대해서는 차단하지 *않으므로*, 형제들은 함께 실행된다.
   - **non-`[P]`(장벽) 태스크** → 그 페이즈의 **모든** 이전 태스크에 대해 차단한다 (실행 중인 `[P]` 배치가 다 빠질 때까지 기다린다) — 그리고 장벽이므로, 위 규칙에 의해 그 페이즈의 이후 모든 태스크가 이것에 대해 차단된다.
3. **페이즈마다 체크포인트 태스크를 하나씩 추가하라.** 그 페이즈의 태스크들 뒤에: `TaskCreate` "Phase N checkpoint: build/test/commit", `addBlockedBy` = 페이즈 N의 모든 팀 태스크 id, 그리고 팀원들이 건너뛰도록 즉시 `TaskUpdate owner: "team-lead"`를 하라 (리드가 체크포인트를 실행한다). 페이즈 N+1의 모든 태스크도 페이즈 N 체크포인트에 대해 `addBlockedBy`하게 하라 — 그 하나의 간선이 페이즈 장벽("no user-story work until Foundational completes")을 강제한다.

임계값은 페이즈 `1..P`만 옮기므로, 팀원이 가져갈 이후 작업이 아예 없다 — 임계값에는 추가 로직이 필요 없다.

## Step 6: 팀원 생성 및 실행

**Agent 도구**로 `agents`명의 팀원을 생성하라. 각각 `team_name: "speckit-<slug>"`, 고유한 `name`(예: `dev-1`), 그리고 `subagent_type: "general-purpose"`를 지정한다 (edit/write/bash가 필요하다 — Explore/Plan 같은 읽기 전용 유형은 구현할 수 없다). 각자에게 동일한 **독립적인 상시 브리프**를 주어라:

```
You are a teammate on the Spec Kit build team. Work the shared task list:
claim the lowest-id available (pending, unowned, unblocked) task with TaskUpdate (owner = your name),
do exactly what its description says, then mark it completed and claim the next. Stay busy.

Touch ONLY the file path(s) named in a task — [P] tasks are partitioned by file so we never collide.
Do NOT edit tasks.md (the lead owns it). Do NOT read spec.md, plan.md, constitution.md — everything is below.

## Story / feature context
{paste the User Story sections from spec.md that the in-scope tasks reference}

## Technical context
{paste tech stack, project structure, paths, conventions from plan.md}

## Constitution
{paste constitution.md, or omit this heading if there is none}

## Build command
{build_command}

## Rules
- One task at a time; include the minimal wiring it needs (imports, DI, nav, build files).
- If a task pairs a test with the code it covers, write the test first.
- Run the build for what you touched if feasible before marking a task completed.
- If you can't finish a task, leave it in_progress and SendMessage the team-lead with "BLOCKED {id}: {what you need}" — never mark a blocked task completed.
- Do not claim a task whose description says "Phase N checkpoint" — those are the lead's.
```

그런 다음 조율 루프를 실행하라:

- 팀원들은 스스로 태스크를 가져가 완료한다. 턴 사이에는 유휴 상태가 된다 (유휴는 정상이다 — 인내심을 가져라. 실제로 진행이 멈춘 게 아니라면 재촉하지 마라).
- **`tasks.md`는 네가 소유한다.** 팀 태스크가 완료로 표시되면 (`TaskList` / 유휴 알림에서 보게 된다), `tasks.md`에서 그 `- [ ] {id}`를 `- [x] {id}`로 바꿔라. 이렇게 하면 하나의 권위 있는 기록이 유지되고, 팀원이 공유 목록에 표시하는 것을 잊는 알려진 지연도 커버된다 — `TaskList`에서 팀원이 유휴 상태인데 태스크가 아직 `in_progress`이고 파일은 분명히 작성되어 있다면, 검증하고 표시하라.
- **각 페이즈 체크포인트는 네가 직접 실행하라.** 그 차단 요소가 해소되면 (blockedBy 태스크가 모두 완료되면): `build_command`를 실행하고, 그 페이즈에 테스트 태스크가 있었다면 `test_command`를 실행하라. 실패하면 멈추고(STOP) 관련된 페이즈/태스크를 보고하라. 그런 다음 `git add -A && git commit -m "feat(phase {N}): {title}"`를 하고, 다음 페이즈가 풀리도록 체크포인트를 완료로 `TaskUpdate`하라.
- **BLOCKED** 메시지를 받으면: 그 팀 태스크는 `in_progress`로, `tasks.md`의 줄은 `[ ]`로 둬라. 그것에 의존하는 태스크들은 그냥 풀리지 않는다. 나머지는 계속 실행하라. 다른 팀원이 맡을 수 있으면 `SendMessage`로 재할당하라.

## Step 7: 임계값 도달 또는 모든 페이즈 완료 — 제어를 돌려주기

임계값 안의 모든 체크포인트가 완료되면:

1. 팀을 종료하라: 각 팀원에게 `SendMessage` `{ "type": "shutdown_request" }`를 보내고, 종료될 때까지 기다린 다음, `TeamDelete`.
2. 완료된 모든 태스크가 `tasks.md`에서 `[x]`인지, 마지막 체크포인트가 커밋되었는지 확인하라.
3. 보고하라:

```
Done through Phase {P or last}.
- Tasks completed: {done}/{attempted}   (blocked: {ids + reasons, or "none"})
- Build: PASS    Tests: PASS (or "n/a")
- Branch: speckit/<slug>   Last commit: {hash}
{If a threshold stopped you early:}
- Stopped at the Phase {P} threshold. Remaining: Phases {P+1}..{last}.
  Resume in a FRESH session with: /speckit-parallelize-agent-teams phase={next milestone}
  (a fresh session keeps the next chunk's context clean — that's the point of the threshold).
```

임계값 때문에 일찍 멈췄다면, 다음 페이즈를 시작하지 마라 — 사용자가 새로 이어서 할 수 있도록 제어를 돌려줘라.

## 실패 처리

- 체크포인트에서 빌드/테스트 실패 → 멈추고(STOP), 페이즈와 원인일 가능성이 높은 태스크를 명시하라. 작업은 이전에 통과한 체크포인트까지 커밋되어 있다.
- 팀원이 멈춤 (미완료 태스크를 가진 채 유휴 상태이고 진행 없음) → `SendMessage`로 다시 참여시키거나 태스크를 다른 팀원에게 재할당하라. 최후의 수단으로, 리드에서 직접 완료하라.
- 한 태스크에서 BLOCKED가 반복됨 → 보고하고, 그것에 의존하지 않는 모든 것은 계속 실행하라. 차단된 태스크를 조용히 완료로 표시하지 마라.
- 끝내기 전에 항상 `TeamDelete`를 하라 (팀원이 아직 활성 상태이면 실패한다 — 먼저 종료시켜라). 그래야 나중의 실행이 새 팀을 만들 수 있다.
