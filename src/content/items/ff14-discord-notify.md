---
title: "FF14 Discord Notify"
summary: "파이널 판타지 XIV 한국 서버의 파티 상태와 채팅을 Discord로 전달하는 ACT 트리거"
devices: [windows]
source: mine
category: notification
repo: "ForUltraplayer/ff14-discord-notify"
---

## 주요 기능

임무 신청, 파티원 참가와 퇴장, 파티 해체, 준비 확인과 파티 모집 완료를 Discord 웹훅으로 알립니다. 파티 채팅 전달도 지원합니다.

## 설치 방법

ACT, 한국 서버용 FFXIV ACT Plugin, Triggernometry와 Discord 웹훅이 필요합니다. 저장소의 `FF14_Discord_Notify_Portable.xml`을 Triggernometry로 가져온 뒤, README의 안내에 따라 게임 내 명령으로 웹훅을 연결합니다.

## 알려진 제한

한국 서버용 플러그인을 기준으로 만들었습니다. 다른 파티원의 직업명은 표시하지 못하며, 게임 내 아이콘 문자는 Discord에 전달되지 않습니다. 웹훅 주소는 공개하지 않습니다.

설치 과정과 테스트 명령은 [저장소 README](https://github.com/ForUltraplayer/ff14-discord-notify#readme)를 참고합니다.
