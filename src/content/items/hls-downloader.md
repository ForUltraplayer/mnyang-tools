---
title: "HLS 다운로더"
summary: "Chrome에서 준비한 영상 세션으로 HLS 영상을 순서대로 내려받아 MP4로 저장하는 Windows 도구"
devices: [windows]
source: mine
category: media
repo: "ForUltraplayer/hls-downloader"
---

## 주요 기능

사용자가 Chrome에서 준비한 영상 세션에 연결하여 HLS 재생목록과 MPEG-TS 조각을 내려받고 FFmpeg로 MP4를 만듭니다. 여러 링크를 순서대로 처리하며, 마스터 재생목록에서는 화질 정보를 비교해 선택합니다.

## 실행 방법

Windows, Google Chrome과 FFmpeg가 필요합니다. `HLS_Downloader.exe` 배포본은 Python 설치 없이 실행할 수 있습니다.

Chrome에서 직접 영상 페이지를 열고 필요한 확인 절차를 마친 뒤 영상을 재생합니다. 프로그램에 영상 페이지 또는 재생목록 URL을 입력하고, 요청에 맞는 Origin과 Referer 및 저장 폴더를 설정한 뒤 대기열 다운로드를 시작합니다.

## 지원 범위

종료된 비암호화 MPEG-TS HLS를 지원합니다. 암호화 영상, 별도 오디오, fMP4, 바이트 범위 요청과 라이브 스트림은 지원하지 않으며, 모든 사이트에서 다운로드를 보장하지 않습니다.

세부 설정과 소스 실행 방법은 [저장소 README](https://github.com/ForUltraplayer/hls-downloader#readme)를 참고합니다.
