# InsightGraphy 기업 연계 프로젝트 · 배달특급 우리동네

**금강산**　배달특급 ‘우리동네’ Figma 프로토타입 설계·제작<br>
**고려대학교 InsightGraphy 1조**　배달특급 기업 연계 프로젝트 · 2024.02.19 – 03.15

배달특급 ‘우리동네’ 탭에 음식점 지도와 이동식 판매 차량의 방문 일정을 결합한 Figma 프로토타입을 설계했다. 팀이 설정한 두 페르소나의 요구를 **가게 위치 비교, 신규 가게 탐색, 방문 일정 확인** 과제로 구체화했다.

<p align="center"><a href="demo/wooridongne.zip?raw=true"><b>프로토타입 다운로드</b></a> · <a href="demo/walkthrough.mp4">발표 시연 61초</a> · <a href="screens/README.md">Figma 화면 11장</a> · <a href="slides/README.md">발표 장표 24장과 기획서</a></p>

<p align="center">
  <a href="screens/01.png"><img src="screens/01.png" width="28%" alt="안양시 동네소식과 맛집 지도가 있는 우리동네 첫 화면"></a>　<a href="demo/walkthrough.mp4"><img src="demo/preview.gif" width="31%" alt="35초 시연. 지도를 열고 한식에서 양식으로 바꾼 뒤 트럭을 눌러 도착 일정을 확인한다."></a>　<a href="screens/11.png"><img src="screens/11.png" width="28%" alt="이동식 트럭 지도에 타코야키 트럭의 도착 일정이 떠 있는 화면"></a>
</p>

<sub>왼쪽부터 우리동네 홈, 지도 탐색 시연, 이동식 차량의 방문 일정. 가게와 일정은 시연용 예시다. [3월 15일 최종 발표 화면](slides/README.md)</sub>

## 설계 근거

| 사용자 시나리오 | 필요한 정보 | 설계안 |
| --- | --- | --- |
| [본가 근처에서 가족과 식사](slides/talk-10.png) | 도보로 갈 수 있는 새 가게 | 같은 지도에 음식 종류별 위치를 표시하고 신규 가게 필터 제공 |
| [여행 중 현지 식당 탐색](slides/talk-15.png) | 지역 주민이 추천하는 가게 | 인기 가게와 숨은 맛집을 구분하고 주민 게시판 연결 |
| [이동식 판매 차량 방문](slides/plan-69.png) | 차량 위치와 방문 일정 | 차량별 지도 아이콘에 요일과 시각 표시 |

위 시나리오는 팀 기획 단계의 설계 가정이다. 프로토타입에서 확인할 수 있는 범위는 정보 배치와 화면 전환이다.

<details>
<summary>발표자료 9–17쪽 · 페르소나와 정보 요구</summary>

![주말에 본가를 찾은 대학생의 시나리오](slides/talk-10.png)

![가까운 거리의 식당과 새로 문을 연 가게를 찾고 싶다는 요구](slides/talk-12.png)

![여행지에서 맛집을 찾는 블로거의 시나리오](slides/talk-15.png)

![현지인 추천 식당과 지역 먹거리를 찾고 싶다는 요구](slides/talk-17.png)

