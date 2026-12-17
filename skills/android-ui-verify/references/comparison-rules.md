# 구조 비교 규칙

## dp 변환 공식

```
dp = px_on_device / density_factor
density_factor = physical_density / 160
```

예: 밀도가 420인 기기의 `density_factor = 2.625`이다.
픽셀 경계가 `[0,0][283,126]`인 요소의 치수는 `108dp x 48dp`이다.

---

## Figma → Android 타입 매핑

Figma 디자인은 Android 위젯 클래스와 1:1로 대응하지 않는 컴포넌트 타입을 사용한다. 의미 기반 매칭을 사용하라.

| Figma 타입 | Android 클래스 | 비고 |
|------------|-------------------|-------|
| Text | `android.widget.TextView`, `android.widget.EditText` | 텍스트 필드 컴포넌트 안에 있으면 EditText |
| Frame (vertical) | `android.view.View`, `android.widget.LinearLayout` | Compose Column은 View로 렌더링된다 |
| Frame (horizontal) | `android.view.View`, `android.widget.LinearLayout` | Compose Row는 View로 렌더링된다 |
| Frame (clickable) | `android.widget.Button`, `android.view.View` (clickable=true) | `clickable` 속성을 확인하라 |
| Rectangle | `android.view.View` | 장식 또는 컨테이너 |
| Image / Vector | `android.widget.ImageView` | 아이콘 식별을 위해 content-desc를 확인하라 |
| Instance (component) | 다양함 | 컴포넌트의 루트 타입에 매핑하라 |
| Boolean (toggle) | `android.widget.Switch`, `android.widget.CheckBox` | `checkable` 상호작용을 확인하라 |
| Input field | `android.widget.EditText` | `focusable`을 확인하라 + 힌트 텍스트가 있을 수 있다 |
| Scroll container | `scrollable="true"`인 모든 요소 | overflow scroll이 설정된 Figma 프레임 |

### Compose 관련 참고 사항

Jetpack Compose는 UI Automator에서 대부분의 요소를 일반 `android.view.View`로 렌더링한다. 다음에 의존하라.
- `resource-id`(`Modifier.testTag()`에 대응)
- `text` 내용
- `content-desc`(`Modifier.semantics { contentDescription = ... }`에 대응)
- 계층 내 위치

Compose UI에서는 `class` 이름에 의존하지 마라 — 대개 그냥 `android.view.View`다.

---

## 계층 정규화

Android의 뷰 계층에는 Figma 디자인에 존재하지 않는 래퍼 노드가 흔히 있다. 비교할 때 이를 무시하라.

### 항상 무시(투명 래퍼)
- 자식이 하나인 `android.widget.FrameLayout`(의미 있는 resource-id가 없는 경우)
- 자식이 하나인 `android.view.ViewGroup`
- 자식이 하나인 `android.widget.LinearLayout`
- `androidx.compose.ui.platform.ComposeView`
- text, resource-id, content-desc가 없고 자식이 하나인 `android.view.View`

### 절대 무시하지 않음(의미 있는 컨테이너)
- `resource-id`가 있는 모든 요소
- `text` 또는 `content-desc`가 있는 모든 요소
- `scrollable="true"`인 모든 요소
- 자식이 여러 개인 모든 요소(레이아웃 컨테이너다)

### 매칭 전략
1. 투명 래퍼를 제거해 두 트리를 평탄화하라.
2. 위에서 아래로 매칭하라: 루트의 의미 있는 요소부터 시작하라.
3. 각 레퍼런스 요소에 대해 다음 기준으로 기기 트리에서 가장 잘 맞는 요소를 찾아라.
   - resource-id 일치(정확히)
   - text 일치(정확히)
   - content-desc 일치(정확히)
   - 타입 + 자식 수 + 형제 내 위치(퍼지)

---

## 크기 비교 규칙

### 허용 오차
- 너비, 높이, 간격에 대해 **±4dp**.
- 검사 결과에 차이값을 보고하라.

