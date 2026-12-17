<!--
  ─────────────────────────────────────────────
  색을 바꾸고 싶으면 아래 값을 찾아 모두 바꾸세요.
    포인트 컬러  12B886  (배지 아이콘, 통계 제목)
    배지 바탕    111315
  물결 색은 헤더·푸터 URL의 color= 값을 바꾸면 됩니다.
    0:12B886,100:3B82F6    초록 → 파랑 (지금)
    0:C3FAE8,100:12B886    연한 민트 → 초록 (부드러움)
    0:F1F3F5,100:12B886    회색 → 초록 (차분함)
  ─────────────────────────────────────────────
-->

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:12B886,100:3B82F6&height=180&section=header&text=Baek%20Kayoung&fontSize=54&fontColor=ffffff&fontAlignY=36&desc=Backend%20Developer&descSize=18&descAlignY=58" alt="Baek Kayoung, Backend Developer" width="100%">

<br>

[![Portfolio](https://img.shields.io/badge/Portfolio-baekkayoung.github.io-12B886?style=flat-square&labelColor=111315)](https://baekkayoung.github.io/)
[![Blog](https://img.shields.io/badge/Blog-baek--zero.tistory.com-12B886?style=flat-square&labelColor=111315)](https://baek-zero.tistory.com/)
[![Notes](https://img.shields.io/badge/Notes-AWS%20DevOps%20%EC%88%98%EC%97%85%20%ED%95%84%EA%B8%B0-12B886?style=flat-square&logo=notion&logoColor=white&labelColor=111315)](https://www.notion.so/4386b4bb87dd81b3986cedd954fd82fe)
[![Email](https://img.shields.io/badge/Email-dev.baekky@gmail.com-12B886?style=flat-square&labelColor=111315)](mailto:dev.baekky@gmail.com)

<br>

요청이 몰리거나 연결된 서비스가 멈춰도 데이터가 어긋나지 않는 서버를 만듭니다.<br>
문제를 직접 재현하고, 개선 전후를 측정해 기록합니다.

</div>

<br>

## 🛠 이런 걸로 만들어요

<div align="center">

**Language & Framework**

![Java](https://img.shields.io/badge/Java-111315?style=flat-square&logo=openjdk&logoColor=12B886)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-111315?style=flat-square&logo=springboot&logoColor=12B886)
![Spring Data JPA](https://img.shields.io/badge/Spring_Data_JPA-111315?style=flat-square&logo=hibernate&logoColor=12B886)
![Spring Cloud](https://img.shields.io/badge/Spring_Cloud-111315?style=flat-square&logo=spring&logoColor=12B886)
![Resilience4j](https://img.shields.io/badge/Resilience4j-111315?style=flat-square)

**Database & Search**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-111315?style=flat-square&logo=postgresql&logoColor=12B886)
![MySQL](https://img.shields.io/badge/MySQL-111315?style=flat-square&logo=mysql&logoColor=12B886)
![Redis](https://img.shields.io/badge/Redis-111315?style=flat-square&logo=redis&logoColor=12B886)
![Elasticsearch](https://img.shields.io/badge/Elasticsearch-111315?style=flat-square&logo=elasticsearch&logoColor=12B886)

**Test & Monitoring**

![JUnit5](https://img.shields.io/badge/JUnit5-111315?style=flat-square&logo=junit5&logoColor=12B886)
![Testcontainers](https://img.shields.io/badge/Testcontainers-111315?style=flat-square)
![k6](https://img.shields.io/badge/k6-111315?style=flat-square&logo=k6&logoColor=12B886)
![Prometheus](https://img.shields.io/badge/Prometheus-111315?style=flat-square&logo=prometheus&logoColor=12B886)
![Grafana](https://img.shields.io/badge/Grafana-111315?style=flat-square&logo=grafana&logoColor=12B886)
![Docker](https://img.shields.io/badge/Docker-111315?style=flat-square&logo=docker&logoColor=12B886)
![AWS S3](https://img.shields.io/badge/AWS_S3-111315?style=flat-square)

**Frontend**

![React](https://img.shields.io/badge/React-111315?style=flat-square&logo=react&logoColor=12B886)
![Next.js](https://img.shields.io/badge/Next.js-111315?style=flat-square&logo=nextdotjs&logoColor=12B886)
![TypeScript](https://img.shields.io/badge/TypeScript-111315?style=flat-square&logo=typescript&logoColor=12B886)

</div>

<br>

## 📦 이런 걸 만들었어요

| | 프로젝트 | 한 줄 소개 | 남은 것 |
|:---:|:---|:---|:---|
| 💱 | **[TravelPay](https://github.com/baekkayoung/travelpay)** | 충전·송금·환전·결제 통합 지갑 (MSA)<br>`환율·환전` `개인 고도화 중` | 견적 저장소를 Redis로 옮겨 처리량 3,051 → 14,525건/초<br>원장 장애 중에도 환율 조회 p50 8.1초 → 0.94ms |
| 🚚 | **[육사발 물류](https://github.com/yuksabal-team6/logistics-msa)** | B2B 물류 관리·배송 시스템 (MSA)<br>`허브·재고` | 동시 주문·재시도에도 재고를 정확히 한 번만 차감<br>품귀 몰림에서 품절 응답 p95 773 → 208ms |
| 📚 | **[BOOGLE](https://github.com/Boo-gle/Boogle-back)** | Elasticsearch 도서 검색 서비스<br>`검색` `프론트엔드` | Nori 사용자·동의어 사전과 필드별 가중치로 검색 정확도 조정<br>초성 검색과 자동완성 |
| 🏝 | **[Workeezy](https://github.com/workeezy/workeezy-backend)** | 기업용 워케이션 예약 플랫폼<br>`예약` | 비관적 락으로 같은 객실 중복 예약 방지<br>예약 임시 저장(Redis)과 확정서 PDF 발급 |

<details>
<summary><b>프로젝트별 자세히 보기</b></summary>

<br>

### 💱 TravelPay · 2026.10 ~ 11 · 5명, 이후 개인 고도화

`Java 21` `Spring Boot 4.1` `PostgreSQL` `Redis` `Resilience4j` `k6`

- 환율 조회를 Redis 캐시로 바꿔 처리량 **6,490 → 17,730건/초**
- 견적 저장소를 DB에서 Redis로 옮겨 처리량 **3,051 → 14,525건/초**, P95 **226 → 33.9ms**
- 원장 호출에 서킷 브레이커를 적용해, 원장이 멈춰도 환율 조회 p50을 **8.1초 → 0.94ms**로 유지
- 결과를 모르는 환전은 복구 스케줄러가 같은 주문 ID로 다시 보내 확정. 쌓인 1,000건 처리 시간 **600 → 24초**

[개인 고도화 저장소](https://github.com/baekkayoung/travelpay) · [팀 저장소](https://github.com/dont-worrys/travelpay) · [서비스](https://travelpay.store) · [측정 기록](https://github.com/baekkayoung/travelpay/blob/HEAD/exchange-service/load-test/README.md)

### 🚚 육사발 물류 · 2026.10 · 5명, 12월 재고 성능 개선

`Java 17` `Spring Boot 3.3` `Spring Cloud` `PostgreSQL` `k6`

- 재고 행 잠금과 주문 번호 기준 중복 방지로, 동시 주문과 재시도에도 재고를 정확히 한 번만 차감
- 품절 상품은 잠금을 기다리지 않고 바로 거절하도록 개선. 처리 능력의 4배가 몰린 조건에서 품절 응답 P95 **773 → 208ms**, 다른 상품 주문 P95 **1,336 → 614ms**
- 모든 요청에서 품절을 확인하면 평소 처리량이 7.8% 줄어, 잠금 경합이 있을 때만 확인하도록 변경 (감소폭 **1.0%**)

[저장소](https://github.com/yuksabal-team6/logistics-msa) · [측정 기록](https://github.com/yuksabal-team6/logistics-msa/blob/HEAD/hub-service/perf/README.md)

### 📚 BOOGLE · 2026.02 ~ 03 · 4명

`Java 17` `Spring Boot 4.0` `Elasticsearch` `Next.js` `TypeScript`

- 제목·저자·출판사 일치 정도에 따라 가중치를 나눠 검색 정확도 조정
- Nori 형태소 분석기에 사용자 사전과 동의어 사전을 적용하고, 초성 검색과 자동완성 구현
- 가격·출간일·카테고리 필터와 정렬, 검색 화면 개발

[백엔드](https://github.com/Boo-gle/Boogle-back) · [프론트엔드](https://github.com/Boo-gle/Boogle-front)

### 🏝 Workeezy · 2025.11 ~ 2026.01 · 3명

`Java 17` `Spring Boot 3.5` `MySQL` `Redis` `React` `AWS S3`

- 비관적 락으로 같은 객실의 중복 예약 방지
- 예약 신청·변경·취소와 반려 후 재신청 흐름 구현
- 작성 중인 예약을 Redis에 임시 저장하고, 예약 목록에 커서 기반 페이지네이션 적용
- 예약 확정서를 PDF로 만들어 S3에 저장

[백엔드](https://github.com/workeezy/workeezy-backend) · [프론트엔드](https://github.com/workeezy/workeezy-frontend)

<br>

<sub>성능 수치는 모두 로컬 환경에서 측정한 결과입니다. 조건과 방법은 각 측정 기록에 있습니다.</sub>

</details>

<br>

## 📒 공부 기록

| | 기록 | 내용 |
|:---:|:---|:---|
| ☁️ | **[AWS 클라우드 기반 DevOps 수업 필기](https://www.notion.so/4386b4bb87dd81b3986cedd954fd82fe)** | 2025.06.09 ~ 2026.01.09 · 103일 수업 필기를 기술 19개로 나눠 날짜순 정리<br>`HTML/CSS/JS` `Java` `Oracle` `JSP` `Spring` `React` `JPA` `AWS` `Docker` `CI/CD` |

<br>

## 📈 기록

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=baekkayoung&show_icons=true&hide_border=true&hide_rank=true&bg_color=00000000&title_color=12B886&icon_color=12B886&text_color=555555">
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=baekkayoung&layout=compact&hide_border=true&langs_count=6&hide=html,css,plsql&bg_color=00000000&title_color=12B886&text_color=555555">

</div>

<br>

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:3B82F6,100:12B886&height=120&section=footer" width="100%">

</div>
