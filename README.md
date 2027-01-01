### 조승현 · 백엔드 개발자

사람이 반복하던 일을 자동화하는 백엔드를 만듭니다. AI는 먼저 시험해 보고 맞힐 수 있는 일에만 쓰고, 최종 결정은 서버의 규칙과 사람이 하게 합니다.

- 주력: Java 17, Spring Boot, PostgreSQL · 보조: JPA, MySQL, Python(FastAPI), Next.js
- 연락: whwlsdn10@naver.com · 블로그 [mynote46175.tistory.com](https://mynote46175.tistory.com/)

#### 1. RelayOps: 쇼핑몰 고객 문의 자동화 백엔드

고객 문의를 AI가 분류합니다. 맞힐 수 있는 문의만 AI가 맡고, 나머지는 넘긴 이유와 요약을 붙여 상담사에게 보냅니다.

**[저장소 보기](https://github.com/seung007/relayops)**

| 풀려던 문제 | 시험 결과 |
|---|---|
| 상담사에게 넘어가는 문의가 너무 많음 | 상담사 없이 AI가 끝낸 문의 **8.3% → 50.7%**, AI가 맡은 문의의 정답률 96.8% |
| 문의가 10배 몰리면 분석이 밀림 | 가장 오래 걸린 시간 **281초 → 47초**, 빠진 할 일 0건 |

합성 데이터로 시험한 값입니다. 실제 고객사는 없고, 새 분류 모델은 아직 서비스에 붙이기 전입니다.

#### 2. 뛰다가 아메리카노: 혼자 운영하는 러닝 사이트

질문 몇 개에 답하면 발에 맞는 러닝화 4켤레를 골라 줍니다. 신발 가격과 대회 일정은 하루 한 번 자동으로 모읍니다.

**[사이트 보기](https://ddaiga-americano.vercel.app)** · **[만든 과정 보기](https://github.com/seung007/ddaiga-americano-portfolio)**

![러닝화 추천 질문, 대회 일정, 러닝 코스 화면](https://raw.githubusercontent.com/seung007/ddaiga-americano-portfolio/main/docs/images/screens.png)

- **실제 운영**: 28일 방문자 165명 (GA4, 2026-11-26~12-23), 사용자 요청 3가지 반영
- **고친 일**: 자동 수집이 멈춘 것을 70시간 뒤에야 알았습니다. 지금은 실패하면 바로 알려 주고, 일부러 실패시킨 시험에서는 1분 1초 만에 알림이 왔습니다

#### 3. 자취도우미: 첫 자취 준비물 찾기

자취 대화방 메시지 62,790개에서 필요한 것 12가지를 정리해 첫 범위를 정했습니다.

**[사이트 보기](https://jachi-helper.vercel.app)** · **[저장소 보기](https://github.com/seung007/jachi-helper)**

#### 4. LXP: 부트캠프 팀 프로젝트, 온라인 강의 플랫폼

수강신청 기능을 맡았습니다. 여러 명이 동시에 신청해도 정원을 넘지 않도록, 강의 행을 먼저 잠그고 인원을 센 뒤 저장합니다.

**[맡은 코드 보기](https://github.com/knjhh5/lxp-2nd/blob/develop/src/main/java/com/gnjhh/lxp_2nd/enrollment/EnrollmentService.java)**

#### 어디에 어떤 기술을 썼나

- **RelayOps**: Java 17, Spring Boot, Spring Security, Spring JDBC, Flyway, PostgreSQL(트리거, 유일 제약, 행 잠금, SKIP LOCKED), FastAPI, scikit-learn, SQLite FTS5, Docker Compose, Kubernetes(kind)
- **뛰다가 아메리카노**: Next.js, TypeScript, Supabase, Vercel, Python, GitHub Actions, Playwright, LangGraph, MCP
- **자취도우미**: JavaScript, Node.js, SQLite, Playwright, Vercel
- **LXP**: Java 17, Spring Boot, JPA, MySQL, Thymeleaf

구현에는 Claude Code와 Codex를 쓰고, 문제 정의와 규칙, 검증 기준은 직접 정합니다.
