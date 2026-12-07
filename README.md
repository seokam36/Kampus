# Kampus - 외국인 유학생 커뮤니티

같은 학교 유학생 선배들의 경험이 쌓이는 커뮤니티입니다. 학교별 게시판, 비자 후기와 일정 알림, 중고거래를 웹과 안드로이드 앱에서 쓸 수 있습니다.

## 프로젝트 소개

### 주제
한국 대학에 다니는 외국인 유학생을 위한 커뮤니티 서비스입니다. 현재 경희대, 고려대, 성균관대, 연세대, 한양대 게시판이 있습니다.

### 배경
- 비자 준비나 학교생활에는 먼저 겪어 본 선배의 경험이 도움이 됩니다. 이 경험을 학교별로 모아 두려고 했습니다.
- 학교 메일만으로는 유학생인지 알 수 없어서, 표준입학허가서로 유학생과 학교를 함께 확인합니다.
- 졸업하거나 귀국하는 선배의 물건을 새로 온 후배에게 넘길 수 있도록 중고거래를 넣었습니다.

### 개발 방식
Claude Code를 활용해 바이브 코딩으로 만든 1인 학습 프로젝트입니다. 게시판 CRUD에서 시작해 기능을 하나씩 추가하고 배포했습니다.

작업은 `계획 → 구현 → 테스트 → 리뷰 → 배포` 순서로 진행했고, 단계마다 역할을 나눈 AI 에이전트를 썼습니다. 에이전트 설정은 [.claude/agents](.claude/agents), 작업 규칙은 [CLAUDE.md](CLAUDE.md)에 있습니다.

## 주요 기능

| 기능 | 설명 |
|---|---|
| 회원 | 가입, 로그인, 토큰 자동 재발급, 닉네임·비밀번호 변경, 탈퇴 |
| 유학생 인증 | 허가서 사진의 글자를 읽어 조건이 모두 맞으면 자동 승인하고, 아니면 관리자가 심사 |
| 학교별 게시판 | 글, 말머리, 댓글, 공감 |
| 비자 후기 | 후기 작성과 검색 조건, 학교·비자 종류별 평균 처리 기간 통계 |
| 비자 일정 | 만료일에 맞춘 할 일 안내, 안드로이드 푸시 알림 |
| 중고거래·나눔 | 사진 업로드, 판매 상태 관리, 판매자에게 쪽지 보내기 |
| AI 챗봇 | "3만 원 이하 자전거 있어?"처럼 물으면 중고 글을 찾아 답변 |
| 신고·관리자 | 글·댓글·중고 글·대화 신고, 부적절한 중고 사진 자동 검사 |

## 기술 스택

| 구분 | 기술 |
|---|---|
| 백엔드 | Java 21, Spring Boot 4.1, Spring Security(JWT), Spring Data JPA, Flyway |
| 데이터 | PostgreSQL 17, Redis 8, Amazon S3 |
| 웹·앱 | Flutter 3.50 (웹과 안드로이드가 같은 코드 사용) |
| 외부 API | Gemini(챗봇), Google Cloud Vision(허가서 판독·사진 검사), Firebase Cloud Messaging(푸시) |
| 인프라 | AWS EC2, Docker Compose, nginx, Cloudflare DNS, Let's Encrypt |
| CI/CD | GitHub Actions, Docker Hub |
| 테스트 | JUnit 5, Testcontainers, Flutter Test, Playwright, k6 |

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
