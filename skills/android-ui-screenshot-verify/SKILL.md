---
name: android-ui-screenshot-verify
description: |
  Android CLI의 주석 달린 스크린샷 도구(`android screen capture --annotate`,
  `android screen resolve`)를 사용하여 단일 Android Compose 화면을 Figma 디자인과 시각적으로 검증한다.
  구조적인 `android-ui-verify` 스킬이 볼 수 없는 겹침, 잘림, 말줄임, 색상 드리프트,
  잘못된 아이콘 모양, 깨진 대비, 시각적 정렬 불량을 잡아낸다. 단일 화면, 단일 뷰포트,
  실제 디바이스/에뮬레이터 전용. 통과/실패 판정과 간결한 이슈 목록을 보고한다 —
  코드를 수정하지 않는다.
  사용자가 직접 호출할 때만 실행된다. 평소의 시안 대조에는 android-preview-figma-verify를 사용하라.
disable-model-invocation: true
---

# Android UI 스크린샷 검증

Android CLI의 주석 달린 스크린샷을 사용하여 실행 중인 단일 Compose 화면을 Figma 디자인과
대조해 검증한다. 프리뷰로 그릴 수 없는 화면이나 실제 디바이스에서만 생기는 문제를 볼 때
사용자가 직접 호출하며, *시각적* 기본 점검 — 겹침, 잘림, 색상 드리프트, 잘못된 아이콘 모양, 정렬 불량 — 즉 `uiautomator` XML이
볼 수 없는 것들을 원한다.

이 스킬은 **보고만 한다**. Compose 코드를 수정하지 않는다. 호출한 에이전트가
보고서를 바탕으로 구현을 수정하고 필요하면 다시 호출한다.

이 스킬은 **`android-ui-verify`와 공존한다**. 둘은 서로 다른 목적을 가진다:

| | `android-ui-verify` | `android-ui-screenshot-verify` (이 스킬) |
|---|---|---|
| 메커니즘 | `uiautomator` XML 덤프 | `android screen capture --annotate` + 시각적 추론 |
| 잡아내는 것 | 계층 구조, 텍스트, dp 크기, 간격 | 겹침, 잘림, 색상, 아이콘 모양, 정렬 |
| 강점 | 구조적, 결정적, dp 허용 오차 | 시각적, XML이 볼 수 없는 것을 본다 |

---

## 사전 조건

호출한 에이전트는 **반드시** 다음을 제공해야 한다:

1. **노드 ID가 포함된 Figma URL** — 비교할 디자인.
2. **현재 상태로부터의 내비게이션 단계** — 대상 화면에 도달하기 위한 탭,
   텍스트 입력, 키 이벤트의 자연어 목록. 앱이 이미 대상 화면에 있다면
   비어 있을 수 있다.

호출한 에이전트가 전달하지 **않는** 것: 무엇을 만들었는지에 대한 설명, 동적 콘텐츠
메모, 예상 요소 목록, 소스 파일. 이 스킬은 Figma
디자인 컨텍스트와 디바이스에서 보이는 것을 바탕으로 작업한다.

환경에는 **반드시** 다음이 있어야 한다:

- `android` CLI 설치됨(`android --version`이 동작함).
- PATH에 `adb`.
- Figma MCP 서버 구성됨(`mcp__plugin_figma_figma__get_design_context`
  도구를 호출할 수 있어야 함).
- 정확히 하나의 디바이스/에뮬레이터가 연결됨.
- 그 디바이스에서 앱이 어떤 이전 상태로 실행되어 있음.

이 스킬은 앱을 설치, 빌드, 실행하지 **않는다**.

---

## 1단계: 디바이스 확인

```bash
adb devices
```

- **디바이스 0개** — 멈춰라. 보고: "No Android device connected. Connect a device
  or start an emulator and re-invoke."
- **디바이스 2개 이상** — 멈춰라. 보고: "Multiple devices connected: <list>. Pass a
  serial via the calling agent's input." 자동으로 고르지 **마라**.
