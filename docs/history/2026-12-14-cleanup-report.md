# 2026-12-14 정리 작업 보고서

작성일: 2026-12-14

## 1. 요약

- **요청**: 프로젝트 전수 분석, 남은 브랜치의 반영 여부 조사와 정리, 문서의 한국어 재정리, 기획 문서와 `docs/` 재정리.
- **사용자 결정**
  - 독립 프로젝트로 두고 방향은 정하지 않는다. 기획 내용은 다른 프로젝트로 넘기고, 이 저장소는 개발을 중단하고 보관한다([D-012](../architecture/decisions.md#d-012-개발-중단과-기획-이전)).
  - git flow를 도입한다([D-010](../architecture/decisions.md#d-010-git-flow-브랜치-전략)).
  - 저장소 이름은 `front-react`를 기준으로 한다([D-011](../architecture/decisions.md#d-011-저장소-이름-front-react-기준)).
  - 로컬 파일은 관련성을 점검해 불필요하면 지운다.
- **결과**
  - 불필요한 로컬 브랜치 3개를 지웠다. 모두 `main`에 반영돼 있었다.
  - 관련 없는 로컬 생성물 3종을 지웠다.
  - 쓰지 않는 추적 파일 1개를 지웠다.
  - `develop`을 만들어 기본 브랜치로 정했다.
  - 문서를 한국어 `docs/` 체계로 다시 썼다.
  - 코드 결함 14건(F-1\~F-14)은 고치지 않고 [로드맵](../product/roadmap.md#4-재개-시-개선-후보)에 기록했다.

## 2. 분석 범위와 방법

- **파일**: `main`의 추적 파일 31개(소스 16개, 약 1,400줄)를 모두 읽었다. 설정 파일과 문서도 포함한다.
- **이력**: `main` 커밋 7개, GitHub PR 3개(#1\~#3)의 head·병합 커밋·개별 커밋, 로컬 reflog를 확인했다.
- **GitHub**
  - 원격 브랜치는 `main`만 있었다. 이슈는 없었다.
  - 저장소 설정: 공개, 기본 브랜치 `main`, 병합 방식 세 가지 허용, 자동 삭제 꺼짐.
  - 브랜치 보호 API는 404(`Branch not protected`)를 돌려줬다. 공개 저장소라 쓸 수 있다는 뜻이다.
- **도구 실행**: `eslint`, `tsc`, `npm ci`, `vite build`, `npm audit`([검증 기록](verification-log.md)).
- **주변 저장소**: 같은 작업 공간의 다른 관리자 앱과 비교했다. 기능이나 코드를 공유하는 부분은 없었다.

## 3. 브랜치 조사

| 브랜치                                | 위치                        | 조사 결과                                                                                                                     | 판정   | 조치                 |
| ------------------------------------- | --------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | ------ | -------------------- |
| `main`                                | 로컬·원격 `b21087d`         | PR #3까지 반영됐다                                                                                                            | 유지   | 릴리스 브랜치로 사용 |
| `0a`                                  | 로컬 `34409cb`              | `main`에서 그대로 만들어졌고(reflog) 커밋이 없다. `34409cb`는 `main`의 조상(PR #2)이다. 이름은 실수로 보인다                  | 불필요 | `git branch -d`      |
| `feature/new-clean`                   | 로컬 `34409cb`              | `0a`와 같은 커밋이다. 커밋이 없다                                                                                             | 불필요 | `git branch -d`      |
| `feature/cleanup`                     | 로컬 `f6298f4`, 원격 삭제됨 | PR #3의 head다. `main`에 squash 병합됐다(`b21087d`). 두 커밋의 트리 diff가 비어 있다. `git cherry`도 반영됨(`-`)으로 판정했다 | 불필요 | `git branch -D`      |
| `copilot/create-basic-temporary-page` | 없음(이전에 삭제됨)         | PR #1·#2의 head였다                                                                                                           | —      | —                    |

- 지운 브랜치의 팁은 다음 경로로 복구할 수 있다.
  - `34409cb`는 `main` 이력에 있다.
  - `f6298f4`는 GitHub의 `refs/pull/3/head`에 남아 있다.
- PR head 참조 `refs/pull/1~3/head`는 GitHub가 관리한다. 지울 수 없고, 지울 필요도 없다.
- VS Code가 git config에 남긴 `branch.undefined` 섹션을 지웠다. 지운 브랜치의 `branch.<이름>.*` 설정은 `git branch -d/-D`가 함께 지웠다.

## 4. 로컬 파일 점검

모두 `.gitignore`나 자체 `.gitignore`로 무시돼 커밋되지 않는 파일이다.

| 대상                 | 관련성                                                                                                                                                                                    | 저장소 보관 필요                      | 조치                                     |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------- | ---------------------------------------- |
| `.DS_Store`(루트)    | macOS Finder 메타데이터다                                                                                                                                                                 | 없음                                  | 삭제                                     |
| `dist/`              | 2026-08-30 빌드 결과다(PR #3 병합 직전 트리, JS 579KB). 소스와 lockfile로 다시 만들 수 있다                                                                                               | 없음. 빌드 결과물은 커밋하지 않는다   | 삭제                                     |
| `.github/modernize/` | VS Code 확장(Java→Azure 마이그레이션, GitHub Copilot app modernization)이 만든 에이전트 훅과 텔레메트리 전송 스크립트다. 확장 설치 경로를 가리키는 파일이 있다. React 프로젝트와 무관하다 | 없음. 로컬 경로가 있어 올리면 안 된다 | 삭제했으나 확장이 곧바로 다시 만듦(아래) |
| `node_modules/`      | 개발과 검증에 필요하다. lockfile과 버전이 달라 `npm ci`로 다시 설치했다                                                                                                                   | 없음                                  | 유지                                     |

추적 파일 중에서는 `src/assets/react.svg`를 지웠다. Vite 템플릿에서 남은 파일이고 어디서도 import하지 않는다. `public/vite.svg`는 파비콘이라 남겼다.

`.github/modernize/`는 지운 직후 같은 시각에 다시 생겼다. VS Code에서 이 폴더가 열려 있는 동안 확장이 자동으로 다시 만든다. 자체 `.gitignore`(`*`)가 있어 커밋되지 않는다. 그래서 더 지우지 않고 그대로 둔다. 없애려면 이 작업 공간에서 해당 확장을 끈 뒤 지운다.

## 5. 저장소 설정 변경

| 항목                 | 이전                                                          | 이후                                                                               |
| -------------------- | ------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| 로컬 origin URL      | `https://github.com/jang4292/front-admin-react.git`(리디렉션) | `https://github.com/jang4292/front-react.git`                                      |
| 브랜치               | `main`                                                        | `main`, `develop`(`b21087d`에서 생성)                                              |
| GitHub 기본 브랜치   | `main`                                                        | `develop`                                                                          |
| rebase 병합          | 허용                                                          | 금지                                                                               |
| squash, merge commit | 허용                                                          | 허용(변경 없음)                                                                    |
| 병합 후 자동 삭제    | 꺼짐                                                          | 꺼짐(변경 없음)                                                                    |
| 브랜치 보호          | 없음                                                          | 없음([D-013](../architecture/decisions.md#d-013-잠정-릴리스-기준점과-브랜치-보호)) |

## 6. 문서 재정리

| 이전                    | 이후                                                                                                                                                         |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `README.md`(영문)       | [README.md](../../README.md)(한국어, 보관 예정 안내) + [README.en.md](../../README.en.md)(영문 진입점)                                                       |
| `DEPLOYMENT.md`(영문)   | [operations/deployment.md](../operations/deployment.md). 업로드 경로, 로그 경로, 헤더 상속 문제를 고쳤다                                                     |
| README의 기능·구조 설명 | [product/requirements.md](../product/requirements.md), [architecture/overview.md](../architecture/overview.md)                                               |
| README의 개발 안내      | [operations/development.md](../operations/development.md). Node 요구 사항과 환경 변수 동작을 고쳤다                                                          |
| 없음                    | [product/overview.md](../product/overview.md), [screens.md](../product/screens.md), [handoff.md](../product/handoff.md), [roadmap.md](../product/roadmap.md) |
| 없음                    | [architecture/decisions.md](../architecture/decisions.md), [operations/workflow.md](../operations/workflow.md)                                               |
| 없음                    | [history/changelog.md](changelog.md), [verification-log.md](verification-log.md), 이 보고서                                                                  |

이전 문서에서 고친 사실 오류:

- Node 18 이상 → `^20.19.0 || >=22.12.0`.
- 모바일 분기점 960px → 900px(MUI v7 `md`).
- `.env`로 프록시 대상을 바꾼다 → 셸 환경 변수로만 바뀐다(F-1).
- 프로젝트 구조에 빠졌던 회원가입·음악 화면과 `utils/`를 추가했다.
- `dist/*`를 `/var/www/admin-panel/`에 올린다 → nginx `root`에 맞춰 `/var/www/admin-panel/dist/`에 올린다.
- 오류 로그 `/var/nginx/error.log` → `/var/log/nginx/error.log`.

## 7. 남은 일

[로드맵 §2 보관 절차](../product/roadmap.md#2-보관-절차)의 2\~7단계가 남았다.

1. 문서 PR을 병합한다.
2. `v0.1.0` 보관 릴리스를 만든다.
3. 역병합한다.
4. 기획 이전 문서를 대상 프로젝트에 전달한다.
5. (선택) GitHub Archive로 바꾼다.
