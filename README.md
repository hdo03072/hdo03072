<p align="center">
  <img width="100%" alt="이현승 · Java와 Spring Boot 백엔드 개발자" src="./profile-banner-cream.svg" />
</p>

<p align="center">
  <a href="https://hdo03072.github.io"><img alt="포트폴리오" src="https://img.shields.io/badge/Portfolio-68564A?style=for-the-badge" /></a>
  <a href="https://ourday.hs-toy.co.kr/"><img alt="Our Day 서비스" src="https://img.shields.io/badge/Our%20Day-79593E?style=for-the-badge" /></a>
  <a href="https://erd.hs-toy.co.kr/"><img alt="ERD Base 서비스" src="https://img.shields.io/badge/ERD%20Base-655E57?style=for-the-badge" /></a>
</p>

<p align="center">
  <img alt="백엔드 개발 경력 5년 이상" src="https://img.shields.io/badge/Experience-5%2B%20years-68564A?labelColor=423832" />
  <img alt="공공·민간 프로젝트 22건" src="https://img.shields.io/badge/Projects-22-79593E?labelColor=423832" />
</p>

안녕하세요, 백엔드 개발자 **이현승**입니다.  
Java와 Spring Boot를 주력으로 API·DB 설계, 인증·인가, 쿼리 튜닝, AWS 배포 자동화를 맡아 왔습니다. 프로젝트에 따라 Node.js와 TypeScript로도 서비스를 개발합니다.

## 💼 경력

### (주)엠플랜잇

**백엔드 개발자** · `2026.03 – 현재`

- **AI Lab 통합 플랫폼** — Java·Spring Boot로 광고 배너·숏폼 영상·AI 챗봇 서비스의 계정과 권한을 통합했습니다. 모델별 토큰 사용량·비용 관리와 ClickHouse 기반 행동 분석 API를 구현했습니다.
- **AWS 배포 자동화** — 광고주 랜딩페이지 게시와 도메인·인증서 설정을 자동화하고, CodePipeline·CodeDeploy로 EC2 서비스 배포를 구성했습니다.

### (주)도로시

**백엔드 개발자** · `2024.08 – 2026.03`

- **공공·민간 프로젝트 5건**에 참여했고, 대부분의 프로젝트에서 Node.js·Spring Boot 백엔드의 설계부터 배포·운영까지 주도했습니다.
- 입찰 데이터 수집을 자동화하고, 쿼리 튜닝으로 AI 통계 API의 평균 응답 시간을 **50ms 이내**로 줄였습니다.

### (주)삼인시스템

**백엔드 개발자** · `2021.03 – 2024.07`

- 교육청 장비 관리, 제조실행시스템(MES), 예약 플랫폼 등 **7개 프로젝트**에서 Spring Boot 백엔드 개발과 DB 설계를 맡았습니다.
- 슬로우 쿼리 튜닝으로 조회 응답 시간을 **70~90% 단축**하고, Spring Security로 역할별 접근 권한을 구현했습니다.

## 🚀 사이드 프로젝트

### Our Day · 모바일 청첩장 제작 서비스

템플릿을 골라 사진과 예식 정보를 편집하고, 완성한 청첩장을 링크나 카카오톡으로 공유할 수 있는 서비스입니다.

<a href="https://ourday.hs-toy.co.kr/"><img alt="서비스 바로가기" src="https://img.shields.io/badge/Live%20Service-79593E?style=for-the-badge" /></a>
<a href="https://ourday.hs-toy.co.kr/preview?templateId=1"><img alt="청첩장 예시 보기" src="https://img.shields.io/badge/Invitation%20Preview-655E57?style=for-the-badge" /></a>

- **백엔드** — Spring Boot·MyBatis·MySQL로 청첩장 발행, 하객 참석 응답, 방명록 API를 개발했습니다.
- **프론트엔드** — React·TypeScript로 편집 화면과 실시간 미리보기를 구현했습니다.
- **배포·운영** — AWS EC2에서 Docker Compose로 서비스를 운영하고, Terraform으로 인프라와 DNS를 관리합니다.

### ERD Base · DDL과 ERD를 함께 편집하는 협업 도구

CREATE TABLE 문을 붙여넣으면 ERD가 그려지고, ERD에서 고치면 DDL이 다시 만들어지는 서비스입니다. MySQL, MariaDB, PostgreSQL, Oracle 문법을 서로 변환하고, 워크스페이스 멤버와 함께 편집합니다.

<a href="https://erd.hs-toy.co.kr/"><img alt="서비스 바로가기" src="https://img.shields.io/badge/Live%20Service-79593E?style=for-the-badge" /></a>

- **백엔드** — 프레임워크 없이 Node.js 기본 HTTP 서버로 API를 만들고, JWT와 비밀번호 해시를 직접 구현했습니다. MySQL에 저장하며 버전 번호로 동시 저장 충돌을 막습니다.
- **실시간 협업** — 멤버 추가, 프로젝트 삭제 같은 알림을 SSE로 바로 보내고, 다른 곳에서 로그인하면 기존 세션을 끊습니다.
- **프론트엔드** — React·Vite로 DDL 편집기와 ERD 캔버스를 만들고, 캔버스에서 테이블·컬럼을 직접 고칠 수 있게 했습니다.
- **배포·운영** — Our Day와 같은 AWS EC2의 Docker Compose에서 운영하고, Terraform으로 DNS를 관리합니다.

### 고루두루 · 교대 근무표 자동 편성 서비스

교대근무를 운영하는 사업장에서 직원의 재직 기간과 휴가, 근무 규칙을 반영해 월간 근무표를 만들고 확정할 수 있는 서비스입니다. 확정 후 휴가나 퇴사가 생기면 영향을 받는 근무와 대체 인력을 미리 확인하고, 적용한 변경을 근무 칸별 이력으로 확인할 수 있습니다.

<a href="https://goruduru.hs-toy.co.kr/"><img alt="고루두루 서비스 바로가기" src="https://img.shields.io/badge/Live%20Service-79593E?style=for-the-badge" /></a>

- **백엔드** — Java·Spring Boot·MySQL로 근무표 API와 확정 후 변경 이력을 구현했습니다.
- **근무표 편성** — Timefold Solver로 근무 규칙에 맞는 배치를 계산합니다. 확정 후 재배정할 때는 영향받지 않은 근무를 고정하고 빈 칸만 다시 계산합니다.
- **프론트엔드** — React·TypeScript로 근무표 검토, 변경 미리보기, 대체 인력 선택 화면을 구현했습니다.
- **배포·운영** — AWS EC2의 Docker Compose에서 운영하고, Terraform으로 인프라와 DNS를 관리합니다.

## 🛠 기술 스택

![Java](https://img.shields.io/badge/Java-68564A?style=for-the-badge)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-68564A?style=for-the-badge&logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-68564A?style=for-the-badge&logo=mysql&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-79593E?style=for-the-badge)
![Docker](https://img.shields.io/badge/Docker-79593E?style=for-the-badge&logo=docker&logoColor=white)

| 분야 | 기술 |
| :--- | :--- |
| **백엔드** | Java · Spring Boot · Spring Security · MyBatis · JPA |
| **기타 백엔드** | Node.js · TypeScript · Express |
| **데이터** | MySQL · PostgreSQL · Oracle · MariaDB · Redis · ClickHouse |
| **클라우드·배포** | AWS EC2 · RDS · Lambda · S3 · CloudFront · CodePipeline · CodeDeploy · Docker · Terraform |

<p align="center">
  <img width="100%" alt="" src="./profile-footer-cream.svg" />
</p>
