---
name: android-cli
description: "`android` 명령줄 도구를 사용해 프로젝트 생성, 배포, SDK 관리, 환경 진단을 포함한 Android 개발 작업을 조율한다."
---
# Android CLI 전문가

이 스킬은 `android` CLI 도구 사용법을 제공한다. 이 도구에는 프로젝트 생성, 애플리케이션 실행, 기기와의 상호작용, CLI 환경 관리를 위한 다양한 명령이 포함되어 있다.

## 설치

android 도구가 path에 없으면 설치하라. 설치하려면 다음 명령을 실행하라:
Linux: curl -fsSL https://dl.google.com/android/cli/latest/linux_x86_64/install.sh | bash
Mac Arm: curl -fsSL https://dl.google.com/android/cli/latest/darwin_arm64/install.sh | bash
Mac Intel: curl -fsSL https://dl.google.com/android/cli/latest/darwin_x86_64/install.sh | bash
Windows: curl -fsSL https://dl.google.com/android/cli/latest/windows_x86_64/install.cmd -o "%TEMP%\i.cmd" && "%TEMP%\i.cmd"

## SDK 관리
Android SDK와 도구의 설치를 관리하려면 `sdk` 명령을 사용하라. 예를 들면:

- `android sdk install <package>[@<version>]...`: 특정 패키지를 설치한다. 여러 패키지를 공백으로 구분해 지정할 수 있다. `<version>`의 기본값은 latest다. 예: `android sdk install platforms/android-30@2 platforms/android-34`
- `android sdk update [<pkg-name>]`: 특정 패키지 또는 모든 패키지를 최신 버전으로 업데이트한다.
- `android sdk remove <pkg-name>`: 로컬 SDK에서 패키지를 제거한다.
- `android sdk list --all`: 설치된 SDK 패키지와 사용 가능한 SDK 패키지를 나열한다.

## 프로젝트 생성
`create` 명령을 사용해 템플릿으로부터 프로젝트를 생성하라.

예: `android create empty-activity --name="My App" --output=./my-app`

## 기기와의 상호작용
실행 중인 기기와의 상호작용에 대한 자세한 내용은 [여기](references/interact.md)를 참고하라

## journey 테스트 실행
journey 실행에 대한 자세한 내용은 [여기](references/journeys.md)를 참고하라

## 문서 검색
`docs` 명령은 Android Knowledge Base에서 권위 있고 품질 높은 Android 개발자 문서를 검색한다.
몇 가지 키워드를 제공하면, 이 도구는 Android API나 라이브러리 사용 방법에 대한 예제나 가이드가 담긴 고품질 문서를 반환한다.
Android 고유의 작업을 수행하는 방법에 대한 추가 정보를 얻거나, Android API, 서피스, 라이브러리, 기기에 대해 더 알아보려면 이 도구를 사용하라.

Android 개념에 대한 최신 정보를 얻으려면 **항상** 이 도구를 사용하라. 전형적인 좋은 사용 사례는 다음과 같다:
  - API 마이그레이션 가이드 찾기.
  - API 예제 찾기.
  - Android API에 대한 최신 정보 찾기.
  - Android 개념에 대한 모범 사례 찾기.

## APK 실행
Android 앱을 실행하려면 `run` 명령을 사용하라.

## 에뮬레이터 관리

`android emulator` 명령을 사용해 Android Virtual Device(AVD)를 관리하라

## 스크린샷 캡처

`android screenshot` 명령을 사용해 연결된 Android 기기의 현재 화면 이미지를 캡처하고 파일로 출력하라.

## 스킬 관리

`android skills` 명령을 사용해 Android용 antigravity 에이전트 스킬을 관리하라.

## UI 레이아웃 검사

Android 애플리케이션의 UI 레이아웃을 검사하려면 `android layout` 명령을 사용하라. 이 명령은 Android 애플리케이션의 레이아웃 트리를 JSON 형식으로 반환한다. UI 오류를 디버깅할 때는 스크린샷을 찍는 것보다 이 방법이 훨씬 빠른 경우가 많다.

## CLI 업데이트

`android update` 명령을 사용해 Android CLI를 업데이트하라.

# `android help` 출력

Usage: android [-hV] [--sdk=PARAM] [COMMAND]
  -h, --help        Show this help message and exit.
      --sdk=PARAM   Path to the Android SDK
  -V, --version     Print version information and exit.
