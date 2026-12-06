# Dwarf Fortress 한국어 패치 배포 저장소

이 저장소는 Dwarf Fortress 한국어 패치의 **정식(`stable`) 배포 자산**만 게시하는 공개 배포 전용 저장소입니다.

## 설치 방법

1. Steam 라이브러리에서 **Dwarf Fortress**를 오른쪽 클릭한 뒤 **관리 → 로컬 파일 보기**를 엽니다.
2. 최신 릴리스의 전체 패키지(`dfko-full-<버전>.zip`)를 내려받아 게임 폴더(`Dwarf Fortress.exe`가 있는 곳)에 그대로 압축을 풉니다.
3. 게임 폴더의 `한국어패치_설치.cmd`를 실행하면 로더를 설치합니다.
   - 이미 DFHack 등의 `dfhooks.dll`이 설치되어 있으면 덮어쓰지 않고 그대로 유지합니다.
4. 게임을 평소처럼 실행합니다. 게임 중 `Ctrl+Shift+K`로 한국어/영어를 전환할 수 있습니다.

## 원클릭 업데이트 및 롤백

- 게임을 종료한 상태에서 게임 폴더의 `한국어패치_업데이트.cmd`를 실행하면 최신 정식 릴리스를 확인하고 엔진 DLL과 번역 데이터(`dfko-data/`)를 한 번에 안전하게 교체합니다.
- 교체 전에 이전 버전을 `dfko-update.prev`에 자동 백업하며, 교체 중 오류가 생기면 자동으로 직전 상태로 되돌립니다.
- 수동으로 직전 버전으로 되돌리려면 게임 폴더에서 아래 명령을 실행하세요.

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\dfko_update.ps1 -Rollback
```

- 파일 변경 없이 새 버전 여부만 확인하려면 `-CheckOnly` 옵션을 붙입니다.
- 기존 설치에 업데이트 CMD가 없다면 이 전체 ZIP을 내려받아 설치하세요.
- 자동 GitHub 확인을 끄려면 게임 폴더에 `dfko-no-net-update.txt`를 만드세요. 원클릭 갱신은 계속 사용할 수 있습니다.

## 자동 데이터팩 갱신

- 번역 문구·사전·규칙만 바뀐 호환 업데이트(`min_engine_api <= 현재 엔진 API`)는 게임 시작 시 `dfko-datapack-<버전>.zip` 기준으로 자동 검증·반영됩니다.
- 자동 데이터팩 ZIP에는 실행 파일(`.dll`, `.exe`, `.cmd`, `.ps1` 등)과 `dfko-data/loader/`가 포함되지 않습니다.
- 엔진 DLL 갱신이 필요한 판에서는 게임 메뉴에 안내가 표시되며, 게임 종료 후 `한국어패치_업데이트.cmd`로 전체 업데이트를 진행하면 됩니다.

## 무결성(SHA-256) 검증

모든 정식 릴리스에는 다음 4종의 자산이 함께 게시됩니다.

- `dfko-datapack-<버전>.zip`: 자동 데이터팩 갱신용(실행 파일 제외)
- `dfko-full-<버전>.zip`: 원클릭 업데이터용 전체 패키지(엔진 DLL + `dfko-data/` + 업데이터)
- `dfko-manifest.json`: 정식 채널 메타데이터 및 개별 파일 SHA-256 목록
- `SHA256SUMS.txt`: 위 3종 자산의 SHA-256 체크섬

PowerShell에서 다음 명령으로 내려받은 파일의 해시를 `SHA256SUMS.txt`와 대조할 수 있습니다.

```powershell
Get-FileHash -Algorithm SHA256 dfko-full-*.zip, dfko-datapack-*.zip, dfko-manifest.json
```

## 문의 및 제보

- 번역 오류나 미번역 문구는 게임 중 `F9`로 저장한 `.dfkoreport` 파일과 함께 아래 메일로 보내 주세요.
- 문의: `dfko@evildragon.co.kr`
- 배포 저장소: `https://github.com/Dragontongue-Translation/dfko-releases`
