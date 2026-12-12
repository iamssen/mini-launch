# shapeflow 적용과 구현 파일의 code/ 격리 (code-isolation)

mini-launch에 shapeflow(Shape → Build → Close)를 적용하고, 구현과 빌드에 관련된 파일을 `code/`로 모읍니다. 루트에는 사람의 진입점과 의도(`README.md`, `AGENTS.md`, `shape/`), 그리고 바로 실행하는 빌드 결과물(`dist/MiniLaunch.app`)만 남깁니다.

## 배경

- 지금 루트에는 소스(`src/`, `tests/`), 빌드 스크립트(`build.sh`, `test.sh`, `build-yaml.sh`), 번들 재료(`Info.plist`, `icon.icon`, `resources/`, `vendor/`), 명세(`SPEC.md`, `HISTORY.md`)와 산출물(`build/`, `dist/`)이 함께 있습니다. 그래서 `README.md`와 `shape/`가 묻힙니다.
- 이 기기의 다른 shapeflow 프로젝트는 구현을 `code/`에 둡니다.
  - market, lens, me: 구현과 도구 설정은 `code/`에 두고, 루트에는 문서·taskfile·`dags/`·`shape/`를 둡니다. `code/` 안의 문서와 명령에 적은 경로는 `code/` 기준입니다.
  - treediff: `code/`가 npm 패키지 루트이고, 루트에는 `README.md`, `AGENTS.md`, `LICENSE`와 도구가 루트에서 찾는 파일(`.vscode/`, `.github/`, `.gitignore`)만 둡니다. `SPEC.md`는 `code/`에 있습니다.
- shapeflow 자체는 `code/`를 강제하지 않습니다(`~/Workspace/shapeflow` 0.4.0). 이 프로젝트는 위 프로젝트들과 맞추려고 `code/`를 택합니다.

## 목표 구조

```
mini-launch/
  README.md          # 사람의 진입점
  AGENTS.md          # 저장소 전체 지침, 구조, shapeflow 안내
  screenshot.webp    # README 이미지
  .gitignore
  dist/
    MiniLaunch.app   # 빌드 결과물. 바로 실행하는 앱이라 루트에 둡니다. git 제외
  shape/
    {id}/
    closed/
  code/
    build.sh  test.sh  build-yaml.sh
    Info.plist  icon.icon/  resources/  vendor/
    src/  tests/
    AGENTS.md        # 구현 지침과 검증 명령
    SPEC.md  HISTORY.md
    build/           # 중간 산출물, git 제외
```

- `code/` 안의 구조와 상대 경로는 그대로 둡니다. 스크립트가 모두 `cd "$(dirname "$0")"`로 시작하므로 함께 옮기면 대부분의 내부 경로는 고칠 필요가 없을 것으로 봅니다. Build에서 확인합니다.
- 예외는 결과물 위치입니다. `code/build.sh`는 앱을 `../dist/MiniLaunch.app`(저장소 루트의 `dist/`)에 조립합니다. 지금과 같은 경로라서 README의 `open dist/MiniLaunch.app`과 이 경로를 가리키는 실행 방식(로그인 항목 등)이 그대로 유지됩니다.
- `code/` 안의 문서(`AGENTS.md`, `SPEC.md`, `HISTORY.md`)에 적은 경로는 `code/` 기준입니다. 그래서 `vendor/libyaml/README.md` 같은 기존 표기는 그대로 맞습니다. 루트 `dist/`만 저장소 루트 기준이라고 밝혀 적습니다.
- `TODO.md`는 git 제외 파일(`TODO.*`)이라 손대지 않습니다.

## 함께 바꾸는 것

- `git mv`로 옮겨 이력을 유지합니다.
- `.gitignore`: `/build/` → `/code/build/`. `/dist/`는 그대로 둡니다.
- `code/build.sh`: 결과물 조립 경로(`dist/MiniLaunch.app`)를 루트 `../dist/MiniLaunch.app`으로 바꾸고, 완료 메시지와 `--install`의 복사 원본도 맞춥니다.
- `README.md`: 빌드 명령의 경로(`./build.sh` → `code/build.sh`, `./build.sh --install` → `code/build.sh --install`). `open dist/MiniLaunch.app`은 그대로입니다.
- `AGENTS.md`를 루트와 `code/AGENTS.md`로 나눕니다. 기존 지침의 문장은 바꾸지 않고 둘 중 한 곳으로 옮깁니다.
  - 루트 `AGENTS.md`: 저장소 전체에 해당하는 지침(응답 존댓말, 문서·주석·테스트 설명의 한국어, 커밋 prefix), 구조 설명(루트와 `code/`의 경계, `code/` 안 문서의 경로 기준, `code/`를 다룰 때 `code/AGENTS.md`를 함께 따른다는 안내), shapeflow 안내 절. shapeflow 안내는 shapeflow doctor의 현재 안내를 그대로 씁니다.
  - `code/AGENTS.md`: 구현 지침(Objective-C/AppKit, ~/Apps 원본, 비공개 API 분리와 실기 검증 기록, 자동 변경 금지)과 검증 명령. 검증 명령은 새 경로로 바꿉니다(`./build.sh`와 `./test.sh` → `code/` 안에서 `./build.sh`와 `./test.sh`, 루트에서는 `code/build.sh`와 `code/test.sh`).
