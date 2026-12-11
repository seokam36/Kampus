# Kampus - 외국인 유학생 커뮤니티

![Java](https://img.shields.io/badge/Java_21-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_4.1-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![AWS](https://img.shields.io/badge/AWS_EC2·S3-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

같은 학교 유학생 선배들의 경험이 쌓이는 커뮤니티입니다. 학교별 게시판, 비자 후기와 일정 알림, 중고거래를 웹과 안드로이드 앱에서 쓸 수 있습니다.

🔗 **사이트**: [kampus.seokam36.com](https://kampus.seokam36.com)

## 프로젝트 소개

### 주제
한국 대학에 다니는 외국인 유학생을 위한 커뮤니티 서비스입니다. 현재 경희대, 고려대, 성균관대, 연세대, 한양대 게시판이 있습니다.

### 배경
- 비자 준비나 학교생활에는 먼저 겪어 본 선배의 경험이 도움이 됩니다. 이 경험을 학교별로 모아 두려고 했습니다.
- 학교 메일만으로는 유학생인지 알 수 없어서, 표준입학허가서로 유학생과 학교를 함께 확인합니다.
- 졸업하거나 귀국하는 선배의 물건을 새로 온 후배에게 넘길 수 있도록 중고거래를 넣었습니다.

### 개발 방식
Claude Code를 활용해 바이브 코딩으로 만든 1인 학습 프로젝트입니다. 게시판 CRUD에서 시작해 기능을 하나씩 추가하고 배포했습니다.

작업은 `계획 → 구현 → 테스트 → 리뷰 → 배포` 순서로 진행했고, 단계마다 역할을 나눈 AI 에이전트를 썼습니다.

<p align="center">
  <img src="docs/images/agent-loop.svg" alt="Claude Code 에이전트가 planner, research, build, tester, review, deploy 순서로 원을 그리며 도는 작업 흐름" width="560">
</p>

- 에이전트마다 할 일과 쓸 수 있는 도구를 나눴습니다. 예를 들어 review는 코드를 읽기만 하고 고치지 않습니다.
- 테스트가 실패하거나 리뷰에서 필수 수정이 나오면 build로 돌아가 고친 뒤 다시 검사합니다.
- 계획, 커밋, 배포는 사람이 확인하고 승인해야 다음으로 넘어갑니다.

**에이전트 설정 파일** (각 에이전트의 역할·쓸 수 있는 도구·지침을 적은 문서)

- [planner](.claude/agents/planner.md): 완료 조건 정리
- [research](.claude/agents/research.md): 공식 문서 확인
- [build](.claude/agents/build.md): 코드 구현
- [tester](.claude/agents/tester.md): 테스트 작성·실행
- [review](.claude/agents/review.md): 코드 검토
- [deploy](.claude/agents/deploy.md): 배포 설정

작업 규칙은 [CLAUDE.md](CLAUDE.md)에 정리해 두었습니다.

## 주요 기능

<table>
  <tr>
    <td align="center"><b>학교별 게시판</b></td>
    <td align="center"><b>비자 후기 통계</b></td>
  </tr>
  <tr>
    <td><img src="docs/images/board.png" alt="학교별 게시판 화면" width="400"></td>
    <td><img src="docs/images/visa-stats.png" alt="비자 후기 통계 화면" width="400"></td>
  </tr>
  <tr>
    <td align="center"><b>중고거래·나눔</b></td>
    <td align="center"><b>AI 챗봇</b></td>
  </tr>
  <tr>
    <td><img src="docs/images/market.png" alt="중고거래 목록 화면" width="400"></td>
    <td><img src="docs/images/chatbot.png" alt="중고 글 AI 챗봇 화면" width="400"></td>
  </tr>
</table>

<sub>화면의 글·닉네임·숫자는 캡처용 예시 데이터입니다.</sub>

| 기능 | 설명 |
|---|---|
| 회원 | 가입, 로그인, 토큰 자동 재발급, 닉네임·비밀번호 변경, 탈퇴 |
| 유학생 인증 | 허가서 사진의 글자를 읽어 조건이 모두 맞으면 자동 승인하고, 아니면 관리자가 심사 |
| 학교별 게시판 | 글, 말머리, 댓글, 공감 |
| 비자 후기 | 후기 작성과 검색 조건, 학교·비자 종류별 평균 처리 기간 통계 |
| 비자 일정 | 만료일에 맞춘 할 일 안내, 안드로이드 푸시 알림 |
| 중고거래·나눔 | 사진 업로드, 판매 상태 관리, 판매자에게 쪽지 보내기 |
| AI 챗봇 | "3만 원 이하 자전거 있어?"처럼 물으면 중고 글을 찾아 답변 |

## 기술 스택

<table>
<tr>
<td width="90"><b>백엔드</b></td>
<td>
<img src="https://skillicons.dev/icons?i=java,spring&perline=10" height="44" alt=""><br>
<img src="https://img.shields.io/badge/Java_21-ED8B00?style=flat-square" alt="Java 21">
<img src="https://img.shields.io/badge/Spring_Boot_4.1-6DB33F?style=flat-square" alt="Spring Boot 4.1">
<img src="https://img.shields.io/badge/Spring_Security_(JWT)-6DB33F?style=flat-square&logo=springsecurity&logoColor=white" alt="Spring Security (JWT)">
<img src="https://img.shields.io/badge/Spring_Data_JPA-6DB33F?style=flat-square" alt="Spring Data JPA">
<img src="https://img.shields.io/badge/Flyway-CC0200?style=flat-square&logo=flyway&logoColor=white" alt="Flyway">
</td>
</tr>
<tr>
<td width="90"><b>데이터</b></td>
<td>
<img src="https://skillicons.dev/icons?i=postgres,redis,aws&perline=10" height="44" alt=""><br>
<img src="https://img.shields.io/badge/PostgreSQL_17-4169E1?style=flat-square" alt="PostgreSQL 17">
<img src="https://img.shields.io/badge/Redis_8-DC382D?style=flat-square" alt="Redis 8">
<img src="https://img.shields.io/badge/Amazon_S3-569A31?style=flat-square&logo=amazons3&logoColor=white" alt="Amazon S3">
</td>
</tr>
<tr>
<td width="90"><b>웹·앱</b></td>
<td>
<img src="https://skillicons.dev/icons?i=flutter,dart&perline=10" height="44" alt=""><br>
<img src="https://img.shields.io/badge/Flutter_3.50-02569B?style=flat-square" alt="Flutter 3.50">
<img src="https://img.shields.io/badge/웹·안드로이드_같은_코드-555555?style=flat-square" alt="웹·안드로이드 같은 코드">
</td>
</tr>
<tr>
<td width="90"><b>외부 API</b></td>
<td>
<img src="https://skillicons.dev/icons?i=gcp,firebase&perline=10" height="44" alt=""><br>
<img src="https://img.shields.io/badge/Gemini_(챗봇)-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini (챗봇)">
<img src="https://img.shields.io/badge/Google_Cloud_Vision-4285F4?style=flat-square&logo=googlecloud&logoColor=white" alt="Google Cloud Vision">
<img src="https://img.shields.io/badge/Firebase_Cloud_Messaging_(푸시)-DD2C00?style=flat-square&logo=firebase&logoColor=white" alt="Firebase Cloud Messaging (푸시)">
</td>
</tr>
<tr>
<td width="90"><b>인프라</b></td>
<td>
<img src="https://skillicons.dev/icons?i=aws,docker,nginx,cloudflare&perline=10" height="44" alt=""><br>
<img src="https://img.shields.io/badge/AWS_EC2-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="AWS EC2">
<img src="https://img.shields.io/badge/Docker_Compose-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker Compose">
<img src="https://img.shields.io/badge/nginx-009639?style=flat-square&logo=nginx&logoColor=white" alt="nginx">
<img src="https://img.shields.io/badge/Cloudflare_DNS-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare DNS">
<img src="https://img.shields.io/badge/Let's_Encrypt-003A70?style=flat-square&logo=letsencrypt&logoColor=white" alt="Let's Encrypt">
</td>
</tr>
<tr>
<td width="90"><b>CI/CD</b></td>
<td>
<img src="https://skillicons.dev/icons?i=githubactions,docker&perline=10" height="44" alt=""><br>
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions">
<img src="https://img.shields.io/badge/Docker_Hub-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker Hub">
</td>
</tr>
<tr>
<td width="90"><b>테스트</b></td>
<td>
<img src="https://img.shields.io/badge/JUnit_5-25A162?style=flat-square&logo=junit5&logoColor=white" alt="JUnit 5">
<img src="https://img.shields.io/badge/Testcontainers-2496ED?style=flat-square" alt="Testcontainers">
<img src="https://img.shields.io/badge/Flutter_Test-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Flutter Test">
<img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white" alt="Playwright">
<img src="https://img.shields.io/badge/k6-7D64FF?style=flat-square&logo=k6&logoColor=white" alt="k6">
</td>
</tr>
</table>

## 부하 테스트

운영 서버(EC2 t3.micro 1대)에 k6로 동시 사용자를 늘려 가며 요청을 보냈습니다.

```mermaid
xychart-beta
    title "초당 처리량 (막대: 고치기 전, 선: 고친 후)"
    x-axis "동시 사용자" ["80명", "160명", "320명"]
    y-axis "초당 요청 수" 0 --> 350
    bar [79.3, 68.9, 103.5]
    line [79.1, 158.7, 316.6]
```

| 동시 사용자 | 고치기 전 (초당 / p95 / 실패) | 고친 후 (초당 / p95 / 실패) |
|---|---|---|
| 80명 | 79 / 11ms / 0% | 79 / 26ms / 0% |
| 160명 | 69 / **6,051ms** / 1.21% | **159 / 16ms / 0%** |
| 320명 | 104 / **7,275ms** / 0.95% | **317 / 21ms / 0%** |

- **문제**: 160명부터 사용자가 늘어도 처리량이 오르지 않고, 일부 요청은 60초 동안 응답이 없었습니다.
- **원인**: nginx가 요청마다 앱 연결을 새로 만들고 끊어서, 리눅스의 연결 기록표(conntrack)가 꽉 차 새 연결을 버렸습니다.
- **해결**: nginx가 앱 연결을 재사용하도록(upstream keepalive) 바꿨습니다.
- **결과**: 같은 조건에서 320명까지 실패 0%, 처리량 약 3배. 더 올려 보니 초당 약 900건까지 버텼습니다.

자세한 측정 기록: [docs/loadtest.md](docs/loadtest.md)

## 서비스 아키텍처

```mermaid
flowchart TB
    web["웹 브라우저"]
    android["안드로이드 앱"]

    subgraph ec2["AWS EC2 (Docker Compose)"]
        nginx["nginx<br/>HTTPS, Flutter 웹 화면"]
        app["Spring Boot API"]
        db[("PostgreSQL")]
        redis[("Redis<br/>리프레시 토큰, 횟수 제한")]
    end

    s3[("Amazon S3<br/>사진")]
    gemini["Gemini<br/>챗봇"]
    vision["Cloud Vision<br/>허가서 판독, 사진 검사"]
    fcm["FCM<br/>푸시 알림"]

    web -->|HTTPS| nginx
    android -->|HTTPS| nginx
    nginx -->|/api| app
    app --> db
    app --> redis
    app --> s3
    app --> gemini
    app --> vision
    app --> fcm
    fcm -.->|비자 일정 알림| android
```

### 배포 흐름

```mermaid
flowchart LR
    push["main에 push"] --> ci["GitHub Actions<br/>테스트, 빌드"]
    ci --> hub["Docker Hub<br/>이미지 저장"]
    hub --> button["Deploy 버튼<br/>수동 실행"]
    button --> backup["DB 백업"]
    backup --> deploy["EC2 배포"]
    deploy --> health["헬스체크"]
```
