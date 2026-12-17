# Apply App Icons 제거 (app-icons)

주도 저장소: computing-setup, shape id `app-icons`

앱 아이콘 적용 기능을 computing-setup의 `apply-app-icons` 명령으로 옮기고, 이 저장소에서는 `Apply App Icons` 기능을 제거합니다.

## 이 저장소에서 바꾸는 범위

- `code/src/AppIconUpdater.{h,m}` 삭제
- `code/src/main.m`: 메뉴 항목 `Apply App Icons`, Advanced의 `Open Apply App Icons Logs`, 로그 준비, 결과 알림 제거
- `code/src/ConfigStore.{h,m}`: `app_icons` 섹션, `appIconsAtURL:`, 기본 설정 템플릿의 `app_icons` 제거
- `code/tests/tests.m`의 app_icons 테스트, `code/test.sh`·`code/build.sh`의 소스 목록
- `README.md`의 "앱 아이콘 변경" 절, `code/SPEC.md`의 관련 항목, `code/HISTORY.md` 기록
