# 문서 안내

최종 갱신: 2026-12-14

front-react 관리자 패널의 기획, 설계, 운영, 이력 문서를 모은 곳이다. 모든 문서는 한국어로 쓴다. 설치와 빠른 시작은 [프로젝트 README](../README.md)([English](../README.en.md))를 본다.

이 저장소는 **개발을 중단하고 보관할 예정**이다. 기획 내용은 [기획 이전 문서](product/handoff.md)로 정리해 다른 프로젝트에 넘긴다. 현재 상태와 보관 절차는 [로드맵](product/roadmap.md)에만 기록한다.

## 문서 지도

| 폴더                 | 문서                                                                 | 내용                                                                                                 |
| -------------------- | -------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `product/` 기획      | [overview.md](product/overview.md)                                   | 한 줄 정의, 배경, 범위, 보관 방침, 용어                                                              |
|                      | [requirements.md](product/requirements.md)                           | 기능·비기능 요구사항과 구현 상태, 근거 파일, 코드가 가정하는 API 계약                                |
|                      | [screens.md](product/screens.md)                                     | 라우트, 화면별 구성과 문구, 테마, 반응형 분기점                                                      |
|                      | [handoff.md](product/handoff.md)                                     | **다른 프로젝트로 넘길 기획 요약**: 이전할 것, 이전하지 않을 것, 대상에서 정할 것                    |
|                      | [roadmap.md](product/roadmap.md)                                     | 현재 상태(유일한 기록), 보관 절차, 결정 대기, 재개 시 개선 후보                                      |
| `architecture/` 설계 | [overview.md](architecture/overview.md)                              | 기술 구성, 디렉터리, 인증 흐름, API 클라이언트, 상태, 스타일, 빌드 설정                              |
|                      | [decisions.md](architecture/decisions.md)                            | 설계 결정(D-001\~D-013)과 이유                                                                       |
| `operations/` 운영   | [development.md](operations/development.md)                          | 개발 환경, 명령, 환경 변수의 실제 동작, Mock 로그인, 로컬 생성물                                     |
|                      | [deployment.md](operations/deployment.md)                            | 정적 빌드, EC2·Nginx 배포, 프록시, 문제 해결, 보안                                                   |
|                      | [workflow.md](operations/workflow.md)                                | git flow 브랜치 전략, PR 방식 릴리스·핫픽스 절차, git-flow CLI와의 차이, 검증 게이트, 커밋·문서 규칙 |
| `history/` 이력      | [changelog.md](history/changelog.md)                                 | 커밋·PR별 변경 이력                                                                                  |
|                      | [verification-log.md](history/verification-log.md)                   | 날짜별 실제 검증 실행 결과                                                                           |
|                      | [2026-12-14-cleanup-report.md](history/2026-12-14-cleanup-report.md) | 2026-12-14 정리 작업 보고서(전수 분석, 브랜치·로컬 파일 정리, 문서 재정리)                           |

## 읽는 순서

- **기획을 넘겨받는 사람**: [기획 이전 문서](product/handoff.md) → [요구사항](product/requirements.md) → [화면 구성](product/screens.md) → [로드맵의 결정 대기](product/roadmap.md#3-결정-대기)
- **처음 보는 사람**: [제품 개요](product/overview.md) → [아키텍처](architecture/overview.md) → [개발 가이드](operations/development.md)
- **개발을 재개하는 사람**: [로드맵의 재개 시 개선 후보](product/roadmap.md#4-재개-시-개선-후보) → [작업 규칙](operations/workflow.md) → [설계 결정](architecture/decisions.md)
- **배포하는 사람**: [배포 문서](operations/deployment.md)

## 문서 관리 원칙

1. **사실의 기준은 코드다.** 문서와 코드가 다르면 코드를 기준으로 문서를 고친다. 서술에는 근거 파일 링크를 단다.
2. **한 정보는 한 곳에만 둔다.**
   - 현재 상태는 [로드맵](product/roadmap.md) §1에 둔다.
   - 알려진 결함은 로드맵 §4에 둔다.
   - 배포 절차는 [배포 문서](operations/deployment.md)에 둔다.
   - 브랜치 규칙은 [작업 규칙](operations/workflow.md)에 둔다.
   - 다른 문서는 이 문서들을 링크로 연결한다.
3. **검증은 실행한 것만 기록한다.** [검증 기록](history/verification-log.md)에 날짜, 환경, 결과, 한계를 남긴다. 실행하지 않은 검사는 `NOT RUN`으로 적는다.
4. **커밋 해시는 실제 커밋만 적는다.** 병합 전에는 브랜치 이름으로 적는다. 병합한 뒤에는 PR 번호와 병합 대상 브랜치의 커밋 해시로 바꾼다. squash 병합한 PR의 개별 커밋은 병합 대상 브랜치 이력에 없으므로 기준 해시로 쓰지 않는다.
5. **결정은 지우지 않는다.** 설계 결정을 바꿀 때는 [decisions.md](architecture/decisions.md)의 기존 항목을 `대체됨`으로 표시하고 새 항목을 추가한다.
6. **이력 기록은 사후에 고치지 않는다.** `history/`의 날짜별 보고서와 검증 기록은 쓴 시점의 사실로 남긴다. 틀린 내용은 새 항목으로 정정한다.
7. **비밀과 개인정보를 적지 않는다.** 공개 저장소다. 자격 증명, 실제 서버 주소, 개인 메일 주소, 로컬 절대 경로를 문서에 넣지 않는다.
8. **문서 상단의 `최종 갱신` 날짜를 고친다.**
