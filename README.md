# front-react 관리자 패널

[English](README.en.md) | **한국어**

> **개발 중단·보관 (2026-12-14)**
> 이 저장소의 기획 내용은 [기획 이전 문서](docs/product/handoff.md)로 정리해 다른 프로젝트(비공개 저장소)에 전달했습니다(2026-12-14). 새 기능은 이곳에 더하지 않습니다. 다시 독립적으로 진행해야 하면 그때 개편합니다. 진행 상황은 [로드맵](docs/product/roadmap.md)에 있습니다.

React 19, TypeScript, Vite, MUI로 만든 관리자 패널 시제품입니다. 로그인과 보호 라우트, 반응형 Drawer 레이아웃을 갖춘 범용 골격 위에 음악 관리 메뉴(목록, 등록, 데모 플레이어)를 붙였습니다. 백엔드는 이 저장소에 없으며, 모든 API 요청은 `/api`로 보내고 개발 서버나 Nginx가 백엔드로 전달합니다.

- GitHub 저장소: `jang4292/front-react` (이전 이름 `front-admin-react`. `package.json`의 `name`은 아직 `front-admin-react`입니다)
- 브랜치: git flow를 씁니다. 작업 기준 브랜치는 `develop`, 릴리스는 `main`입니다([작업 규칙](docs/operations/workflow.md)).

## 화면

| 경로            | 화면          | 상태                                                 |
| --------------- | ------------- | ---------------------------------------------------- |
| `/login`        | 로그인        | API 로그인과 Mock 로그인 동작                        |
| `/register`     | 회원가입      | 입력·검증만 있음. API 미연결                         |
| `/`             | 대시보드      | 고정 샘플 값 표시                                    |
| `/music-list`   | 음악 목록     | 자리표시 화면                                        |
| `/music-upload` | 음악 등록     | 입력·검증만 있음. API 미연결                         |
| `/musics`       | 데모 플레이어 | Web Audio 합성음으로 재생하는 데모. 로그인 없이 열림 |
| `/settings`     | 설정          | 자리표시 화면                                        |

화면별 상세는 [화면 구성](docs/product/screens.md), 기능별 상태는 [요구사항](docs/product/requirements.md)에 있습니다.

## 빠른 시작

Node.js `^20.19.0` 또는 `>=22.12.0`과 npm이 필요합니다(Vite 7 요구 사항).

```sh
git clone https://github.com/jang4292/front-react.git
cd front-react
npm ci
npm run dev          # http://localhost:5173/
```

백엔드 없이 화면을 보려면 로그인 화면의 **Demo Login (Mock)** 버튼을 누릅니다.

| 명령              | 설명                                           |
| ----------------- | ---------------------------------------------- |
| `npm run dev`     | 개발 서버. `/api` 요청을 백엔드로 프록시       |
| `npm run build`   | `tsc -b`(타입 검사) 후 프로덕션 빌드 → `dist/` |
| `npm run lint`    | ESLint                                         |
| `npm run preview` | 빌드 결과 미리보기                             |

테스트와 포매터는 없습니다.

## 환경 변수

| 변수                | 실제 동작                                                                                                                                                               |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `VITE_API_BASE_URL` | 개발 서버 프록시 대상. `vite.config.ts`가 `process.env`에서 읽으므로 **`.env` 파일에 적어도 반영되지 않고** 셸 환경 변수로만 반영됩니다. 기본값 `http://localhost:8080` |
| `VITE_APP_NAME`     | `.env.example`에 있지만 코드에서 쓰지 않습니다                                                                                                                          |

```sh
VITE_API_BASE_URL=http://localhost:8080 npm run dev
```

자세한 내용은 [개발 가이드](docs/operations/development.md#환경-변수)에 있습니다.

## 배포

`npm run build`로 만든 `dist/`를 Nginx 같은 정적 서버에 올리고, `/api/`를 백엔드로 프록시합니다. 예시 설정은 [`nginx.conf.example`](nginx.conf.example)에 있습니다. 절차와 주의 사항은 [배포 문서](docs/operations/deployment.md)를 참조하세요. 실제 배포는 검증하지 않았습니다.

## 프로젝트 구조

```text
src/
  main.tsx                    진입점
  App.tsx                     MUI 테마, 라우팅
  components/Layout.tsx       AppBar와 반응형 Drawer, 메뉴
  components/ProtectedRoute.tsx  토큰이 없으면 /login으로 이동
  lib/apiClient.ts            Axios 인스턴스(/api, 토큰 헤더, 401 처리)
  store/authStore.ts          Zustand 인증 상태(localStorage 저장)
  utils/mockAuth.ts           Mock 로그인 값
  pages/                      화면 7개
nginx.conf.example            운영 Nginx 예시
docs/                         기획·설계·운영·이력 문서
```

## 문서

| 문서                                                                                                                                                        | 내용                           |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------ |
| [docs/README.md](docs/README.md)                                                                                                                            | 문서 전체 안내와 관리 원칙     |
| [기획 이전 문서](docs/product/handoff.md)                                                                                                                   | 다른 프로젝트로 넘길 기획 요약 |
| [제품 개요](docs/product/overview.md) · [요구사항](docs/product/requirements.md) · [화면 구성](docs/product/screens.md) · [로드맵](docs/product/roadmap.md) | 기획                           |
| [아키텍처](docs/architecture/overview.md) · [설계 결정](docs/architecture/decisions.md)                                                                     | 설계                           |
| [개발](docs/operations/development.md) · [배포](docs/operations/deployment.md) · [작업 규칙](docs/operations/workflow.md)                                   | 운영                           |
| [변경 이력](docs/history/changelog.md) · [검증 기록](docs/history/verification-log.md)                                                                      | 이력                           |

## 라이선스

MIT 라이선스입니다([LICENSE](LICENSE)).
