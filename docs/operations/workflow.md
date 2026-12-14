# 작업 규칙

최종 갱신: 2026-12-14

브랜치, 릴리스, 검증, 커밋, 문서 규칙이다. git flow는 2026-12-14에 도입했다([D-010](../architecture/decisions.md#d-010-git-flow-브랜치-전략)). 세부 규칙은 권장안으로 시작했고, 쓰면서 보완한다.

## 브랜치 종류

| 브랜치           | 분기 원본 | 병합 대상 | 병합 방식    | 용도                                                                          |
| ---------------- | --------- | --------- | ------------ | ----------------------------------------------------------------------------- |
| `main`           | —         | —         | —            | 릴리스된 상태. 병합마다 `vX.Y.Z` 태그를 붙인다. 직접 커밋하지 않는다          |
| `develop`        | `main`    | —         | —            | 통합 브랜치이자 GitHub 기본 브랜치. 직접 커밋하지 않는다                      |
| `feature/<주제>` | `develop` | `develop` | squash       | 기능, 문서, 잡무, 일반 버그 수정 등 `develop`으로 가는 모든 작업              |
| `release/X.Y.Z`  | `develop` | `main`    | merge commit | 버전 올림, 릴리스 전 검증, 상태·릴리스 문서 기록만 한다. 기능을 더하지 않는다 |
| `hotfix/X.Y.Z`   | `main`    | `main`    | merge commit | 릴리스된 상태의 긴급 수정. PATCH 버전을 올린다                                |
| 역병합           | `main`    | `develop` | merge commit | release·hotfix 병합 직후 PR `main → develop`                                  |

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

PR 두 개로 진행한다. 왜 두 개인지는 [PR 방식과 git-flow CLI](#pr-방식과-git-flow-cli)에 있다.

1. 릴리스 브랜치를 만든다.

   ```sh
   git switch develop && git pull --ff-only
   git switch -c release/X.Y.Z
   ```

2. 릴리스 준비 커밋을 단계별로 만든다. 기능은 더하지 않는다.
   - 버전: `npm version X.Y.Z --no-git-tag-version`(`package.json`과 `package-lock.json`). 커밋 예: `chore(release): 버전 X.Y.Z`.
   - 상태·문서: [로드맵 §1](../product/roadmap.md#1-현재-상태), [변경 이력](../history/changelog.md), [검증 기록](../history/verification-log.md)을 갱신한다.
   - [검증 게이트](#검증-게이트)를 실행한다.
3. PR①을 열고 **merge commit**으로 병합한다. squash하지 않는다.

   ```sh
   git push -u origin release/X.Y.Z
   gh pr create --base main --head release/X.Y.Z --title "chore(release): vX.Y.Z"
   gh pr merge <PR번호> --merge --match-head-commit <release 팁 해시>
   ```

4. `main`의 병합 커밋에 태그를 붙이고 GitHub Release를 만든다.

   ```sh
   git switch main && git pull --ff-only
   git tag -a vX.Y.Z -m "vX.Y.Z"
   git push origin vX.Y.Z
   gh release create vX.Y.Z --verify-tag --title "vX.Y.Z" --generate-notes
   ```

5. PR②(역병합 `main → develop`)를 열고 **merge commit**으로 병합한다.

   ```sh
   gh pr create --base develop --head main --title "chore: vX.Y.Z 역병합 (main → develop)"
   gh pr merge <PR번호> --merge
   ```

   > **주의**: 역병합 PR을 병합할 때 `--delete-branch`(웹 화면의 "Delete branch" 버튼 포함)를 쓰지 않는다. head가 `main`이므로 `main`이 지워진다.

6. `release/X.Y.Z`를 원격과 로컬에서 지운다.

   ```sh
   git push origin --delete release/X.Y.Z
   git switch develop && git pull --ff-only
   git branch -D release/X.Y.Z
   ```

7. 릴리스 결과(PR 번호, 태그)는 `feature/*` PR로 `develop`의 로드맵과 변경 이력에 기록한다. 이 기록은 다음 릴리스 전까지 `main`에는 보이지 않는다.

보관 릴리스(`v0.1.0`)도 이 절차를 따른다([로드맵 §2](../product/roadmap.md#2-보관-절차)).

## PR 방식과 git-flow CLI

git flow는 브랜치 운영 모델이다. 실행 방법은 두 가지다. 이 저장소는 **PR 방식**을 쓴다.

| 항목           | git-flow CLI(`git flow release finish`)                                                                     | PR 방식(이 저장소)                                                                |
| -------------- | ----------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| 병합 위치      | 로컬. 병합 결과를 `main`·`develop`·태그로 직접 push한다                                                     | GitHub. PR마다 병합 버튼(또는 `gh pr merge`)으로 병합한다                         |
| 명령 수        | 명령 하나가 아래를 차례로 한다: release를 `main`에 병합(`--no-ff`) → 태그 → `develop`에 병합 → release 삭제 | 두 PR로 나눈다: PR① `release → main` → 태그 → PR② `main → develop` → release 삭제 |
| `develop` 반영 | 같은 명령 안에서 바로 반영된다                                                                              | PR②를 병합해야 반영된다. PR①만으로는 `develop`에 들어가지 않는다                  |
| 기록           | 커밋과 태그만 남는다                                                                                        | PR 설명, 변경 비교, 병합 시각이 GitHub에 남는다                                   |
| 필요한 것      | git-flow 도구 설치(이 컴퓨터에는 없다)                                                                      | `git`과 `gh`                                                                      |
| 최종 결과      | `main`에 병합 커밋과 태그, `develop`에 같은 변경                                                            | 같다                                                                              |

- **PR 하나는 base 브랜치 하나에만 병합된다.** 그래서 PR 방식에서는 `main`과 `develop`에 동시에 반영되지 않는다. 같은 결과를 얻으려면 PR②까지 마쳐야 한다. 그 사이에는 `main`이 `develop`보다 병합 커밋 하나만큼 앞서 있다.
- **역병합의 head를 `main`으로 하는 이유**: 태그가 붙은 병합 커밋이 `develop` 이력에 들어간다. 그래서 `git describe`와 다음 릴리스의 변경 비교가 맞다. 다음 `release → main` PR에서 같은 변경이 다시 충돌하지도 않는다. CLI는 release 브랜치(또는 태그)를 `develop`에 병합하는데, 결과 트리는 같다.
- **merge commit을 쓰는 이유**: GitHub의 "Create a merge commit"은 빨리 감기(fast-forward)할 수 있어도 항상 병합 커밋을 만든다. CLI의 `--no-ff`와 같다.
- 브랜치 보호가 없으므로 PR을 거치지 않고 로컬에서 병합해 push하는 것(CLI 방식)도 기술적으로는 된다. 하지만 이 저장소에서는 PR을 유일한 검토 기록으로 쓰기 때문에 그렇게 하지 않는다.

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
