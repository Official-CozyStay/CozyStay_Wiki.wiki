<br>

<p align="center">
  <img width="400" alt="Group 1" src="https://github.com/user-attachments/assets/80fcb50f-6697-4b9b-bfb1-e89bcaafb623">
</p>

<p align="center">
  <a href="https://www.notion.so/cozystay">Notion 📖</a> &nbsp; | &nbsp; 
  <a href="[배포/Demo 링크 또는 Architecture Wiki 링크]">Deploy 🚀 / Architecture 🏗️</a> &nbsp; | &nbsp; 
  <a href="https://www.figma.com/design/cozystay">Figma 🎨</a>
</p>

---

## 🏡 프로젝트 소개: CozyStay

CozyStay는 여행자들이 **편안하고 안전한 숙소를 찾고 예약**할 수 있는 플랫폼을 목표로 합니다.

지역, 날짜, 인원, 가격 등 **다양한 필터**를 통해 원하는 숙소를 검색하고, **실시간 가용성 확인**과 **간편한 예약 시스템**을 제공합니다. 호스트는 자신의 숙소를 등록 및 관리하며, 게스트는 예약 후 **투명한 리뷰**를 작성하여 다른 여행자들에게 도움을 줍니다. **모든 과정이 투명하고 안전하게 이루어지는 것**이 CozyStay의 핵심 가치입니다.

### [➡️ CozyStay의 상세 기획 및 목표가 궁금하다면? Wiki 바로가기](https://github.com/CozyStay/project-wiki/wiki)

---

## 🏢 CozyStay Organization

CozyStay는 숙소 예약 플랫폼의 **확장성과 안정성**을 위해 **마이크로서비스 아키텍처(MSA)**를 채택했습니다. 각 서비스는 독립적으로 개발 및 배포되며, 서로 협력하여 완전하고 안정적인 숙소 예약 경험을 제공합니다.

| 서비스 | 주요 역할 |
| :--- | :--- |
| **Host Service** | 호스트 등록, 숙소 정보 관리, 숙소 승인 로직 |
| **Reservation Service** | 실시간 예약 생성 및 관리, 결제 연동 |
| **Search Service** | 숙소 검색 및 필터링, 검색 인덱싱 관리 |
| **Review Service** | 게스트 리뷰 생성/조회, 평점 계산 |
| **Auth Service** | 사용자(게스트/호스트) 인증 및 인가 (JWT) |

---

## 🛠️ 개발 기술 스택 (Tech Stack)

CozyStay 프로젝트에 사용된 주요 기술 스택입니다. **Microservice** 환경에 맞춰 다양한 언어와 프레임워크를 활용했습니다.

### ☁️ 인프라 및 데이터베이스 (Infra & DB)

<p align="left">
  <img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white"/>
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"/>
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white"/>
  <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white"/>
  <img src="https://img.shields.io/badge/Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white"/>
</p>

### 💻 프론트엔드 (Frontend)

<p align="left">
  <img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white"/>
  <img src="https://img.shields.io/badge/StyledComponents-DB7093?style=for-the-badge&logo=styled-components&logoColor=white"/>
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white"/>
</p>

### ⚙️ 백엔드 (Backend)

<p align="left">
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white"/>
  <img src="https://img.shields.io/badge/Java-007396?style=for-the-badge&logo=openjdk&logoColor=white"/>
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white"/>
  <img src="https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white"/>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white"/>
</p>

### 🛠️ 개발 도구 및 협업 (Dev Tools & Collaboration)

<p align="left">
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/>
  <img src="https://img.shields.io/badge/Jira-0052CC?style=for-the-badge&logo=jira&logoColor=white"/>
  <img src="https://img.shields.io/badge/Notion-000000?style=for-the-badge&logo=notion&logoColor=white"/>
  <img src="https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white"/>
</p>

---

## 💡 학습과 성장의 기록 (Technical Deep Dive)

프로젝트를 구현하며 마주했던 기술적 도전과 해결 과정, 그리고 깊이 학습한 내용을 정리했습니다.

* **[🏗️ 마이크로서비스 설계 상세](https://github.com/CozyStay/project-wiki/wiki/Architecture-Design)**: CozyStay의 **MSA 패턴** 및 **서비스 간 통신 전략 (Kafka)** 상세 분석.
* **[🛡️ 핵심 트러블 슈팅](https://github.com/CozyStay/project-wiki/wiki/Trouble-Shooting)**: **분산 트랜잭션** 처리 (SAGA 패턴)와 **실시간 예약 가용성** 처리 과정 극복기.
* **[📚 심화 학습 기록](https://github.com/CozyStay/project-wiki/wiki/Study-History)**: 멀티 모듈 (Multi-Module) 설계 및 **Kotlin** 코루틴, **NestJS** 파이프라인 등 기술 심화 내용.

---

## 👥 CozyStay 개발팀

| 역할 | 담당자 | GitHub Profile |
| :--- | :--- | :--- |
| **Backend** | 모정민 | [@JeongMin](https://github.com/mozmin/mozmin) |
| **Backend** | 소영재 | [@YoungJae](https://github.com/YoungjaeSo/YoungjaeSo) |
| **Frontend** | 박예은 | [@Yeeun](https://github.com/yeni023?tab=repositories) |
| **Full Stack** | 이예인 | [@Yeain](https://github.com/yeainlee?tab=repositories) |

---

## 📝 주차별 회의록 (Retrospective)
정기적인 회고를 통해 진행 상황을 공유하고, 기술적 난제를 해결하며 팀의 목표 달성도를 점검했습니다.

* **1주차 회고**: [주요 내용 요약 및 Wiki 링크]
* **2주차 회고**: [주요 내용 요약 및 Wiki 링크]
* **3주차 회고**: [주요 내용 요약 및 Wiki 링크]

👀 **[전체 회고록 및 회의록 보러가기](https://github.com/CozyStay/project-wiki/wiki/History)**