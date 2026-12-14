# 화면 구성

최종 갱신: 2026-12-14

라우트는 [App.tsx](../../src/App.tsx), 메뉴는 [Layout.tsx](../../src/components/Layout.tsx)에 있다.

## 라우트

| 경로            | 화면          | 파일                                               | 접근 조건                | Layout(AppBar·Drawer) | 메뉴 항목    |
| --------------- | ------------- | -------------------------------------------------- | ------------------------ | --------------------- | ------------ |
| `/login`        | 로그인        | [Login.tsx](../../src/pages/Login.tsx)             | 토큰이 있으면 `/`로 이동 | 없음                  | —            |
| `/register`     | 회원가입      | [Register.tsx](../../src/pages/Register.tsx)       | 토큰이 있으면 `/`로 이동 | 없음                  | —            |
| `/`             | 대시보드      | [Dashboard.tsx](../../src/pages/Dashboard.tsx)     | 보호(토큰 필요)          | 있음                  | Dashboard    |
| `/music-list`   | 음악 목록     | [MusicList.tsx](../../src/pages/MusicList.tsx)     | 보호                     | 있음                  | Music List   |
| `/music-upload` | 음악 등록     | [MusicUpload.tsx](../../src/pages/MusicUpload.tsx) | 보호                     | 있음                  | Upload Music |
| `/musics`       | 데모 플레이어 | [Musics.tsx](../../src/pages/Musics.tsx)           | **누구나**               | **없음**              | Musics       |
| `/settings`     | 설정          | [Settings.tsx](../../src/pages/Settings.tsx)       | 보호                     | 있음                  | Settings     |
| `*`             | —             | —                                                  | `/`로 이동               | —                     | —            |

메뉴 순서는 Dashboard → Music List → Upload Music → Musics → Settings다. `/musics`는 PR #2에서 보호 라우트 밖에 추가됐고, 메뉴 항목은 PR #3에서 붙었다. 그래서 메뉴에서 Musics를 누르면 AppBar와 Drawer가 사라지고 돌아갈 메뉴가 없다(F-3).

## 공통 레이아웃

- **AppBar**: 왼쪽은 사용자 이름(`user.name`, 없으면 "Welcome")이다. 오른쪽은 Logout 버튼이다. 900px 미만에서는 햄버거 버튼이 보인다.
- **Drawer**: 너비는 240px이고 제목은 "Admin Panel"(하드코딩)이다.
  - 900px 미만이면 임시 Drawer다. 메뉴를 누르면 닫힌다.
  - 900px 이상이면 항상 보이는 고정 Drawer다.
- **본문**: 안쪽 여백은 `p: 3`이다. AppBar 높이만큼 비워 둔다.
- **테마**([App.tsx](../../src/App.tsx)): 밝은 모드다. primary는 `#1976d2`, secondary는 `#dc004e`다. 그 밖은 MUI 기본값이다.

## 화면별 구성

### 로그인 `/login`

- 가운데 카드에 제목 "Admin Login"이 있다.
- 입력: Email Address, Password.
- 버튼
  - **Sign In**: 요청 중에는 "Logging in..."으로 바뀌고 비활성화된다.
  - **Demo Login (Mock)**: 구분선 "OR" 아래에 있다.
- 링크: "계정이 없으신가요? 회원가입" → `/register`.
- 오류: 서버 `message`를 보여 준다. 없으면 "Login failed. Please try again."을 보여 준다.

### 회원가입 `/register`

- 제목은 "회원 가입"이다.
- 입력: 아이디, 비밀번호, 닉네임.
- 버튼은 "가입하기"다.
- 하나라도 비면 "아이디, 비밀번호, 닉네임을 모두 입력해주세요."를 보여 준다.
- 모두 채우면 "회원가입 준비가 완료되었습니다."를 보여 주고 폼을 비운다. 서버로 보내지는 않는다.
- 링크: "이미 계정이 있으신가요? 로그인" → `/login`.

### 대시보드 `/`

