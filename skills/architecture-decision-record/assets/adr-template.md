---
# Metadata 블록 — 선택. 최소 ADR이라면 front matter 전체를 삭제하거나,
# 필요한 필드만 남겨라. `deciders`, `consulted`, `informed`는 모두 선택이다.
status: "{proposed | rejected | accepted | deprecated | superseded by NNNN}"
date: { YYYY-MM-DD }
deciders: { 결정에 책임을 지는 사람 } # optional
consulted: { 자문한 전문가, 양방향 } # optional
informed: { 진행 상황을 공유받는 이해관계자, 단방향 } # optional
---

# {짧은 제목 — 해결한 문제와 선택한 해결책}

## Context and Problem Statement

{상황과 결정을 강제하는 문제를 설명하는 두세 문장.
대개 질문 형태로 표현하는 것이 가장 좋다. 새로 온 사람이 왜 선택이 필요했는지
이해할 수 있을 만큼 맥락을 제공하라.}

## Decision Drivers <!-- 선택 (권장) — 쓰지 않으면 삭제 -->

- {동인 / 압력 / 제약, 예: 법적 또는 규정 준수 위험}
- {동인, 예: 사용자 데이터 유출에 대한 우려 → 보안 요구사항}
- {동인, 예: 팀 역량, 비용, 성능, 출시 기간}

## Considered Options

- {옵션 1}
- {옵션 2}
- {옵션 3}

## Decision Outcome

Chosen option: "{옵션}", because {근거 — 결정 동인과 연결하라}.

### Consequences

- Good, because {긍정적 결과}.
- Good, because {긍정적 결과}.
- Bad, because {부정적 결과 / 비용 / 떠안는 위험}.
- Neutral, because {명확히 좋지도 나쁘지도 않은 결과}. <!-- 선택 줄 -->

### Confirmation <!-- 선택 — 쓰지 않으면 삭제 -->

{이 결정의 구현을 어떻게 검증하고 강제하는지 — 예: 코드 리뷰,
자동화 테스트, CI의 아키텍처 피트니스 함수, 린터 규칙.}

## Pros and Cons of the Options <!-- 선택 — 쓰지 않으면 삭제 -->

### {옵션 1}

- Good, because {논거}.
- Neutral, because {논거}.
- Bad, because {논거}.

### {옵션 2}

- Good, because {논거}.
- Bad, because {논거}.

## More Information <!-- 선택 — 쓰지 않으면 삭제 -->

{관련 ADR이나 문서 링크, 수집한 근거, 팀 합의 정도, 확신
수준, 그리고 이 결정을 언제 재검토해야 하는지. 해당하면 여기에 "Supersedes NNNN"을 적어라.}
