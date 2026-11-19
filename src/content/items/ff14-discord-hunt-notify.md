---
title: "FF14 Discord Hunt Notify"
summary: "파이널 판타지 XIV 황금 지역 A급 및 S급 마물의 좌표와 지도를 Discord로 보내는 알림기"
devices: [windows]
source: mine
category: notification
repo: "ForUltraplayer/ff14-discord-hunt-notify"
---

## 주요 기능

ACT OverlayPlugin에서 받은 게임 로그로 황금 지역의 A급과 S급 마물을 감지합니다. 지역명과 좌표를 기록하고, 지도에 위치를 표시한 이미지를 Discord 웹훅으로 전송합니다.

## 사용 방법

Discord 웹훅을 만든 뒤 `config/local.config.example.json`을 `config/local.config.json`으로 복사하고 웹훅 주소와 감지자 이름을 설정합니다. `start-live.bat`을 실행하고 ACT OverlayPlugin의 MiniParse 오버레이에 `overlay/ingest-bridge.html`을 연결합니다.

서버 실행과 ACT 오버레이 연결이 모두 필요합니다. 웹훅 주소가 포함된 로컬 설정 파일은 공개하지 않습니다.

## 검증 상태

README에서 충분한 검증이 끝나지 않은 프로토타입으로 안내하고 있습니다. 실제 사용 전에 감지 조건, 좌표와 Discord 알림을 직접 확인해야 합니다.

설정 화면과 연결 점검 방법은 [저장소 README](https://github.com/ForUltraplayer/ff14-discord-hunt-notify#readme)를 참고합니다.
