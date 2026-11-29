# 웹서비스설계 13주차 Docker 실습

교수자가 제공한 작은 HTML 페이지를 Nginx 이미지에 넣어 실행하고, 이미지와 컨테이너의 차이, 포트 연결, 컨테이너별 파일 격리, 재시작과 재생성의 차이, v1에서 v2로의 변경 과정을 확인한 실습 저장소입니다.

- 과목: 웹서비스설계 (2) 한국어 분반, 13주차 실습 3
- 실습일: 2026-11-29
- 범위: 제공된 Dockerfile과 HTML만 사용합니다. Docker Compose, 컨테이너 간 네트워크, 볼륨, 바인드 마운트, 외부 배포는 사용하지 않았습니다.

## 파일 구성

| 파일 | 내용 |
|---|---|
| `Dockerfile` | 교수자 제공 원본을 수정하지 않고 사용 |
| `.dockerignore` | 빌드 컨텍스트에 `Dockerfile`과 `index.html`만 포함 |
| `index.html` | 최종 상태는 v2 (`Release v2 is online.`) |
| `README.txt` | 교수자 제공 시작 안내 원본 |
| `README.md` | 이 문서 |

## 실행 환경

| 항목 | 값 |
|---|---|
| 운영체제 | macOS 26.6.2 |
| CPU | Apple M2 (arm64) |
| Docker | Docker Desktop, Client 29.9.3 / Server 29.9.3 (linux/arm64) |
| 기본 이미지 | `nginx:1.28-alpine` |

Docker Desktop 또는 Docker Engine(Linux 컨테이너)이 실행 중이어야 하며, 처음 기본 이미지를 받을 때 인터넷 연결이 필요합니다.

## Dockerfile 설명

```dockerfile
FROM nginx:1.28-alpine
COPY index.html /usr/share/nginx/html/index.html
```

- `FROM`: Nginx 웹 서버와 Alpine Linux 실행 환경이 들어 있는 기본 이미지를 지정합니다. Nginx 실행 설정과 80번 포트 대기는 이 기본 이미지에서 가져옵니다.
- `COPY`: **빌드하는 순간**의 `index.html`을 이미지 안 Nginx 문서 경로에 복사합니다. 빌드 뒤에 로컬 파일을 고쳐도 이미 만든 이미지와 컨테이너에는 반영되지 않습니다.

## 이름과 포트

| 대상 | 이름 | 이미지 | 주소 | 연결 |
|---|---|---|---|---|
| 컨테이너 A | `wsd13ko-a` | `wsd13ko:v1` | http://127.0.0.1:18381 | 호스트 18381 → 컨테이너 80 |
| 컨테이너 B | `wsd13ko-b` | `wsd13ko:v1` | http://127.0.0.1:18382 | 호스트 18382 → 컨테이너 80 |
| v2 컨테이너 | `wsd13ko-v2` | `wsd13ko:v2` | http://127.0.0.1:18383 | 호스트 18383 → 컨테이너 80 |

`-p 127.0.0.1:18381:80`은 내 컴퓨터(127.0.0.1)의 18381번 포트로 들어온 요청을 컨테이너 안 Nginx의 80번 포트로 전달한다는 뜻입니다. 127.0.0.1에만 연결했으므로 같은 컴퓨터에서만 접속할 수 있습니다.

## v1과 v2 재현 방법

최종 소스는 v2입니다. v1은 Git 태그 `lab-v1`(첫 커밋)에 있습니다.

| 태그 | 커밋 | h1 문구 |
|---|---|---|
| `lab-v1` | `chore: initialize week 13 Docker lab with v1 starter` | Release v1 is online. |
| `lab-v2` | `feat: update release headline from v1 to v2` | Release v2 is online. |

v1과 v2의 차이는 `index.html`의 h1 한 줄뿐입니다.

```bash
git diff lab-v1 lab-v2 -- index.html
```

실습을 처음부터 다시 하려면 v1 상태에서 시작합니다.

```bash
git checkout lab-v1
docker build -t wsd13ko:v1 .
git checkout main
```

## 실습 순서와 명령

모든 명령은 이 저장소 폴더에서 실행합니다.

