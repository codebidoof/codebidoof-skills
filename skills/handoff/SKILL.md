---
name: handoff
description: |
  세션 연속성을 위해 구조화된 핸드오프 문서를 생성하거나 그것에서 작업을 재개한다.
  사용자가 "핸드오프 만들어 줘", "핸드오프 작성해 줘",
  "X 핸드오프", "핸드오프에서 이어서 해 줘", "X 핸드오프 읽어 줘",
  "X 핸드오프에서 계속해 줘", "X 하던 데서 이어서 해 줘"라고 말할 때마다 이 스킬을 사용하라.
  세션 사이에 목표, 진행 상황, 결정, 실패한 접근 방식, 인터페이스, 다음 단계를 보존하는
  작업 이름과 타임스탬프가 붙은 핸드오프 파일을 생성한다.
---

# Handoff — 세션 연속성 문서

이 스킬에는 두 가지 모드가 있다. 사용자가 어느 것을 원하는지 감지하고 관련된 지침**만** 로드하라.

## 모드 감지

**Write 모드** — 사용자가 핸드오프를 **생성**하려 한다:
- "create handoff for sync"
- "write handoff"
- "handoff for the auth feature"
- "save a handoff"

**Read/Resume 모드** — 사용자가 핸드오프에서 **이어서** 하려 한다:
- "resume from the sync handoff"
- "read handoff for sync"
- "continue from sync handoff"
- "pick up where we left off on sync"

## 지침

1. 사용자의 메시지에서 모드를 결정하라.
2. 이 스킬 디렉터리(이 SKILL.md 파일을 담은 폴더)의 경로를 확인하라.
3. **Write 모드:** 이 스킬 디렉터리의 `references/write-handoff.md`를 읽고 정확히 따르라.
4. **Read/Resume 모드:** 이 스킬 디렉터리의 `references/read-handoff.md`를 읽고 정확히 따르라.

두 파일을 모두 읽지 **마라**. 감지된 모드에 맞는 것 하나만 로드하라.
