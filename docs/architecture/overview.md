# 아키텍처 개요

최종 갱신: 2026-12-14

백엔드 없는 단일 페이지 애플리케이션(SPA)이다. 브라우저에서 React가 라우팅과 화면을 그리고, 데이터는 같은 출처의 `/api`로 요청한다.

## 기술 구성

버전은 `package-lock.json`에 고정된 값이다. `package.json`에는 caret 범위(`^`)로 선언돼 있다.

| 구분   | 패키지                                                                                    | 고정 버전                     | 용도                          |
| ------ | ----------------------------------------------------------------------------------------- | ----------------------------- | ----------------------------- |
| UI     | `react`, `react-dom`                                                                      | 19.2.3                        | 화면                          |
| UI     | `@mui/material`, `@mui/icons-material`                                                    | 7.3.6                         | 컴포넌트, 아이콘              |
| UI     | `@emotion/react`, `@emotion/styled`                                                       | 11.14.0, 11.14.1              | MUI 스타일 엔진               |
| 라우팅 | `react-router-dom`                                                                        | 7.10.1                        | BrowserRouter 기반 라우팅     |
| 상태   | `zustand`                                                                                 | 5.0.9                         | 인증 상태와 localStorage 저장 |
| HTTP   | `axios`                                                                                   | 1.13.2                        | API 클라이언트                |
| 빌드   | `vite`, `@vitejs/plugin-react`                                                            | 7.2.7, 5.1.2                  | 개발 서버, 번들               |
| 스타일 | `tailwindcss`, `@tailwindcss/vite`                                                        | 4.0.0, 4.1.18                 | 설치·import만 됨(F-9)         |
| 스타일 | `@tailwindcss/postcss`, `autoprefixer`, `postcss`                                         | 4.1.18, 10.4.22, 8.5.6        | 쓰이지 않음(F-9)              |
| 언어   | `typescript`                                                                              | 5.9.3                         | 타입 검사(`tsc -b`)           |
| 검사   | `eslint`, `typescript-eslint`, `eslint-plugin-react-hooks`, `eslint-plugin-react-refresh` | 9.39.1, 8.49.0, 7.0.1, 0.4.24 | lint                          |

Node.js 요구 사항은 Vite 7과 `@vitejs/plugin-react` 5 기준 `^20.19.0 || >=22.12.0`이다.

## 디렉터리

```text
index.html                    #root와 /src/main.tsx를 불러오는 HTML
vite.config.ts                플러그인, 개발 프록시, base, 빌드 출력
tsconfig.json                 tsconfig.app.json(src)과 tsconfig.node.json(vite.config.ts) 참조
eslint.config.js              ESLint flat 설정
nginx.conf.example            운영 Nginx 예시
public/vite.svg               파비콘
src/
  main.tsx                    StrictMode로 App을 렌더한다
  index.css                   Tailwind import, body·code 글꼴
  App.tsx                     MUI 테마, CssBaseline, 라우트 정의
  components/
    Layout.tsx                AppBar, 반응형 Drawer, 메뉴, 로그아웃
    ProtectedRoute.tsx        토큰이 없으면 /login으로 Navigate
  lib/apiClient.ts            Axios 인스턴스와 인터셉터
  store/authStore.ts          Zustand 인증 저장소(persist)
  utils/mockAuth.ts           Mock 로그인 값 생성
  pages/                      Login, Register, Dashboard, MusicList, MusicUpload, Musics, Settings
```

## 모듈 책임