- **디바이스 1개** — 계속하라. 이후의 모든 `adb` 명령은 `-s` 없이
  그 디바이스를 대상으로 실행된다.

---

## 2단계: Figma 디자인 컨텍스트 가져오기

Figma URL을 파싱하여 `fileKey`와 `nodeId`를 추출하라:

- `figma.com/design/:fileKey/:fileName?node-id=:nodeId` → nodeId에서 `-`를 `:`로
  변환하라.
- `figma.com/design/:fileKey/branch/:branchKey/:fileName` → `branchKey`를
  fileKey로 사용하라.

`fileKey`와 `nodeId`로 **`mcp__plugin_figma_figma__get_design_context`**를
호출하라. `get_screenshot`은 호출하지 **마라** — `get_design_context`가 진실
공급원이다. Figma 스크린샷은 손실이 있으며 구조화된
컨텍스트가 이미 담고 있지 않은 정보를 추가하지 않는다.

응답으로부터 대상 화면에 무엇이 있어야 하는지에 대한 머릿속
체크리스트를 만들어라:

- 컴포넌트 계층 구조(부모 → 자식 중첩).
- 요소 유형과 Code Connect 매핑.
- 모든 텍스트 노드의 텍스트 내용, 정확한 문자열.
- 프레임 치수(Figma 논리 px ≈ dp).
- 레이아웃 방향(row/column)과 형제 간 간격.
- 색상 / 디자인 토큰.
- 아이코노그래피(단지 "여기에 아이콘이 있다"가 아니라, 어떤 아이콘인지).

Figma MCP 호출이 실패하거나 URL 형식이 잘못되었다면, 멈추고 오류를 보고하라.

---

## 3단계: 대상 화면으로 이동

내비게이션 목록이 비어 있으면 이 단계를 건너뛰어라.

각 내비게이션 단계마다:

### 3a. 주석과 함께 현재 상태 캡처

```bash
android screen capture --annotate -o /tmp/uiverify-nav-<N>.png
```

결과 PNG를 시각적으로 살펴보라. 각 상호작용 요소에는 번호가 매겨진
경계 상자가 있다.

### 3b. 대상 라벨 식별

