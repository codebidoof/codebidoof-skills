---
name: android-ui-verify
description: |
  구조 비교를 통해 Android UI를 Figma 디자인 또는 HTML 목업과 대조해 검증한다.
  기기의 UI Automator 트리를 사용해 레이아웃 계층, 텍스트 내용, 크기(±4dp 허용 오차의 dp)를
  비교한다 — 픽셀 단위 일치는 절대 요구하지 않는다.
  사용자가 직접 호출할 때만 실행된다. 평소의 시안 대조에는 android-preview-figma-verify를,
  동작 확인에는 android-ui-testing을 사용하라.
disable-model-invocation: true
---

# Android UI 검증

실행 중인 Android 앱의 UI를 레퍼런스 디자인(Figma 또는 HTML)과 구조적으로 대조해 검증한다.
프리뷰로 그릴 수 없는 화면이나 실제 기기에서만 생기는 문제를 볼 때 사용자가 직접 호출한다.

**동작은 검증하지 않는다.** 기기에 떠 있는 화면만 비교하며, 스크롤 외에는 앱을 조작하지 않는다.
클릭, 입력, 화면 이동, 로딩과 오류 전환은 `android-ui-testing`의 계측 테스트로 확인하라.

**철학**: Android UI는 밀도와 화면비가 다양하므로 결코 픽셀 단위로 일치하지 않는다. 이 스킬은 색상, 그림자, 픽셀 렌더링이 아니라 *구조*, *텍스트*, *dp로 환산한 크기*를 비교한다.

---

## 사전 조건

호출하는 에이전트는 **반드시** 다음을 제공해야 한다.
1. **무엇을 만들었는가** — 화면 이름, 예상되는 요소
2. **레퍼런스 소스** — 다음 중 하나:
   - Figma URL(스킬이 MCP를 통해 `get_design_context`를 호출한다)
   - HTML 파일 경로(스킬이 파일을 읽고 DOM을 파싱한다)

검증할 화면은 기기에 이미 떠 있어야 한다. 다른 화면이 떠 있으면 사용자에게 열어 달라고 요청하라.

스킬은 원시 스크린샷만으로 동작해서는 **절대** 안 된다 — 구조화된 컴포넌트와 텍스트 데이터가 필요하다.

---

## 1단계: 기기 설정

다음 명령을 실행해 대상 기기를 감지하고 설정하라.

```bash
# List connected devices
adb devices

# Get screen density (for px → dp conversion)
adb shell wm density
# Example output: "Physical density: 420"

# Get screen resolution
adb shell wm size
# Example output: "Physical size: 1080x2400"
```

### 기기 선택 규칙
- **연결된 기기가 없음**: 중단하고 오류를 보고하라 — "No Android device detected. Connect a device or start an emulator."
- **기기가 하나**: 자동으로 그 기기를 사용하라.
- **기기가 여러 대**: 사용자에게 경고하고 기기 시리얼 번호를 나열하라. 어느 것을 사용할지 물어라. 이후의 모든 `adb` 명령에는 `-s <serial>`을 포함해야 한다.

### 밀도 계산

```
density_factor = physical_density / 160
```

이후의 모든 px → dp 변환을 위해 `density_factor`를 저장하라.

---

## 2단계: 레퍼런스 디자인 확인

### Figma URL

URL에서 추출한 `fileKey`와 `nodeId`로 Figma MCP의 `get_design_context` 도구를 호출하라. 응답에서 다음을 추출하라.
- 컴포넌트 이름과 계층(부모-자식 중첩)
- 모든 텍스트 노드의 텍스트 내용
- Figma의 논리 px 단위로 된 프레임/컴포넌트 치수(너비, 높이)(이 값은 dp와 동등하다)
- 레이아웃 방향(가로/세로)과 자식 간 간격
- 요소가 스크롤 가능으로 표시되어 있거나 overflow가 있는지 여부

### HTML 파일

HTML 파일을 읽어라. DOM을 파싱해 다음을 추출하라.
- 요소 타입(div, button, input, span, img 등)
- 텍스트 내용
- CSS width/height 값(필요하면 px를 dp 동등값으로 변환)
- Flex/grid 레이아웃 방향과 gap 값
- visibility 및 display 속성

