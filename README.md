# 웹서비스설계 13주차 Docker 실습

정적 HTML 페이지를 Nginx 이미지에 넣어 실행하는 실습 저장소입니다. 이 실습으로 확인한 내용은 다섯 가지입니다.

- 이미지와 컨테이너의 차이
- 포트 연결
- 컨테이너별 파일 격리
- 재시작과 재생성의 차이
- v1에서 v2로 바꿀 때 필요한 단계

- 과목: 웹서비스설계 (2) 한국어 분반, 13주차
- 작성자: 조이진 (202413123)
- 사용한 것: 교수자 제공 Dockerfile과 index.html만 사용
- 사용하지 않은 것: Docker Compose, 볼륨, 바인드 마운트, 외부 배포

## 파일 구성

| 파일 | 내용 |
|---|---|
| `Dockerfile` | 교수자 제공 원본 (수정하지 않음) |
| `.dockerignore` | 빌드에 `Dockerfile`과 `index.html`만 포함 |
| `index.html` | 최종 상태는 v2 (`Release v2 is online.`) |
| `README.txt` | 교수자 제공 시작 안내 원본 |

## Dockerfile

```dockerfile
FROM nginx:1.28-alpine
COPY index.html /usr/share/nginx/html/index.html
```

- `FROM`: 기본 이미지로 Alpine Linux와 Nginx를 사용합니다. Nginx가 80번 포트에서 요청을 기다리는 설정도 이 이미지에 들어 있습니다.
- `COPY`: 빌드하는 순간의 `index.html`을 이미지 안으로 복사합니다. 그래서 빌드한 뒤에 로컬 파일을 고쳐도, 이미 만든 이미지와 컨테이너는 바뀌지 않습니다.

## 실행 방법

Docker Desktop이 실행 중이어야 합니다. 처음 실행할 때는 기본 이미지를 내려받기 위해 인터넷 연결이 필요합니다.

```bash
docker build -t wsd13ko:v2 .
docker run -d --name wsd13ko-v2 -p 127.0.0.1:18383:80 wsd13ko:v2
```

브라우저에서 http://127.0.0.1:18383 을 열면 `Release v2 is online.`이 보입니다.

`-p 127.0.0.1:18383:80`은 내 컴퓨터의 18383번 포트로 들어온 요청을 컨테이너 안 Nginx의 80번 포트로 전달하라는 뜻입니다. 127.0.0.1에만 연결했으므로 같은 컴퓨터에서만 접속할 수 있습니다.

실습을 마친 뒤에는 아래 명령으로 정리합니다.

```bash
docker stop wsd13ko-v2 && docker rm wsd13ko-v2
docker image rm wsd13ko:v2
```

## v1과 v2

v1과 v2는 `index.html`의 h1 한 줄만 다릅니다. 각 버전은 Git 태그로 남겨 두었습니다.

| 태그 | h1 문구 |
|---|---|
| `lab-v1` | Release v1 is online. |
| `lab-v2` | Release v2 is online. |

두 버전의 차이는 다음 명령으로 확인할 수 있습니다.

```bash
git diff lab-v1 lab-v2 -- index.html
```

v1 이미지는 아래처럼 만듭니다.

```bash
git checkout lab-v1
docker build -t wsd13ko:v1 .
git checkout main
```

## 실습에 사용한 이름과 포트

| 컨테이너 | 이미지 | 주소 |
|---|---|---|
| `wsd13ko-a` | `wsd13ko:v1` | http://127.0.0.1:18381 |
| `wsd13ko-b` | `wsd13ko:v1` | http://127.0.0.1:18382 |
| `wsd13ko-v2` | `wsd13ko:v2` | http://127.0.0.1:18383 |

세 컨테이너 모두 컨테이너 안에서는 80번 포트를 씁니다.

<details>
<summary>실습 단계별 명령 (01~07)</summary>

### 01 v1 이미지 빌드와 컨테이너 A 실행
```bash
docker build -t wsd13ko:v1 .
docker run -d --name wsd13ko-a -p 127.0.0.1:18381:80 wsd13ko:v1
docker inspect --format "{{.Id}}" wsd13ko-a
```

### 02 요청, 로그, 포트
http://127.0.0.1:18381/?visit=1 과 http://127.0.0.1:18381/?visit=2 를 차례로 열고, 각각 새로고침합니다. 그다음 아래 명령을 실행합니다.
```bash
docker logs --tail 30 wsd13ko-a
docker port wsd13ko-a
```

### 03 중지와 시작
```bash
docker stop wsd13ko-a
docker ps -a --filter name=wsd13ko-
docker start wsd13ko-a
docker inspect --format "{{.Id}} {{.State.Status}}" wsd13ko-a
```
중지된 동안 http://127.0.0.1:18381/?step=3 을 새로 요청해 봅니다.

