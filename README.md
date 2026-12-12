![screenshot](screenshot.webp)

# MiniLaunch

`~/Apps`에 정리한 앱을 반투명 Grid로 여는 macOS 런처입니다.
Finder alias와 하위 폴더로 앱을 구성하며, Cursor 최근 폴더 열기와 잠자기 방지 기능을 제공합니다.

## 빌드와 설치

macOS 13 이상에서 실행합니다. 빌드에는 Icon Composer를 지원하는 Xcode 26 이상의 CLI 도구가 필요합니다.
Command Line Tools만으로는 아이콘을 빌드할 수 없습니다. 서명에는 키체인의 Apple Development 인증서와 대응하는 개인 키가 필요합니다.
빌드 시 유효한 Apple Development 인증서가 하나면 자동으로 사용합니다. 여러 개면 `security find-identity -v -p codesigning`에서 사용할 지문을 확인해 `MINILAUNCH_SIGNING_IDENTITY` 환경 변수에 지정해 주세요.
기존 ad-hoc 빌드에서 전환하면 권한을 한 번 다시 허용해야 할 수 있습니다. Dock 위치 연동은 관리 메뉴의 `Advanced → Allow Dock Position Access…`에서 손쉬운 사용 승인을 확인해 주세요. 터미널 명령을 사용한다면 명령을 실행해 iTerm 또는 Terminal에 대한 자동화 승인도 확인해 주세요.

```sh
# Xcode 초기 구성 요소가 설치되지 않았다면 한 번 실행합니다.
sudo xcodebuild -runFirstLaunch

code/build.sh
open dist/MiniLaunch.app
```

사용자 Applications 폴더에 설치하려면 다음 명령을 사용합니다.

```sh
code/build.sh --install
open ~/Applications/MiniLaunch.app
```

기존 설치는 덮어쓰지 않습니다. 업데이트하려면 앱을 종료하고 기존 앱을 옮긴 뒤 다시 설치해 주세요.
Dock에 고정하려면 실행한 앱의 Dock 메뉴에서 직접 설정해 주세요.

## 앱 구성

Finder에서 `~/Apps` 폴더를 만들고 사용할 앱의 가상본(alias)을 넣어 주세요.
앱 번들과 심볼릭 링크도 지원하며, 실제 하위 폴더를 만들면 Grid 안에서 탐색할 수 있습니다.

```text
~/Apps/
├── Safari
├── Notes
└── 개발/
    ├── Terminal
    └── Visual Studio Code
```

이름순으로 표시하며 깨진 alias는 흐리게 표시합니다. 앱 폴더의 내용은 자동 수정하지 않습니다.
alias 자체에 Finder Tag를 지정하면 Tag 이름순으로 그룹화합니다. 여러 Tag가 있으면 각 그룹에 표시하고,
Tag 없는 항목은 마지막에 모읍니다. 다시 열거나 ⌘R을 누르면 변경 사항을 읽습니다.

다른 앱 폴더를 사용하려면 앱을 종료하고 경로를 지정해 실행합니다.

```sh
open dist/MiniLaunch.app --args -AppsDirectory "/절대/경로/Apps"
```

## 조작

| 입력 | 동작 |
| --- | --- |
| 메뉴 막대 아이콘 클릭 | Grid 열기·닫기 |
| 메뉴 막대 아이콘 오른클릭 / Control-클릭 | 관리 메뉴 |
| Dock의 MiniLaunch 클릭 | Grid 열기 |
| 앱 클릭 / Return | 선택한 앱 실행 |
| Grid의 폴더 클릭 / Return | 하위 폴더로 이동 |
| 방향키 | 앱·최근 폴더 선택 |
| ⌘↑ / ‹ 버튼 | 상위 폴더로 이동 |
| ⌘R | 목록 다시 읽기 |
| Esc / 바깥 클릭 | Grid 닫기 |
| ⌘Q / 관리 메뉴의 Quit MiniLaunch | 앱 종료 |
| 네 손가락 또는 다섯 손가락 모으기 | Grid 열기 |
| 네 손가락 또는 다섯 손가락 펼치기 | Grid 닫기 |

창을 닫아도 앱은 계속 실행되며 ⌘Tab 목록에는 나타나지 않습니다.
관리 메뉴의 `Open <경로>`로 앱 폴더를 Finder에서 열 수 있습니다.

앱을 오른클릭하면 `Reveal in Finder`로 실제 앱을 선택하거나,
`Uninstall with AppCleaner…`로 AppCleaner의 분석 화면을 열 수 있습니다.
실제 삭제는 AppCleaner에서 결정하며, 시스템 앱에는 제거 메뉴가 표시되지 않습니다.
AppCleaner가 설치되지 않았다면 해당 메뉴가 비활성화됩니다.

## Cursor 최근 폴더