### 레퍼런스 모델 구성

소스와 관계없이 다음과 같은 멘탈 모델로 정규화하라.
- **트리 구조**: 부모 → 자식 중첩
- **요소별**: 타입, 텍스트 내용, dp 단위의 예상 너비/높이, content description
- **레이아웃**: 방향(row/column), dp 단위의 형제 간 간격
- **스크롤 가능 영역**: 어떤 컨테이너가 스크롤되며 어떤 콘텐츠를 담는지

---

## 3단계: 기기에서 UI 트리 캡처

```bash
adb exec-out uiautomator dump /dev/tty
```

이 명령은 XML을 반환한다. 각 `node` 요소를 파싱해 다음을 추출하라.

| XML 속성 | 용도 |
|---------------|-----|
| `class` | 요소 타입(예: `android.widget.TextView`, `android.widget.Button`) |
| `text` | 보이는 텍스트 내용 |
| `resource-id` | Android 리소스 ID(가장 좋은 식별자) |
| `content-desc` | 접근성 설명 |
| `bounds` | `[left,top][right,bottom]` 형식의 픽셀 경계 |
| `scrollable` | 요소가 스크롤되는지 여부 |
| `clickable` | 요소를 탭할 수 있는지 여부 |
| `enabled` | 요소가 상호작용 가능한지 여부 |
| `focused` | 요소가 입력 포커스를 가지고 있는지 여부 |

### bounds를 dp로 변환

`bounds="[left,top][right,bottom]"`에서:
```
width_dp  = (right - left) / density_factor
height_dp = (bottom - top) / density_factor
x_dp      = left / density_factor
y_dp      = top / density_factor
```

### 요소 식별(최선 노력)

다음 우선순위로 레퍼런스와 기기 사이의 요소를 매칭하라.
1. `resource-id`(가장 신뢰할 수 있음)
2. `text` 내용(정확히 일치)
3. `content-desc`(접근성 레이블)
4. 요소 타입 + 계층 내 위치(가장 신뢰도 낮음)

**요소를 신뢰성 있게 식별할 수 없으면**(resource-id, text, content-desc가 모두 없고 위치도 모호하면) 경고를 기록하라.
> "Element at [bounds] has no resource-id, text, or content-desc — consider adding a `testTag` or semantics modifier for reliable identification."

그래도 검증은 계속하라 — 중단하지 마라.

---

## 4단계: 구조 비교

레퍼런스 모델을 기기 UI 트리와 비교하라. 다음 각 측면을 확인하라.

### 계층
- 부모-자식 중첩이 의미적으로 일치해야 한다.
- Android에는 존재하지만 디자인에는 없는 중간 래퍼 노드는 **허용**하라(예: `ComposeView`를 감싸는 `View` 컨테이너, `FrameLayout` 래퍼).
- 의미 있는 요소가 누락되었거나 잘못된 부모 아래에 중첩되어 있으면 **실패**로 판정하라.

### 텍스트 내용
- 보이는 모든 텍스트는 대소문자를 구분해 정확히 문자열이 일치해야 한다.
- 동적 콘텐츠(타임스탬프, 개수, 사용자별 데이터)의 경우: 정확한 값을 매칭하는 대신 텍스트 필드가 존재하고 비어 있지 않은지 확인하라. 어떤 필드가 동적인지는 호출하는 에이전트가 지정해야 한다.

### 요소 타입
- 레퍼런스 타입을 Android 클래스에 의미적으로 매핑하라. 전체 매핑은 [comparison-rules.md](references/comparison-rules.md)를 참고하라.
- 예: Figma "Text" 노드는 `android.widget.TextView`와 매칭되고, "클릭 핸들러가 있는 Frame"은 클릭 가능한 `View` 또는 `Button`과 매칭된다.

