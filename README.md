# Portfolio

신입 백엔드 개발자 송주창의 프로젝트 포트폴리오입니다.

[웹 포트폴리오 바로가기 →](https://wnckd010339.github.io/Portfolio/)

Java와 Spring Boot를 중심으로 학습하며 제작한 프로젝트를 정리한 포트폴리오 웹사이트입니다.

## 프로젝트

| 프로젝트 | 담당 영역 | 배포 상태 |
| :--- | :--- | :--- |
| **Gymrovia** · 개인 | 기획부터 구현·AWS 배포까지 | 배포 완료 |
| **Knowva** · 7인 팀 | 관리자·운영 기능 | 과거 배포 · 운영 종료 |
| **AcornAuction** · 팀 | 경매 등록·이미지 처리·조회·페이징 | 미배포 |

### 01. Gymrovia

**헬스장 통합 운영 관리 시스템**

관리자·트레이너·회원의 회원권, 결제·환불, 출석·예약 및 운동 관리를 연결한 웹 서비스입니다.

`Java 17` `Spring Boot` `Spring Security` `MyBatis` `MySQL` `Flyway` `Thymeleaf`

- **담당 구현** — 기획·요구사항 정의·DB 설계·화면 및 백엔드 구현·테스트·AWS 배포
- **구현 내용**
  - 결제 승인 후 저장 실패에 대한 보상 취소와 환불 정합성 처리
  - 트레이너 예약 잠금과 일정 중복 검사
  - 한국 시간 기준 출석 처리 및 날짜 집계
- **설계·개선** — 외부 결제와 내부 데이터의 정합성, 예약 중복 방지, 배포 환경의 시간대 처리
- **배포 상태** — 배포 완료 · Docker·EC2·RDS·Nginx·HTTPS 기반 수동 배포

핵심 기능 개발: 2026.07.29 ~ 2026.09.02 · 최초 배포: 2026.09.03

**[상세 보기](https://wnckd010339.github.io/Portfolio/gymrovia.html)** · [서비스](https://gymrovia.com) · [GitHub](https://github.com/wnckd010339/Gymrovia)

<details>
<summary>구현 화면 보기 · 관리자 대시보드</summary>

![Gymrovia 관리자 대시보드](./images/gymrovia-admin-dashboard.jpg)

</details>

---

### 02. Knowva

**E-Learning 코딩 학습 플랫폼**

학습 로드맵·코딩 테스트·AI 분석·커뮤니티를 연결한 7인 팀 프로젝트입니다.

`Java 17` `Spring Boot` `MyBatis` `MySQL` `Thymeleaf`

- **담당 구현** — 관리자 대시보드·학습 콘텐츠·회원·신고·공지·운영 로그 관리
- **구현 내용**
  - 과목·커리큘럼·이론·문제 콘텐츠의 등록·조회·수정·삭제
  - 회원 상태 관리와 관리자 권한별 접근 제어
  - 신고 처리·공지 관리 및 관리자 작업 이력 조회
- **설계·개선** — 관리자와 다른 도메인의 책임 구분, 권한별 접근 제어와 운영 이력 추적
- **배포 상태** — 과거 배포 · 현재 운영 종료

**[상세 보기](https://wnckd010339.github.io/Portfolio/elearning.html)** · [GitHub](https://github.com/hyunkyumlee/Acorn-E-Learning) · [기획·산출물](https://app.notion.com/p/E-Knowva-37b04ef58e2a803287a3e65d4ec452b9) · [시연 영상](https://www.youtube.com/watch?v=8a7laRKY914&t=1s)

<details>
<summary>구현 화면 보기 · 관리자 운영 통계</summary>

![Knowva 관리자 운영 통계](./images/ELearning_AdminDashBoard.png)

</details>

---

### 03. AcornAuction

**MVC2 경매 플랫폼**

회원 인증, 경매 상품 등록·검색, 입찰과 낙찰 결과 확인, 마이페이지 및 관리자 기능을 제공하는 JSP·Servlet 기반 팀 프로젝트입니다.

`Java` `Servlet` `JSP · JSTL` `JDBC` `Oracle` `Tomcat 9`

- **담당 구현** — 경매 상품 등록·이미지 처리·목록 및 상세 조회·카테고리별 조회·페이지네이션
- **구현 내용**
  - 로그인 세션 기반 상품 등록과 생성된 상품 ID를 이용한 상세 화면 연결
  - Multipart 이미지 업로드, 바이트 배열의 DB 저장 및 이미지 조회 응답
  - 진행 상태·카테고리 조건과 Oracle `ROWNUM` 기반 페이지네이션
  - 최고 입찰가·입찰 건수 조회 및 입찰이 없는 상품의 시작가 표시
- **설계·개선** — 페이징 링크의 닫는 태그 누락 수정, DAO·Service 반환 타입을 `ArrayList`에서 `List`로 변경
- **배포 상태** — 미배포

**[상세 보기](https://wnckd010339.github.io/Portfolio/auction.html)** · [GitHub](https://github.com/shangpa/AcornAuction)

<details>
<summary>구현 화면 보기 · 경매 상품 상세</summary>

![AcornAuction 경매 상품 상세](./images/Auction_Detail.png)

</details>

---

## 포트폴리오 사이트 제작 기술

HTML · CSS · JavaScript로 제작한 정적 웹사이트이며, GitHub Pages로 배포합니다.
