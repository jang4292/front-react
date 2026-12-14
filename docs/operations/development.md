# 개발 가이드

최종 갱신: 2026-12-14

이 저장소는 보관 예정이다([로드맵](../product/roadmap.md)). 새 기능은 더하지 않는다. 이 문서는 화면을 다시 띄워 보거나 개발을 재개할 때를 위한 것이다.

## 요구 환경

| 항목    | 요구 사항                                                                               |
| ------- | --------------------------------------------------------------------------------------- |
| Node.js | `^20.19.0` 또는 `>=22.12.0`(Vite 7, `@vitejs/plugin-react` 5 기준)                      |
| npm     | lockfile은 `package-lock.json`이다(lockfileVersion 3). 다른 패키지 매니저는 쓰지 않는다 |
| 백엔드  | 없어도 된다. Mock 로그인으로 화면을 볼 수 있다                                          |

2026-12-14에는 Node v24.14.1과 npm 11.19.0으로 검증했다([검증 기록](../history/verification-log.md)).

## 설치와 실행

```sh
npm ci               # lockfile 그대로 설치. lockfile을 바꾸지 않는다
npm run dev          # http://localhost:5173/
```

- `npm install`은 범위 안의 새 버전으로 lockfile을 바꿀 수 있다. 의존성을 갱신할 때만 쓴다.
- 2026-12-14 점검 때 로컬 `node_modules`가 lockfile과 달랐다(예: vite 7.3.6이 설치돼 있었지만 lockfile은 7.2.7). `npm ci`로 다시 맞췄다.

## 명령

| 명령              | 내용                                                  |
| ----------------- | ----------------------------------------------------- |
| `npm run dev`     | Vite 개발 서버. `/api`를 백엔드로 프록시한다          |
| `npm run build`   | `tsc -b`(타입 검사) 다음 `vite build`. 결과는 `dist/` |
| `npm run lint`    | `eslint .`(`dist` 제외)                               |
| `npm run preview` | `dist/`를 미리 보는 정적 서버                         |

테스트, 포매터, `typecheck` 스크립트는 없다. 타입 검사만 하려면 `npx tsc -b`를 쓴다.

## 환경 변수

`.env.example`에 두 변수가 있다. 실제 동작은 문서에 적힌 것과 다르다.

| 변수                | 읽는 곳                                              | 실제 동작                                                                                                                                                          |
| ------------------- | ---------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `VITE_API_BASE_URL` | [vite.config.ts](../../vite.config.ts) `process.env` | 개발 프록시 대상. Vite는 설정 파일을 평가할 때 `.env`를 `process.env`에 넣지 않는다. 그래서 `.env`에 적어도 반영되지 않는다(F-1). 기본값은 `http://localhost:8080` |
| `VITE_APP_NAME`     | 없음                                                 | 쓰이지 않는다(F-2)                                                                                                                                                 |

개발 프록시 대상을 바꾸려면 셸 환경 변수로 넘긴다.

```sh
VITE_API_BASE_URL=http://localhost:8080 npm run dev
```

- `VITE_` 접두어가 붙은 변수는 `import.meta.env`로 클라이언트 번들에 들어갈 수 있다. 비밀 값은 넣지 않는다.
- `.env`, `.env.*.local`은 커밋하지 않는다(`.gitignore`의 `*.local`).

## Mock 로그인

1. 로그인 화면에서 **Demo Login (Mock)** 을 누른다.
2. 토큰 `mock-jwt-token-<시각>`과 사용자 "Admin User"가 저장되고 대시보드로 이동한다.
3. 로그아웃하거나 브라우저 localStorage의 `auth-storage`를 지우면 풀린다.

Mock 토큰으로 실제 API를 호출하면 서버가 401을 돌려준다. 그러면 자동으로 로그아웃된다.

## 코드 규칙(현재 관례)

- 화면은 `src/pages/`에 하나씩 둔다. 함수 컴포넌트(`React.FC`)와 default export를 쓴다.
- 레이아웃이 필요한 보호 화면은 [App.tsx](../../src/App.tsx)에서 `<ProtectedRoute><Layout>…</Layout></ProtectedRoute>`로 감싼다. 메뉴는 [Layout.tsx](../../src/components/Layout.tsx)의 `menuItems`에 더한다.
- API 호출은 [apiClient.ts](../../src/lib/apiClient.ts)를 쓴다. 경로는 `/api` 뒤만 적는다(예: `apiClient.get('/users')`).
- 스타일은 MUI 컴포넌트와 `sx` prop으로 한다.
- TypeScript `strict`와 `noUnusedLocals`·`noUnusedParameters`를 지킨다. `npm run build`가 실패하면 커밋하지 않는다.

## 로컬 생성물

모두 `.gitignore`로 무시된다. 지워도 다시 만들 수 있다.

| 경로                 | 만드는 것                                                     | 비고                                                                                      |
| -------------------- | ------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `node_modules/`      | `npm ci`                                                      | 개발에 필요하다                                                                           |
| `dist/`              | `npm run build`                                               | 배포할 때만 필요하다. 커밋하지 않는다                                                     |
| `node_modules/.tmp/` | `tsc -b`의 `tsbuildinfo`                                      |                                                                                           |
| `.DS_Store`          | macOS Finder                                                  | 프로젝트와 무관하다                                                                       |
| `.github/modernize/` | VS Code의 Java→Azure 마이그레이션(Copilot modernization) 확장 | 프로젝트와 무관한 에이전트 훅이다. 자체 `.gitignore`로 무시된다. 확장이 다시 만들 수 있다 |

2026-12-14에 `.DS_Store`, `dist/`, `.github/modernize/`를 지웠다. `.github/modernize/`는 VS Code가 열려 있는 동안 확장이 곧바로 다시 만들었다. 커밋되지 않으므로 그대로 둔다([정리 보고서](../history/2026-12-14-cleanup-report.md#4-로컬-파일-점검)).