### 크기
- dp 단위로 너비와 높이를 비교하라.
- **허용 오차: ±4dp**. 차이가 4dp를 초과할 때만 FAIL로 보고하라.
- `match_parent`/`fillMaxWidth`인 요소(전체 너비 요소)는 크기 비교를 건너뛰고, 대신 비율로 비교하라(화면 너비에 가까워야 한다).

### 간격
- 세로 레이아웃에서 연속된 형제 간 간격을 계산하라: `next_element.y_dp - (current_element.y_dp + current_element.height_dp)`.
- **허용 오차: ±4dp**.

### 형제 순서
- 자식은 레퍼런스 디자인과 같은 순서로 나타나야 한다.

### 가시성
- 레퍼런스 디자인의 모든 요소는 기기 UI 트리에 존재해야 한다.
- 누락된 요소는 FAIL이다 — **단, 소스 코드 검증(4b단계)에서 재분류되는 경우는 예외다**.

---

## 4b단계: 불일치에 대한 소스 코드 검증

**중요**: 4단계에서 불일치를 발견하면 즉시 FAIL로 보고하지 마라. 먼저 관련 Compose 소스 코드를 교차 확인해 그 불일치가 실제 버그인지, 아니면 데이터/상태에 따른 차이인지 판단하라.

호출하는 에이전트는 어떤 Composable을 만들었는지 이미 알고 있다. `Grep`으로 이름을 통해 Composable을 찾은 다음, 파일을 `Read`해 레이아웃 로직을 파악하라.

### 분류

| 소스 코드를 읽은 결과... | 보고 방식 | 조치 |
|------------------------------|-----------|--------|
| 불일치가 실제 레이아웃 버그다(잘못된 modifier, 코드에 요소 누락) | **FAIL** | 보고서에 포함 |
| 불일치가 데이터에 따른 것이다(아이템 수가 적음, 빈 상태, 조건부 가시성) | **INFO** | 버그가 아닌 이유에 대한 설명과 함께 보고서에 포함 |
| 불일치가 예상된 Android 동작이다(시스템 래퍼, 밀도 반올림) | — | 완전히 숨김 |

### 검증할 구체적인 시나리오

1. **스크롤 가능 여부 불일치** — 레퍼런스는 스크롤 가능한 목록을 보여주지만 기기는 `scrollable="false"`를 보인다:
   - Composable을 읽어라. `LazyColumn`, `LazyRow`, 또는 `verticalScroll`/`horizontalScroll`을 사용한다면 콘텐츠가 뷰포트를 넘을 때 **반드시** 스크롤된다. 현재 데이터가 단지 스크롤을 유발하지 않을 뿐이다.
   - **INFO로 보고하라**: "LazyColumn in `HabitListScreen.kt:42` — not scrollable because current item count (3) fits within viewport. Will scroll with more items."

2. **요소 누락** — 레퍼런스는 N개의 아이템을 보여주지만 기기는 그보다 적게 보여준다:
   - Composable이 동적 데이터를 순회하는지(`items(list)`, `forEach`) 확인하라. 그렇다면 개수는 런타임 데이터에 따라 달라진다.
   - **INFO로 보고하라**: "List shows 3 items vs. 8 in reference — composable uses `items(habits)` at `HabitListScreen.kt:55`, count is data-dependent."

3. **가시성 불일치** — 레퍼런스에는 있는 요소가 기기에는 없다:
   - 조건부 렌더링을 확인하라: `if (state.showX)`, `AnimatedVisibility`, `state.isLoading`.
   - **INFO로 보고하라**: "Empty state illustration not shown — guarded by `if (habits.isEmpty())` at `HabitListScreen.kt:30`, currently has data."

4. **허용 오차를 넘는 크기 불일치** — 요소가 레퍼런스보다 현저히 크거나 작다:
   - Composable이 `wrapContentSize`, `IntrinsicSize`, 또는 콘텐츠/데이터에서 파생된 크기를 사용하는지 확인하라.
   - 크기가 콘텐츠에 따라 달라진다면 **INFO로 보고하라**: "Card height 64dp vs. expected 96dp — uses `wrapContentHeight()`, height depends on text length."

