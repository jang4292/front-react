# 검증 기록

최종 갱신: 2026-12-14

실제로 실행한 검증만 날짜별로 적는다. 최신 항목이 위에 온다. 실행하지 않은 검사는 `NOT RUN`으로 적는다. 과거 결과를 새 결과로 재사용하지 않는다.

## 2026-12-14 — v0.1.0 릴리스 결과

릴리스 병합 뒤 저장소 상태를 확인했다. 코드 검증은 바로 아래 항목(`release/0.1.0`)의 결과다.

| 검사                         | 결과 | 근거                                                                     |
| ---------------------------- | ---- | ------------------------------------------------------------------------ |
| PR #5 병합 방식              | PASS | `main` `2bc01ab`의 부모가 2개다(`b21087d`, `4d6d360`)                    |
| 태그 위치                    | PASS | `v0.1.0`은 annotated 태그이고 `2bc01ab`을 가리킨다                       |
| GitHub Release               | PASS | `v0.1.0 — 보관 릴리스`, Latest, 초안 아님                                |
| PR #6 역병합                 | PASS | `develop` `7469566`의 부모가 2개다(`34955a7`, `2bc01ab`)                 |
| `main`·`develop` 트리        | PASS | 역병합 직후 `git diff origin/main origin/develop`가 비어 있었다          |
| 태그가 `develop` 이력에 있음 | PASS | `git merge-base --is-ancestor v0.1.0 origin/develop` 참                  |
| 브랜치                       | PASS | 로컬·원격 모두 `main`, `develop`만 남았다(이 기록 PR의 작업 브랜치 제외) |

## 2026-12-14 — v0.1.0 릴리스 브랜치

- 환경: macOS 27.2.1(Apple Silicon), Node v24.14.1, npm 11.19.0
- 대상: `release/0.1.0`(`develop` `34955a7` + 릴리스 준비 커밋. 검증 시점 팁 `7934a6d`)

| 검사                                            | 결과        | 근거                                                                                                                              |
| ----------------------------------------------- | ----------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `npm ci`                                        | PASS        | 종료 코드 0                                                                                                                       |
| `npm run lint`                                  | PASS        | 종료 코드 0                                                                                                                       |
| `npx tsc -b`                                    | PASS        | 종료 코드 0                                                                                                                       |
| `npm run build`                                 | PASS(경고)  | `index.html` 0.47kB, CSS 4.52kB(gzip 1.48kB), JS 559.52kB(gzip 178.40kB). 500kB 초과 청크 경고(F-12). 결과 `dist/`는 확인 후 지움 |
| `npm audit`                                     | 취약점 23건 | critical 1, high 16, moderate 5, low 1. 이전 항목과 같다(F-13). 고치지 않음                                                       |
| 문서 상대 링크·앵커                             | PASS        | 문서 16개, 링크 215개                                                                                                             |
| `npx prettier --check`(문서)                    | PASS        | `README.md`, `README.en.md`, `docs/**/*.md`                                                                                       |
| 이스케이프되지 않은 `~`                         | PASS        | 코드 밖 `~` 없음(GitHub 취소선 방지)                                                                                              |
| 브라우저 화면 조작, 실제 API 연동, 배포, 테스트 | NOT RUN     | 이전 항목과 같은 이유                                                                                                             |

CSS 크기가 이전 항목(4.54kB)과 다르다. Tailwind가 저장소 파일을 훑어 클래스 후보를 모으는데, 그 사이 문서가 바뀌었기 때문으로 보인다(미확인). 화면 코드는 바뀌지 않았다.

## 2026-12-14 — 전수 분석과 문서 재정리

- 환경: macOS 27.2.1(Apple Silicon), Node v24.14.1, npm 11.19.0
- 대상: `feature/korean-docs-reorganization`(`develop` = `main` `b21087d` + `src/assets/react.svg` 삭제)

| 검사                                                                               | 결과        | 근거                                                                                                                                                         |
| ---------------------------------------------------------------------------------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `npx eslint .`(정리 전 `node_modules`)                                             | PASS        | 출력 없음                                                                                                                                                    |
| `tsc -p tsconfig.app.json --noEmit`, `tsc -p tsconfig.node.json --noEmit`(정리 전) | PASS        | 출력 없음                                                                                                                                                    |
| `npm ci`                                                                           | PASS        | lockfile 그대로 설치. 설치 전 `node_modules`는 lockfile과 달랐다(vite 7.3.6 / lock 7.2.7, react-router-dom 7.18.3 / 7.10.1, axios 1.20.0 / 1.13.2)           |
| `npm run lint`                                                                     | PASS        | 종료 코드 0                                                                                                                                                  |
| `npx tsc -b`                                                                       | PASS        | 종료 코드 0                                                                                                                                                  |
| `npm run build`                                                                    | PASS(경고)  | vite 7.2.7, 모듈 11,759개. `index.html` 0.47kB, CSS 4.54kB(gzip 1.49kB), JS 559.52kB(gzip 178.40kB). 500kB 초과 청크 경고(F-12). 결과 `dist/`는 확인 후 지움 |
| `npm audit`                                                                        | 취약점 23건 | critical 1(cross-spawn, 간접), high 16, moderate 5, low 1. 직접 의존성: vite, axios, react-router-dom, postcss(F-13). 고치지 않음(보관 방침)                 |
| 문서 상대 링크·앵커                                                                | PASS        | 문서 16개의 상대 링크 211개와 `#앵커`가 모두 실제 파일·제목을 가리킨다(작업 공간 밖 임시 스크립트)                                                           |
| `npx prettier --check`(문서)                                                       | PASS        | `README.md`, `README.en.md`, `docs/**/*.md`                                                                                                                  |
| 문서 개인정보 검사                                                                 | PASS        | 메일 주소(코드의 예시 주소 제외)와 로컬 절대 경로 없음                                                                                                       |
| `npm run dev`·브라우저 화면 조작                                                   | NOT RUN     | —                                                                                                                                                            |
| 실제 API 연동                                                                      | NOT RUN     | 백엔드가 없다                                                                                                                                                |
| EC2·Nginx 배포                                                                     | NOT RUN     | —                                                                                                                                                            |
| 테스트                                                                             | NOT RUN     | 테스트가 없다                                                                                                                                                |
