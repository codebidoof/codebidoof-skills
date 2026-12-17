# 청크 파일 템플릿

파일 이름: `docs/breakdown/chunks/NN-<id>.md`, `NN`은 빌드 스크립트 출력에서 가져온다. 짧게 유지하라. 이것은 청크 자체의 심층 탐구 세션의 출발점이며, 실제 스펙은 그 세션이 만든다.

```markdown
# <Title>

| | |
|---|---|
| ID | `<id>` |
| Area | <Area name> |
| Size | S / M / L (for L: why it can't be split) |
| Wave | <n> |
| Depends on | `<id>` (<what this chunk uses from it>), … or "none" |
| Unlocks | `<id>`, … or "none" |

## Surface units
- The units from the surface inventory this chunk builds, or "none".

## Goal
One or two sentences: the single outcome of this chunk.

## In scope
- The high-level pieces of work that belong here.

## Out of scope
- Related work that belongs to another chunk (name the chunk id) or is excluded from the first version.

## Builds on
- What it consumes from its dependencies and from existing foundations in the repo.

## Provides
- What later chunks rely on from this one (modules, services, components, contracts, deployed environments).

## Done when
- Verifiable criteria. For client chunks built before the backend: say what is stubbed.

## Decisions from the breakdown
- Stack or architecture decisions from the interview that apply here, with the reason.

## Open questions for the deep-dive session
- Implementation details deliberately deferred during the breakdown.
```
