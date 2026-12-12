# MiniLaunch 구현 지침

이 문서의 경로는 `code/` 기준입니다. 저장소 전체 지침과 구조는 [루트 AGENTS.md](../AGENTS.md)에 있습니다.

- Objective-C/AppKit과 Command Line Tools로 빌드합니다. Xcode 프로젝트, 외부 패키지, Developer ID는 필요하지 않아야 합니다.
- 앱 구성의 원본은 ~/Apps의 Finder alias와 실제 하위 폴더입니다.
- 공개 AppKit/Accessibility API와 비공개 MultitouchSupport 코드를 분리합니다.
- 비공개 API의 감지와 시스템 제스처 차단을 혼동하지 않습니다. 실기 검증 여부를 기록합니다.
- 사용자 앱 폴더, Dock 설정, 시스템 제스처 설정을 자동 변경하지 않습니다.
- ./build.sh와 ./test.sh로 변경을 검증합니다. 저장소 루트에서는 code/build.sh와 code/test.sh로 실행합니다. 빌드한 앱은 저장소 루트의 dist/MiniLaunch.app에 만들어집니다.
