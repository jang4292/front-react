# 작업 규칙

최종 갱신: 2026-12-14

브랜치, 릴리스, 검증, 커밋, 문서 규칙이다. git flow는 2026-12-14에 도입했다([D-010](../architecture/decisions.md#d-010-git-flow-브랜치-전략)). 세부 규칙은 권장안으로 시작했고, 쓰면서 보완한다.

## 브랜치 종류

| 브랜치           | 분기 원본 | 병합 대상 | 병합 방식    | 용도                                                                 |
| ---------------- | --------- | --------- | ------------ | -------------------------------------------------------------------- |
| `main`           | —         | —         | —            | 릴리스된 상태. 병합마다 `vX.Y.Z` 태그를 붙인다. 직접 커밋하지 않는다 |
| `develop`        | `main`    | —         | —            | 통합 브랜치이자 GitHub 기본 브랜치. 직접 커밋하지 않는다             |
| `feature/<주제>` | `develop` | `develop` | squash       | 기능, 문서, 잡무, 일반 버그 수정 등 `develop`으로 가는 모든 작업     |
| `release/X.Y.Z`  | `develop` | `main`    | merge commit | 버전 올림, 릴리스 전 검증, 상태 기록만 한다. 기능을 더하지 않는다    |
| `hotfix/X.Y.Z`   | `main`    | `main`    | merge commit | 릴리스된 상태의 긴급 수정. PATCH 버전을 올린다                       |
| 역병합           | `main`    | `develop` | merge commit | release·hotfix 병합 직후 PR `main → develop`                         |

- `<주제>`는 영문 kebab-case로 쓴다(예: `feature/korean-docs-reorganization`).
- **squash는 `feature/*` → `develop`에만 쓴다.**
  - release, hotfix, 역병합을 squash하면 `main`과 `develop`의 이력이 갈라진다. 그러면 릴리스 때마다 충돌한다.
  - rebase 병합은 저장소 설정에서 껐다.
- **병합 후 head 브랜치 자동 삭제는 켜지 않는다.**
  - 켜 두면 역병합 PR(head `main`)을 병합할 때 `main`이 지워질 수 있다.
  - 작업 브랜치는 병합한 뒤 직접 지운다.
- **브랜치 보호를 설정하지 않았다**([D-013](../architecture/decisions.md#d-013-잠정-릴리스-기준점과-브랜치-보호)).
  - GitHub가 직접 push나 잘못된 병합 방식을 막지 않는다.
  - PR을 열 때는 base 브랜치를, 병합할 때는 병합 방식을 직접 확인한다.
- 이 저장소의 GitHub 설정(2026-12-14)
  - 기본 브랜치는 `develop`이다.
  - squash와 merge commit은 허용하고, rebase는 끈다.
  - 자동 삭제는 꺼져 있다.

병합한 브랜치를 로컬에서 정리하는 명령:

```sh
git fetch --prune
git branch -d feature/<주제>      # squash 병합된 브랜치는 -D가 필요할 수 있다
```

squash 병합한 브랜치는 `develop`의 조상이 아니다. 그래서 `-d`가 거부된다. PR이 병합됐는지 확인한 뒤 `-D`로 지운다.

## 기능 작업

```sh
git switch develop && git pull
git switch -c feature/<주제>
# 커밋 후
git push -u origin feature/<주제>
gh pr create --base develop
```

[검증 게이트](#검증-게이트)를 통과하면 **squash 병합**하고 원격 브랜치를 지운다.

## 릴리스

`develop`에 모인 작업을 `main`에 내보낸다. 릴리스는 배포가 아니다. 검증을 마친 상태에 이름을 붙이는 일이다.

1. 릴리스 브랜치를 만든다.

   ```sh
   git switch develop && git pull
   git switch -c release/X.Y.Z
   ```

2. 버전과 상태를 갱신한다.
   - `package.json`과 `package-lock.json`의 `version`을 `X.Y.Z`로 올린다(`npm version X.Y.Z --no-git-tag-version`).
   - [로드맵 §1](../product/roadmap.md#1-현재-상태)과 [검증 기록](../history/verification-log.md)을 갱신한다.
   - 커밋 예: `chore(release): vX.Y.Z`.
3. PR `release/X.Y.Z → main`을 열고 **merge commit**으로 병합한다.
4. `main`의 병합 커밋에 태그를 붙이고 GitHub Release를 만든다.

   ```sh
   git switch main && git pull
   git tag -a vX.Y.Z -m "vX.Y.Z"
   git push origin vX.Y.Z
   gh release create vX.Y.Z --verify-tag --generate-notes
   ```

5. PR `main → develop`(역병합)을 열고 **merge commit**으로 병합한다.
6. `release/X.Y.Z`를 원격과 로컬에서 지운다.

보관 릴리스(`v0.1.0`)도 이 절차를 따른다([로드맵 §2](../product/roadmap.md#2-보관-절차)).

## 핫픽스

`main`에 릴리스된 상태에 결함이 있고 `develop`을 기다릴 수 없을 때만 쓴다. 보관 중에는 쓰지 않는다.

1. `main`에서 `hotfix/X.Y.Z`를 만든다. PATCH 버전을 올린다(예: `0.1.0` → `0.1.1`).
2. 고치고 `package.json`의 `version`을 올린다.
3. PR `hotfix/X.Y.Z → main`을 **merge commit**으로 병합한다. 그다음 태그와 GitHub Release를 만든다(릴리스 4단계).
4. `main`을 `develop`으로 역병합한다. 진행 중인 `release/*`가 있으면 그 브랜치로 역병합한다.
5. `hotfix/X.Y.Z`를 지운다.

## 버전

- `package.json`의 `version`이 저장소 릴리스 버전이다. 현재 `0.0.0`이다. 아직 릴리스한 적이 없다.
- SemVer 0.x로 매긴다.
  - MINOR는 마일스톤 릴리스다.
  - PATCH는 hotfix다.
  - `1.0.0`은 실제 운영 배포를 할 때 정한다.
- 태그는 `main`에만 붙인다. annotated 태그 `vX.Y.Z`를 쓴다. 첫 릴리스는 보관 릴리스 `v0.1.0`이다.

## 검증 게이트

CI가 없다. 병합 전에 로컬에서 실행하고 결과를 PR 설명에 적는다.

| 변경 종류 | 실행할 것                                                                                          |
| --------- | -------------------------------------------------------------------------------------------------- |
| 코드·설정 | `npm ci`, `npm run lint`, `npm run build`. 화면을 바꿨으면 `npm run dev`로 해당 화면을 조작해 본다 |
| 의존성    | 위와 같다. 그리고 `npm audit` 결과를 적는다                                                        |
| 문서만    | 상대 링크 대상이 있는지 확인한다. `npx prettier --check <변경한 문서>`                             |

- 실행하지 않은 검사는 통과로 적지 않는다. `NOT RUN`으로 적는다.
- `npm run build`가 만든 `dist/`는 커밋하지 않는다.

## 커밋 규칙

- Conventional Commits 형식을 쓴다: `feat:`, `fix:`, `docs:`, `chore:`, `refactor:`. 설명은 한국어로 쓴다.
- 코드 변경과 문서 재정리는 별도 커밋으로 나눈다.
- squash 커밋 제목이 되는 PR 제목도 같은 형식으로 쓴다.
- 비밀 값, `.env`, 빌드 결과(`dist/`)를 커밋하지 않는다.

## 문서 규칙

- 문서는 한국어로 쓴다. 영문은 루트 [README.en.md](../../README.en.md)만 둔다.
- 구조와 관리 원칙은 [docs/README.md](../README.md)를 따른다.
- 현재 상태는 [로드맵 §1](../product/roadmap.md#1-현재-상태)에만 적는다.
- `history/`의 날짜별 기록은 사후에 고치지 않는다.