### 소스 코드를 확인하지 말아야 할 때
- 텍스트 내용 불일치(잘못된 문자열) — 항상 실제 문제다.
- 형제 순서 불일치 — 레이아웃 순서는 데이터가 아니라 코드가 결정한다.
- 요소 타입 불일치(Button vs. Text) — 항상 실제 문제다.

---

## 5단계: 스크롤 가능한 콘텐츠

UI Automator 요소가 `scrollable="true"`일 때:

1. **먼저 보이는 콘텐츠를 검증하라** — 현재 화면에 있는 것에 대해 구조 비교를 실행하라.
2. 스크롤 가능한 요소의 `bounds`로부터 **스크롤 경계를 계산하라**.
3. **천천히 스크롤하라**:
   ```bash
   # Scroll down: swipe from bottom-center to top-center of the scrollable area
   adb shell input swipe <centerX> <bottom_80%> <centerX> <top_20%> 800
   ```
4. **500ms 기다린 다음** UI 트리를 다시 덤프하라:
   ```bash
   sleep 0.5 && adb exec-out uiautomator dump /dev/tty
   ```
5. 새로 보이게 된 요소를 레퍼런스와 대조해 **검증하라**.
6. **스크롤 끝을 감지하라**: 연속된 두 덤프의 요소 text/resource-id가 동일하면 목록이 끝까지 스크롤된 것이다.
7. 최대 20회까지 스크롤을 **반복하라**(안전 한도).
8. 끝나면 **맨 위로 다시 스크롤하라**:
   ```bash
   # Swipe down repeatedly to return to top
   adb shell input swipe <centerX> <top_20%> <centerX> <bottom_80%> 800
   ```

---

## 6단계: 구조 검증 결과 보고

구조 검증이 끝나면 다음 JSON 보고서를 출력하라.

```json
{
  "device": {
    "density": 420,
    "resolution": "1080x2400",
    "density_factor": 2.625
  },
  "screens": [
    {
      "name": "Screen Name",
      "reference_source": "figma://file/KEY?node=X:Y or path/to/file.html",
      "status": "PASS | PARTIAL | FAIL",
      "checks": [
        {
          "element": "Element description",
          "check": "What was compared (e.g., 'height', 'text content', 'presence')",
          "status": "PASS | FAIL | INFO",
          "expected": "Expected value",
          "actual": "Actual value",
          "delta_dp": null,
          "source_verified": "LazyColumn in HabitListScreen.kt:42 — not scrollable because item count fits viewport"
        }
      ],
      "warnings": [
        "Warning messages (unidentifiable elements, slow loads, etc.)"
      ]
    }
  ],
  "summary": {
    "screens_verified": 0,
    "passed": 0,
    "partial": 0,
    "failed": 0,
    "total_checks": 0,
    "checks_passed": 0,
    "checks_failed": 0,
    "checks_info": 0,
    "warnings": 0
  }
}
```

### 상태 정의
- **PASS**: 모든 구조 검사가 허용 오차 내에서 통과했다.
- **PARTIAL**: 구조는 일치하지만 일부 크기/간격 검사가 ±4dp 허용 오차를 초과했다.
- **FAIL**: 요소 누락, 잘못된 텍스트, 깨진 계층 — 소스 코드 검증 후 실제 버그로 확인되었다.
- **INFO**: 불일치가 감지되었지만 소스 코드 검증 결과 데이터에 따른 것이거나 예상된 동작으로 확인되었다. 버그가 아니다.

### 구조 검증 결과를 보고한 후
- **INFO 검사는 실패로 집계하지 않는다** — 이는 문제가 아니라 맥락이다.
- 코드를 수정하려 하지 마라 — 발견 사항만 보고하라.

---

## 빠른 참조: ADB 명령

| 동작 | 명령 |
|--------|---------|
| 기기 목록 | `adb devices` |
| 밀도 조회 | `adb shell wm density` |
| 해상도 조회 | `adb shell wm size` |
| UI 덤프 | `adb exec-out uiautomator dump /dev/tty` |
| 스와이프/스크롤 | `adb shell input swipe <x1> <y1> <x2> <y2> <ms>` |
