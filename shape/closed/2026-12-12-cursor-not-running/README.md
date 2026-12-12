# Cursor 미실행 시에도 최근 폴더 표시 (cursor-not-running)

Cursor가 실행되어 있지 않아도 첫 화면 하단에 Cursor 최근 폴더가 나오게 합니다.

## 증상

- 재부팅 뒤 Cursor를 한 번도 실행하지 않은 상태에서는 MiniLaunch에 최근 폴더가 나오지 않습니다.
- Cursor를 실행하면 나옵니다.
- Cursor를 완전히 종료한 뒤 패널을 다시 열어도 나옵니다. 같은 MiniLaunch 프로세스가 계속 떠 있던 상태였습니다.

## 원인

2026-12-12에 확인했습니다.

- Cursor의 `state.vscdb`는 WAL mode입니다. header의 journal 바이트가 `02 02`입니다.
- Cursor가 실행 중이면 `state.vscdb-wal`, `state.vscdb-shm`이 함께 있고, 종료하면 `state.vscdb`만 남습니다. 실행 중과 종료 후의 파일 목록을 `ls`로 봤습니다.
- `RecentDirectories`는 `SQLITE_OPEN_READONLY`로 엽니다. 읽기 전용 connection은 `-wal`을 새로 만들 수 없어서, `-wal`이 없는 WAL DB를 조회하면 `SQLITE_CANTOPEN`(14)으로 실패합니다.
  - Cursor를 종료한 상태의 실제 DB를 앱과 같은 플래그로 열었을 때: `prepare=14 unable to open database file`
  - 복사본으로 파일 조합별 결과를 봤습니다. db만 있거나 db와 `-shm`만 있으면 실패하고, `-wal`이 있으면 성공합니다.
- 실패하면 `refresh`가 결과를 `nil`로 받고 기존 캐시를 유지합니다. 오류는 `error:nil`로 버려집니다.
  - 재부팅 직후에는 캐시가 비어 있어 목록이 나오지 않습니다.
  - Cursor를 실행하면 조회가 성공해 캐시가 채워집니다.
  - Cursor를 종료한 뒤에는 조회가 다시 실패하지만, 남아 있는 캐시가 보입니다.
- 관련 코드는 `src/RecentDirectories.m`의 `sqlite3_open_v2`, `refresh`의 `error:nil`, `if (!directories ...) return;`입니다.

MiniLaunch 화면에서 직접 재현하지는 않았습니다. 위 결과는 DB 파일을 직접 연 실험과 프로세스 시작 시각(부팅 직후부터 같은 PID)으로 추정한 것입니다.

## 결정

- **읽기 전용 열기가 `SQLITE_CANTOPEN`으로 실패하고 `-wal` 파일이 없을 때만**, URI `file:<경로>?mode=ro&immutable=1`(`SQLITE_OPEN_URI`)로 한 번 더 엽니다.
  - `-wal`이 없다는 것은 Cursor가 DB를 열고 있지 않다는 뜻이므로, 그 순간에는 파일이 변하지 않는다고 봅니다.
  - Cursor를 정상 종료하면 `-wal`의 내용은 본 DB로 합쳐집니다. 그래서 본 DB만 읽어도 데이터가 빠지지 않는다고 봅니다. SQLite 기본 동작에 근거한 추정이며, Cursor의 종료 동작을 따로 확인하지는 않았습니다.
  - `immutable=1`은 lock을 잡지 않고 `-wal`/`-shm`을 만들지도 열지도 않습니다. Cursor 저장소에 파일을 만들지 않습니다.
  - 복사본(db만 있는 상태)에서 이 방식으로 `history.recentlyOpenedPathsList`를 읽은 것을 확인했습니다. 새 파일은 생기지 않았습니다.
- Cursor가 실행 중일 때(`-wal`이 있을 때)는 지금처럼 일반 읽기 전용으로 읽습니다.
- 남는 위험: `-wal`이 없는 것을 확인한 뒤 읽기를 마치기 전에 Cursor가 시작되는 몇 ms의 경합이 이론상 있습니다. 그 사이 Cursor가 쓴 내용은 checkpoint 전까지 `-wal`에만 있으므로 영향이 거의 없다고 봅니다. 다음 갱신 때 정상 경로로 다시 읽습니다.

## 완료 조건

- Cursor가 실행되지 않고 `-wal`이 없는 상태에서 MiniLaunch를 새로 시작하면 최근 폴더가 나옵니다.
- Cursor가 실행 중일 때의 동작은 그대로입니다.
- 자동 테스트에 "`-wal`이 없는 WAL DB" 케이스가 있고 통과합니다. 기존 WAL 테스트는 `-wal`이 있는 경우를 다룹니다.
- SPEC의 "Cursor 최근 폴더" 절에 이 fallback과, 그래도 Cursor 저장소에 파일을 만들지 않는다는 점이 적혀 있습니다.
- `build.sh`, `test.sh`가 통과합니다.

## 하지 않는 것

- Cursor를 로그인 시 실행에 등록하거나 MiniLaunch가 Cursor를 띄우는 것
- 읽기·쓰기 모드로 열어 Cursor 저장소에 `-wal`/`-shm`을 만드는 것
- DB 파일을 임시 폴더에 복사해서 읽는 것
- 최근 목록의 디스크 캐시

## 다른 Shape와의 관계

`code-isolation`이 먼저 반영되면 위 경로는 `code/` 아래가 되고, 검증 명령도 그에 맞게 바뀝니다. 어느 쪽을 먼저 진행해도 됩니다.

## 구현 기록

- 의뢰서와 달라진 점은 없습니다.
- macOS 시스템 SQLite는 마지막 connection을 닫아도 0바이트 `-wal`과 `-shm`을 남깁니다(작은 C 프로그램으로 실험). Cursor 종료 후 상태를 재현하려고 테스트에서 닫기 전에 `SQLITE_FCNTL_PERSIST_WAL`을 0으로 끕니다.
- DB 파일이 없으면 fallback하지 않습니다. 저장소 부재는 기존처럼 오류입니다.
- 검증: `./test.sh`, `./build.sh` 통과. Cursor를 종료한 상태의 실기 화면은 Agent가 확인하지 않았습니다.
