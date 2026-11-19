---
title: "TouchDeck"
summary: "앱 실행, 단축키와 오디오 제어를 위한 Windows 터치 패널 런처"
devices: [windows]
source: mine
category: system
repo: "ForUltraplayer/TouchDeck"
---

## 주요 기능

실행 파일, 바로가기, 폴더와 웹 주소를 버튼으로 등록하는 Windows 런처입니다. 터치모니터와 마우스를 지원하며, 단축키와 여러 동작의 순차 실행, 볼륨 조절, 오디오 출력 장치 전환, 미디어 제어를 제공합니다.

버튼 배치와 배경을 바꾸고 여러 페이지를 구성할 수 있습니다. Discord 음소거 제어와 하드웨어 상태 표시도 지원합니다.

## 실행 방법

Windows와 Microsoft Edge WebView2 Runtime이 필요합니다. 릴리스의 실행 파일을 사용하거나, 저장소 README의 개발 환경을 준비한 뒤 `npm run tauri build -- --no-bundle`로 빌드합니다.

실행 파일 옆에 `data/` 폴더를 만들거나 설정에서 포터블 모드로 전환하면 설정과 아이콘을 같은 폴더에 저장합니다.

자세한 설정과 빌드 방법은 [저장소 README](https://github.com/ForUltraplayer/TouchDeck#readme)를 참고합니다.
