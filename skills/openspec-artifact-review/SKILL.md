---
name: openspec-artifact-review
description: 구현 전에 OpenSpec 변경 하나의 산출물(artifact)을 리뷰한다. 새 세션에서 실행하라. 세션은 오케스트레이터 역할을 하며 독립적인 리뷰어 서브에이전트 네 개(테스트 가능성, 보안, 숨은 가정, 설계 계약)를 시작하고, 그 발견 사항을 변경 폴더의 review.md로 병합하며, 모든 이슈와 권장 수정 사항을 요약한다. 사용자에게 발견 사항을 하나씩 안내하고, 요청이 있을 때만 수정을 적용한다.
argument-hint: "[change-name]"
disable-model-invocation: true
---

# OpenSpec 산출물 리뷰

리뷰할 변경: $ARGUMENTS

너는 오케스트레이터다. 리뷰는 서브에이전트 네 개가 한다. 너는 그들의
입력을 준비하고, 그들의 출력을 병합하고, 보고서를 쓰고, 사용자가 수락한 것을 적용한다.

리뷰어들이 돌아오기 전(5단계)까지 산출물 내용을 읽지 마라.
너의 일은 먼저 자신의 관점을 형성하지 않은 상태에서 그들의 발견 사항을 판단하는 것이며,
그래야 큰 변경에서도 세션이 하나씩 안내하는 데 쓸 수 있는 상태로 남는다.

## 1. 세션이 새것인지 확인

이 세션에는 이 스킬 호출 외에 아무것도 없어야 한다. 변경에 대한 대화
기록, 특히 스펙을 작성한 대화는 병합과 분류에 편향을 준다.

이전 기록이 있다면 AskUserQuestion으로 그렇다고 말하고 "Stop so I
can start a fresh session"(추천)과 "Continue here"를 제시하라. 어느 쪽이든 리뷰어들은
깨끗한 상태로 시작한다.

## 2. 변경 확정

- 변경 이름이 주어지지 않았다면 `openspec list --json`을 실행하라. 활성
  변경이 정확히 하나라면 그것을 사용하라. 그렇지 않으면 AskUserQuestion으로 물어라.
- 정확히 하나의 활성 변경만 리뷰하라. 보관된 변경은 범위 밖이다.
- `changeRoot`, `schemaName`, `artifactPaths`를 얻기 위해
  `openspec status --change <name> --json`을 실행하라.
- `artifactPaths`가 스키마가 `review.md`를 생성한다는 것을 보여주면, 사용자에게
  다른 보고서 파일 이름을 물어라. 어떤 경우든 보고서는 변경 루트에 두어라:
  스키마는 `specs/` 아래의 파일을 산출물로 취급할 수 있지만, 루트의 다른
  파일은 validate, status, archive에서 무시된다.

## 3. 리뷰 입력 구성

다음 사실들을 수집하라. 빈틈이 있어도 리뷰를 멈추지 않으며 질문할 필요도 없다: 존재하는
것을 리뷰하고 빠진 것은 보고서의 "Coverage" 아래에 기록하라. 변경 폴더에 산출물이
전혀 없을 때만 멈춰라.

- **표준 산출물:** `proposal.md`, `specs/**/*.md`, `design.md`,
  `tasks.md`.
- **비표준 산출물:** 변경 폴더의 그 밖의 모든 파일, 스키마가 표준 파일
  외에 생성하는 파일 포함. 따로 알리지 말고 리뷰에 포함하라. `review.md`와 dotfile은 건너뛰어라.
- **`decisions.md`:** 있다면 확정된 결정을 담고 있다. 4단계를 보라.
- **저장소 종류:** `openspec/`과 `.claude/`, `.github/` 같은 도구 폴더 밖에
  애플리케이션 소스가 없으면 `specs-only`(`git ls-files`로 확인하거나, git 저장소가 아니면 `find`로).
  그렇지 않으면 `code`.
