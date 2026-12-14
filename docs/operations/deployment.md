# 배포

최종 갱신: 2026-12-14

정적 빌드를 EC2의 Nginx로 서빙하고, `/api/`를 백엔드로 프록시하는 방식이다. 이전 `DEPLOYMENT.md`의 내용을 한국어로 다시 쓰고 틀린 부분을 고쳤다. **실제 배포는 한 번도 검증하지 않았다.**

## 구성

```text
브라우저 ──HTTPS──> Nginx(EC2)
                    ├─ /api/  → proxy_pass http://localhost:8080/api/   (백엔드)
                    ├─ 정적 자산 → 1년 캐시
                    └─ 그 밖의 경로 → index.html (React Router가 처리)
```

예시 설정은 [`nginx.conf.example`](../../nginx.conf.example)이다.

## 1. 빌드

```sh
npm ci
npm run build        # tsc -b && vite build → dist/
```

결과는 `dist/index.html`, `dist/assets/*.js`·`*.css`, `dist/vite.svg`다. 2026-12-14 빌드에서 JS는 559.52kB(gzip 178.40kB) 한 덩어리였고, Vite가 500kB 경고를 냈다(F-12).

## 2. 업로드

예시 설정의 `root`는 `/var/www/admin-panel/dist`다. **`dist/` 내용을 그 경로에 올린다.** 이전 문서는 `/var/www/admin-panel/`에 올리라고 해서 `root`와 맞지 않았다.

```sh
rsync -avz --delete dist/ <사용자>@<서버>:/var/www/admin-panel/dist/
```

`--delete`는 이전 빌드에서 남은 해시 파일을 지운다. 경로를 바꾸려면 Nginx의 `root`도 함께 바꾼다.

## 3. Nginx 설정

```sh
sudo cp nginx.conf.example /etc/nginx/sites-available/admin-panel
sudo nano /etc/nginx/sites-available/admin-panel     # 아래 항목 수정
sudo ln -s /etc/nginx/sites-available/admin-panel /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

고칠 항목:

| 항목                                     | 내용                                           |
| ---------------------------------------- | ---------------------------------------------- |
| `server_name`                            | 실제 도메인(두 server 블록 모두)               |
| `ssl_certificate`, `ssl_certificate_key` | 인증서 경로                                    |
| `root`                                   | 2단계에서 올린 경로                            |
| `proxy_pass`                             | 백엔드 주소. 기본 `http://localhost:8080/api/` |

예시 설정이 하는 일:

- 80 포트 요청을 HTTPS로 리디렉션한다.
- TLS 1.2·1.3을 쓴다.
- gzip으로 압축한다.
- `/api/`를 프록시한다. Host, X-Real-IP, X-Forwarded-For, X-Forwarded-Proto 헤더와 WebSocket 업그레이드 헤더를 넘긴다.
- `try_files $uri $uri/ /index.html`로 SPA 경로를 처리한다.
- 정적 자산(`js`, `css`, 이미지, 글꼴)에 1년 `immutable` 캐시를 붙인다.
- 보안 헤더(`X-Frame-Options`, `X-Content-Type-Options`, `X-XSS-Protection`)를 붙인다.

## 4. HTTPS 인증서(선택)

```sh
sudo apt-get update
sudo apt-get install certbot python3-certbot-nginx
sudo certbot --nginx -d <도메인>
```

## 개발 환경의 프록시

개발 서버는 [vite.config.ts](../../vite.config.ts)의 `server.proxy`로 `/api`를 넘긴다. 대상은 셸 환경 변수 `VITE_API_BASE_URL`, 없으면 `http://localhost:8080`이다. `.env` 파일 값은 반영되지 않는다([개발 가이드](development.md#환경-변수), F-1).

## 주의 사항

- **루트 경로 배포만 지원한다.** 하위 경로(예: `/admin/`)에 배포하면 문제가 생긴다(F-10).
  - 파비콘 `/vite.svg`, 401 리디렉션 `/login`, BrowserRouter 경로가 모두 루트 기준이다.
  - `base: './'` 때문에 중첩 경로를 새로고침하면 자산을 못 찾을 수 있다.
- **보안 헤더 상속(F-14)**: Nginx는 `location` 블록에 `add_header`가 하나라도 있으면 상위 블록의 `add_header`를 상속하지 않는다. 예시 설정의 정적 자산 `location`에는 `Cache-Control`이 있다. 그래서 JS·CSS·이미지 응답에는 보안 헤더가 빠진다. 필요하면 그 `location`에도 보안 헤더를 다시 적는다.
- `X-XSS-Protection`은 현행 브라우저가 무시한다. 콘텐츠 보안 정책(CSP)을 검토한다.
- 캐시 무효화: Vite가 자산 파일 이름에 해시를 붙인다. `index.html`에는 긴 캐시를 걸지 않는다. 예시 설정은 html을 캐시 대상에서 뺐다.

## 문제 해결

| 증상                         | 확인할 것                                                                                                                |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| 흰 화면                      | 브라우저 콘솔 오류. `root` 경로에 `index.html`과 `assets/`가 있는지. 파일 권한(`sudo chown -R www-data:www-data <root>`) |
| 새로고침 시 404              | `location /`에 `try_files $uri $uri/ /index.html;`이 있는지                                                              |
| API 호출 실패                | 백엔드가 떠 있는지, `proxy_pass` 주소, Nginx 오류 로그                                                                   |
| 로그인 직후 다시 로그인 화면 | 백엔드가 401을 돌려주는지(토큰 형식, 만료). 401이면 클라이언트가 자동으로 로그아웃한다                                   |

로그 확인:

```sh
sudo tail -f /var/log/nginx/access.log
sudo tail -f /var/log/nginx/error.log
```

이전 문서의 `/var/nginx/error.log`는 틀린 경로다.

## 보안

- 운영에서는 HTTPS만 쓴다.
- `.env` 파일을 커밋하지 않는다. `VITE_` 변수는 번들에 들어갈 수 있으니 비밀 값을 넣지 않는다.
- 토큰은 localStorage에 저장된다(F-12). XSS 방어가 중요하다.
- 백엔드 CORS는 필요한 출처만 허용한다. 같은 출처 프록시라면 CORS를 열 필요가 없다.
- 운영 빌드에도 Mock 로그인 버튼이 보인다(F-4). 서버가 모든 API에서 토큰을 검증해야 한다.

## 갱신 배포

1. 최신 `main`(릴리스)을 받는다.
2. `npm ci && npm run build`를 실행한다.
3. `rsync --delete`로 업로드한다.
4. Nginx는 다시 읽을 필요가 없다. 설정을 바꿨을 때만 `nginx -t`와 `reload`를 한다.

자동 배포(CI/CD)는 없다.