첫 화면 하단에 Cursor에서 최근에 연 로컬 폴더를 표시합니다.
각 폴더의 Finder 아이콘과 이름을 줄마다 가운데 정렬하며, 별도 스크롤이나 개수 제한은 없습니다.
폴더 아이콘은 Quick Look의 아이콘 모드로 비동기 생성하여 시스템이 그린 색상과 내용물·장식을 표시합니다. 생성 중이거나 실패한 경우에는 NSWorkspace의 아이콘을 표시합니다.
클릭하거나 방향키로 선택한 뒤 Return을 누르면 Cursor에서 열립니다. 전체 경로는 툴팁으로 확인할 수 있습니다.

폴더 오른클릭 메뉴의 `Reveal in Finder`는 상위 폴더에서 대상을 선택하고,
`Open in Finder`는 폴더 내부를 엽니다. `Open in iTerm`은 iTerm으로 폴더를 엽니다.
iTerm이 설치되지 않았다면 해당 메뉴가 비활성화됩니다. Grid의 하위 폴더에도 같은 메뉴를 제공합니다.

## 터미널 명령

선택한 앱 폴더의 `config.yml`에 명령을 작성하면 최근 폴더와 웹사이트 뒤에 이어서 표시합니다.
기본 경로는 `~/Apps/config.yml`입니다. 관리 메뉴와 Dock 메뉴의 `Open ~/Apps/config.yml`로 Cursor에서 열 수 있습니다.
파일이 없으면 메뉴를 누를 때 `websites: {}`, `commands: {}`와 한국어 안내 주석이 포함된 기본 파일을 생성합니다. 기존 파일은 덮어쓰지 않습니다.
다른 앱 폴더를 선택하면 메뉴에도 해당 경로가 표시됩니다. 파일에 작성한 순서대로 Terminal 아이콘과 이름을 표시하며,
최근 폴더·웹사이트·명령 사이에 강제 줄바꿈을 넣지 않습니다.

```yaml
commands:
  "server:ssh": ssh -t user@host
  "작업 목록": |
    cd Workspace
    ls -al
```

클릭하거나 방향키로 선택한 뒤 Return을 누르면 **항상 새 창**에서 실행합니다.
iTerm이 설치되어 있으면 iTerm을 사용하고, 없으면 macOS 기본 Terminal을 사용합니다.
시작 위치·PATH·셸은 터미널 기본 프로필을 따르며, 여러 줄은 줄바꿈을 유지하여 같은 셸에 전달합니다.
사용 중인 셸의 문법으로 작성해 주세요. 실패 시 중단할 필요가 있다면 명령 본문에 직접 조건을 작성합니다.

명령이 끝나도 셸이 남아 창이 열려 있습니다. 창을 닫으려면 명령 앞에 `exec`를 붙여 주세요.
셸을 해당 명령으로 대체하므로 Ctrl+C·원격 `exit`·오류 등 어떤 이유로 끝나도 세션이 종료되어 창이 닫힙니다.
연결 실패 같은 오류 메시지도 함께 사라지므로, 오류를 확인해야 하는 명령에는 붙이지 마세요.
창이 닫히지 않으면 iTerm 프로필의 Session 설정에서 세션 종료 후 동작이 Close인지 확인해 주세요.

```yaml
commands:
  "설정 편집": exec cursor ~/.config/fish/config.fish
  "서버 접속": exec ssh -t user@host
```

최초 실행 시 macOS에서 터미널 제어를 위한 자동화 권한을 요청할 수 있습니다.
거부하셨다면 시스템 설정 → 개인정보 보호 및 보안 → 자동화에서 허용해 주세요.
iTerm 실행 오류나 권한 거부 시에는 오류를 알리며 Terminal로 재실행하지 않습니다.

설정은 시작 시 미리 읽고, Grid를 열거나 ⌘R을 누를 때 백그라운드에서 갱신합니다.
문법 오류가 있으면 오류를 표시하고 웹사이트와 명령의 마지막 정상 목록을 유지합니다. 파일을 삭제하면 두 목록을 비웁니다.
명령 이름과 본문은 비어 있지 않은 문자열이어야 하며 이름을 중복할 수 없습니다.
숫자·불리언처럼 해석될 수 있는 문자열은 따옴표로 감싸 주세요. 파일 크기는 256KiB까지 지원합니다.
YAML 파서는 앱에 포함되므로 별도 설치가 필요하지 않습니다.

## 웹사이트

같은 `config.yml`의 `websites`에 이름과 URL을 작성하면 최근 Cursor 폴더와 터미널 명령 사이에 작성한 순서대로 표시합니다.

```yaml
websites:
  "dagu:local": "http://localhost:8480"
  "검색": "https://www.google.com"
```

