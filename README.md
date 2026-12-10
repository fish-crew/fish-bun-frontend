![붕어빵 탐험대](docs/images/banner.png)

<p align="center">
  팥냥이와 함께 떠나는 붕어빵 탐험!<br>
  겨울마다 찾아오는 붕어빵을 기록해 보세요.<br>
  먹은 붕어빵을 남기고, 맛 도감을 하나씩 채우고, 우리 동네 붕어빵 가게를 찾아볼 수 있어요.
</p>

<p align="center">
  <b>👉 <a href="https://bunglog.coreluma.kr">붕어빵 탐험대 바로가기</a></b> — 모바일에서 이용하는 걸 추천해요.
</p>

## 주요 기능

### 🍞 붕어빵 기록

| 메인 | 붕어빵 등록 | 붕어 도감 | 붕어 탐험 일지 |
| :---: | :---: | :---: | :---: |
| <img src="docs/images/main.jpg" width="180" alt="요일별 붕어빵 틀이 있는 메인 화면"> | <img src="docs/images/register.jpg" width="180" alt="사진과 맛을 고르는 붕어빵 등록 화면"> | <img src="docs/images/book.jpg" width="180" alt="맛별 붕어빵을 모은 도감 화면"> | <img src="docs/images/calendar.jpg" width="180" alt="날짜별 기록을 보여 주는 일지 화면"> |
| 요일마다 붕어빵 틀이 있고, 먹은 날은 노릇하게 구워져요 | 오늘 먹은 붕어빵의 사진과 맛, 개수를 남겨요 | 먹어 본 맛이 하나씩 채워지고, 맛마다 별점을 매겨요 | 달력에서 먹은 날과 이번 달 기록을 한눈에 봐요 |

메인 화면에서 내 붕어빵 틀을 **캡처**하거나 **공유**하고, **일지**와 **도감**으로 바로 이동할 수 있어요.

### 🎮 붕어빵 취향 테스트

| 시작 | 질문 | 결과 | 궁합 · 공유 |
| :---: | :---: | :---: | :---: |
| <img src="docs/images/game-start.jpg" width="180" alt="붕어빵 취향 테스트 시작 화면"> | <img src="docs/images/game-question.jpg" width="180" alt="취향 테스트 질문 화면"> | <img src="docs/images/game-result.jpg" width="180" alt="취향 테스트 결과 화면"> | <img src="docs/images/game-share.jpg" width="180" alt="환상 조합·환장 조합과 결과 공유 화면"> |

몇 가지 질문에 답하면 나와 닮은 붕어빵과 환상 조합·환장 조합 붕어빵을 알려 주고, 결과를 친구에게 공유할 수 있어요. 로그인 없이도 해 볼 수 있어요.

### 그 밖의 기능

| 기능 | 설명 |
| --- | --- |
| 🗳️ 붕어빵 토론 | "머리부터 vs 꼬리부터" 같은 주제에 실시간으로 투표하고 댓글을 남겨요 |
| 🗺️ 붕어빵 지도 | 주변 붕어빵 가게를 찾고, 새로운 가게를 직접 등록할 수 있어요 |

카카오 계정으로 간편하게 로그인할 수 있어요.

## 🛠️ 기술 스택

| 분야 | 기술 스택 |
| :---: | --- |
| Frontend | <img src="https://cdn.simpleicons.org/react" width="16"> React · <img src="https://cdn.simpleicons.org/redux" width="16"> Redux Toolkit · <img src="https://cdn.simpleicons.org/tailwindcss" width="16"> Tailwind CSS · <img src="https://cdn.simpleicons.org/axios" width="16"> axios · 🔌 SockJS·STOMP |
| Backend | <img src="https://cdn.simpleicons.org/springboot" width="16"> Spring Boot · <img src="https://cdn.simpleicons.org/springsecurity" width="16"> Spring Security·OAuth2 · <img src="https://cdn.simpleicons.org/hibernate" width="16"> Spring Data JPA · <img src="https://cdn.simpleicons.org/mysql" width="16"> MySQL · <img src="https://cdn.simpleicons.org/swagger" width="16"> Swagger |
| Infra | <img src="https://cdn.simpleicons.org/docker" width="16"> Docker · <img src="https://cdn.simpleicons.org/nginx" width="16"> Nginx |
| External | <img src="https://cdn.simpleicons.org/kakaotalk" width="16"> Kakao API (로그인 · 지도 · 공유) |

## 시스템 구조

```mermaid
flowchart LR
    User["사용자<br/>(모바일 웹)"]

    subgraph FE["fish-bun-frontend"]
        Nginx["Nginx<br/>React 정적 파일"]
    end

    subgraph BE["fish-bun-backend"]
        Spring["Spring Boot<br/>REST API · Security"]
        WS["WebSocket<br/>STOMP / SockJS"]
        DB[(MySQL)]
    end

    Kakao["Kakao<br/>OAuth2 · 지도 · 공유"]

    User -->|"HTTPS"| Nginx
    User -->|"/api"| Spring
    User <-->|"/api/ws 실시간 투표"| WS
    Spring --> DB
    WS --> DB
    Spring <-->|"OAuth2 로그인"| Kakao
    User -->|"Kakao JS SDK·지도"| Kakao
```

- 프론트엔드(이 저장소)는 React로 만들어 Nginx로 제공하고, 백엔드([fish-bun-backend](https://github.com/fish-crew/fish-bun-backend))는 Spring Boot로 만들었어요.
- 로그인은 카카오 OAuth2를 사용해요.
- 토론 투표 결과는 WebSocket(STOMP)으로 실시간 반영돼요.

### 서비스 흐름

```mermaid
flowchart TD
    Login["카카오 로그인"] -->|첫 방문| Nickname["닉네임 설정 · 튜토리얼"]
    Login --> Main["메인"]
    Nickname --> Main

    Main --> Add["붕어빵 기록"]
    Add --> Report["새로운 맛 제보"]
    Main --> Book["도감"]
    Book --> BookDetail["맛 상세 · 별점"]
    Main --> Calendar["캘린더"]
    Calendar --> Detail["기록 상세"]
    Main --> Debate["토론"]
    Debate --> DebatePost["실시간 투표 · 댓글"]
    Main --> Map["붕어빵 지도"]
    Map --> Store["가게 정보"]
    Map --> MapRegister["가게 등록"]

    Game["붕어빵 취향 테스트<br/>(로그인 불필요)"] --> GameResult["나의 붕어빵 결과 · 공유"]
```

## 팀 멤버

<table>
  <tr>
    <th colspan="3">Frontend</th>
    <th colspan="2">Backend</th>
  </tr>
  <tr>
    <td align="center"><a href="https://github.com/hyunglee2"><img src="https://github.com/hyunglee2.png" width="100" alt="hyunglee2"><br>hyunglee2</a></td>
    <td align="center"><a href="https://github.com/jeongyou"><img src="https://github.com/jeongyou.png" width="100" alt="Youjeong Jeong"><br>Youjeong Jeong</a></td>
    <td align="center"><a href="https://github.com/kamg2218"><img src="https://github.com/kamg2218.png" width="100" alt="Hyunji Yoon"><br>Hyunji Yoon</a></td>
    <td align="center"><a href="https://github.com/seungwonni"><img src="https://github.com/seungwonni.png" width="100" alt="Seungwon Kim"><br>Seungwon Kim</a></td>
    <td align="center"><a href="https://github.com/hyebinnn"><img src="https://github.com/hyebinnn.png" width="100" alt="hyebinnn"><br>hyebinnn</a></td>
  </tr>
</table>

![팥냥이](docs/images/patnyang-center.png)
