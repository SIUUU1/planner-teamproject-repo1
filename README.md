# WePlan

**개인과 팀의 일정, 목표, 협업을 한곳에서 관리하는 생산성 플랫폼**

할 일과 일정, 목표 달성도를 관리하고 친구 및 스터디 그룹과 게시판, 쪽지, 실시간 채팅을 이용해 소통할 수 있는 풀스택 웹 애플리케이션입니다.

![Java](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.3.2-6DB33F?logo=springboot&logoColor=white)
![React](https://img.shields.io/badge/React-18.3.1-61DAFB?logo=react&logoColor=black)
![Oracle](https://img.shields.io/badge/Oracle-21c-F80000?logo=oracle&logoColor=white)
![MyBatis](https://img.shields.io/badge/MyBatis-3.0.3-555555)

## 프로젝트 개요

| 항목 | 내용 |
| --- | --- |
| 개발 기간 | 2024.07.19 ~ 2024.08.15 |
| 개발 인원 | 3명 |
| 프로젝트 유형 | 팀 프로젝트 · Full Stack |
| 팀원 | [SIUUU1](https://github.com/SIUUU1), [SieunLim2024](https://github.com/SieunLim2024), [UrekMazinoL](https://github.com/UrekMazinoL) |

## 주요 기능

| 기능 | 설명 |
| --- | --- |
| 일정 및 목표 관리 | To-do List, 일정 등록·수정·삭제, 목표 달성 현황 및 시각화 |
| 회원 및 인증 | 일반·소셜 로그인, 회원가입 중복 검사·입력 검증, JWT 인증, 이메일을 통한 계정 복구 |
| 대시보드 | 할 일, 일정, 달성표, 게시글, 날씨 및 명언 조회 |
| 친구 및 스터디 그룹 | 친구 검색·추가·삭제, 그룹 생성 및 가입 신청·수락·거절·추방 |
| 게시판 | 개인·친구·그룹별 게시판, 검색·정렬·페이지네이션, 댓글·대댓글, 파일 첨부 및 다운로드 |
| 커뮤니케이션 | 실시간 오픈 채팅, 보낸·받은 쪽지 조회·검색·답장·읽음 상태, 활동 알림 |
| 결제 및 테마 | PortOne(아임포트) 결제 연동, 사용자 테마 변경 |
| 관리자 | 회원·채팅방·그룹 관리, 공지사항·FAQ·1:1 문의 관리, 회원·결제 통계 |

## 주요 화면

포트폴리오에 수록된 실제 서비스 구현 화면입니다.

| 로그인 및 소셜 로그인 | 회원가입 및 중복 검사 |
| :---: | :---: |
| ![로그인 및 소셜 로그인](docs/images/login.png) | ![회원가입 및 아이디 중복 검사](docs/images/signup.png) |
| **게시판 목록** | **게시글 작성** |
| ![게시판 검색 및 목록](docs/images/board-list.png) | ![React Quill 게시글 작성](docs/images/board-editor.png) |
| **WePlan Pro 결제** | **관리자 고객 문의 답변** |
| ![WePlan Pro 결제](docs/images/payment.png) | ![관리자 고객 문의 답변](docs/images/admin-qna.png) |

<details>
<summary><b>게시글 상세 및 댓글 화면</b></summary>

![게시글 상세 및 댓글](docs/images/board-detail.png)

</details>

## 기술 스택

| 구분 | 기술 |
| --- | --- |
| Frontend | React 18.3.1, JavaScript, HTML5/CSS3, Vite 5, React Router |
| Backend | Java 17, Spring Boot 3.3.2, Spring Security, MyBatis 3.0.3, Maven |
| Database | Oracle Database 21c |
| Authentication | JWT, OAuth 2.0, BCrypt |
| Real-time | WebSocket |
| External API | Google·Naver·Kakao Login, 기상청 단기예보 API, PortOne(Iamport) |
| Libraries | React Quill, Day.js, Nivo, Font Awesome |
| WAS / Tools | Apache Tomcat 10.1.26, STS4, VS Code, Oracle SQL Developer |
| Collaboration | Git, GitHub, Sourcetree |

## 시스템 구성

```mermaid
flowchart LR
    U["사용자"] --> FE["React / Vite"]
    FE <-->|"HTTP API"| BE["Spring Boot"]
    FE <-->|"WebSocket"| BE
    BE --> SEC["Spring Security / JWT"]
    BE <-->|"MyBatis"| DB[("Oracle Database")]
    FE & BE -.-> API["외부 API<br/>소셜 로그인 · 결제 · 날씨"]
```

## 담당 역할 및 기여

**안시우 ([SIUUU1](https://github.com/SIUUU1)) · 팀장 / 풀스택 개발 · 기여도 55% (포트폴리오 기준)**

- 프로젝트 기획, 개발환경 구축, 팀 회의 진행 및 코드 리뷰
- 인증·회원 관리, 게시판, 친구 관리, 스터디 그룹, 결제, 쪽지 및 알림 기능 구현
- 메인 대시보드 개발에 공동 참여 및 날씨·명언 API 연동
- 관리자 공지사항·FAQ, 고객 문의 답변 및 회원·채팅방·그룹 관리 기능 구현

### 핵심 구현

| 기능 | 구현 내용 |
| --- | --- |
| JWT 인증 | Spring Security의 인증·인가 필터에서 JWT 발급 및 검증. Access Token(10분) 만료 시 Refresh Token(7일)을 검증하여 재발급하고, Refresh Token까지 만료되면 재로그인 유도 |
| 회원가입 | 비동기 API 요청으로 아이디 중복 여부 확인, 일반·소셜 회원별 입력 폼 분리 및 정규식 기반 입력값 검증, BCrypt 비밀번호 해시 저장 |
| 계정 복구 | 이메일로 영문·숫자 6자리 보안코드 발송, 세션 기반 10분 만료 및 검증 처리, 소셜 로그인 회원 예외 처리 |
| 게시판 | SQL `LIKE` 기반 검색, React 상태를 활용한 정렬·페이지네이션, React Quill 에디터, 파일 업로드와 다운로드 |
| 댓글 및 대댓글 | `ref`, `step`, `depth`를 활용해 계층형 댓글 구조 관리, 댓글 등록 시 관련 사용자에게 알림 |
| 그룹·쪽지 | 그룹 가입 수락·거절·추방, 발송·수신 쪽지 분류 및 검색, 답장·읽음 상태 관리 |
| 결제 연동 | PortOne API로 결제를 요청하고, 결제 성공 시 서버에 결제 내역 등록 및 사용자 정보 갱신 |
| 고객센터 | 관리자 문의 답변 등록과 이메일·서비스 내 알림 전송 연결 |

## 프로젝트 구조

```text
planner-teamproject-repo1/
├── BackEnd/                             # Spring Boot 서버
│   ├── src/main/
│   │   ├── java/com/zeus/backend/
│   │   │   ├── controller/               # HTTP 요청 처리
│   │   │   ├── service/                  # 비즈니스 로직
│   │   │   ├── mapper/                   # 데이터 접근
│   │   │   ├── domain/                   # 도메인 객체
│   │   │   ├── security/                 # 인증 및 보안
│   │   │   ├── chat/                     # 채팅
│   │   │   └── config/                   # 애플리케이션 설정
│   │   └── resources/
│   │       ├── com/zeus/backend/mapper/  # MyBatis SQL 매퍼 XML
│   │       └── mybatis-config.xml
│   ├── mvnw
│   └── pom.xml
└── frontend/                            # React 클라이언트
    ├── src/
    │   ├── member/                       # 회원
    │   ├── todoList/                     # 할 일
    │   ├── schedule/                     # 일정
    │   ├── attainment/                   # 목표 달성표
    │   ├── studygroup/                   # 스터디 그룹
    │   ├── board/                        # 게시판
    │   ├── openChat/                     # 오픈 채팅
    │   ├── message/                      # 쪽지
    │   ├── notification/                 # 알림
    │   ├── pay/                          # 결제
    │   ├── manager/                      # 관리자
    │   ├── components/                   # 공통 컴포넌트
    │   └── router/                       # 라우팅
    ├── package.json
    └── vite.config.js
```

## 실행 방법

### 1. 저장소 다운로드

```bash
git clone https://github.com/SIUUU1/planner-teamproject-repo1.git
cd planner-teamproject-repo1
```

### 2. 실행 환경 준비

- Java 17, Node.js 18 이상 및 npm, Oracle Database
- Oracle DB 스키마와 계정, Spring Boot 데이터소스 설정
- JWT 서명 키, 소셜 로그인, 이메일, 날씨 및 결제 연동 설정

> 공개 저장소에는 애플리케이션 설정 파일과 전체 DB 초기화 스크립트가 확인되지 않습니다. DB 및 외부 API 설정을 별도로 준비해야 전체 기능을 실행할 수 있습니다. 실제 인증 정보와 비밀 키는 Git에 커밋하지 마세요.

### 3. Backend

```bash
cd BackEnd
./mvnw spring-boot:run
```

Windows에서는 `mvnw.cmd spring-boot:run`을 사용합니다. 위 명령은 서버 설정과 DB 연결을 완료한 후 실행합니다.

### 4. Frontend

새 터미널에서 저장소 루트로 이동한 뒤 실행합니다.

```bash
cd frontend
npm ci
npm run dev
```

Vite 터미널에 표시되는 로컬 URL로 접속합니다. 프론트엔드의 API 요청 주소 및 CORS 설정이 백엔드 실행 환경과 일치해야 합니다.

## 개발 회고

- React와 Spring Boot 간 API 연동 문제를 브라우저 개발자 도구와 서버 로그로 추적하며 디버깅 역량을 강화했습니다.
- 개발 중 데이터베이스 스키마 변경에 따른 일정 지연을 경험하며 초기 화면·DB 설계와 팀 간 명확한 기준 합의의 중요성을 배웠습니다.
