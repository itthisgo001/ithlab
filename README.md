# IT핥기 홈페이지와 강의자료실 (ithlab.kr)

Cloudflare Workers(정적 자산 + `src/index.js`)로 서비스한다. 유튜브 IT핥기 강사 채널의 홈페이지와 수업 자료실이 한 사이트에 있다.

## 주소

| 경로 | 내용 |
|---|---|
| `/` | 홈페이지 (`public/index.html`, `public/css/home.css`) |
| `/class/` | 강의자료실 첫 화면 (`public/class/index.html`, `public/css/style.css`) |
| `/aws/` `/security/` `/kubernetes/` `/cyber/` `/docker/` | 수업 비밀번호 보호 |
| 그 밖의 과목 경로(`/java/` 등) | 파일이 없으면 "준비 중" 화면 |
| `/youtube/` | 홈의 목차(`/#lectures`)로 301 |
| `class.ithlab.kr/…`, `www.ithlab.kr/…` | `ithlab.kr/…`로 308 (`class.ithlab.kr/`은 `/class/`로) |

## 홈페이지에서 자주 고치는 곳 (`public/index.html`)

- **숫자**: 첫 화면 `stats`의 강의 영상 수와 구독자 수.
- **목차**: `toc` 안의 `chap`마다 재생목록 링크와 강 수가 있다. 새 재생목록은 `<li><a href="…" target="_blank" rel="noopener"><b>이름</b><i></i><span>N강</span></a></li>`로 한 줄 더한다(`<i></i>`가 점선 이음줄).
- **다음 라이브**: `id="live"` 절의 `live-when`, `live-title`, `live-desc`.
- **디스코드**: 초대 링크가 생기면 "준비 중" 포스트잇을 지우고 바로 아래 주석의 포스트잇을 살린다.
- **바닥글 사업자 정보**: `ithlab-cbt`의 `apps/core/legal.py`와 같게 둔다.

디자인은 크림색 교실 벽에 나무 틀 초록 칠판을 건 모습이다. 휴대폰 기준이고 768px와 1200px에서 넓힌다. 외부 스크립트와 외부 글꼴은 넣지 않는다.

## 과목 자료

과목 페이지는 `public/<과목>/index.html`에 둔다. 노션 교안 링크는 그 파일에 넣는다.

## 배포

`main`에 푸시하면 Cloudflare가 배포한다. 로컬 확인은 `npx wrangler dev` (Node 22 이상).

## Secrets

Workers 설정의 Variables and Secrets에 Secret 타입으로 등록한다: `AWS_PASSWORD` `SECURITY_PASSWORD` `K8S_PASSWORD` `CYBER_PASSWORD` `DOCKER_PASSWORD`. 값이 없는 과목은 "준비 중" 화면이 나온다. 인증 쿠키는 8시간(Max-Age=28800)이다.

## 도메인

Workers 설정의 Domains & Routes에 `ithlab.kr`, `class.ithlab.kr`, (쓰면) `www.ithlab.kr`을 Custom Domain으로 붙인다. `ithlab.kr`을 붙이기 전에 Cloudflare의 리디렉션 규칙(`ithlab.kr` → `cbt.ithlab.kr`)과 `@` A 레코드(`192.0.2.1`)를 지운다. MX와 TXT 레코드(Email Routing)는 건드리지 않는다.