- `code/SPEC.md`: 결과물 경로(`dist/MiniLaunch.app`)를 저장소 루트의 `dist/`로 고치고, 파일 구성 표처럼 루트 파일을 가리키는 곳이 있으면 고칩니다.

## 영향과 주의

- **실행 중인 앱과 로그인 시 실행:** 지금 실행 중인 MiniLaunch는 저장소의 `dist/MiniLaunch.app`에서 떠 있습니다(2026-12-12, 부팅 직후부터 같은 프로세스). 결과물 경로가 바뀌지 않으므로 로그인 항목을 다시 등록할 필요가 없을 것으로 봅니다. 로그인 항목이 실제로 어느 경로를 가리키는지는 확인하지 않았습니다.
- **루트에 남은 `build/`:** git 제외 중간 산출물이라 옮겨지지 않고 디스크에 남습니다. 이제 쓰이지 않으므로 지워도 되는지 사용자에게 알립니다. Build에서 직접 지우지는 않습니다.
- `build.sh --install`의 설치 위치(`~/Applications/MiniLaunch.app`)는 바뀌지 않습니다.

## 결정

- **빌드 결과물 앱은 루트 `dist/`에 둡니다.** 이 프로젝트는 빌드한 앱을 바로 실행해서 쓰기 때문에, 결과물을 사람이 찾기 쉬운 루트에 둡니다. 지금과 같은 경로라 기존 실행 방식도 유지됩니다. 중간 산출물 `build/`는 `code/`로 옮깁니다.

- **빌드 명령은 `code/build.sh`로 실행합니다** (Build 시작 시 확정). 루트에 wrapper를 두지 않습니다. market·lens처럼 루트에서 바로 실행하는 명령 파일을 따로 두지 않고, wrapper 중복을 피합니다.
- **AGENTS는 루트 `AGENTS.md`와 `code/AGENTS.md`로 나눕니다** (Build 시작 시 확정). market·lens와 같은 구성입니다.
- **`HISTORY.md`는 내용 그대로 `code/HISTORY.md`로 옮깁니다** (Build 시작 시 확정). 과거 기록 속 `./build.sh` 같은 표기는 당시 사실이므로 고치지 않고, 문서 간 링크만 새 위치에 맞춥니다.

## 완료 조건

- 위 목표 구조대로 옮겨졌고, 루트에는 `README.md`, `AGENTS.md`, `screenshot.webp`, `.gitignore`, `shape/`만 git으로 추적됩니다.
- `code/build.sh`와 `code/test.sh`가 통과하고, 저장소 루트에 `dist/MiniLaunch.app`이 만들어집니다. `code/dist/`는 생기지 않습니다.
- 어느 디렉토리에서 `code/build.sh`를 실행해도 결과 위치가 같습니다.
- 새로 만든 앱을 실행해 첫 화면이 뜨는 것을 확인합니다.
- README·AGENTS·SPEC·스크립트에 옛 경로(루트의 `./build.sh`, `./test.sh`, `src/` 등)가 남아 있지 않습니다.
- `AGENTS.md`에 shapeflow 안내가 있고, `/shapeflow:doctor`로 점검했을 때 고칠 것이 없습니다.
- 루트에 남은 `build/`를 정리해도 되는지 사용자에게 알렸습니다.

## 하지 않는 것

- `src/`, `tests/` 안의 구조나 코드 변경
- Xcode 프로젝트, taskfile 같은 새 빌드 도구 도입
- 로그인 항목, Dock 설정 등 시스템 설정 변경
- 기존 `HISTORY.md` 내용을 `shape/closed/`로 변환하는 것

## 진행 기록

- 2026-12-12: 파일 이동과 경로 수정. scratchpad·저장소 루트·`code/` 세 위치에서 `code/test.sh`, `code/build.sh`가 통과했고, 앱은 매번 루트 `dist/MiniLaunch.app`에 만들어졌습니다(`code/dist/` 없음). 기존 실행 중이던 앱을 정상 종료하고 새 빌드를 띄워 Grid 첫 화면(앱 Grid, 최근 폴더, 웹사이트, 명령, `Apps…`)이 뜨는 것을 화면 캡처로 확인했습니다. 로그인 항목의 경로와 `/shapeflow:doctor`는 확인하지 않았습니다.