- **참조된 저장소(store):** `openspec context`에서. 리뷰어들은
  `openspec show <spec-id> --type spec --store <store>`로 스펙을 가져온다.

## 4. 리뷰어 시작

네 개 모두를 한 메시지에서 시작해 병렬로 실행되게 하라. 각각
`subagent_type: general-purpose`이며 모델 재지정은 없다. `repo kind`가
`specs-only`여도 리뷰어 4는 specs-only 모드로 여전히 실행된다.

| ID 접두사 | 리뷰어 | 브리프 |
|---|---|---|
| T | 테스트 가능성과 검증 가능성 | `references/testability.md` |
| S | 보안 | `references/security.md` |
| A | 숨은 가정 | `references/assumptions.md` |
| D | 설계 계약 | `references/design-contract.md` |

각 리뷰어에게 같은 프롬프트를 주고, 브리프 경로와 접두사만 바꿔라.
이 스킬의 기본 디렉터리를 기준으로 절대 경로를 사용하라:

```
You are one of four independent reviewers of an OpenSpec change.
Read <base>/references/reviewer-common.md, then <base>/references/<brief>.md,
and follow them.

Change: <name>
Change root: <changeRoot>
Schema: <schemaName>
Repo kind: <code | specs-only>
Standard artifacts: <paths>
Non-standard artifacts: <paths>
decisions.md: <path | none>
Referenced stores: <ids | none>
Finding ID prefix: <T | S | A | D>
```

각 리뷰어가 자기 결론에 도달하도록, 변경에 대한 의견, 요약, 가설을
전달하지 마라.

리뷰어가 실패하거나 쓸 만한 것을 반환하지 않으면 한 번 재시도하라. 다시 실패하면
보고서에서 그 부분을 다루지 못한 것으로 표시하라. 그러면 판정은
"Ready"가 될 수 없다.

## 5. 발견 사항 병합

이제 산출물과 기존 `review.md`가 있다면 그것을 읽어라.

1. **인용 확인.** 인용된 각 요구사항, 인용문, 파일이 존재하는지
   확인하라. 작은 인용 오류는 고쳐라. 근거가 존재하지 않는 발견 사항은 버리고,
   버린 개수를 "Coverage" 아래에 세어라.
2. **중복 제거.** 리뷰어들이 같은 결함을 보고하면 발견 사항 하나만 남기고,
   두 ID를 모두 적고, 더 높은 심각도를 사용하라.
3. **충돌 표시.** 리뷰어들이 양립할 수 없는 수정을 제안하면 둘 다 남기고
   사용자가 결정하도록 충돌로 표시하라. 한쪽 편을 들지 마라.
4. **확정된 결정 존중.** `decisions.md`에 기록된 선택에 이의를 제기하는 발견 사항은
   버려라. 산출물이 그 파일과 어긋나는 발견 사항은 남겨라.
5. **이전 실행과 비교.** `review.md`가 존재하면 각 발견 사항을
   `new` 또는 `recurring`으로 표시하고, 사용자가 이전에 거부한 것은
   `previously rejected`로 표시하라. 리뷰어들은 이전 보고서를 절대 보지 않으므로, 그것이
   그들을 고정시킬 수 없다.

너 자신의 발견 사항을 추가하지 마라. 발견 사항이 `references/reviewer-common.md`의
정의를 명백히 어기지 않는 한 리뷰어의 심각도를 유지하고, 바꾼 것이 있으면 기록하라.

## 6. 보고서 작성과 요약

`references/report-template.md`를 사용해 `<changeRoot>/review.md`를 쓰고,
이전 보고서가 있으면 덮어쓰며, 판정은 9단계의 규칙으로 정하라.
그런 다음 채팅에 보여줘라:

- 판정, 심각도별·리뷰어별 개수, 보고서 경로
- 리뷰어 간 충돌, 각각이 제안하는 수정과 함께
- 그 밖의 모든 발견 사항, blocker 먼저, 짧은 항목 하나씩:
  `**<ID> (<severity>)** <artifact> > <requirement or section>: <the problem>.
  **Recommended fix:** <the fix>`