단계(예: "tap the Sign In button", "enter test@example.com in the
email field")를 읽고 그것에 해당하는 번호 라벨을 찾아라. 보이는
텍스트, 위치, 모양을 사용하여 구별하라.

### 3c. 상호작용 실행

- **탭**:
  ```bash
  adb shell input $(android screen resolve --screen /tmp/uiverify-nav-<N>.png --string "tap #X")
  ```
  `X`를 식별한 라벨 번호로 바꿔라.

- **텍스트 입력**: 먼저 필드를 탭하라(위와 같이). 그런 다음 `android layout --pretty | grep -A2 focused`를
  실행하거나 다시 캡처해서 확인하여 필드에
  `focused="true"`가 있는지 검증하라. 그런 다음:
  ```bash
  adb shell input text "<value>"
  ```
  공백에는 `adb shell input keyevent 62`를 사용하라. 엔터에는 `keyevent 66`을 사용하라.

- **뒤로**: `adb shell input keyevent 4`.
- **홈**: `adb shell input keyevent 3`.
- **스와이프 / 스크롤**(내비게이션 단계에 명시적으로 포함된 경우):
  `adb shell input swipe <x1> <y1> <x2> <y2> 800`.

### 3d. UI가 안정될 때까지 대기

```bash
sleep 0.5
```

다음 단계 전에.

### 실패 처리

단계를 실행할 수 없다면 — 대상 라벨이 화면에 없거나, 한 번 안정된 후에도 탭이
화면을 바꾸지 않거나, 앱이 크래시하면 — **멈춰라**. 현재 상태를
캡처하라:

```bash
android screen capture --annotate -o /tmp/uiverify-nav-failed.png
```

즉시 `Verdict: NAV_FAILED`로 반환하라(6단계 참고). 자동으로 재시도하지 **마라**.
이후의 내비게이션 단계로 계속 진행하지 **마라**.

---

## 4단계: 대상 화면 캡처

```bash
android screen capture --annotate -o /tmp/uiverify-target.png
```

PNG를 시각적으로 살펴보라.

### 주석 실패 시 대체 방법

다음 중 하나라도 해당하면 대체 방법을 사용하라:

- 명령이 실패하거나 비어 있는/0바이트 파일을 만든다.
- PNG는 열리지만 번호 상자가 보이지 않는다(예: 화면이
  WebView이거나, Canvas만 사용하는 커스텀 뷰이거나,
  `uiautomator`가 요소를 해석할 수 없는 애니메이션이 진행 중).
- 라벨이 너무 빽빽하거나 겹쳐서 요소를 신뢰성 있게
  식별할 수 없다.

대체 명령:

```bash
android screen capture -o /tmp/uiverify-target-plain.png
android layout --pretty -o /tmp/uiverify-target-layout.json
```

그러면 검증은 일반 스크린샷 + 레이아웃 JSON을 함께 놓고 추론한다.
보고서의 요소 참조는 라벨 번호 대신 레이아웃 JSON의
`text` 내용이나 `resourceId`를 사용한다.

주석 달린 캡처를 자동으로 재시도하지 **마라**.

---

## 5단계: Figma 디자인 컨텍스트와 비교

디자인 컨텍스트의 모든 요소를 체크리스트처럼 훑어라. 각 요소에 대해
주석 달린 스크린샷을 보고 그것이 존재하고 올바른지 판단하라. 네 가지
차원을 확인하라:

### 5a. 요소 존재 + 텍스트 내용

- 모든 Figma 요소가 대상 화면 어딘가에 존재한다.
- 보이는 모든 텍스트 문자열이 정확히 일치한다(대소문자 구분).
- 누락된 요소와 잘못된 텍스트는 항상 실제 이슈다.

### 5b. 레이아웃 / 배치 / 순서

- 행과 열이 디자인의 레이아웃 방향과 일치한다.
- 형제 순서가 일치한다.
- 각 부모 내의 정렬이 일치한다(start / center / end / baseline).

### 5c. 시각적 크기 & 간격 — 비례로만

- 패딩, 마진, 간격, 요소 크기가 비례적으로 맞아 보인다.
- 이것은 픽셀 단위 완벽 비교가 **아니며** dp 허용 오차 비교도 **아니다** — 그것은
  `android-ui-verify`의 역할이다.
- 기준은 "사람이 흘끗 봐도 명백히 틀린 것"이다. ~20% 너무 커 보이는 버튼은
  보고하지 않는다. 칩이어야 하는데 화면의 절반을 차지하는 버튼은
  보고한다.

### 5d. 시각 전용 이슈

이것들은 이 스킬에만 있는 이슈다 — XML은 이것들을 볼 수 없다:

- 요소 간 겹침.
- 잘림(요소가 부모의 경계에 의해 잘림).
- 텍스트 말줄임 / 의도치 않은 생략 부호.
- 보여야 하는데 화면 밖에 있는 요소.
- 깨지거나 누락된 이미지.
- 잘못된 색상(배경, 텍스트, 버튼, 테두리, 아이콘 틴트).
- 잘못된 아이콘 모양(chevron vs caret, filled vs outlined, 잘못된 글리프).
- 깨진 대비(배경과 같은 색의 텍스트 등).

### 식별 규칙

이슈를 보고할 때는 주석 달린 스크린샷의 라벨 번호로 요소를 참조하라. 예:
`"#7 (the Sign In button)"`. 대체 방법을 사용했다면, 대신 레이아웃 JSON의
`text`나 `resourceId`로 참조하라.

### 재현율보다 정밀도

확실하지 않을 때 — 주석이 모호하거나, 요소의 정체가 불분명하거나,
불일치가 의도된 것일 가능성이 있을 때 — **침묵하라**. 출력은
정밀도가 높아야 호출한 에이전트가 보고된 모든 이슈를 신뢰할 수 있다. 거짓
양성은 수정 주기를 낭비하고 스킬에 대한 신뢰를 무너뜨린다.

참고: 데이터에 따른 차이(테스트 데이터에 3개가 있어서 디자인의 8개와 달리 목록에 3개 항목이 표시됨)는
이슈가 **아니다**. 호출한 에이전트는 무엇이 데이터에 따른 것인지 이미 알고 있다.
목록 개수 불일치, 동적 타임스탬프 텍스트, 카운터 값은 구조적 버그(잘못된 템플릿,
잘못된 형식 등)를 드러내지 않는 한 보고하지 마라.

---

## 6단계: 보고

정확히 이 형식으로 출력하라. 간결하게. "통과한 모든 것"을 나열하지 마라.

```
Verdict: PASS | ISSUES_FOUND | NAV_FAILED

Issues:
  - <issue 1, with element reference>
  - <issue 2, ...>

Evidence:
  - Annotated screenshot: /tmp/uiverify-target.png
  - (if fallback used) Plain screenshot: /tmp/uiverify-target-plain.png
  - (if fallback used) Layout JSON: /tmp/uiverify-target-layout.json
  - (if NAV_FAILED) Failure-state screenshot: /tmp/uiverify-nav-failed.png
  - Figma reference: <original URL>
```

### 판정 정의

- **PASS** — 체크리스트를 다 훑었고, 이슈가 없다. `Issues:`는 비어 있다.
- **ISSUES_FOUND** — 확인된 이슈가 하나 이상 있다. 각각을 나열하라.
- **NAV_FAILED** — 대상 화면에 도달할 수 없었다. `Issues:`에 어느
  단계가 실패했는지(그대로)와 대신 화면에 무엇이 있었는지를 기술한다.

### 이슈 작성 스타일

- 라벨이 붙은 요소를 참조하라: `"#7 overlaps #9 (the Save button is on top of the Cancel button)"`.
- 무언가 잘못되었다는 것만이 아니라 무엇이 잘못되었는지 구체적으로 써라:
  ✅ `"#3 (Continue button) text is white on a white background — invisible"`
  ❌ `"button has wrong color"`
- 글머리 기호 하나에 이슈 하나. 관련 이슈는 하나의 근본 원인을 공유할 때만
  묶어라(예: "all four #4–#7 list items have their leading icon clipped").

---

## 빠른 참조

| 단계 | 명령 |
|---|---|
| 디바이스 확인 | `adb devices` |
| Figma 컨텍스트 가져오기 | Figma MCP `get_design_context(fileKey, nodeId)` |
| 주석 달린 스크린샷 | `android screen capture --annotate -o <path>` |
| 라벨을 좌표로 해석 | `android screen resolve --screen <path> --string "tap #N"` |
| 탭 | `adb shell input tap <x> <y>` (또는 `screen resolve`에서 파이프) |
| 텍스트 입력 | `adb shell input text "<value>"` |
| 뒤로 / 홈 / 엔터 / 공백 | `adb shell input keyevent 4 / 3 / 66 / 62` |
| 일반 스크린샷 대체 | `android screen capture -o <path>` |
| 레이아웃 JSON 대체 | `android layout --pretty -o <path>` |
| 안정 대기 | `sleep 0.5` |

## 이 스킬이 아닌 것

- 스크린샷 테스트 프레임워크가 아니다. 기준 이미지도, PNG 비교도,
  Paparazzi/Roborazzi도 없다. "테스트"는 실시간 Figma 디자인이다.
- 픽셀 단위로 완벽하지 않다. 기준은 "사람이 봐도 명백히 틀린 것"이다.
- 코드 수정 도구가 아니다. 보고만 한다.
- 프리뷰를 다룰 수 없다. 실제 디바이스 전용이다. 프리뷰에는 `android-preview-figma-verify`를 사용하라.
- 동작 테스트가 아니다. 탭과 입력은 대상 화면에 도달하는 데만 쓴다. 동작은 `android-ui-testing`으로 확인하라.
- 다중 화면이 아니다. 호출당 하나의 화면이다.
- 내비게이터가 아니다. 내비게이션 단계는 호출한 에이전트로부터 그대로 온다.
