# 도구
`android layout --help`와 `android screen --help`를 실행하라.

## UI 덤프
`android layout`은 화면에 있는 UI 요소의 평평한 JSON 목록을 반환한다.
`android layout --diff`는 마지막 `layout` 또는 `layout --diff` 호출 이후 변경된 UI 요소의 평평한 JSON 목록을 반환한다

각 JSON 객체는 Android 앱의 UI 요소 하나를 나타낸다. 다음 속성이 있을 수 있다:
- `text` - 요소에 포함된 모든 리터럴 텍스트
- `resourceId` - 요소를 참조하는 데 사용되는 Android 리소스 id
- `contentDesc` - 접근성 도구에서 사용하기 위한 UI 요소 설명
- `interactions` - 요소가 지원하는 사용자 상호작용의 집합. `checkable`, `clickable`, `focusable`, `scrollable`, `long-clickable`, `password` 중 하나 이상을 포함할 수 있다
- `state` - 요소가 놓인 상태의 집합. `checked`, `focused`, `selected` 중 하나 이상을 포함할 수 있다
- `bounds` - 요소의 경계 사각형의 화면 좌표, 형식은 `[min X,min Y][max X, max Y]`
- `center` - 요소 중심의 화면 좌표, 형식은 `[x,y]`
- `off-screen` - true이면 요소가 UI 계층 구조에는 있지만 보이지 않는다. 보려면 스크롤이 필요할 수 있다.

Android 앱을 살펴보는 주된 수단으로 `layout`을 사용하라. 변경 사항에 집중하고 컨텍스트를 작게 유지하려면 `layout --diff`를 사용하라.
예: 계산기에 숫자를 입력할 때는 `layout --diff`를 사용해 숫자 표시 요소만 출력하라.

앱이 WebView나 애니메이션을 표시하고 있으면 `layout`이 실패할 수 있다. 이런 경우 `android screen --annotate`를 사용해 앱을 검사하라.
이 실패는 현재 화면에서 다른 곳으로 이동하면 해결될 가능성이 높다.

## 스크린샷
`android screen capture -o <file path>`는 현재 기기 화면의 PNG를 `<file path>`에 저장한다

Android 앱을 살펴보는 보조 수단으로 `screen capture`를 사용하라
예:
- 화면에 표시된 이미지의 내용 이해하기
- `WebView` 보기(웹 콘텐츠가 ui 덤프에 항상 나타나는 것은 아니다)
- 시각적 외형으로 UI 요소 찾기

**중요**: 다른 어떤 작업을 하기 전에, `android screen`이 반환한 PNG 이미지를 **항상** *시각적으로* 살펴보라.

## 주석이 달린 스크린샷
`android screen capture --annotate -o <file path>`
`android screen resolve --screen <path> --string <string>`

`--annotate` 명령은 UI 요소 주위에 숫자 레이블과 경계 상자를 추가한다. `layout` 출력에서 찾을 수 없는
UI 요소를 찾으려면 이 명령을 사용하라.

**중요**: `android screen --annotate`를 사용할 때는 결과 PNG 파일을 **항상** *시각적으로* 살펴보라.

입력 명령에서 이 레이블을 참조하려면 `screen resolve`를 사용해 레이블을 좌표로 변환하라:

`android screen resolve --screen <file path> --string "#3"`은 `<x coord of region 3> <y coord of region 3>`을 반환한다

턴을 절약하려면 셸 명령을 결합할 수 있다:

`adb shell input $(android screen resolve --screen screen.png --string "tap #34")`

이 명령은 `screen.png`의 영역 #34를 탭한다

## 입력
Android 기기와 상호작용하려면 `adb shell input`을 사용하라.
특정 요소에 어떤 상호작용을 수행할 수 있는지는 요소의 `"interactions"` 속성을 참고하라.

UI 요소의 `center` 좌표 또는 `bounds` 좌표를 사용해 상호작용하라:
```json
{
  "key": -248568265,
  "class": "android.widget.Button",
  "bounds": "[138,9][167,38]",
  "center": "[152,23]"
}
```
이 버튼을 탭하려면 `adb shell input tap 152 23`을 실행하면 된다. 이는 중심을 탭한다.

```json
{
  "key": 12487234,
  "class": "com.example.ui.ScrollableList",
  "bounds": "[100,200][400,600]",
  "center": "[250,400]"
}
```
이 목록을 아래로 스크롤하려면 `adb shell input swipe 250 400 600 500`을 실행하면 된다. 이는 500ms에 걸쳐 중심에서 아래쪽으로 스와이프한다.

# Android 상호작용 규칙
1. 텍스트를 입력하기 전에 텍스트 입력 필드의 `"state"` 목록에 `"focused"`가 있는지 **항상** 확인하라
2. 요소의 `"interactions"` 목록에 `"scrollable"`이 있으면, 누락된 UI 요소를 찾을 때 그 요소를 스크롤해 보라
2. 스크롤 입력을 실행할 때는 **항상** 천천히 스크롤하라. `adb shell input swipe`의 다섯 번째 인수가 스크롤 지속 시간을 제어한다.
3. 콘텐츠가 로드되는 데 시간이 걸릴 수 있다. 작업을 수행한 후 `layout`에 정보가 누락되어 있으면 몇 초 기다린 다음 `layout --diff`를 수행해 변경 사항이 있는지 확인하라.