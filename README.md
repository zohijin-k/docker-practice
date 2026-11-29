## 실습 03
### Docker Practice — Nginx 정적 웹페이지 컨테이너

report: [202413123_조이진_웹설13_Docker.pdf](202413123_%EC%A1%B0%EC%9D%B4%EC%A7%84_%EC%9B%B9%EC%84%A413_Docker.pdf)

#### 1. 프로젝트 소개

정적 HTML 페이지를 Nginx 이미지에 넣어 Docker 컨테이너로 실행한 실습 프로젝트입니다. 실습 과정과 결과는 위 보고서 PDF에 정리했습니다.

#### 2. 개발 환경

- Docker Desktop (Client·Server 29.9.3)
- 기본 이미지: `nginx:1.28-alpine`
- macOS (Apple Silicon, arm64)
- 볼륨, 바인드 마운트, Docker Compose는 사용하지 않음

#### 3. 실행 방법

1. Docker Desktop을 실행합니다.
2. 프로젝트 폴더에서 이미지를 빌드합니다.
   ```bash
   docker build -t wsd13ko:v2 .
   ```
3. 컨테이너를 실행합니다.
   ```bash
   docker run -d --name wsd13ko-v2 -p 127.0.0.1:18383:80 wsd13ko:v2
   ```
4. 서버 주소: `http://127.0.0.1:18383` (`Release v2 is online.`이 표시됩니다)
5. 실습을 마치면 컨테이너와 이미지를 정리합니다.
   ```bash
   docker stop wsd13ko-v2 && docker rm wsd13ko-v2
   docker image rm wsd13ko:v2
   ```

#### 4. 파일 구성

| 파일 | 내용 |
|---|---|
| `Dockerfile` | `FROM nginx:1.28-alpine`, `COPY index.html /usr/share/nginx/html/index.html` |
| `.dockerignore` | 빌드할 때 `Dockerfile`과 `index.html`만 포함 |
| `index.html` | 실습 페이지 (최종 상태는 v2) |
| `README.txt` | 자료에서 제공한 시작 안내 |

#### 5. v1과 v2

- `index.html`의 h1 한 줄만 `Release v1 is online.`에서 `Release v2 is online.`으로 바꿨습니다.
- v1은 Git 태그 `lab-v1`, v2는 `lab-v2`로 남겼습니다.

```bash
git diff lab-v1 lab-v2 -- index.html
```
