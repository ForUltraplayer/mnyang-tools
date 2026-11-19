# 직접 제작 저장소 등록

2026-11-19에 ForUltraplayer 계정의 공개 저장소 목록과 각 저장소의 README 및 루트 파일 목록을 확인하여 프로젝트 6개를 등록했다. 기존 항목과 합치면 전체 51개, Windows 45개, Android 5개, 웹 2개다. 여러 디바이스에 속하는 항목은 각 탭에서 센다.

## 선정 기준

- 공개 저장소 중 GitHub의 포크 표시가 없고, 기존 항목에 등록되지 않은 직접 제작 프로젝트를 대상으로 했다.
- GitHub에서 포크로 표시되지 않더라도 README나 설명에 다른 프로젝트의 수정판이라고 명시된 저장소는 직접 제작 항목으로 새로 등록하지 않았다. 기존 수정판 항목은 유지했다.
- 비공개 저장소와 이 사이트 자체인 `mnyang-tools`는 추가 대상에서 제외했다. 이미 등록된 `pc_optimizer`는 중복 등록하지 않았다.
- 신규 항목은 모두 `source: mine`으로 등록했다. 기존 `owned` 필터는 직접 제작 7개와 수정판 5개를 합친 12개를 표시한다.
- X Media Downloader는 브라우저 확장 프로그램이므로 웹 탭에 넣었다. 나머지 5개는 README의 실행 환경에 따라 Windows 탭에 넣었다.

## 등록 항목

| 항목 | 용도 분류 | 디바이스 |
|---|---|---|
| TouchDeck | 시스템 및 진단 | Windows |
| X Media Downloader | 미디어 및 녹화 | 웹 |
| KR FFXIV FileChecker | 파일 관리 | Windows |
| FF14 Discord Notify | 알림 | Windows |
| FF14 Discord Hunt Notify | 알림 | Windows |
| HLS 다운로더 | 미디어 및 녹화 | Windows |

## 확인한 원본

파일 식별자는 GitHub Contents API가 반환한 README의 Git blob SHA다. 아래 README 링크는 각 저장소의 기본 브랜치를 가리키므로 이후 내용이 바뀔 수 있다.

| 저장소 | 설명 출처 | README blob SHA |
|---|---|---|
| TouchDeck | [README](https://github.com/ForUltraplayer/TouchDeck/blob/main/README.md) | `81ddbdb5be34bf3254d5ae38f3d3273f675eff05` |
| x-media-downloader | [README](https://github.com/ForUltraplayer/x-media-downloader/blob/main/README.md) | `96e687492a85db9fa3e416a2e7e85c7d68c72394` |
| KR_FFXIV_FileChecker | [README](https://github.com/ForUltraplayer/KR_FFXIV_FileChecker/blob/master/README.md) | `7e6a04bfd7c02cf3c0ff2f9bb07616851838a09e` |
| ff14-discord-notify | [README](https://github.com/ForUltraplayer/ff14-discord-notify/blob/main/README.md) | `4d6b4cc88425426db24533d47b2d41fed8c6b12d` |
| ff14-discord-hunt-notify | [README](https://github.com/ForUltraplayer/ff14-discord-hunt-notify/blob/main/README.md) | `087f8a46efcb7f51ce2feff5848327a17777600e` |
| hls-downloader | [README](https://github.com/ForUltraplayer/hls-downloader/blob/main/README.md) | `db2ab428f1b82376d7c64fc13aa025628279911b` |

## 설명 범위

각 상세 페이지에는 README에서 확인한 용도와 실행 조건을 옮겼다. 마물 알림기의 프로토타입 상태, 파일 검사기의 핫픽스 덮어쓰기 주의사항, HLS 다운로더의 지원 형식 제한을 유지했다. 각 프로그램을 설치하거나 실제 기능을 실행하여 검증한 기록은 아니다.

이번 등록은 수동 반영이다. GitHub에 새 저장소가 생겨도 사이트에 자동으로 추가되지 않는다.
