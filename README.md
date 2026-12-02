# 안녕하세요, 백엔드 개발자 이용욱(LEE YONG UK)입니다.

운영 안정성과 웹 보안을 함께 고려해 설계·구현하는 **Java · Spring 백엔드 개발자**입니다.

- **Portfolio**: https://aked2134.github.io
- **Email**: dldyddnr2003@gmail.com

---

## Tech Stack

- **Backend**: `Java 21`, `Spring Boot 3.3`, `Spring MVC`, `Spring Security`, `MyBatis`, `Spring JDBC`
- **Database**: `MySQL`, `Oracle`, `H2`
- **Frontend**: `Vue.js 3`, `JavaScript`, `JSP / JSTL`, `HTML5 / CSS`
- **Security & Tools**: `Cloudflare Turnstile`, `Logback`, `Burp Suite`, `WebGoat`, `Git / GitHub`, `Docker`, `Python`

---

## Featured Projects

### 1. Ice Cream Kiosk · 아이스크림 키오스크 통합 관리 시스템
- **Repository**: [warning1210/kiosk (`develop3.0`)](https://github.com/warning1210/kiosk/tree/develop3.0) *(최종 구현 코드는 `develop3.0` 브랜치에 있습니다)*
- **Stack**: `Java 21`, `Spring Boot 3.3`, `Spring Security`, `MyBatis`, `MySQL 8`, `Vue 3`, `Vite`, `Firebase Auth`, `Cloudflare Turnstile`, `Toss Payments API`
- **주요 담당 및 구현**
  - 지점 상품 노출 제어(`BranchProductService` `orElseGet` 지연 생성) 및 고객 키오스크 메뉴(`MenuService`) 연동
  - 당일 경과 미처리 주문 자동 취소 스케줄러(`OrderCleanupService`, `@Scheduled` · `@Transactional` · SSE 발행)
  - 지점 주문 관리/내역 분리, 주문 상세 조회(`BranchOrderService`), 상품·재고 페이징 및 예외 방어 로직 구현
  - `logback-spring.xml` 기반 `INFO`/`WARN` 서버 로그 파일 분리 저장 및 401 미인증 응답 시 Axios 인터셉터 세션 정리·로그인 리다이렉트
  - Cloudflare Turnstile 봇 방어 사전 검증(Python PoC) 및 토큰 단기 캐시 적용, 초기 ERD(25개 테이블) 모델링 및 Rate Limit·CRLF 보안 대응 참여

### 2. BOOK STORE · 온라인 서점 플랫폼
- **Repository**: [zxcvbmn790-prog/BookStore](https://github.com/zxcvbmn790-prog/BookStore)
- **Stack**: `Java 21`, `Spring MVC`, `Spring Security`, `Spring WebSocket`, `Spring JDBC`, `JSP / JSTL`, `H2 / Oracle`, `Kakao Open API`
- **주요 담당 및 구현**
  - 브라우저 쿠키(`GUEST_UUID`, 7일 유지) 기반 비회원 장바구니·주문 프로세스 및 인터셉터 경로 분리(`CartController`, `OrderController`, `dispatcher-servlet.xml`)
  - 도서 표지 이미지 확보율을 높이기 위해 국립중앙도서관 API에서 **카카오 도서 검색 Open API**로 전환·연동(`KakaoBookController`)
  - ISBN 입력 시 AJAX 비동기 통신으로 도서 메타데이터 6개 항목 자동 입력·표지 미리보기 및 카테고리 등록 구현

---

## Education & Certification

- **서일대학교** 정보통신공학과 (2027.02 졸업 예정)
- **대우능력개발원** AI 에이전트 클라우드·보안코딩 개발자 양성 과정 수료 (2025.12 ~ 2026.09)
- **JLPT N3** (2024.08)