[두 페르소나의 설정과 시나리오 9장](slides/README.md#사용자-시나리오)

</details>

## 지도 탐색과 필터

[기획서 67쪽](slides/plan-67.png)에서는 동네의 범위를 반경 5km로 설정했다. 음식 종류를 전환할 때 지도 중심을 유지하고 가게 이름과 핀 색상을 변경했다. 지도 오른쪽 위의 ‘전체보기’에서 ‘우리 동네 맛집’, ‘새로 오픈한 가게’, ‘요즘 핫한 가게’를 선택하도록 구성했다.

<p align="center">
<a href="screens/07.png"><img src="screens/07.png" width="30%" alt="한식 탭과 빨간 한식 가게 핀"></a>　<a href="screens/08.png"><img src="screens/08.png" width="30%" alt="양식 탭과 초록 양식 가게 핀"></a>　<a href="screens/09.png"><img src="screens/09.png" width="30%" alt="전체보기 메뉴를 펼친 양식 지도"></a>
</p>

**화면 07–09.** 음식 종류 변경 전후와 필터 목록. [Figma 원본 크기로 보기](screens/README.md)

### 이동식 판매 차량의 방문 일정

‘이동식 트럭’을 선택하면 지도에 차량 세 대의 위치가 표시된다. 차량을 선택하면 방문 요일과 시각이 아이콘 위에 나타난다. 이 화면은 기획서에서 제안한 일정 조회 방식의 시연 예시다.

<p align="center">
<a href="screens/10.png"><img src="screens/10.png" width="37%" alt="노란 트럭 세 대가 표시된 지도"></a>　<a href="screens/11.png"><img src="screens/11.png" width="37%" alt="타코야키 트럭을 누른 뒤 요일과 19시가 나타난 지도"></a>
</p>

[![최종 발표 64쪽. 이동식 트럭의 일정과 우리동네 게시판을 함께 소개한 장표](slides/final-64.png)](slides/final-64.png)

## 지도 진입 전 정보 구조

**맛집 카드와 챗봇**　지도 아래에 인기 가게와 숨은 맛집을 나란히 배치했다. 추천 아이콘을 선택하면 음식 추천을 안내하는 말풍선이 나타난다. 시연 범위는 추천 대화의 진입 화면까지다.

<p align="center">
<a href="screens/05.png"><img src="screens/05.png" width="37%" alt="지도 아래 인기 가게와 숨겨진 맛집 카드"></a>　<a href="screens/06.png"><img src="screens/06.png" width="37%" alt="챗봇이 음식 추천을 제안하는 미리보기"></a>
</p>

**지역 혜택과 커뮤니티**　동네소식을 펼치면 경기도와 시 단위의 혜택을 구분해 표시한다. 홈 하단에는 전통시장 판매 품목과 할인 정보, 주민 추천과 가맹점 홍보를 위한 게시판을 배치했다.

<p align="center">
<a href="screens/02.png"><img src="screens/02.png" width="30%" alt="경기도와 안양시가 제공하는 혜택"></a>　<a href="screens/03.png"><img src="screens/03.png" width="30%" alt="반찬 쇼핑, 시장 맛집과 할인 품목"></a>　<a href="screens/04.png"><img src="screens/04.png" width="30%" alt="전통시장 아래 HOT 게시판, 맛집게시판, 홍보게시판"></a>
</p>

[![최종 발표 63쪽. 안양시 동네소식과 챗봇 미리보기](slides/final-63.png)](slides/final-63.png)

<details>
<summary>지도와 게시판 설계에 참고한 서비스 · 22–23쪽</summary>

[![발표본 22쪽. 동네 가게가 주민에게 소식을 전하는 커뮤니티 사례](slides/talk-22.png)](slides/talk-22.png)

[![팀 발표 23쪽. 우리동네에 맛집 지도를 넣는 아이디어와 참고 서비스](slides/talk-23.png)](slides/talk-23.png)

</details>

## 프로토타입 및 발표 기록

[![최종 발표 65쪽 시연 첫 장면. 누르면 61초 영상을 연다.](slides/final-65.png)](demo/walkthrough.mp4)

[발표 시연 영상](demo/walkthrough.mp4)은 동네소식, 챗봇 안내, 지도 필터, 이동식 차량 일정과 커뮤니티를 순서대로 보여준다. 3월 6일 녹화본을 3월 15일 최종 발표에 사용했다.

ZIP 압축을 풀고 **wooridongne.html**을 브라우저에서 열면 된다. 화면 11장의 전환은 당시 Figma 시연을 바탕으로 재구성했다.

<details>
<summary><b>팀이 함께 제안한 주문 화면 변경 전후 보기</b></summary>

팀 제안 범위는 하단 탐색 메뉴, 픽업 할인, 쿠폰 적용 가격, 알림 개수 표시를 포함한다.

![하단바 메뉴의 이름, 아이콘, 배치 전후](slides/talk-18.png)

![주문 방법을 고를 때 보이는 픽업 할인](slides/talk-19.png)

![쿠폰을 적용한 메뉴 가격 비교](slides/talk-20.png)

![홈 화면 알림 개수 표시 전후](slides/talk-21.png)

</details>

---

[발표 장표 24장](slides/README.md) · [기획서의 화면 설명 6쪽](slides/README.md#기획서) · [원본 크기로 보기](screens/README.md) · [데모 소스](demo/index.html)
