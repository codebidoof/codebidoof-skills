# codebidoof-skills

Android, Kotlin Multiplatform, React, Spring Boot 개발과 계획·리뷰·검증 워크플로를 위한 **한국어 에이전트 스킬 모음**입니다.
스킬 68개와 서브에이전트 7개로 구성되어 있으며, Claude Code를 비롯해 `SKILL.md`를 지원하는 에이전트에서 사용할 수 있습니다.

## 목차

- [설치](#설치)
- [플러그인 묶음](#플러그인-묶음)
- [함께 쓰면 좋은 조합](#함께-쓰면-좋은-조합)
- [스킬 목록](#스킬-목록)
- [서브에이전트](#서브에이전트)
- [사용 예시](#사용-예시)
- [라이선스](#라이선스)

## 설치

### Claude Code (플러그인 마켓플레이스)

마켓플레이스를 한 번 등록한 뒤, 필요한 묶음을 설치합니다.

```
/plugin marketplace add codebidoof/codebidoof-skills
```

```
/plugin install all@codebidoof-skills        # 전체
/plugin install android@codebidoof-skills    # Android만
/plugin install workflow@codebidoof-skills   # 워크플로만
```

묶음 구성은 [플러그인 묶음](#플러그인-묶음)을 참고하세요. 플러그인으로 설치한 스킬은 `android:android-navigation`처럼 묶음 이름이 앞에 붙습니다.

### skills.sh CLI (스킬 단위 설치)

스킬을 하나씩 고르고 싶을 때 편합니다.

```bash
npx skills add codebidoof/codebidoof-skills                              # 목록에서 골라 설치 (전체 선택 가능)
npx skills add codebidoof/codebidoof-skills --skill android-navigation   # 스킬 하나만 설치
npx skills add codebidoof/codebidoof-skills --list                       # 설치 가능한 스킬 목록 보기
```

> 이 방식은 스킬만 설치합니다. `verify` 스킬을 쓰려면 [서브에이전트](#서브에이전트)를 따로 복사하세요.

### 직접 복사

`skills/<스킬 이름>/` 폴더를 에이전트의 스킬 폴더에 복사합니다.

| 에이전트 | 위치 |
|---|---|
| Claude Code | `~/.claude/skills/` (서브에이전트는 `~/.claude/agents/`) |
| OpenAI Codex | `~/.codex/skills/` (또는 `~/.agents/skills/`) |
| 그 외 `SKILL.md`를 지원하는 에이전트 | 해당 에이전트의 skills 폴더 |

```bash
git clone https://github.com/codebidoof/codebidoof-skills
cp -R codebidoof-skills/skills/android-navigation ~/.claude/skills/   # 하나만
cp -R codebidoof-skills/skills/* ~/.claude/skills/                    # 전체
cp codebidoof-skills/subagents/*.md ~/.claude/agents/                 # 서브에이전트
```

Windows PowerShell:

```powershell
git clone https://github.com/codebidoof/codebidoof-skills
Copy-Item -Recurse codebidoof-skills\skills\* $HOME\.claude\skills\
Copy-Item codebidoof-skills\subagents\*.md $HOME\.claude\agents\
```

### 일반 챗봇

`skills/<스킬 이름>/SKILL.md` 본문을 붙여 넣고, 이어서 하고 싶은 작업을 말합니다. `references/`의 파일은 필요한 것만 같이 붙여 넣으세요.

## 플러그인 묶음

| 묶음 | 설치 명령 | 포함 내용 |
|---|---|---|
| `all` | `/plugin install all@codebidoof-skills` | 스킬 68개 전체 + 서브에이전트 7개 |
| `android` | `/plugin install android@codebidoof-skills` | `android-*` 19개 + `compose-adaptive-layouts`, `kotlin-comments`, `kotlin-coroutines`, `kotlin-flows` |
| `kmp` | `/plugin install kmp@codebidoof-skills` | `kmp-*` 12개 + `android-background`, `android-version-catalog`, `compose-adaptive-layouts`, `kotlin-comments`, `kotlin-coroutines`, `kotlin-flows` |
| `react` | `/plugin install react@codebidoof-skills` | `react-*` 11개 |
| `spring` | `/plugin install spring@codebidoof-skills` | `spring-*` 9개 |
| `workflow` | `/plugin install workflow@codebidoof-skills` | 계획·설계·리뷰·검증·커밋 스킬 13개 + 서브에이전트 7개 |

- 기술 스택 묶음 하나와 `workflow`를 함께 설치하는 구성을 추천합니다. 예: `android` + `workflow`
- `android`와 `kmp`는 일부 스킬(코루틴, Flow, 적응형 레이아웃 등)이 겹칩니다. 둘 중 프로젝트에 맞는 하나만 설치하세요.

## 함께 쓰면 좋은 조합

각 스킬의 본문에서 서로 참조하는 관계를 기준으로 정리했습니다.

### Android / KMP

KMP 프로젝트라면 `android-` 대신 `kmp-` 스킬을 쓰면 됩니다. 단, 백그라운드 작업과 버전 카탈로그는 두 플랫폼 모두 `android-background`, `android-version-catalog`를 사용합니다.

| 상황 | 함께 쓸 스킬 |
|---|---|
| 새 프로젝트 뼈대 잡기 | `android-module-structure` + `android-version-catalog` + `android-di-koin` |
| 화면 하나 추가하기 | `android-presentation-mvi` + `android-compose-architecture` + `android-compose-components` + `android-navigation` |
| 데이터 연동하기 | `android-data-layer` + `android-error-handling` + `android-di-koin` |
| 백그라운드 동기화 | `android-background` + `android-data-layer` + `android-di-koin` |
| 태블릿·가로 모드 대응 | `compose-adaptive-layouts` + `android-compose-components` |
| 테스트 작성하기 | `android-unit-testing` + `android-integration-testing` + `android-ui-testing` |
| 커버리지 측정하기 | `android-jacoco-setup` + `android-jvm-test-coverage` |
| Figma와 화면 대조하기 | `android-cli` + `android-ui-verify` + `android-ui-screenshot-verify` + `android-preview-figma-verify` |
| 비동기 코드 | `kotlin-coroutines` + `kotlin-flows` |
| 기존 Android 앱을 KMP로 옮기기 | `kmp-migration-analyzer` + `kmp-module-structure` |

### React

| 상황 | 함께 쓸 스킬 |
|---|---|
| 프로젝트 구조 잡기 | `react-project-structure` + `react-routing` + `react-ui-components` |
| 화면 하나 추가하기 | `react-presentation-mvi` + `react-screen-architecture` + `react-routing` + `react-ui-components` |
| API 연동하기 | `react-data-layer` + `react-server-state` + `react-error-handling` |
| 로그인·인증 | `react-security` + `react-routing` + `react-data-layer` |
| 테스트 작성하기 | `react-unit-testing` + `react-integration-testing` |

### Spring Boot (Kotlin)

| 상황 | 함께 쓸 스킬 |
|---|---|
| 프로젝트 구조 잡기 | `spring-module-structure` + `spring-di-configuration` |
| API 기능 추가하기 | `spring-api-layer` + `spring-service-layer` + `spring-persistence-jpa` |
| 인증·인가 | `spring-security` + `spring-api-layer` |
| 외부 API 호출하기 | `spring-rest-client` + `spring-service-layer` |
| 테스트 작성하기 | `spring-unit-testing` + `spring-integration-testing` |

### 워크플로

| 상황 | 함께 쓸 스킬 |
|---|---|
| 기능 계획부터 구현까지 | `careful-planning` → `project-breakdown` → `design` → (구현) → `verify` → `git-commit` |
| 결정 기록 남기기 | `careful-planning` + `architecture-decision-record` |
| 세션 넘겨주기·이어받기 | `handoff` + `agent-onboarding` |
| OpenSpec 산출물 리뷰 | `openspec-artifact-review` 또는 `openspec-artifact-review-light` |
| Spec Kit 작업 병렬 실행 | `speckit-parallelize-subagents` 또는 `speckit-parallelize-agent-teams` |
| 같은 실수 막기 | `verify` + `never-again` |

## 스킬 목록

### Android

| 스킬 | 설명 | 함께 쓰면 좋은 스킬 |
|---|---|---|
| `android-module-structure` | 모듈 레이아웃, 의존성 규칙, Gradle 컨벤션 플러그인 | `android-version-catalog`, `android-background` |
| `android-version-catalog` | `libs.versions.toml` 관리와 컨벤션 플러그인 작성 | `android-module-structure` |
| `android-presentation-mvi` | MVI 프레젠테이션 레이어 (State, Action, Event, ViewModel) | `android-compose-architecture`, `android-navigation`, `android-error-handling` |
| `android-compose-architecture` | Compose 화면 수준 아키텍처 (안정성, 리컴포지션, 상태 소유권) | `android-compose-components`, `android-presentation-mvi` |
| `android-compose-components` | 개별 Compose UI 컴포넌트 작성 | `android-compose-architecture`, `compose-adaptive-layouts` |
| `android-navigation` | 타입 안전 Compose Navigation | `android-presentation-mvi`, `android-module-structure` |
| `android-data-layer` | DataSource, Repository, DTO, Room, Ktor, 오프라인 우선 | `android-error-handling`, `android-di-koin` |
| `android-error-handling` | Result 래퍼와 에러 타입 | `android-data-layer`, `android-presentation-mvi` |
| `android-di-koin` | Koin 의존성 주입 설정 | `android-data-layer`, `android-background` |
| `android-background` | WorkManager, 포그라운드 서비스, 백그라운드 동기화 (Android/KMP 공용) | `android-data-layer`, `android-di-koin` |
| `android-unit-testing` | 단위 테스트 (JUnit5, AssertK, Turbine, 페이크) | `android-integration-testing`, `android-ui-testing` |
| `android-integration-testing` | 통합 테스트 (인메모리 Room, Ktor MockEngine) | `android-unit-testing`, `android-ui-testing` |
| `android-ui-testing` | Compose UI 테스트와 E2E 테스트 | `android-unit-testing`, `android-integration-testing` |
| `android-jacoco-setup` | JaCoCo 코드 커버리지 설정 | `android-jvm-test-coverage`, `verify` |
| `android-jvm-test-coverage` | JVM 단위 테스트 커버리지 측정과 리포트 | `android-jacoco-setup`, `android-unit-testing` |
| `android-cli` | `android` CLI로 프로젝트 생성, 배포, SDK 관리, 환경 진단 | `android-preview-figma-verify`, `android-ui-screenshot-verify` |
| `android-ui-verify` | UI Automator 트리로 Figma·목업과 구조 비교 | `android-ui-screenshot-verify`, `android-cli` |
| `android-ui-screenshot-verify` | 주석 달린 스크린샷으로 Figma와 시각 비교 | `android-ui-verify`, `android-cli` |
| `android-preview-figma-verify` | 기기 없이 `@Preview`를 Figma 프레임과 비교 | `android-cli` (필수), `android-ui-screenshot-verify` |

### Kotlin Multiplatform

| 스킬 | 설명 | 함께 쓰면 좋은 스킬 |
|---|---|---|
| `kmp-module-structure` | KMP 모듈 구성, Gradle 9 컨벤션 플러그인, Compose Multiplatform 설정 | `android-version-catalog`, `android-background` |
| `kmp-presentation-mvi` | MVI 프레젠테이션 레이어 | `kmp-compose-architecture`, `kmp-navigation` |
| `kmp-compose-architecture` | Compose Multiplatform 화면 수준 아키텍처 | `kmp-compose-components`, `kmp-presentation-mvi` |
| `kmp-compose-components` | 개별 Compose Multiplatform UI 컴포넌트 작성 | `kmp-compose-architecture`, `compose-adaptive-layouts` |
| `kmp-navigation` | 타입 안전 Compose Navigation | `kmp-presentation-mvi`, `kmp-module-structure` |
| `kmp-data-layer` | DataSource, Repository, DTO, Room, Ktor, 오프라인 우선 | `kmp-error-handling`, `kmp-di-koin` |
| `kmp-error-handling` | Result 래퍼와 에러 타입 | `kmp-data-layer`, `kmp-presentation-mvi` |
| `kmp-di-koin` | Koin 의존성 주입과 Android/iOS 플랫폼 모듈 | `kmp-data-layer`, `android-background` |
| `kmp-unit-testing` | `commonTest` 단위 테스트 (kotlin.test, AssertK, Turbine) | `kmp-integration-testing`, `kmp-ui-testing` |
| `kmp-integration-testing` | 통합 테스트 (인메모리 Room, Ktor MockEngine) | `kmp-unit-testing`, `kmp-ui-testing` |
| `kmp-ui-testing` | `runComposeUiTest` 공유 UI 테스트 (iOS 시뮬레이터 + Android 기기) | `kmp-unit-testing`, `kmp-integration-testing` |
| `kmp-migration-analyzer` | Android 코드베이스를 분석해 KMP 마이그레이션 순서·배치 보고서 작성 | `kmp-module-structure` |

### Kotlin 공통 / Compose 공통

| 스킬 | 설명 | 함께 쓰면 좋은 스킬 |
|---|---|---|
| `kotlin-comments` | 한국어 KDoc과 본문 인라인 주석 작성 스타일 | `android-compose-components` 또는 `kmp-compose-components` |
| `kotlin-coroutines` | 코루틴, 취소 안전성, 구조화된 동시성, 병렬 실행 | `kotlin-flows` |
| `kotlin-flows` | Flow 타입, 연산자, 백프레셔, 생명주기 인식 수집 | `kotlin-coroutines` |
| `compose-adaptive-layouts` | 기기 구성에 따라 구조가 다른 적응형 레이아웃 | `android-compose-components` 또는 `kmp-compose-components` |

### React

| 스킬 | 설명 | 함께 쓰면 좋은 스킬 |
|---|---|---|
| `react-project-structure` | Vite + TypeScript SPA 폴더 구조와 import 경계 | `react-presentation-mvi`, `react-data-layer`, `react-routing` |
| `react-presentation-mvi` | Root/Screen 컴포넌트 분리와 view-model hook | `react-screen-architecture`, `react-server-state`, `react-ui-components` |
| `react-screen-architecture` | 리렌더 동작, 상태 배치, `useEffect` 대안, Suspense | `react-presentation-mvi`, `react-routing` |
| `react-ui-components` | Tailwind 기반 디자인 시스템 컴포넌트 | `react-project-structure`, `design` |
| `react-data-layer` | fetch 기반 HTTP 클라이언트, OpenAPI 스펙 연동 | `react-server-state`, `react-error-handling` |
| `react-server-state` | TanStack Query v5 서버 상태 | `react-data-layer`, `react-routing` |
| `react-routing` | TanStack Router 타입 안전 라우팅 | `react-server-state`, `react-security` |
| `react-error-handling` | DataError, 에러 바운더리, 재시도 | `react-data-layer`, `react-server-state` |
| `react-security` | 토큰 인증, XSS, CSP 등 클라이언트 보안 | `react-routing`, `react-data-layer` |
| `react-unit-testing` | Vitest 단위 테스트 | `react-integration-testing` |
| `react-integration-testing` | Testing Library, MSW, Playwright 테스트 | `react-unit-testing` |

### Spring Boot (Kotlin)

| 스킬 | 설명 | 함께 쓰면 좋은 스킬 |
|---|---|---|
| `spring-module-structure` | 모듈러 모놀리스 구조, 컨벤션 플러그인, 버전 카탈로그 | `spring-api-layer`, `spring-service-layer`, `spring-persistence-jpa` |
| `spring-api-layer` | REST 컨트롤러, DTO, 검증, 에러 계약 | `spring-service-layer`, `spring-security` |
| `spring-service-layer` | 서비스·도메인 레이어, 트랜잭션, 이벤트 | `spring-api-layer`, `spring-persistence-jpa` |
| `spring-persistence-jpa` | JPA Entity, Repository, Flyway 마이그레이션 | `spring-service-layer`, `spring-integration-testing` |
| `spring-security` | JWT 기반 인증·인가 | `spring-api-layer`, `spring-integration-testing` |
| `spring-di-configuration` | 의존성 주입과 `@ConfigurationProperties` 설정 | `spring-service-layer`, `spring-unit-testing` |
| `spring-rest-client` | `@HttpExchange` 선언적 HTTP 클라이언트 | `spring-service-layer`, `spring-integration-testing` |
| `spring-unit-testing` | 단위 테스트 (JUnit 5, AssertK, 페이크) | `spring-integration-testing` |
| `spring-integration-testing` | Testcontainers 기반 통합·E2E 테스트 | `spring-unit-testing` |

### 워크플로

| 스킬 | 설명 | 함께 쓰면 좋은 스킬 |
|---|---|---|
| `careful-planning` | 질문으로 결정을 모두 확정하고 `decisions.md`에 기록 | `project-breakdown`, `architecture-decision-record` |
| `project-breakdown` | 앱을 세션 크기 작업 청크의 의존성 그래프로 계획 | `careful-planning`, `design` |
| `design` | UI 디자인과 HTML 디자인 파일·`tokens.json` 생성 | `project-breakdown`, `react-ui-components`, `android-compose-components` |
| `architecture-decision-record` | MADR 형식 ADR 작성 | `careful-planning` |
| `agent-onboarding` | 코드베이스 특정 영역에 대한 AI 세션 온보딩 문서 작성 | `handoff` |
| `handoff` | 세션 연속성을 위한 핸드오프 문서 작성·재개 | `agent-onboarding`, `git-commit` |
| `verify` | diff 리뷰와 테스트를 묶은 로컬 검증 게이트. `--pr=<번호>`로 GitHub PR도 리뷰 (`gh` 로그인 필요) | 서브에이전트 6개 (필수), `git-commit`, `never-again` |
| `never-again` | 코드 피드백을 자동 검사로 바꿔 같은 실수 방지 | `verify` |
| `git-commit` | 변경 사항을 원자적인 Conventional Commits로 커밋 | `verify`, `handoff` |
| `openspec-artifact-review` | OpenSpec 산출물을 리뷰어 서브에이전트 4개로 리뷰 | `openspec-artifact-review-light` |
| `openspec-artifact-review-light` | 서브에이전트 없이 단일 세션으로 빠르게 리뷰 | `openspec-artifact-review` |
| `speckit-parallelize-subagents` | 서브에이전트 + git worktree로 Spec Kit `tasks.md` 병렬 실행 | `speckit-parallelize-agent-teams` |
| `speckit-parallelize-agent-teams` | Claude Code Agent Teams로 Spec Kit `tasks.md` 병렬 실행 | `speckit-parallelize-subagents` |

## 서브에이전트

`subagents/` 폴더의 서브에이전트입니다. 플러그인 `all` 또는 `workflow`로 설치하면 함께 설치되고, 그 외 방식이라면 `~/.claude/agents/`에 직접 복사해야 합니다.

| 에이전트 | 역할 | 사용하는 스킬 |
|---|---|---|
| `skip-checker` | 문서만 바뀌는 등 리뷰가 필요 없는 diff인지 빠르게 분류 | `verify` |
| `bug-reviewer` | diff의 로직 버그 리뷰 (null 안전성, off-by-one, 경쟁 상태 등) | `verify` |
| `convention-reviewer` | CLAUDE.md·스펙·스킬 규칙을 인용하며 컨벤션 준수 리뷰 | `verify` |
| `security-reviewer` | 보안, 동작 이탈, 누락된 테스트 커버리지 리뷰 | `verify` |
| `issue-validator` | 리뷰어가 제기한 이슈 하나를 독립적으로 검증 (YES/NO) | `verify` |
| `verify-audit` | `/verify` 리포트의 발견 사항을 KEEP/CUT/UNSURE로 감사 | `verify` |
| `mutation-worker` | 일회용 git worktree에서 뮤테이션 테스트 실행 | 이 레포에 없는 `kotlin-mutation-testing` 스킬용 |

## 사용 예시

```
새 KMP 프로젝트 모듈 구조 잡아 줘. feature는 auth랑 chat.
```

```
이 화면에 ViewModel 추가하고 단위 테스트까지 작성해 줘.
```

```
로그인 API 붙여 줘. 토큰은 메모리에만 두고 401이면 한 번만 재시도해.
```

```
이번 기능 신중한 계획으로 결정 사항부터 정리하자.
```

```
/verify
```

```
/verify --pr=123
```

## 라이선스

MIT. 원본 저작권은 PL Coding GmbH에 있으며, 자세한 내용은 [LICENSE](LICENSE)를 참고하세요.