Commands:
  create    Create a new Android project
  describe  Analyzes an Android project to generate descriptive metadata.
  docs      Android documentation commands
  emulator  Emulator commands
  help      Shows the help of all commands
  info      Print environment information (SDK Location, etc.)
  init      Initializes the environment (eg. skills) for Android CLI.
  layout    Returns the layout tree of an application
  run       Deploy an Android Application
  screen    Commands to view the device
  sdk       Download and list SDK packages
  skills    Manage skills
  studio    Android Studio commands
  update    Update the Android CLI

create
          Usage: android create [-h] [--verbose] [--list] [--minSdk=api]
                                --name=applicationName [-o=dest-path] [template-name]
          Create a new Android project
                [template-name]      The template name
            -h, --help               Show this help message and exit.
                --minSdk=api         The 'minSdk' supported by the application (default
                                       is defined in the template)
                --name=applicationName
                                     The name of the application (e.g. 'My Application')
            -o, --output=dest-path   The destination project directory path (default is
                                       '.')
                --verbose            Enables verbose output
                --list               List all available templates

describe
          Usage: android describe [-hV] [--project_dir=PARAM]
          Analyzes an Android project to generate descriptive metadata.
          This command identifies and outputs the paths to JSON files that detail the
          project's structure, including build targets and their corresponding output
          artifact locations (e.g., APKs). This information enables other tools and
          commands to locate build artifacts efficiently.
            -h, --help                Show this help message and exit.
                --project_dir=PARAM   The project directory to describe
            -V, --version             Print version information and exit.

docs
          Usage: android docs [-h] [COMMAND]
          Android documentation commands
            -h, --help   Show this help message and exit.
          Commands:
            search  Search Android documentation
            fetch   Fetch Android documentation

emulator
          Usage: android emulator [-h] [COMMAND]
          Emulator commands
            -h, --help   Show this help message and exit.
          Commands:
            create  Creates a virtual device
            start   Launches the specified virtual device. This command will return when
                      the emulator is fully started and ready to use.
            stop    Stops the specified virtual device
            list    Lists available virtual devices
            remove  Delete a virtual device

help
          Usage: android help [COMMAND]
          Shows the help of all commands
                [COMMAND]   The command to show help for

info
          Usage: android info <field>
          Print environment information (SDK Location, etc.)
                <field>   The specific field to print the value of. If omitted print all.

init
          Usage: android init
          Initializes the environment (eg. skills) for Android CLI.

layout
          Usage: android layout [-dhp] [--device=PARAM] [-o=PARAM]
          Returns the layout tree of an application
            -d, --diff           Returns a flat list of the layout elements that have
                                   changed since the last invocation of ui-dump
                --device=PARAM   The device serial number
            -h, --help           Show this help message and exit.
            -o, --output=PARAM   Writes the layout tree to the specified file or
                                   directory. If omitted, prints the tree to standard
                                   output
            -p, --pretty         Pretty-prints the returned JSON

run
          Usage: android run [-h] [--debug] [--activity=PARAM] [--device=PARAM]
                             [--type=PARAM] [--apks=PARAM[,PARAM...]]...
          Deploy an Android Application
                --activity=PARAM   The activity name
                --apks=PARAM[,PARAM...]
                                   The paths to the APKs
                --debug            Run in debug mode
                --device=PARAM     The device serial number
            -h, --help             Show this help message and exit.
                --type=PARAM       The component type (ACTIVITY, SERVICE, etc.)

screen
          Usage: android screen [-h] [COMMAND]
          Commands to view the device
            -h, --help   Show this help message and exit.
          Commands:
            capture  Outputs the device screen to a PNG
            resolve  Target UI elements visually

sdk
          Usage: android sdk [COMMAND]
          Download and list SDK packages
          Commands:
            install  Install SDK packages
            update   Update one or all packages to the latest version
            remove   Remove a package from the SDK
            list     List installed and available SDK packages

skills
          Usage: android skills [COMMAND]
          Manage skills
          Commands:
            add     Install a skill
            remove  Remove a skill
            list    List available skills
            find    Find skills by keyword

studio
          Usage: android studio [-h] [COMMAND]
          Android Studio commands
            -h, --help   Show this help message and exit.
          Commands:
            find-declaration        Find declaration of a symbol
            find-usages             Find usages of a symbol
            open-file               Open a file in Android Studio
            check                   Check the status of running Studio instances
            analyze-file            Analyze a file in Android Studio
            render-compose-preview  Render a Compose preview in Android Studio
            version-lookup          Looks up the latest available versions on the
                                      internet of maven artifacts, Android versions, and
                                      more.

update
          Usage: android update [--url=PARAM]
          Update the Android CLI
                --url=PARAM   The URL to download the update from

