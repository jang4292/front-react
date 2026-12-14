# 변경 이력

최종 갱신: 2026-12-14

최신 항목이 위에 온다. PR로 병합된 변경은 PR 번호와 병합 대상 브랜치(`develop` 또는 `main`)의 커밋 해시를 함께 적는다. 병합 전에는 브랜치 이름으로 적고, 병합한 뒤 바꾼다.

## 2026-12-14 — 기획 이전 문서 전달 (브랜치 `feature/handoff-delivered`)

보관 절차 6단계를 마쳤다. 코드 변경은 없다.

- [기획 이전 문서](../product/handoff.md)를 대상 프로젝트(비공개 저장소)에 전달했다.
  - 대상은 메뉴 구조(대시보드를 맨 앞에 두는 구성)와 반응형 레이아웃 패턴을 가져갔다. 설정 화면은 만들지 않았다.
  - 문서의 "이전하지 않을 것"(§5)은 가져가지 않았다.
  - 결정 질문 H-01\~H-11은 대상 프로젝트에서 처리한다.
- 로드맵 §1·§2, 설계 결정 D-012, 제품 개요, README를 전달 완료 기준으로 고쳤다.
- 남은 일은 GitHub Archive(7단계) 결정뿐이다.

## 2026-12-14 — v0.1.0 보관 릴리스 (PR #5·#6)

git flow 도입 뒤 첫 릴리스이자 보관 시점의 기준 릴리스다. 새 기능은 없다.

- `release/0.1.0`(분기 원본 `develop` `34955a7`)의 릴리스 준비 커밋
  - `986d446` `chore(release): 버전 0.1.0`: `package.json`, `package-lock.json`
  - `43975c0` `docs: PR #4 병합 결과 반영`
  - `7934a6d` `docs: PR 방식 릴리스 절차와 git-flow CLI 차이 설명`
  - `4d6d360` `docs: v0.1.0 릴리스 상태와 검증 기록`
- **PR #5** `release/0.1.0 → main`: merge commit으로 병합(`2bc01ab`).
- **태그** `v0.1.0`: annotated, `2bc01ab`. [GitHub Release](https://github.com/jang4292/front-react/releases/tag/v0.1.0)도 만들었다.
- **PR #6** `main → develop`: 역병합, merge commit으로 병합(`7469566`). `main`과 `develop`의 트리가 같아졌다.
- `release/0.1.0`을 원격과 로컬에서 지웠다.

## 2026-12-14 — 전수 분석, 브랜치 정리, git flow 도입, 문서 재정리

상세는 [정리 보고서](2026-12-14-cleanup-report.md)에 있다.

- **브랜치 정리**: 로컬 브랜치 `0a`, `feature/new-clean`, `feature/cleanup`을 지웠다. 모두 `main`에 반영돼 있었다.
- **저장소 설정**
  - 원격 URL을 `jang4292/front-react`로 바꿨다.
  - `main`(`b21087d`)에서 `develop`을 만들어 GitHub 기본 브랜치로 정했다.
  - rebase 병합을 껐다.
- **로컬 정리**: `.DS_Store`, `dist/`, `.github/modernize/`를 지웠다(git 추적 대상 아님). `.github/modernize/`는 VS Code 확장이 곧바로 다시 만들었다.
- **PR #4 문서 재정리 (`develop` `34955a7`)**: head `feature/korean-docs-reorganization`, squash 병합. git flow 도입 뒤 `develop`으로 연 첫 PR이다. PR 안의 개별 커밋 3개(`be9f47f`, `1dcf4f8`, `3c6a669`)는 GitHub의 `refs/pull/4/head`에 남아 있다.
  - `src/assets/react.svg`를 지웠다(쓰지 않는 템플릿 파일).
  - 문서
    - README를 한국어로 다시 썼다. `README.en.md`를 추가했다.
    - `DEPLOYMENT.md`를 [배포 문서](../operations/deployment.md)로 옮기며 고쳤다.
    - `docs/` 체계(product, architecture, operations, history)와 [기획 이전 문서](../product/handoff.md)를 추가했다.

## 2026-08-30 — PR #3 로그인·로그아웃·회원가입 갱신 (`b21087d`)

head `feature/cleanup`, squash 병합.

- 회원가입 화면 `/register`를 추가했다(아이디·비밀번호·닉네임, 필수값 검증, API 미연결).
- 로그인 화면에 "계정이 없으신가요? 회원가입" 링크를 달았다. 로그인한 상태로 `/register`에 오면 `/`로 보낸다.
- 음악 등록 화면을 입력 폼으로 바꿨다(제목, 아티스트, BGM 파일, URL, 필수값 검증, API 미연결).
- 메뉴에 Musics(`/musics`) 항목을 추가했다.
- `vite.config.ts`에 `base: './'`를 추가했다.

## 2026-08-30 — PR #2 데모 플레이어 (`34409cb`)

head `copilot/create-basic-temporary-page`, squash 병합. GitHub Copilot 코딩 에이전트 작업에서 시작했다.

- Web Audio 합성음 플레이어 화면 `src/pages/Musics.tsx`를 추가했다. 가상 트랙 3개, 재생·일시정지·이전·다음·음량, 기기·방향 감지가 있다.
- `/musics` 라우트를 보호 라우트와 Layout 밖에 추가했다.
- PR의 개별 커밋은 4개다: Initial plan, Musics player page created, Fixed some files for PR resolving conflict, Minimize PR diff for musics route.

## 2025-12-13 — 음악 메뉴 추가 (`a294ddf`)

`main`에 직접 커밋했다.

- 메뉴에 Music List(`/music-list`)와 Upload Music(`/music-upload`)을 추가했다. 두 화면 모두 자리표시였다.
- `App.tsx`의 라우트를 화면마다 `ProtectedRoute`와 `Layout`으로 감싸는 형태로 다시 짰다.

## 2025-12-12 — PR #1 관리자 패널 골격 (`3f26521`\~`d69b864`)

head `copilot/create-basic-temporary-page`. GitHub Copilot 코딩 에이전트가 작성했다. 커밋 3개가 그대로 `main`에 들어갔다.

- `3f26521`: 관리자 패널 구현
  - React 19, Vite, TypeScript, MUI, Tailwind, Zustand, Axios, React Router 구성
  - 로그인과 Mock 로그인, 보호 라우트, 반응형 Layout
  - 대시보드·설정 화면
  - 401 자동 로그아웃
  - `nginx.conf.example`, `.env.example`, 영문 README
- `033866b`: 쓰지 않는 `App.css`를 지웠다.
- `d69b864`: 영문 배포 가이드 `DEPLOYMENT.md`를 추가했다.

## 2025-12-12 — 저장소 생성 (`fa5674d`)

`.gitignore`, `LICENSE`(MIT), `README.md`를 추가했다.
