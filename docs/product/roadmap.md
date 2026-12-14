# 로드맵

최종 갱신: 2026-12-14

이 저장소의 현재 상태는 이 문서 §1에만 기록한다. 다른 문서는 이곳을 링크한다.

## 1. 현재 상태

| 항목         | 상태                                                                                                                                                                            |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 판정         | **개발 중단, 보관 릴리스 `v0.1.0` 완료**([D-012](../architecture/decisions.md#d-012-개발-중단과-기획-이전)). 새 기능은 더하지 않는다                                            |
| 기획 이전    | [기획 이전 문서](handoff.md)를 2026-12-14 대상 프로젝트(비공개 저장소)에 전달했다. 대상은 메뉴 구조와 반응형 레이아웃 패턴을 가져갔고, 결정 질문 H-01\~H-11은 대상에서 처리한다 |
| 버전         | `0.1.0`. 태그 `v0.1.0`(`main` `2bc01ab`)과 [GitHub Release](https://github.com/jang4292/front-react/releases/tag/v0.1.0)                                                        |
| 브랜치       | `main`(`2bc01ab` = `v0.1.0`), `develop`(역병합 PR #6 `7469566` 뒤로는 릴리스 결과 기록만 있다. GitHub 기본 브랜치)                                                              |
| 진행 중 작업 | 없음. 남은 일은 §2의 7단계(결정 대기)다                                                                                                                                         |
| 정적 검사    | `npm ci`, `eslint .`, `tsc -b`, `vite build` 통과(2026-12-14 `release/0.1.0`, [검증 기록](../history/verification-log.md))                                                      |
| 미검증       | 브라우저 화면 조작, 실제 API 연동, EC2·Nginx 배포. 모두 `NOT RUN`                                                                                                               |
| 알려진 결함  | §4 F-1\~F-14. 보관 방침에 따라 고치지 않는다                                                                                                                                    |

## 2. 보관 절차

| 순서 | 할 일                                                                                                                              | 상태      |
| ---- | ---------------------------------------------------------------------------------------------------------------------------------- | --------- |
| 1    | 전수 분석, 브랜치·로컬 생성물 정리, git flow 도입([정리 보고서](../history/2026-12-14-cleanup-report.md))                          | 완료      |
| 2    | 문서 재정리 PR #4(`feature/korean-docs-reorganization` → `develop`)를 squash 병합한다(`34955a7`)                                   | 완료      |
| 3    | `release/0.1.0`을 만들고 `package.json`의 `version`을 `0.1.0`으로 올린다. 상태·문서·검증 기록을 단계별 커밋으로 갱신한다           | 완료      |
| 4    | PR #5 `release/0.1.0 → main`을 **merge commit**으로 병합했다(`2bc01ab`). `main`에 태그 `v0.1.0`을 붙이고 GitHub Release를 만들었다 | 완료      |
| 5    | 역병합 PR #6 `main → develop`을 **merge commit**으로 병합했다(`7469566`). `release/0.1.0`을 삭제했다                               | 완료      |
| 6    | [기획 이전 문서](handoff.md)를 대상 프로젝트에 전달한다. 2026-12-14 대상 프로젝트(비공개 저장소)에 반영했다                        | 완료      |
| 7    | (선택) GitHub 저장소를 Archive(읽기 전용)로 바꾼다. Archive하면 PR과 push가 막히므로 2\~5를 끝낸 뒤에 한다                         | 결정 대기 |

명령은 [작업 규칙 §릴리스](../operations/workflow.md#릴리스)에 있다. 4·5단계의 결과(PR 번호, 태그)는 릴리스 뒤 `feature/*` PR로 `develop`에 기록한다. 그래서 `main`(`v0.1.0`)의 이 문서는 릴리스 시점의 "진행 중" 상태로 남는다.

## 3. 결정 대기

이 저장소에 대한 결정이다. 대상 프로젝트에서 정할 것은 [기획 이전 문서 §4](handoff.md#4-대상-프로젝트에서-정할-것)에 있다.

| 항목                    | 내용                                                                                                                                  | 기본값(잠정)    |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| GitHub Archive          | 보관 절차를 마친 뒤 저장소를 읽기 전용으로 바꿀지                                                                                     | 사용자가 정한다 |
| `package.json`의 `name` | `front-admin-react`를 저장소 이름 `front-react`에 맞출지. 코드 변경이라 보관 중에는 바꾸지 않는다                                     | 유지            |
| 브랜치 보호             | 공개 저장소라 쓸 수 있다. 보관 예정이라 설정하지 않았다([D-013](../architecture/decisions.md#d-013-잠정-릴리스-기준점과-브랜치-보호)) | 설정 안 함      |
| 개발 재개               | 대상 프로젝트에 반영한 뒤에도 독립 진행이 필요하면 §4·§5를 기준으로 개편한다                                                          | 재개하지 않음   |

## 4. 재개 시 개선 후보

2026-12-14 전수 분석에서 확인했다. 보관 중에는 고치지 않는다. "확인"은 코드나 도구 출력으로 확인했다는 뜻이고, "의심"은 코드 읽기로 추정했을 뿐 실행해 보지 않았다는 뜻이다.

| ID   | 내용                                                                                                                                                                                   | 근거                                                                                                                                              | 영향                                                                                  | 제안                                                                                       | 확인 |
| ---- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ | ---- |
| F-1  | 개발 프록시 대상을 `process.env.VITE_API_BASE_URL`에서 읽는다. Vite는 설정 파일을 평가할 때 `.env`를 `process.env`에 넣지 않는다                                                       | [vite.config.ts](../../vite.config.ts)                                                                                                            | 이전 문서의 안내(`.env` 수정)대로 하면 프록시가 바뀌지 않는다                         | `loadEnv(mode, process.cwd(), '')`로 읽는다                                                | 확인 |
| F-2  | `VITE_APP_NAME`을 쓰는 곳이 없다. Drawer 제목 "Admin Panel"은 하드코딩이다                                                                                                             | [.env.example](../../.env.example), [Layout.tsx](../../src/components/Layout.tsx)                                                                 | 설정이 효과가 없다                                                                    | `import.meta.env.VITE_APP_NAME`을 쓰거나 변수를 지운다                                     | 확인 |
| F-3  | `/musics`가 보호 라우트와 Layout 밖에 있는데 메뉴에 있다                                                                                                                               | [App.tsx](../../src/App.tsx), [Layout.tsx](../../src/components/Layout.tsx)                                                                       | 메뉴에서 이동하면 Drawer가 사라지고 돌아갈 길이 없다                                  | 보호 라우트와 Layout 안으로 옮기거나 메뉴에서 뺀다                                         | 확인 |
| F-4  | Mock 로그인 버튼이 운영 빌드에도 보인다. 보호 라우트는 토큰이 있는지만 본다                                                                                                            | [Login.tsx](../../src/pages/Login.tsx), [ProtectedRoute.tsx](../../src/components/ProtectedRoute.tsx)                                             | 누구나 관리 화면 골격에 들어갈 수 있다. 데이터 보호는 서버에 달려 있다                | `import.meta.env.DEV`일 때만 보인다                                                        | 확인 |
| F-5  | 인증 모델이 맞지 않는다. 로그인은 email, 회원가입은 username·nickname, `User`는 id·email·name을 쓴다. 회원가입 API가 없다(TODO). 로그아웃은 클라이언트에서만 한다                      | [Login.tsx](../../src/pages/Login.tsx), [Register.tsx](../../src/pages/Register.tsx), [authStore.ts](../../src/store/authStore.ts)                | 가입한 계정으로 로그인할 수 있는지 정할 수 없다                                       | 식별자를 하나로 정하고(H-01) API를 연결한다                                                | 확인 |
| F-6  | 음악 등록이 BGM 파일과 URL을 모두 필수로 받는다. API가 없다(TODO). `apiClient` 기본 헤더가 JSON이다                                                                                    | [MusicUpload.tsx](../../src/pages/MusicUpload.tsx), [apiClient.ts](../../src/lib/apiClient.ts)                                                    | 파일을 보내려면 `multipart/form-data`가 필요하다                                      | 음원 정책(H-04)을 정한 뒤 필드와 전송 방식을 정한다                                        | 확인 |
| F-7  | 데모 플레이어가 `setPosition` updater 안에서 `stopPlayback`과 `setActiveTrackIndex`를 호출한다. interval 콜백은 시작할 때의 `activeTrack`을 붙잡는다                                   | [Musics.tsx](../../src/pages/Musics.tsx)                                                                                                          | StrictMode 개발 모드는 updater를 두 번 호출하므로 곡이 끝날 때 두 곡을 건너뛸 수 있다 | 종료 판정을 updater 밖(effect)으로 옮긴다                                                  | 의심 |
| F-8  | 대시보드 지표는 하드코딩 값이다. 음악 목록과 설정은 자리표시 화면이다                                                                                                                  | [Dashboard.tsx](../../src/pages/Dashboard.tsx), [MusicList.tsx](../../src/pages/MusicList.tsx), [Settings.tsx](../../src/pages/Settings.tsx)      | 실제 기능이 아니다                                                                    | 지표(H-08)와 목록 API(H-11)를 정한다                                                       | 확인 |
| F-9  | `@tailwindcss/postcss`, `autoprefixer`, `postcss`는 설정 파일이 없어 쓰이지 않는다. Tailwind는 import하지만 유틸리티 클래스(`className`)를 쓰지 않는다. `CssBaseline`이 두 번 렌더된다 | [package.json](../../package.json), [index.css](../../src/index.css), [App.tsx](../../src/App.tsx), [Layout.tsx](../../src/components/Layout.tsx) | 의존성과 CSS 리셋이 겹친다(Tailwind preflight와 MUI CssBaseline)                      | Tailwind를 쓸지 정하고, 쓰지 않으면 관련 의존성을 지운다. CssBaseline은 한 번만 둔다       | 확인 |
| F-10 | `base: './'`(PR #3)와 BrowserRouter를 함께 쓴다. 파비콘 `/vite.svg`와 401 리디렉션 `/login`은 절대 경로다                                                                              | [vite.config.ts](../../vite.config.ts), [index.html](../../index.html), [apiClient.ts](../../src/lib/apiClient.ts)                                | 중첩 경로를 새로고침하면 자산 경로가 깨질 수 있다. 하위 경로 배포가 일관되지 않다     | 루트 배포면 `base: '/'`로 되돌린다. 하위 경로면 `base`, `basename`, 리디렉션을 함께 맞춘다 | 의심 |
| F-11 | Typography의 `paragraph` prop은 MUI v7에서 deprecated다                                                                                                                                | [Dashboard.tsx](../../src/pages/Dashboard.tsx)                                                                                                    | 다음 메이저 버전에서 빠진다                                                           | `component="p"`와 `sx={{ mb: 2 }}`로 바꾼다                                                | 확인 |
| F-12 | 토큰을 localStorage(`auth-storage`)에 저장한다. JS 번들이 559.52kB 한 덩어리라 Vite가 500kB 경고를 낸다                                                                                | [authStore.ts](../../src/store/authStore.ts), [검증 기록](../history/verification-log.md)                                                         | XSS가 생기면 토큰이 노출된다. 첫 로딩이 무겁다                                        | 토큰 보관 방식(H-02)을 정한다. 화면별 `lazy()`로 코드를 나눈다                             | 확인 |
| F-13 | `npm audit` 23건(critical 1, high 16, moderate 5, low 1). 직접 의존성 vite, axios, react-router-dom, postcss가 포함된다                                                                | [검증 기록](../history/verification-log.md)                                                                                                       | 개발 서버 파일 노출 등. 운영 번들에 들어가는 axios·react-router도 해당                | 의존성을 갱신하고 lockfile을 다시 만든다                                                   | 확인 |
| F-14 | `nginx.conf.example`의 정적 자산 `location`에 `add_header`가 있어 server 수준 보안 헤더를 상속하지 않는다. `X-XSS-Protection`은 현행 브라우저가 쓰지 않는다                            | [nginx.conf.example](../../nginx.conf.example)                                                                                                    | 정적 자산 응답에 보안 헤더가 빠진다                                                   | 보안 헤더를 `location`마다 다시 적거나 `include`로 묶는다. CSP를 검토한다                  | 확인 |

## 5. 재개 시 할 일

독립 진행을 재개할 때 §4와 함께 처리한다.

1. 테스트를 도입한다(Vitest와 Testing Library). 인증 저장소, 보호 라우트, 401 처리부터 시작한다.
2. CI를 추가한다(GitHub Actions). PR마다 `npm ci`, `npm run lint`, `npm run build`를 실행한다.
3. 포매터(Prettier)와 `typecheck` 스크립트를 추가한다.
4. `main`과 `develop`에 브랜치 보호를 설정한다. 공개 저장소라 쓸 수 있다.
5. 의존성을 갱신한다(F-13).
6. [기획 이전 문서 §4](handoff.md#4-대상-프로젝트에서-정할-것)의 결정을 이 저장소 기준으로 다시 내린다.
