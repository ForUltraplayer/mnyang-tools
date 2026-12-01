[English](README.en.md)

# mnyang-tools

Windows와 Android, 웹 유틸리티를 디바이스와 카테고리별로 찾아 다운로드하는 정적 사이트임

- 사이트: https://forultraplayer.github.io/mnyang-tools/
- 항목마다 원본 저장소에 없는 설치 방법과 팁을 직접 작성함
- 외부 항목은 원본 링크만 제공하고, 실행 파일을 이 저장소에 복사해 재배포하지 않음

## 구성

| 항목 | 내용 |
|---|---|
| 프레임워크 | Astro(정적 출력) |
| 호스팅 | GitHub Pages(`base: /mnyang-tools`) |
| 항목 데이터 | `src/content/items/*.md`(파일 1개 = 항목 1개) |
| 항목 스키마 | `src/lib/schema.ts` |
| 최신 Release 표시 | 빌드 시 GitHub API 조회(방문자 브라우저 미호출) |
| 프로필 이미지 | 빌드 · 개발 서버 시작 시 `public/avatar.png` 다운로드 |

## 로컬 개발

| 명령 | 동작 |
|---|---|
| `npm ci` | 의존성 설치 |
| `npm run dev` | 개발 서버 시작 |
| `npm test` | 단위 테스트(`tests/dist.test.ts` 제외) |
| `npm run build` | `dist/` 생성 |
| `npm run test:dist` | `dist/` 검사(base 경로 · 외부 자원 미사용, 빌드 후 실행) |
| `npm run preview` | 빌드 결과 미리보기 |

- Node.js 24를 기준으로 함(배포 워크플로와 동일, astro 요구 버전 22.23.4 이상)
- `GITHUB_TOKEN` 환경 변수가 있으면 Release 조회에 사용함
- 토큰이 없으면 비인증 조회로 처리되어 시간당 60회 제한이 적용됨
- 로컬에서는 Release나 프로필 이미지 조회에 실패해도 경고만 출력함
- `CI=true` 환경에서는 같은 실패로 빌드가 중단됨

## 항목 추가

`src/content/items/<slug>.md` 파일을 만들고 앞부분(frontmatter)에 아래 필드를 기재함

| 필드 | 값 | 필수 |
|---|---|---|
| `title` | 표시 이름 | 필수 |
| `summary` | 목록 카드 한 줄 요약 | 필수 |
| `devices` | `windows` · `android` · `web` 중 1개 이상 | 필수 |
| `source` | `mine` · `modified` · `external` 중 하나 | 필수 |
| `category` | `src/lib/categories.ts`의 값 중 하나 | 필수 |
| `repo` | `owner/name` | `repo` · `website` 중 1개 이상 |
| `website` | http/https 주소 | `repo` · `website` 중 1개 이상 |
| `download` | http/https 주소(미지정 시 `repo`의 최신 Release 링크) | 선택 |
| `order` | 정렬 값(기본값 100) | 선택 |

- 본문은 마크다운으로 쓰며 상세 화면에 표시됨

## 배포

| 실행 조건 | 시각 |
|---|---|
| `main` 브랜치 push | 즉시 |
| 정기 실행(`schedule`) | 매일 21:17 UTC(06:17 KST) |
| 수동 실행(`workflow_dispatch`) | Actions 화면에서 실행 |

- 워크플로(`.github/workflows/deploy.yml`)는 `npm ci && npm test` 후 `withastro/action`으로 빌드하고 `actions/deploy-pages`로 배포함
- 정기 실행은 다른 저장소에 새 Release가 나왔을 때 사이트의 버전 표시를 갱신하기 위한 것임
- 저장소 설정의 Pages 배포 원본은 GitHub Actions여야 함

## 라이선스

- 이 저장소의 사이트 코드는 [MIT 라이선스](LICENSE)를 따름
- 목록에 실린 외부 도구와 그 스크린샷, 상표는 각 권리자의 라이선스를 따름