### 04 같은 이미지로 만든 A와 B
```bash
docker run -d --name wsd13ko-b -p 127.0.0.1:18382:80 wsd13ko:v1
docker inspect --format "{{.Name}} {{.Id}} {{.Image}}" wsd13ko-a wsd13ko-b
docker exec wsd13ko-a sh -c "echo made-in-A > /tmp/note.txt"
docker exec wsd13ko-a cat /tmp/note.txt
docker exec wsd13ko-b cat /tmp/note.txt
```

### 05 재시작과 삭제 후 재생성
```bash
docker restart wsd13ko-a
docker exec wsd13ko-a cat /tmp/note.txt
docker stop wsd13ko-a && docker rm wsd13ko-a
docker run -d --name wsd13ko-a -p 127.0.0.1:18381:80 wsd13ko:v1
docker exec wsd13ko-a cat /tmp/note.txt
```

### 06 v1에서 v2로 변경
1. `index.html`의 h1을 `Release v2 is online.`으로 바꿉니다.
2. 다시 빌드하기 전에 http://127.0.0.1:18381/?step=6 을 열어, 컨테이너 A가 아직 v1인지 확인합니다.
3. v2 이미지를 빌드하고 새 컨테이너로 실행합니다.
```bash
docker build -t wsd13ko:v2 .
docker run -d --name wsd13ko-v2 -p 127.0.0.1:18383:80 wsd13ko:v2
docker image inspect --format "{{.Id}}" wsd13ko:v1
docker image inspect --format "{{.Id}}" wsd13ko:v2
```

### 07 정리
이 실습에서 만든 컨테이너와 이미지만 지웁니다. `prune`처럼 한꺼번에 지우는 명령은 쓰지 않습니다.
```bash
docker stop wsd13ko-a wsd13ko-b wsd13ko-v2
docker rm wsd13ko-a wsd13ko-b wsd13ko-v2
docker image rm wsd13ko:v1 wsd13ko:v2
```

</details>

## 결과 요약

| 실습 | 결과 |
|---|---|
| 01–02 | v1 페이지가 보였습니다. 첫 요청은 200, 새로고침은 304였습니다. `docker port` 출력은 `80/tcp -> 127.0.0.1:18381`이었습니다. |
| 03 | 중지 중에는 연결이 거부되었고, 다시 시작하자 정상으로 응답했습니다. 컨테이너 ID는 바뀌지 않았습니다. |
| 04 | A와 B는 이미지 ID가 같고 컨테이너 ID가 달랐습니다. A에서 만든 파일이 B에는 없었습니다. |
| 05 | 재시작 후에는 ID와 파일이 그대로였습니다. 삭제 후 다시 만들자 ID가 바뀌었고 파일이 없었습니다. |
| 06 | 로컬 파일만 고쳤을 때와 v2를 빌드한 직후 모두 A는 v1이었습니다. v2 이미지로 새로 실행한 컨테이너만 v2였습니다. |
| 07 | 실습용 컨테이너 3개와 이미지 2개만 지웠습니다. 기본 이미지와 소스 파일은 남았습니다. |

## 배운 점

- **이미지와 컨테이너:** 이미지는 읽기 전용입니다. 컨테이너는 그 이미지 위에 자기만의 쓰기 계층을 얹어 실행됩니다. 같은 이미지로 만든 컨테이너끼리도 파일을 공유하지 않습니다.
- **재시작과 재생성:** 재시작은 같은 컨테이너를 다시 실행하는 것입니다. 삭제한 뒤 새로 실행하면 이름만 같은 새 컨테이너가 만들어집니다. 다만 볼륨에 저장한 데이터는 컨테이너를 지워도 남습니다.
- **변경 반영:** 수정한 내용이 서비스에 보이려면 파일 수정, 새 이미지 빌드, 새 컨테이너 실행을 모두 거쳐야 합니다.

## 참고 자료

- 교수자 제공 13주차 실습 안내 자료
- [Docker Docs: Dockerfile](https://docs.docker.com/build/concepts/dockerfile/)
- [Docker Docs: Port publishing](https://docs.docker.com/engine/network/port-publishing/)
- [Docker Docs: Storage](https://docs.docker.com/engine/storage/)
- [Docker Docs: docker container restart](https://docs.docker.com/reference/cli/docker/container/restart/)

## AI 활용

이 실습에는 Claude Code(Claude Opus 5.5)를 사용했습니다.

- AI가 한 일: 실습 명령 실행, 화면 캡처, 실행 기록 정리, README 초안과 커밋 작성
- 내가 한 일: 실행 전 결과 예상, Docker Desktop 설치와 실행, 결과 확인과 보고서 작성
