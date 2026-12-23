<p align="center">
  <img src="https://raw.githubusercontent.com/ticketcatch/.github/main/profile/assets/ticketcatch.svg" alt="TicketCatch" width="320">
</p>
<p align="center"><strong>원하는 공연, 원하는 자리, 티켓캐치</strong></p>

TicketCatch는 공연을 찾고, 회차별 좌석 배치도에서 원하는 자리를 골라 예매하는 웹 서비스입니다.

## 팀원 소개

| [<img src="https://avatars.githubusercontent.com/u/83275495?v=4" width="88" alt="신동준">](https://github.com/Shin-Dong-Jun) | [<img src="https://avatars.githubusercontent.com/u/94896373?v=4" width="88" alt="신승경">](https://github.com/tmdrud0) |
| :---: | :---: |
| **신동준** · [@Shin-Dong-Jun](https://github.com/Shin-Dong-Jun) | **신승경** · [@tmdrud0](https://github.com/tmdrud0) |
| 회원 인증과 소셜 로그인<br>KOPIS 공연 데이터 수집 및 검색<br>Redis 대기열과 회차별 입장 제어<br>예매 화면과 마이티켓 API 연동 | 좌석 선점과 만료 처리<br>토스페이먼츠 결제·취소·환불 처리<br>AI를 활용한 자연어 예매 조건 분석<br>조건에 맞는 좌석 탐색과 선점 재시도 |

## 주요 기능

| 기능 | 이용 방법 |
| --- | --- |
| 공연 탐색 | 키워드로 검색하고 장르, 지역, 날짜로 결과를 좁힙니다. |
| 회차별 대기열 | 원하는 날짜와 시간을 선택하고 내 앞에 몇 명이 대기 중인지 확인합니다. |
| 좌석 선택과 결제 | 배치도에서 좌석을 선택해 선점하고 제한 시간 안에 결제합니다. |
| 마이티켓 | 공연 일시와 좌석, 결제 상태를 확인하고 기한 안에 예매를 취소합니다. |

> 시연에는 토스페이먼츠 테스트 결제를 사용합니다.

## 원하는 좌석을 찾는 두 가지 방법

**직접 선택** · 관객이 회차별 좌석 배치도에서 빈자리를 확인하고 원하는 좌석을 직접 고릅니다.

**AI 조건 예매 API**

> “두 명이 1층에 앉고 싶어요. 예산은 둘이 합쳐 20만 원이에요.”

AI가 요청에서 인원, 층, 예산을 추출하고 관객이 조건을 확인해 저장합니다. 대기열을 통과한 뒤 조건 예매를 요청하면 서버가 조건에 맞는 빈자리를 찾아 선점을 시도합니다. 다른 관객이 먼저 선점하면 남은 좌석에서 후보를 다시 찾습니다. 결제는 관객이 직접 진행합니다.

## 같은 좌석을 여러 명이 선택하면 어떻게 될까요?

대기열을 통과해도 좌석이 바로 확보되지는 않습니다. Redis 대기열은 회차별로 좌석 선택 화면에 입장하는 인원을 조절합니다.

좌석을 선점할 때는 MySQL에서 해당 회차의 판매 가능한 좌석만 `AVAILABLE`에서 `HELD`로 변경합니다. 두 사람이 같은 좌석을 선택하면 먼저 선점한 사람만 결제로 넘어갑니다. 여러 자리를 한 번에 요청한 경우에도 한 자리라도 선점하지 못하면 요청 전체가 실패합니다.

## 기술 스택

### Frontend

![Vue 3](https://img.shields.io/badge/Vue_3-35495E?style=flat-square&logo=vuedotjs&logoColor=4FC08D)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5835B0?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-0F344D?style=flat-square&logo=tailwindcss&logoColor=38BDF8)

### Backend

![Java 21](https://img.shields.io/badge/Java_21-B84600?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-387B24?style=flat-square&logo=springboot&logoColor=white)
![Spring MVC](https://img.shields.io/badge/Spring_MVC-387B24?style=flat-square&logo=spring&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-02303A?style=flat-square&logo=gradle&logoColor=white)

| 영역 | 사용 기술 |
| --- | --- |
| 회원 인증과 세션 | Spring Security, OAuth 2.0, Spring Session, Redis |
| 데이터 저장과 스키마 관리 | MySQL, MyBatis, Flyway |
| 공연·공연장 정보 수집 | KOPIS API, Spring Batch |
| 자연어 예매 조건 분석 | Spring AI, OpenAI |
| 결제 | 토스페이먼츠 테스트 결제 |

## 저장소

- [Frontend](https://github.com/ticketcatch/frontend) · 공연 검색, 좌석 배치도, 결제 및 마이티켓 화면
- [Backend](https://github.com/ticketcatch/backend) · 공연 정보 수집, 대기열, 좌석 선점 및 결제 처리

두 저장소는 비공개이며, 로컬 실행 방법은 각 저장소의 README에서 확인할 수 있습니다.