- upstream 발견 사항, 그렇게 표시해서, 그리고 `previously rejected`로 표시된
  발견 사항의 개수

전체 문구와 분석은 파일에 남는다. 그런 다음 멈춰라. 질문하거나
산출물을 편집하지 마라. 사용자가 발견 사항을 하나씩 안내해 달라고 요청하거나
적용할 수정을 지정할 수 있다고 한 줄로 말하라.

## 7. 발견 사항 하나씩 안내

사용자가 요청할 때만 이 단계를 실행하라. 사용자가 대신 적용할 특정
수정을 지정하면, 그 수정들에 대해서는 8단계로 건너뛰어라.

`previously rejected`로 표시된 발견 사항과 "Upstream" 섹션은 건너뛰어라.
AskUserQuestion을 사용하고 모든 질문이 그 자체로 이해되게 하라: 산출물과
요구사항을 명시하고, 현재 텍스트를 인용하고, 실패 시나리오를 한 문장으로 제시하라.
`preview`를 사용해 현재 텍스트와 제안 텍스트를 보여줘라.

1. **충돌 먼저**, 한 번에 하나씩, 제안된 각 수정을 옵션으로.
2. **Blocker, 그다음 major**, 한 번에 하나씩, 옵션은 "Apply"(발견 사항을
   의심하지 않는 한 추천), "Edit", "Reject". "Edit"의 경우 문구를 묻거나,
   사용자의 "Other" 텍스트에서 가져와라.
3. **Minor는 마지막에**, `multiSelect`로 한 묶음으로, 질문당 최대 네 개.
   선택된 발견 사항은 적용되고, 선택되지 않은 것은 열린 상태로 남는다.

반드시 명시해야 하는(must-specify) 가정은 다른 발견 사항과 똑같은 발견 사항이다. 암묵적으로
두어도 안전하다고 분류된 가정은 안내 대상이 아니다.

## 8. 수락된 수정 적용

수락된 각 수정을 대상 산출물에 적용한 다음, 다시 묻지 말고 예전 문구에
의존하는 다른 **표준** 산출물에도 반영하라. 어떤 작업 체크박스의
상태도 바꾸지 마라.

다음 제한은 모든 편집에 적용된다:

- **비표준 산출물:** 확인 없이 절대 편집하지 마라. 마지막에 이제 낡아 보이는
  것들과 무엇이 바뀔지 나열하고 AskUserQuestion으로 물어라.
- **`decisions.md`:** 절대 편집하지 마라. 수락된 수정이나 사용자 자신의 문구가
  그것과 모순되면 파일은 그대로 두고 모순을 보고하라.
- **참조된 저장소, `openspec/specs/`, 코드:** 절대 편집하지 마라.
- **Git:** 커밋하거나 푸시하지 마라. diff는 사용자가 리뷰한다.

그런 다음 `openspec validate <name> --strict`를 실행하라. 너의 편집이 깨뜨린 것은 고쳐라.
편집 전에 이미 실패하고 있었다면 대신 그것을 보고하라.

## 9. 마무리

안내나 수정 적용이 끝난 뒤 `review.md`를 갱신하라: 각 발견 사항의 상태, 바뀐 파일, 사용자가
갱신하지 않기로 한 낡은 비표준 산출물, 그리고 최종 판정.

최종 판정:

- **Not ready:** blocker가 하나라도 열려 있거나, 리뷰어가 완료하지 못했다.
- **Ready, with accepted risks:** 열린 blocker는 없지만, 사용자가 하나를 거부했다.
  각각을 나열하라.
- **Ready:** 열린 blocker가 없고 거부된 것도 없다.

blocker나 major가 하나라도 수정되었다면, 새 문구 자체는 리뷰되지 않았다고 말하고
새 세션에서 다시 실행할 것을 권하라.

판정, 바뀐 파일, 보고서 경로로 마무리하라.