| 모듈                                                          | 책임                                                                                                | 의존                          |
| ------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | ----------------------------- |
| [App.tsx](../../src/App.tsx)                                  | 테마, 라우트, 로그인 상태에 따른 `/login`·`/register` 리디렉션                                      | authStore, 모든 화면          |
| [Layout.tsx](../../src/components/Layout.tsx)                 | 메뉴 목록, 선택 표시, 모바일 Drawer 열림 상태, 로그아웃                                             | authStore, react-router       |
| [ProtectedRoute.tsx](../../src/components/ProtectedRoute.tsx) | `token`이 비면 `/login`으로 보낸다                                                                  | authStore                     |
| [apiClient.ts](../../src/lib/apiClient.ts)                    | `baseURL: '/api'`, JSON 헤더, 요청마다 Bearer 토큰 첨부, 401이면 로그아웃 후 `/login`으로 전체 이동 | authStore                     |
| [authStore.ts](../../src/store/authStore.ts)                  | `token`, `user`, `setAuth`, `logout`. `persist`로 localStorage 키 `auth-storage`에 저장             | zustand                       |
| [mockAuth.ts](../../src/utils/mockAuth.ts)                    | `mock-jwt-token-<시각>` 토큰과 고정 사용자(`id: '1'`, `name: 'Admin User'`)를 만든다                | —                             |
| [pages/](../../src/pages/)                                    | 화면. API를 호출하는 화면은 Login 하나다                                                            | MUI, 일부 authStore·apiClient |

화면 간 공유 컴포넌트는 Layout과 ProtectedRoute뿐이다. 화면별 폼 상태는 각 화면의 `useState`에 있다.

## 인증 흐름

```text
[로그인 화면] --email,password--> POST /api/auth/login
      │                                   │
      │                         { token, user } 응답
      ▼                                   ▼
 Mock 버튼 → mockLogin()          setAuth(token, user)
      └──────────────┬────────────────────┘
                     ▼
     authStore(token, user) ── persist ──> localStorage "auth-storage"
                     │
   ┌─────────────────┼──────────────────────────────┐
   ▼                 ▼                              ▼
ProtectedRoute   apiClient 요청 인터셉터        App 라우트
token 있으면 통과  Authorization: Bearer token   token 있으면 /login·/register → /
                     │
             응답 401 → logout() → window.location.href = '/login'
```

- 토큰의 유효성, 만료, 갱신은 클라이언트가 확인하지 않는다.
- 로그아웃은 `authStore.logout()`으로 상태만 비운다. 서버에는 알리지 않는다.
- 새로고침해도 localStorage에서 상태를 복원한다. 그래서 로그인이 유지된다.

## API 요청 경로

| 환경 | 브라우저 요청                   | 전달                                                                                                                      |
| ---- | ------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| 개발 | `http://localhost:5173/api/...` | Vite `server.proxy['/api']` → `process.env.VITE_API_BASE_URL` 또는 `http://localhost:8080`. 경로는 `/api/...` 그대로(F-1) |
| 운영 | `https://<도메인>/api/...`      | Nginx `location /api/` → `proxy_pass http://localhost:8080/api/`                                                          |

같은 출처로 요청하므로 브라우저 CORS 설정이 필요 없다.

## 스타일

- 화면은 MUI 컴포넌트와 `sx` prop으로 꾸민다.
- `App.tsx`에서 `createTheme`로 primary·secondary 색만 바꾼다.
- `CssBaseline`을 `App.tsx`와 `Layout.tsx`에서 각각 렌더한다(F-9).
- `index.css`가 `@import "tailwindcss"`를 하므로 Tailwind의 preflight가 적용된다. 하지만 Tailwind 유틸리티 클래스를 쓰는 곳은 없다(F-9).

## 빌드와 검사 설정

| 파일                                           | 주요 설정                                                                                                                                    |
| ---------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| [vite.config.ts](../../vite.config.ts)         | `base: './'`(F-10), 플러그인 `react()`·`tailwindcss()`, `/api` 프록시(`changeOrigin`, `secure: false`), `outDir: 'dist'`, `sourcemap: false` |
| [tsconfig.app.json](../../tsconfig.app.json)   | `ES2022`, `moduleResolution: bundler`, `jsx: react-jsx`, `strict`, `noUnusedLocals`, `noUnusedParameters`, `erasableSyntaxOnly`, `noEmit`    |
| [tsconfig.node.json](../../tsconfig.node.json) | `vite.config.ts`만 검사한다. `ES2023`, `types: ["node"]`                                                                                     |
| [eslint.config.js](../../eslint.config.js)     | `dist` 제외. `js.recommended`, `typescript-eslint` recommended, react-hooks flat recommended, react-refresh vite                             |

`npm run build`는 `tsc -b && vite build`다. 그래서 빌드가 곧 타입 검사다. 별도 `typecheck`와 `test` 스크립트는 없다.