### 전체 너비 요소
레퍼런스에서 화면 전체 너비에 걸치는 요소(너비가 디자인의 프레임 너비와 같음)는 기기에서도 화면 전체 너비에 걸쳐야 한다. 다음과 같이 비교하라.
```
abs(element_width_dp - screen_width_dp) <= 4dp
```

### 고정 크기 요소
dp 단위의 레퍼런스 치수와 직접 비교하라.
```
abs(actual_dp - expected_dp) <= 4dp
```

### 비율 기반 요소
레퍼런스 디자인이 백분율 기반 크기(예: "부모 너비의 50%")를 사용한다면 비율을 비교하라.
```
actual_ratio = element_width_dp / parent_width_dp
expected_ratio = reference_width / reference_parent_width
abs(actual_ratio - expected_ratio) <= 0.05  (5% tolerance)
```

---

## 간격 계산

### 형제 간 세로 간격
```
spacing_dp = (next_sibling.top_dp - current_sibling.bottom_dp)
where:
  top_dp = bounds_top_px / density_factor
  bottom_dp = bounds_bottom_px / density_factor
```

### 형제 간 가로 간격
```
spacing_dp = (next_sibling.left_dp - current_sibling.right_dp)
```

### 패딩(요소와 부모 사이)
```
padding_top_dp    = (child.top_dp - parent.top_dp)
padding_left_dp   = (child.left_dp - parent.left_dp)
padding_bottom_dp = (parent.bottom_dp - child.bottom_dp)
padding_right_dp  = (parent.right_dp - child.right_dp)
```

---

## 스크롤 감지 휴리스틱

스크롤 가능한 컨테이너가 끝까지 스크롤되었는지 판단하려면:

1. 스크롤하기 전에 보이는 모든 자식의 `text`와 `resource-id`를 기록하라.
2. 각 스크롤 후에 같은 것을 기록하라.
3. 다음 중 하나라도 해당하면 **스크롤 끝**이다:
   - 보이는 요소 집합이 이전 덤프와 동일하다(새 콘텐츠가 나타나지 않았다).
   - "footer" 또는 "목록의 끝" 표시가 보인다.
   - 스크롤 동작이 어떤 요소의 위치도 바꾸지 않았다(bounds 변화 없음).
4. **안전 한도**: 어떤 경우든 20회 스크롤 후 중단하라.

---

## 텍스트 매칭 규칙

### 정적 텍스트
- 대소문자를 구분해 정확히 일치해야 한다.
- 비교 전에 앞뒤 공백을 제거하라.
- 예: 레퍼런스가 "Submit"이면 → 기기도 "Submit"을 보여야 한다("submit"이나 "SUBMIT"이 아니라).

### 동적 텍스트
호출하는 에이전트는 어떤 텍스트 필드가 동적 콘텐츠를 담는지 표시해야 한다. 이러한 필드에 대해서는:
- 요소가 존재하고 비어 있지 않은 텍스트를 담고 있는지 검증하라.
- 정확한 값을 매칭하지 마라.
- 동적 콘텐츠의 예: 타임스탬프, 사용자 이름, 개수, 가격, ID.

### 플레이스홀더 / 힌트 텍스트
- Figma 디자인은 입력 필드에 플레이스홀더 텍스트를 보여주는 경우가 많다.
- Android에서는 이것이 `text`로 나타나거나(포커스가 없을 때), 나타나지 않을 수 있다(필드가 비어 있고 포커스가 있을 때).
- 플레이스홀더 텍스트를 요소의 `text` 속성과 매칭하라. 비어 있다면 요소가 `EditText`인지 확인하라 — 플레이스홀더는 UI Automator 덤프에 나타나지 않을 수 있다.
- 플레이스홀더 텍스트를 검증할 수 없으면 WARNING으로 보고하라(FAIL이 아니다).

---

## 흔한 거짓 양성 시나리오

다음은 실패로 보고하지 마라.