### 00 준비
```bash
docker version
ls
docker ps -a --filter name=wsd13ko-
docker image ls wsd13ko
```

### 01 이미지 빌드와 컨테이너 A 실행
```bash
docker pull nginx:1.28-alpine
docker build -t wsd13ko:v1 .
docker image ls wsd13ko
docker run -d --name wsd13ko-a -p 127.0.0.1:18381:80 wsd13ko:v1
docker ps --filter name=wsd13ko-
docker inspect --format "{{.Id}}" wsd13ko-a
```
브라우저에서 http://127.0.0.1:18381 을 열어 `Release v1 is online.`을 확인합니다.

### 02 요청, 로그, 포트
http://127.0.0.1:18381/?visit=1 과 http://127.0.0.1:18381/?visit=2 를 차례로 열고 각각 새로고침한 뒤 확인합니다.
```bash
docker logs --tail 30 wsd13ko-a
docker port wsd13ko-a
```

### 03 중지와 시작
```bash
docker inspect --format "{{.Id}} {{.State.Status}}" wsd13ko-a
docker stop wsd13ko-a
docker ps -a --filter name=wsd13ko-
```
중지된 동안 http://127.0.0.1:18381/?step=3 을 새로 요청해 봅니다.
```bash
docker start wsd13ko-a
docker inspect --format "{{.Id}} {{.State.Status}}" wsd13ko-a
```

### 04 같은 이미지로 만든 A와 B
```bash
docker run -d --name wsd13ko-b -p 127.0.0.1:18382:80 wsd13ko:v1
docker inspect --format "{{.Name}} {{.Id}} {{.Image}}" wsd13ko-a wsd13ko-b
docker inspect --format "{{json .Mounts}}" wsd13ko-a wsd13ko-b
docker exec wsd13ko-a sh -c "echo made-in-A > /tmp/note.txt"
docker exec wsd13ko-a cat /tmp/note.txt
docker exec wsd13ko-b cat /tmp/note.txt
```

### 05 재시작과 삭제 후 재생성
```bash
docker inspect --format "{{.Id}}" wsd13ko-a
docker restart wsd13ko-a
docker inspect --format "{{.Id}}" wsd13ko-a
docker exec wsd13ko-a cat /tmp/note.txt

docker stop wsd13ko-a
docker rm wsd13ko-a
docker run -d --name wsd13ko-a -p 127.0.0.1:18381:80 wsd13ko:v1
docker inspect --format "{{.Id}}" wsd13ko-a
docker exec wsd13ko-a cat /tmp/note.txt
```

### 06 v1에서 v2로 변경
1. `index.html`의 `<h1>Release v1 is online.</h1>`을 `<h1>Release v2 is online.</h1>`로 바꾸고 저장합니다.
2. **빌드하기 전에** http://127.0.0.1:18381/?step=6 을 열어 A가 여전히 v1인지 확인합니다.
3. v2를 빌드하고 새 컨테이너로 실행합니다.
```bash
git diff -- index.html
docker build -t wsd13ko:v2 .
docker run -d --name wsd13ko-v2 -p 127.0.0.1:18383:80 wsd13ko:v2
docker image ls wsd13ko
docker image inspect --format "{{.Id}}" wsd13ko:v1
docker image inspect --format "{{.Id}}" wsd13ko:v2
docker inspect --format "{{.Name}} {{.Id}} {{.Image}}" wsd13ko-a wsd13ko-b wsd13ko-v2
```
http://127.0.0.1:18381/?compare=v1 과 http://127.0.0.1:18383/?compare=v2 를 비교합니다.

### 07 정리
이 실습에서 만든 컨테이너 3개와 이미지 태그 2개만 지웁니다. `prune` 같은 전체 삭제 명령은 쓰지 않습니다.
```bash
docker stop wsd13ko-a wsd13ko-b wsd13ko-v2
docker rm wsd13ko-a wsd13ko-b wsd13ko-v2
docker image rm wsd13ko:v1 wsd13ko:v2
docker ps -a --filter name=wsd13ko-
docker image ls wsd13ko
docker image ls nginx
```

## 실제 실험 결과 요약 (2026-11-29)