Safari 아이콘과 이름을 표시하며, 아이콘 크기와 세로 위치·줄바꿈·가운데 정렬은 Terminal 아이콘과 같습니다.
클릭하거나 방향키로 선택한 뒤 Return을 누르면 시스템 기본 브라우저로 엽니다. URL은 툴팁으로 확인할 수 있습니다.
이름은 비어 있지 않은 문자열이어야 하며 중복할 수 없습니다. URL은 호스트를 포함한 `http://` 또는 `https://` 주소여야 합니다.
명령과 함께 시작·Grid 열기·⌘R에서 갱신하며, `websites`를 삭제하거나 `{}`로 비우면 웹사이트 목록을 비웁니다.

## 전체 앱 탐색

첫 화면 하단의 최근 폴더·웹사이트·터미널 명령 뒤에 `Apps…`를 표시합니다.
macOS의 Apps 아이콘을 Terminal 아이콘과 같은 크기와 세로 위치로 배치하며, 같은 줄바꿈·가운데 정렬 규칙을 따릅니다.
클릭하거나 방향키로 선택한 뒤 Return을 누르면 MiniLaunch가 닫히고 시스템 Apps가 열려 즐겨찾기 이외의 앱도 탐색할 수 있습니다.
`/System/Applications/Apps.app`이 있는 시스템에서만 표시합니다.

## 잠자기 방지 (Caffein)

메뉴 막대 아이콘을 오른클릭하고 다음 모드 중 하나를 선택합니다.

| 모드 | 동작 |
| --- | --- |
| Off | 잠자기 방지 끄기 |
| Prevent Sleep | 유휴 상태의 시스템 잠자기 방지, 화면 꺼짐 허용 |
| Prevent Sleep and Display Sleep | 유휴 상태의 시스템 잠자기와 화면 꺼짐 방지 |

활성화 중에는 메뉴 막대에 커피잔을 표시하며, 화면 꺼짐까지 방지하는 모드에서는 주의를 나타내도록 커피잔만 빨간색으로 표시합니다. 앱을 시작하면 항상 Off이며 종료 시 해제됩니다.
수동 잠자기나 덮개 닫기로 인한 잠자기를 차단하지는 않습니다.

## 권한과 문제 해결

- Dock 위치를 정확히 맞추려면 관리 메뉴의 `Advanced → Allow Dock Position Access…`에서 접근성 권한을 허용해 주세요. 권한 없이도 사용할 수 있으며, 위치를 확인하지 못하면 화면 중앙에 표시합니다.
- 제스처가 작동하지 않으면 `Advanced → Gesture Status…`로 상태를 확인하고 `Reconnect Gesture Devices`로 다시 연결해 주세요.
- 제스처는 비공개 macOS 기능을 사용하므로 OS 업데이트에 따라 동작이 달라질 수 있습니다. 펼치기로 Grid를 닫을 때 macOS의 Show Desktop이 함께 작동할 수 있습니다.
- 잠자기 방지 로그는 `Advanced → Open Caffein Logs`에서 확인할 수 있습니다.

제스처 없이 실행하려면 앱을 종료한 뒤 다음 명령을 사용합니다.

```sh
open dist/MiniLaunch.app --args -DisableGestures YES
```

구현 사양과 테스트 방법은 [SPEC.md](code/SPEC.md), 변경·검증 기록과 남은 실기 확인 항목은 [HISTORY.md](code/HISTORY.md)에 있습니다.

## 앱 아이콘 변경

메뉴 막대 아이콘을 오른쪽 클릭하고 Caffein 아래의 **Apply App Icons**를 선택합니다. 선택할 때마다 앱 폴더의 `config.yml`에서 다음 설정을 읽습니다. 절대 경로, `~/` 경로, 설정 파일 기준 상대 경로를 사용할 수 있습니다.

```yaml
app_icons:
  "~/Applications/Chrome Apps.localized/ChatGPT.app": "icons/chatgpt.png"
```

지정한 PNG에서 생성한 아이콘과 현재 아이콘의 데이터가 같거나, 32px와 1024px로 그린 픽셀이 두 크기 모두 일치하면 앱을 그대로 둡니다. 커스텀 아이콘이 없으면 시스템이 표시하는 앱 아이콘을 비교합니다. 다르면 해당 경로의 앱에 정상 종료를 요청하고 최대 10초 기다립니다. 종료되면 아이콘을 적용하고 원래 실행 중이던 앱을 다시 엽니다. 종료가 거부되거나 시간이 초과되면 해당 앱의 변경을 건너뜁니다. 이미 일치하는 앱은 알림 없이 건너뛰고, 변경과 오류만 알림에 표시합니다. 모든 앱의 처리 결과와 앱·PNG 경로는 날짜별 JSONL에 7일간 보관합니다. `Advanced → Open Apply App Icons Logs`에서 로그 폴더를 엽니다.