1. **시스템 UI 겹침**: 상태 표시줄과 내비게이션 바 요소가 UI 덤프에 나타나지만 앱의 일부가 아니다. `resource-id`가 `com.android.systemui`로 시작하는 요소를 걸러내라.
2. **키보드 표시**: 텍스트 필드에 포커스가 있으면 소프트 키보드가 콘텐츠를 위로 밀어 올릴 수 있다. `InputMethod` 요소가 있는지 확인해 이를 고려하라.
3. **Compose 리컴포지션 잔재**: 내비게이션 직후 UI 트리에 오래된 노드가 남아 있을 수 있다. 비교하기 전에 **항상** 500ms 기다리고 다시 덤프하라.
4. **Toolbar/ActionBar**: 앱의 툴바에는 시스템이 주입한 추가 요소(오버플로 메뉴, 내비게이션 아이콘)가 있을 수 있다. 제목과 명시적으로 디자인된 툴바 콘텐츠만 비교하라.
5. **RecyclerView/LazyColumn 아이템 재활용**: 화면 밖 아이템은 트리에 존재하지 않을 수 있다. 이는 예상된 동작이다 — 스크롤을 통해 검증하라(SKILL.md의 5단계).
6. **LazyColumn/LazyRow가 스크롤 불가로 표시됨**: 뷰포트를 채우기에 아이템이 부족한 lazy 목록은 UI Automator에서 `scrollable="false"`로 보고된다. 이는 올바른 Android 동작이다 — 아이템이 더 추가되면 목록은 **반드시** 스크롤된다. **항상 소스 코드로 검증하라**: Composable이 `LazyColumn`/`LazyRow`를 사용한다면 FAIL이 아니라 INFO로 보고하라.
7. **동적 아이템 수 불일치**: Figma 목업은 플레이스홀더 아이템(예: 목록 아이템 8개)을 보여주지만 기기는 그보다 적게(예: 3개) 보여준다. Composable이 `items(data)` 또는 `forEach`를 사용한다면 개수는 데이터에 따라 달라진다. INFO로 보고하라.
8. **조건부 가시성**: `if (condition)`, `AnimatedVisibility`, 또는 `Crossfade`로 감싼 요소는 현재 상태에 따라 나타나지 않을 수 있다. FAIL로 보고하기 전에 소스 코드에서 조건을 검증하라.
9. **데이터에 따른 크기**: `wrapContentSize`, `IntrinsicSize`, 또는 텍스트 내용에서 파생된 높이를 사용하는 요소는 실제 데이터가 목업 데이터와 다르면 레퍼런스와 다를 수 있다. 소스 코드로 검증하라.

---

## 소스 코드 교차 확인 규칙

구조 비교에서 불일치가 나오면, FAIL로 분류하기 전에 **항상 소스 코드를 교차 확인하라**. 이는 불필요한 코드 변경과 잠재적 버그로 이어질 수 있는 거짓 양성을 방지한다.

### 소스 코드를 읽어야 할 때

데이터나 상태에 따라 달라질 수 있는 모든 불일치에 대해 소스 코드를 읽어라.
- scrollable 속성이 일치하지 않음
- 요소 개수가 일치하지 않음
- 트리에서 요소가 누락됨
- 요소 크기가 레퍼런스와 현저히 다름
- 컨테이너의 레이아웃 방향이 잘못된 것처럼 보임

다음에 대해서는 소스 코드를 읽지 마라.
- 잘못된 텍스트 내용(항상 실제 문제)
- 잘못된 형제 순서(데이터가 아니라 코드가 결정)
- 잘못된 요소 타입(항상 실제 문제)

### 소스 코드에서 찾아볼 것

