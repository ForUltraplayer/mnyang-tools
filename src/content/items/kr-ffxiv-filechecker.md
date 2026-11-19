---
title: "KR FFXIV FileChecker"
summary: "파이널 판타지 XIV 한국 서버의 게임 파일을 검사하고 손상되거나 누락된 파일을 받는 스크립트"
devices: [windows]
source: mine
category: files
repo: "ForUltraplayer/KR_FFXIV_FileChecker"
---

## 주요 기능

한국 서버의 파일 목록과 로컬 게임 파일의 크기 및 MD5 해시를 비교합니다. 손상되거나 누락된 파일은 병렬로 내려받아 게임 폴더 옆의 별도 폴더에 저장합니다.

## 사용 방법

Windows 10 이상, PowerShell 7, 관리자 권한과 인터넷 연결이 필요합니다. 게임과 런처를 종료한 뒤 저장소의 `patch.ps1`을 게임의 `game` 폴더에 넣고 실행합니다.

```powershell
pwsh .\patch.ps1
```

다운로드 결과를 확인한 뒤 필요한 파일을 게임 폴더에 직접 복사하여 적용합니다.

## 사용 전 확인

README 기준으로 기본 버전 파일을 받으므로, 핫픽스가 적용된 파일을 덮어쓰면 핫픽스가 제거될 수 있습니다. `nvngx_dlss.dll`은 검사에서 제외되며, 정상적인 게임 업데이트는 공식 런처를 사용합니다.

자세한 실행 조건과 주의사항은 [저장소 README](https://github.com/ForUltraplayer/KR_FFXIV_FileChecker#readme)를 확인합니다.
