## 🛠️ 기본 보안 업데이트 후 Pull 했을시 개인 로컬 세팅해야 할 것들

### 1. 🔑 환경 변수 설정 (IntelliJ Configuration 활용)

민감한 보안 정보를 Git에 푸시하지 않도록, IntelliJ IDEA의 **Run/Debug Configurations**에 직접 환경 변수를 설정해야 합니다.

| 변수 이름 | 값 | 설명 |
| :--- | :--- | :--- |
| `SPRING_MAIL_USERNAME` | (본인 구글 계정) | 메일 발송에 사용할 Gmail 주소 |
| `SPRING_MAIL_PASSWORD` | (앱 비밀번호) | Google 계정 -> 보안 2단계 인증 ->  **앱 비밀번호** |
| `GOOGLE_CLIENT_ID` | (클라이언트 ID) | Google OAuth 클라이언트 ID |
| `GOOGLE_CLIENT_SECRET` | (클라이언트 Secret) | Google OAuth 클라이언트 Secret |
| `SPOTIFY_CLIENT_ID` | (클라이언트 ID) | Spotify OAuth 클라이언트 ID |
| `SPOTIFY_CLIENT_SECRET` | (클라이언트 Secret) | Spotify OAuth 클라이언트 Secret |

> **설정 위치:** IntelliJ IDEA → **Run** → **Edit Configurations...** 에서 해당 설정을 찾아 **Environment variables**에 위 변수들을 입력합니다.

---

### 2. 💾 Redis 서버 설치 및 연동

보안 기능을 위해 인메모리 redis를 넣었으므로 각자 로컬에도 설치해야 합니다.

> [**Redis 설치 가이드 (외부 블로그 링크)**](https://ittrue.tistory.com/318)를 참고하여 Redis 서버를 설치하고 실행해 주세요.