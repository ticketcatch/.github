<p align="center">
  <img src="https://raw.githubusercontent.com/ticketcatch/.github/main/profile/assets/ticketcatch.svg" alt="TicketCatch" width="320">
</p>
<p align="center"><strong>원하는 공연, 원하는 자리, 티켓캐치</strong></p>

TicketCatch는 원하는 공연과 좌석을 직접 고르거나, 예산과 좌석 조건을 말로 입력해 빈자리를 찾을 수 있는 공연 예매 서비스입니다.

> SSAFY 2인 팀 프로젝트입니다. 프로젝트를 마치고 공개 서비스를 일시 중지했습니다. 시연에는 토스페이먼츠 테스트 결제를 사용했습니다.

## [▶ 시연 영상 보기 · 1분 20초](https://raw.githubusercontent.com/ticketcatch/.github/main/profile/assets/ticketcatch-demo.mp4)

**00:00 · AI 원스톱 예매**

“토요일 저녁 콘서트 추천해 줘. 한 장에 12만 원까지, 두 자리 붙여서.” 공연을 정하지 않은 상태에서 시작합니다. 제안받은 공연 중 하나를 고르면 조건에 맞는 연석을 찾아 선점합니다.

**00:35 · AI 조건 예매**

이번에는 공연과 회차를 먼저 고릅니다. “VIP 2자리 붙어서 앞쪽으로, 없으면 R석 1층 중앙으로 잡아 줘”라고 요청하면 중앙에 해당하는 구역을 다시 묻습니다. C구역을 선택하고 우선순위를 확인한 뒤 선점을 요청합니다.

<table>
  <tr>
    <th width="50%">01:02 · 좌석 조건과 우선순위 확인</th>
    <th width="50%">01:12 · 선점한 C구역 연석 확인</th>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/ticketcatch/.github/main/profile/assets/demo-priorities.png" alt="1순위 VIP 연석과 2순위 1층 C구역 R석 연석"></td>
    <td><img src="https://raw.githubusercontent.com/ticketcatch/.github/main/profile/assets/demo-seats.png" alt="무대 앞 C구역 1열에서 선점한 두 자리"></td>
  </tr>
</table>

**01:18 · 테스트 결제창**

좌석과 총금액을 확인한 뒤 관객이 직접 결제합니다. 영상은 테스트 결제창을 여는 장면에서 끝납니다.

## 예매 방법

| 시작 화면 | 예매 방법 |
| --- | --- |
| 홈 · AI 원스톱 예매 | 공연명, 날짜, 매수, 예산을 입력하면 공연과 회차를 찾습니다. 빠진 조건은 다시 묻고, 조건에 맞는 빈자리가 있으면 선점을 시도합니다. |
| 공연 상세 · 조건 예매 | 판매 전에는 원하는 층, 등급, 연석 여부를 저장해 두고 판매가 시작되면 선점을 요청합니다. 다른 관객이 먼저 좌석을 선점하면 남은 후보를 다시 찾습니다. |
| 좌석 배치도 · 직접 선택 | 공연을 장르·지역·날짜로 검색하고 회차를 고른 뒤, 등급과 가격을 확인하며 좌석을 선택합니다. |

대기열이 있는 회차에서는 원스톱 예매가 입장 절차를 안내합니다. 입장한 뒤 직접 선택하거나 조건 예매를 이용할 수 있습니다. 마이티켓에서 결제 상태와 좌석을 확인하고 기한 안에 취소할 수 있습니다.

## 두 사람이 같은 좌석을 선택하면

Redis 대기열은 회차별 입장 인원을 조절합니다. 입장한 관객끼리 같은 좌석을 선택할 수 있으므로, 선점 여부는 MySQL에서 결정합니다.

예를 들어 두 사람이 각각 A1·A2와 A2·A3을 요청했다고 가정해 보겠습니다.

1. 첫 번째 요청이 판매 가능한 A1·A2를 `AVAILABLE`에서 `HELD`로 바꿉니다.
2. 두 번째 요청은 A2를 이미 다른 사람이 선점했으므로 A3만 변경할 수 있습니다.
3. 변경된 좌석 수가 요청한 두 자리보다 적어 두 번째 요청 전체를 롤백합니다. A3은 다른 관객이 선택할 수 있습니다.

## 팀원 소개

| [<img src="https://avatars.githubusercontent.com/u/83275495?v=4" width="88" alt="신동준">](https://github.com/Shin-Dong-Jun) | [<img src="https://avatars.githubusercontent.com/u/94896373?v=4" width="88" alt="신승경">](https://github.com/tmdrud0) |
| :---: | :---: |
| **신동준** · [@Shin-Dong-Jun](https://github.com/Shin-Dong-Jun) | **신승경** · [@tmdrud0](https://github.com/tmdrud0) |
| 회원 인증과 소셜 로그인<br>KOPIS 공연 데이터 수집 및 검색<br>Redis 대기열과 회차별 입장 제어<br>예매 화면과 마이티켓 API 연동 | 좌석 선점과 만료 처리<br>토스페이먼츠 결제·취소·환불 처리<br>AI를 활용한 자연어 예매 조건 분석<br>조건에 맞는 좌석 탐색과 선점 재시도 |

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
| 자연어 예매 조건 분석 | Spring AI, GMS(OpenAI 호환 API) |
| 결제 | 토스페이먼츠 테스트 결제 |

## 배포 구성

GitHub Actions로 Vue 앱은 Vercel에, Spring Boot API는 Google Cloud 서울 리전의 Compute Engine에 배포했습니다. Vercel이 API와 소셜 로그인 요청을 VM의 Nginx로 전달하고, VM에서는 Docker Compose로 백엔드와 MySQL, Redis를 실행했습니다.

## 저장소

- [Frontend](https://github.com/ticketcatch/frontend) · 공연 검색, 좌석 배치도, 결제 및 마이티켓 화면
- [Backend](https://github.com/ticketcatch/backend) · 공연 정보 수집, 대기열, 좌석 선점 및 결제 처리

두 저장소는 비공개이며, 로컬 실행 방법은 각 저장소의 README에서 확인할 수 있습니다.