- 제목 "Welcome, {이름 또는 Admin}!"과 안내 문구가 있다.
- 지표 카드 3개가 있다. 값은 하드코딩이다.
  - Total Users 1,234
  - Active Sessions 89
  - Reports 24
- 카드 배치: 화면 너비에 따라 1, 2, 3열로 바뀐다.
- "Recent Activity" 영역은 "No recent activity to display."로 고정돼 있다.

### 음악 목록 `/music-list`

제목 "Music List"와 "MusicList configuration will be available here." 문구만 있다.

### 음악 등록 `/music-upload`

- 제목은 "Register Music"이다. 카드의 최대 너비는 480px이다.
- 입력: Title, Artist, BGM 파일 선택 버튼(`audio/*`, 선택하면 파일 이름 표시), URL(placeholder `https://example.com/music`).
- 버튼은 "Register"다.
- 하나라도 비면 "Title, artist, bgm, and url are all required."를 보여 준다.
- 모두 채우면 `"<제목>" is ready to be registered.`를 보여 주고 폼을 비운다. 서버로 보내지는 않는다.

### 데모 플레이어 `/musics`

- 레이아웃
  - 데스크톱이거나 모바일 가로 화면이면 두 칸(재생 카드 + 플레이리스트)이다.
  - 모바일 세로 화면이면 한 칸이다.
  - 모바일 판단 기준은 화면 너비 900px 미만이다. 이 화면은 MUI 분기점을 쓰지 않고 `window.innerWidth`로 직접 판단한다.
- **재생 카드**
  - 곡별 그라디언트 커버를 보여 준다.
  - 칩: BPM, 분위기, 기기·방향.
  - "Now Playing"과 함께 제목, 아티스트를 보여 준다.
  - 진행 막대와 시간을 보여 준다.
  - 조작 버튼: 이전, 재생/일시정지, 다음.
- **플레이리스트**: 기기, 방향, 해상도 칩이 있다. 곡 카드 3개는 누르면 그 곡을 고른다. 음량 슬라이더(0\~1, 기본 0.55)와 "Play Music" 버튼이 있다.
- **트랙**: 모두 코드에 정의된 가상 곡이다. Web Audio 오실레이터가 박자마다 음 하나를 낸다.

  | 제목          | 아티스트     | 분위기 | BPM | 길이 |
  | ------------- | ------------ | ------ | --- | ---- |
  | Midnight Grid | Studio Admin | Focus  | 92  | 1:36 |
  | Solar Lobby   | Panel Keys   | Bright | 118 | 1:24 |
  | Soft Terminal | Route State  | Calm   | 76  | 1:48 |

- 곡이 끝나면 다음 곡을 선택하고 멈춘다. 자동으로 이어서 재생하지는 않는다.

### 설정 `/settings`

제목 "Settings"와 "Settings configuration will be available here." 문구만 있다.

## 반응형 분기점

| 위치                | 기준                               | 값          |
| ------------------- | ---------------------------------- | ----------- |
| Layout Drawer       | MUI `theme.breakpoints.down("md")` | 900px       |
| 대시보드 카드 열 수 | MUI `xs`·`sm`·`md`                 | 0·600·900px |
| 데모 플레이어       | `window.innerWidth < 900`          | 900px       |

이전 README에 적힌 "960px"은 MUI v4 기준 값이라 틀렸다. MUI v7의 `md`는 900px이다.

## UI 언어

| 언어   | 화면·요소                                                                                      |
| ------ | ---------------------------------------------------------------------------------------------- |
| 영어   | 로그인(제목, 입력란, 버튼, 오류), 대시보드, 메뉴, AppBar, 음악 목록, 음악 등록, 플레이어, 설정 |
| 한국어 | 회원가입 화면 전체, 로그인 화면의 회원가입 링크 문구                                           |

`index.html`의 `lang`은 `en`이고 문서 제목은 `front-admin-react`다. UI 언어를 정하는 일은 [기획 이전 문서](handoff.md#4-대상-프로젝트에서-정할-것)의 결정 항목에 넣었다.
