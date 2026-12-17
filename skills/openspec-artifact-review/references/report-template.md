# review.md 보고서 템플릿

이 구조를 사용하라. 섹션 옆의 메모가 그렇게 말할 때만 그 섹션을 빼라.
발견 사항의 필드는 리뷰어가 반환한 그대로 유지하고, 브리프가 추가하는 필드도
포함하라. 발견 사항은 blocker 먼저, 그다음 major, 그다음 minor 순으로 정렬하라.

상태 값: `open`, `applied`, `applied with edits`, `rejected`.
실행 표시: `new`, `recurring`, `previously rejected`. 실행 표시는
이전 보고서가 존재했을 때만 사용하라.

```markdown
# Artifact review: <change-name>

**Verdict:** <Not ready | Ready, with accepted risks | Ready>
**Reviewed:** <YYYY-MM-DD>, schema `<schema>`, repo kind `<code | specs-only>`

| Reviewer | Blocker | Major | Minor |
|---|---|---|---|
| Testability | n | n | n |
| Security | n | n | n |
| Hidden assumptions | n | n | n |
| Design contract | n | n | n |

## Conflicts between reviewers
<!-- Leave out if there are none. -->
<Finding IDs, what each proposes, why they can't both apply, the user's decision.>

## Findings

### <ID>: <title>
**Status:** <status> · **Run:** <run mark>
<The reviewer's fields. For merged duplicates, list both IDs.>

## Security analysis

### Trust boundaries
<The boundary sections, including those where the spec stops the attack.>

### Test versus production
<The invariant sections.>

## Assumptions safe to leave implicit
| Assumption | Where it is implied | Why it is safe |
|---|---|---|

## New abstractions
<!-- Leave out in specs-only repos. -->
<Each abstraction: keep and document, challenge, or fine as is, with one line.>

## Upstream: shared specs
<!-- Leave out if there are none. -->
<Findings in referenced stores, with the store and spec ID. Not edited here; they
need a change in that store. A blocker here makes the verdict Not ready.>

## Coverage
- Artifacts reviewed: <list>
- Missing artifacts: <list, or none>
- Testability: <requirements and scenarios checked, flagged>
- Security: <boundaries and invariants examined>
- Hidden assumptions: <areas not applicable>
- Design contract: <mode, what was checked>
- Reviewers that did not complete: <list, or none>
- Findings dropped because their evidence did not exist: <count>
- Findings dropped because they challenged decisions.md: <count>

## Applied changes
<!-- Added after the walk-through. -->
- Files changed: <list>
- Stale non-standard artifacts the user chose not to update: <list, or none>
- Contradictions with decisions.md: <list, or none>
- Accepted risks: <rejected blockers, or none>
```