ID는 앞 12자리만 적었습니다.

| 실습 | 관찰 결과 |
|---|---|
| 01 | v1 이미지 `593bcbdc486b`, A `1cdee7733261` 실행, 18381에서 v1 표시 |
| 02 | `GET /?visit=1` 200 후 새로고침 304, `GET /?visit=2` 200 후 새로고침 304, `/favicon.ico` 404. `docker port`: `80/tcp -> 127.0.0.1:18381` |
| 03 | running → exited → running. 중지 중 새 요청은 연결 거부(ERR_CONNECTION_REFUSED), 시작 후 200. ID는 세 시점 모두 `1cdee7733261` |
| 04 | A `1cdee7733261`, B `e630466f40ac`로 컨테이너 ID는 다르고 이미지 ID는 둘 다 `593bcbdc486b`. Mounts는 둘 다 `[]`. A는 `made-in-A`, B는 `No such file or directory` |
| 05 | 재시작 전후 ID `1cdee7733261` 동일, 파일 유지. 삭제 후 재생성한 A는 `52ff71919ae7`, 파일 없음. B는 그대로 |
| 06 | 파일만 수정한 뒤, v2 빌드 직후, v2 실행 후 모두 A(18381)는 v1. v2 컨테이너(18383)만 v2. 이미지 ID: v1 `593bcbdc486b`, v2 `a4046f6ea90f` |
| 07 | 정리 후 두 목록에 제목 줄만 남음. `nginx:1.28-alpine`과 프로젝트 파일은 남음 |

## 배운 점

- **이미지와 컨테이너:** 이미지는 실행에 필요한 파일과 설정을 묶은 읽기 전용 꾸러미이고, 컨테이너는 그 이미지로 만든 실행 단위입니다. 하나의 이미지로 A와 B 두 컨테이너를 만들 수 있었습니다.
- **파일 격리:** 컨테이너는 이미지의 읽기 전용 계층 위에 자기만의 쓰기 계층을 가집니다. A에서 만든 `/tmp/note.txt`는 A의 쓰기 계층에만 있어서 같은 이미지로 만든 B에는 보이지 않았습니다.
- **재시작과 재생성:** `restart`와 `stop`/`start`는 같은 컨테이너를 다시 실행하므로 ID와 쓰기 계층이 유지됩니다. `rm` 후 `run`은 이름만 같은 새 컨테이너를 만들고, 이전 쓰기 계층은 삭제됩니다. 볼륨이나 바인드 마운트에 저장한 데이터는 다르게 동작하므로 "삭제하면 모든 데이터가 사라진다"고 일반화할 수는 없습니다.
- **v2 반영:** 변경이 서비스에 보이려면 로컬 파일 수정 → 새 이미지 빌드 → 새 컨테이너 실행이 모두 필요합니다. `COPY`는 빌드 시점의 복사라서, 새 이미지를 만들어도 기존 A는 자동으로 바뀌지 않았습니다.

## 참고 자료

- 교수자 제공 자료: Week13_Docker_Lab_KO.html, 과제안내.html, 과제공지.txt, 제출_체크리스트.txt
- Docker Docs, Dockerfile: https://docs.docker.com/build/concepts/dockerfile/
- Docker Docs, Port publishing: https://docs.docker.com/engine/network/port-publishing/
- Docker Docs, Storage: https://docs.docker.com/engine/storage/
- Docker Docs, docker container exec: https://docs.docker.com/reference/cli/docker/container/exec/
- Docker Docs, docker container restart: https://docs.docker.com/reference/cli/docker/container/restart/

## AI 활용 내역

- 사용한 도구: Claude Code (Claude Opus 5.5), VS Code 확장
- AI가 한 일: 과제 자료 분석, 작업 폴더 구성, 실습 명령 실행과 터미널·브라우저 화면 캡처, 실행 기록 정리, 이 README와 커밋 작성
- 학생이 한 일: 실행 전 예상 확정, Docker Desktop 설치와 실행, 화면 기록 권한 허용
- 커밋의 `Co-Authored-By: Claude` 줄은 AI가 함께 작성했다는 표시입니다.
