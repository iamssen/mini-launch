# MiniLaunch 작업 지침
- 사용자에게 보내는 한국어 응답은 존댓말로 작성합니다.
- 사람이 읽는 문서, 주석, 테스트 설명은 한국어로 작성합니다.
- Git 커밋 메시지는 변경 성격에 맞게 `feat:`, `fix:`, `chore:` 등의 접두사를 붙입니다.

## 구조

- 저장소 루트에는 사람의 진입점(`README.md`, `screenshot.webp`), 이 지침, 진행 중인 구상(`shape/`), 도구가 루트에서 찾는 `.gitignore`만 둡니다. 소스, 빌드 스크립트, 번들 재료, 명세(`SPEC.md`)와 변경·검증 기록(`HISTORY.md`)은 `code/`에 둡니다.
- 빌드 결과물 `dist/MiniLaunch.app`은 바로 실행하는 앱이라 저장소 루트의 `dist/`에 만듭니다. 중간 산출물은 `code/build/`에 둡니다. 둘 다 git에서 제외합니다.
- `code/`의 파일을 읽거나 수정·검증할 때는 구현 지침인 [`code/AGENTS.md`](code/AGENTS.md)를 함께 따릅니다.
- 루트 문서에 적은 경로는 저장소 루트 기준입니다. `code/` 안의 문서·주석·스크립트의 경로는 `code/` 기준이며, 그 안에서도 `dist/`, `shape/`와 루트 문서는 저장소 루트 기준입니다.

## shapeflow

- 이 프로젝트는 shapeflow(Shape → Build → Close)를 따른다.
- main에서 변경을 요청받았을 때, 그것이 버그 수정 같은 작은 변경이 아니라 무엇을 만들지 정해야 하는 작업이면 바로 구현하지 않는다. Shape로 정리하고 `/shapeflow:build`를 쓰도록 권한다. 사용자가 그대로 진행하라고 하면 따른다.
- `shape/{id}/`는 진행 중인 구상이고, `shape/closed/`는 요청할 때만 읽는다.
- `build/{id}` 브랜치에서는 `shape/{id}/README.md`가 의뢰서다.
- SPEC은 `shape/`를 근거로 삼지 않는다.