| 불일치 유형 | 소스에서 찾을 것 | 발견되면 → 분류 |
|---------------|-------------------|----------------------|
| 스크롤되어야 하는데 `scrollable="false"` | `LazyColumn`, `LazyRow`, `verticalScroll()`, `horizontalScroll()` | **INFO** — 콘텐츠가 더 많아지면 스크롤된다 |
| 레퍼런스보다 아이템이 적음 | `items(list)`, `itemsIndexed(list)`, `forEach { }` | **INFO** — 개수가 데이터에 따라 달라진다 |
| 요소 누락 | `if (state.x)`, `AnimatedVisibility`, `when (state)` | **INFO** — 조건부로 렌더링된다 |
| 잘못된 크기 | `wrapContentSize()`, `IntrinsicSize`, `height(IntrinsicSize.Min)` | **INFO** — 크기가 콘텐츠에 따라 달라진다 |
| 요소 누락 | 조건부 로직이 없음 — 요소가 항상 존재해야 한다 | **FAIL** — 실제 버그 |
| 잘못된 크기 | 레퍼런스와 맞지 않는 고정 크기 modifier(`height(48.dp)`) | **FAIL** — 실제 버그 |

### 소스 코드를 찾는 방법

1. 호출하는 에이전트가 사전 조건으로 Composable 이름을 제공한다.
2. `Grep`으로 Composable 함수를 찾아라: `@Composable.*fun ScreenName`.
3. 파일을 읽어 레이아웃 로직을 파악하라.
4. Composable이 하위 Composable에 위임한다면 그 체인을 따라가라.

### 분류 출력

소스 코드로 검증한 각 발견 사항에 대해 보고서에 다음을 포함하라.
```json
{
  "status": "INFO",
  "source_verified": "LazyColumn in HabitListScreen.kt:42 — scrollable='false' because 3 items fit within viewport. Will scroll when more habits are added."
}
```

---

## 동작 검증 규칙

구조 검사 후, 스킬은 기능을 실제로 실행해 기능적으로 동작하는지 검증한다.

### 테스트 가능한 흐름 도출

무엇이 만들어졌는지에 대한 호출 에이전트의 맥락으로부터 다음을 식별하라.
1. **CRUD 흐름**: 데이터를 생성, 조회, 수정, 삭제하는 모든 화면
2. **내비게이션 흐름**: 아이템을 탭하면 상세 화면이 열리고, 뒤로 가면 목록으로 돌아간다
3. **상태 변경 흐름**: 유지되는 토글, 체크박스, 선택
4. **검증 흐름**: 잘못된 데이터로 폼을 제출하면 오류가 표시되어야 한다

### 입력 생성

UI 덤프에서 찾기 쉬운, 알아보기 쉬운 테스트 문자열을 사용하라.
- 텍스트 필드: `"Test Item 12345"`, `"Test Habit ABC"`
- 이메일 필드: `"test@example.com"`
- 숫자 필드: `"42"`, `"100"`
- `adb shell input text`가 처리할 수 없는 특수 문자는 피하라(공백에는 `keyevent 62`가 필요하다)

### 결과 검증

동작을 수행한 뒤 다음 방법으로 결과를 검증하라.
1. 결과가 나타나야 하는 화면으로 이동하기
2. UI 트리 덤프하기
3. 요소의 `text` 속성에서 테스트 데이터 검색하기
4. 찾지 못하면 스크롤해 보기(아이템이 화면 밖에 있을 수 있다)

### 비동기 작업의 타이밍

동적 상태 검증과 동일하다.
- 1초 간격으로 최대 5회 폴링하라
- 5초 후에도 결과가 나타나지 않으면 소스 코드에서 백엔드 의존성을 확인하라

### 동작 실패가 코드 버그가 아닌 경우

모든 동작 실패를 소스 코드로 검증하라.
- **백엔드 필요**: 저장 로직이 실행 중이지 않은 원격 API를 호출한다 → INFO
- **인증 필요**: 동작에 테스트 환경에서 설정되지 않은 인증이 필요하다 → INFO
- **의존성 누락**: 기능이 아직 만들어지지 않은 다른 기능에 의존한다 → INFO
- **코드가 실제로 망가짐**: 클릭 핸들러가 연결되지 않음, 잘못된 내비게이션 경로 → FAIL
