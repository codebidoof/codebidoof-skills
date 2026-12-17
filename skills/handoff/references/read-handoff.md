# Read/Resume Handoff — 전체 지침

기존 핸드오프 문서에서 작업을 재개하라. 어떤 작업이든 시작하기 전에 전체 맥락으로 세션의 방향을 잡아라.

## 1단계: 핸드오프 찾기

1. 사용자의 요청에서 작업 슬러그를 추출하라(예: "resume from sync handoff" → 슬러그는 `sync`)
2. 일치하는 파일을 glob하라: 프로젝트 루트의 `handoffs/HANDOFF-<slug>-*.md`
3. 여러 개가 일치하면: 파일 이름의 날짜 기준으로 가장 최신 것을 골라라
4. 일치하는 것이 없으면: 슬러그가 부분 문자열일 경우를 대비해 더 넓은 glob `handoffs/HANDOFF-*<slug>*.md`를 시도하라
5. 그래도 일치하는 것이 없으면: `handoffs/`의 모든 파일을 나열하고 사용자에게 어느 것을 의미했는지 물어라
6. 정확히 하나가 일치하면: 그것을 사용하라

## 2단계: 읽고 파싱하기

핸드오프 파일을 읽어라. 다음을 추출하라:
- 목표
- 진행 상황 요약
- 실패한 것 (매우 중요 — 이것들이 가드레일이다)
- 알려진 문제 & 블로커
- 다음 단계 (이것들이 지금 무엇을 할지 결정한다)
- 핵심 인터페이스
- 결정 로그

## 3단계: 현재 상태 검증

다음 명령을 실행하고 핸드오프의 "Git State" 섹션과 비교하라:

```bash
git branch --show-current
git status
git log --oneline -5
```

불일치가 있으면 표시하라:
- **잘못된 브랜치:** "핸드오프는 브랜치 `feature/sync`를 기대하지만 현재 `main`에 있다. 브랜치를 전환할까?"
- **예상치 못한 커밋:** "핸드오프가 작성된 후의 커밋이 있다 — 누군가 작업을 이어갔을 수 있다."
- **더러운 작업 트리:** "핸드오프에 언급되지 않은 커밋되지 않은 변경이 있다."
- **뒤처진 브랜치:** "브랜치가 원격보다 뒤처져 있다 — pull이 필요할 수 있다."

## 4단계: 방향 제시

간결한 블록으로 요약하라 — ~15줄을 넘지 않게:

```
**Resuming: <Task Name>**
**Goal:** <1 sentence>
**Status:** <where we left off>
**Branch:** <branch> (✅ matches handoff / ⚠️ discrepancy)

**Key constraints from last session:**
- <what failed and shouldn't be retried>
- <important decisions already made>

**Immediate next steps:**
1. <first thing to do>
2. <second thing>
3. <third thing>
```

## 5단계: 확인 대기

방향을 제시한 후, 어떤 작업이든 하기 전에 **멈추고 사용자가 확인할 때까지 기다려라**. 이렇게 말하라:

> "여기서부터 이어갈 준비가 됐다. 1단계부터 시작할까, 아니면 계획을 조정하고 싶은가?"

사용자가 진행하라고 명시적으로 말할 때까지 구현을 시작하지 **마라**.
