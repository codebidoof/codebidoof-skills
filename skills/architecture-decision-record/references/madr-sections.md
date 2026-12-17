# MADR 섹션 — 레퍼런스

MADR 템플릿의 모든 섹션, 각 섹션의 용도, 필수인지 선택인지, 그리고 짧은
작성 예시. 무엇을 포함할지 정하고 사용자에게 올바른 질문을 하는 데 이것을 사용하라.

최소("MADR light") 형태는 필수 섹션만으로 이루어진다(권장되는 Decision Drivers 추가).
전체 형태는 모든 선택 섹션을 추가한다. 선택 섹션은 실제 정보를 담을 때만 포함하라
— 빈 선택 섹션은 섹션이 없는 것보다 나쁘다.

---

## Title — **필수**

결정에 대한 짧고 설명적인 이름. 해결한 문제와, 가능하면 선택한 해결책을
명시해서 ADR을 한눈에 검색할 수 있게 하라. kebab-case 파일 이름이 된다.

> **예시:** `Use PostgreSQL as the primary data store`

---

## Metadata — *선택*

최대 다섯 개 필드로 된 YAML front-matter 블록. 거버넌스와 추적성에 유용하다. 가벼운
ADR에서는 생략하라.

- **status** — `proposed | rejected | accepted | deprecated | superseded by NNNN`
- **date** — `YYYY-MM-DD`, 마지막으로 의미 있게 갱신한 날짜
- **deciders** — 결정에 책임을 지는 / 결정을 내리는 사람
- **consulted** — 자문한 해당 분야 전문가 (양방향 대화)
- **informed** — 진행 상황을 공유받는 이해관계자 (단방향)

> **예시:**
> ```yaml
> status: accepted
> date: 2026-06-22
> deciders: Platform team
> consulted: Security, DBA guild
> informed: All engineering
> ```

---

## Context and Problem Statement — **필수**

상황과 결정을 강제하는 문제를 설명하는 두세 문장. 대개 질문 형태로
표현하는 것이 가장 좋다. 새로 온 사람이 *왜* 선택이 필요했는지 이해할 수 있을 만큼 맥락을 제공하라.

> **예시:** "우리 프로토타입은 모든 것을 평면 JSON 파일에 저장하는데, 이는 수천 건의
> 레코드를 넘어서면 더 이상 확장되지 않고 트랜잭션 보장도 제공하지 않는다. 곧 나올
> 결제 기능을 위해 관계형 쿼리와 ACID 트랜잭션을 지원하는 주 데이터 저장소가 필요하다."

---

## Decision Drivers — *선택 (권장)*

결정을 한쪽으로 밀어붙인 압력, 품질 특성, 관심사, 제약 — *무엇이 그 결정에
이르게 했는가*. 옵션들을 판단하는 기준이 된다.

> **예시:**
> - 법적/규정 준수 위험 — 결제 데이터는 감사 가능해야 한다
> - 사용자 데이터 유출에 대한 우려 → 성숙한 보안 및 접근 제어가 필요하다
> - 팀이 이미 SQL을 안다. 운영 예산이 제한적이다
> - 트랜잭션을 지원해야 한다

---

## Considered Options — **필수**

실제로 조사한 대안들을 같은 추상화 수준으로 나열한 것. 여기서는 단순한
목록이면 충분하다. 상세한 분석은 "Pros and Cons of the Options"에 들어간다.

> **예시:**
> - PostgreSQL
> - MongoDB
> - 평면 파일 유지 + 쿼리 레이어 추가

---

## Decision Outcome — **필수**

선택한 옵션 **과 그 근거**. 명확하게 진술하고 결정 동인과
연결하라. 이것이 ADR의 핵심이다.

> **예시:** Chosen option: **PostgreSQL**, because 트랜잭션 및 관계형 요구사항을
> 충족하고, 팀이 이미 SQL로 생산성을 내고 있으며, 관리형 서비스가 운영 부담을 낮게
> 유지해 주기 때문이다 — 법적/감사 가능성 및 보안 동인을 가장 잘 충족한다.

---

## Consequences — **필수**

그 결과로 무엇이 쉬워지고 무엇이 어려워지는가. 정직한 양면적 관점을 강제하도록 `Good, because …` / `Bad,
because …` 문구를 사용하라. 적절한 곳에는 `Neutral, because …`를 추가하라.

> **예시:**
> - Good, because 트랜잭션과 관계 무결성이 엔진에 의해 보장된다.
> - Good, because 채용 인력 풀과 도구 생태계가 크다.
> - Bad, because 일부 NoSQL 저장소보다 수평 확장이 어렵다.
> - Bad, because 이제 스키마 마이그레이션을 관리해야 한다.

---

## Confirmation / Validation — *선택*

결정이 의도대로 실제로 구현되었는지 팀이 어떻게 확인할 것인가 — 결정을 강제하는
검사들. 이것이 결정을 검증 가능한 것으로 바꾼다.

> **예시:** "영속성 레이어의 코드 리뷰와, 어떤 모듈이든 Postgres가 아닌 데이터 클라이언트를 import하면
> 실패하는 CI의 아키텍처 피트니스 테스트로 강제한다."

---

## Pros and Cons of the Options — *선택*

대안들을 옵션별로 더 깊이 분석한 것 — "Considered
Options" 뒤에 있는 상세 분석. 대안들이 비슷하거나 결정에 논쟁이 있을 때 포함하라. 명백한
판단에는 생략하라. 옵션마다 `Good / Neutral / Bad, because …`를 사용하라.

> **예시:**
> ### MongoDB
> - Good, because 적은 노력으로 수평 확장된다.
> - Neutral, because 팀이 그 쿼리 모델을 배워야 한다.
> - Bad, because 다중 문서 트랜잭션이 Postgres보다 약해서 결제 무결성 위험이 커진다.

---

## More Information — *선택*

그 밖에 남겨 둘 가치가 있는 모든 것: 관련 ADR이나 문서 링크, 수집한 근거, 팀이
얼마나 합의했는지, 확신 수준, 그리고 결정을 언제 재검토해야 하는지.

> **예시:** "Supersedes 0001. 확신: 높음. 벤치마크 노트는 /docs/benchmarks/db-2026.md에 있다.
> 쓰기 처리량이 50k/s를 넘으면 재검토한다."
