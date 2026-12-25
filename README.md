# InsightGraphy 기업 연계 프로젝트 · 배달특급 우리동네

**타코야키 트럭, 오늘도 올까?**

트럭이 어제 서 있던 자리를 알아도 오늘 몇 시에 오는지는 알기 어렵다. 배달특급의 ‘우리동네’ 지도에 노란 트럭을 놓고, 누르면 다음 방문 요일과 시각이 보이도록 Figma에서 만들었다.

<p align="center">
  <a href="screens/01.png"><img src="screens/01.png" width="28%" alt="안양시 동네소식과 맛집 지도가 있는 우리동네 첫 화면"></a>　<a href="demo/walkthrough.mp4"><img src="demo/preview.gif" width="31%" alt="35초 시연. 지도를 열고 한식에서 양식으로 바꾼 뒤 트럭을 눌러 도착 일정을 확인한다."></a>　<a href="screens/11.png"><img src="screens/11.png" width="28%" alt="이동식 트럭 지도에 타코야키 트럭의 도착 일정이 떠 있는 화면"></a>
</p>

<p align="center"><a href="demo/wooridongne.zip?raw=true"><b>직접 눌러 보기 ↓</b></a>　 ·　 <a href="demo/walkthrough.mp4">발표 시연 61초</a>　 ·　 <a href="screens/README.md">Figma 화면 11장</a>　 ·　 <a href="slides/README.md">발표 장표 24장과 기획서</a></p>

**금강산**　배달특급 ‘우리동네’ Figma 프로토타입 설계·제작<br>
**고려대학교 InsightGraphy 1조**　배달특급 기업 연계 프로젝트　 ·　 2024.02.19 – 03.15

ZIP을 풀고 **wooridongne.html**을 열면 화면을 직접 눌러 볼 수 있다. 당시 녹화와 Figma에서 내보낸 화면 11장을 바탕으로 화면 전환을 재구성했다. 가게와 트럭 일정은 시연용 예시다.

## ‘우리동네’를 언제 열어볼까?

팀은 맛집을 찾는 두 가지 상황을 가정했다. 주말에 본가에 가는 대학생은 **새로 생긴 가게**를 가족에게 소개하고 싶어 했다. 여행기를 쓰는 블로거는 검색 결과에 늘 나오는 체인점 사이에서 **동네 사람들이 자주 가는 곳**을 찾고 싶어 했다.

[![팀 발표 23쪽. 우리동네에 맛집 지도를 넣는 아이디어와 참고 서비스](slides/talk-23.png)](slides/talk-23.png)

당시 ‘우리동네’ 탭을 열면 지역 이벤트가 먼저 보였다. 나는 이 탭의 첫 화면에 **우리동네 맛집 소식** 지도를 넣었다. 지도에 들어가면 동네에서 인기 있는 가게와 숨겨진 맛집을 나란히 보고, 지도를 한 번 더 눌러 가게 위치를 찾을 수 있다.

<details>
<summary>두 페르소나가 가게를 찾는 상황과 필요한 정보 · 3월 15일 발표</summary>

![주말에 본가를 찾은 대학생의 시나리오](slides/talk-10.png)

![가까운 거리의 식당과 새로 문을 연 가게를 찾고 싶다는 요구](slides/talk-12.png)

![여행지에서 맛집을 찾는 블로거의 시나리오](slides/talk-15.png)

![현지인 추천 식당과 지역 먹거리를 찾고 싶다는 요구](slides/talk-17.png)

[두 페르소나의 설정과 시나리오 9장](slides/README.md#두-사람의-식사)

</details>

## 음식 종류를 바꿔도 지도는 같은 자리에

한식을 보다가 양식이 궁금해지면 상단에서 **양식**을 누른다. 도로와 하천의 위치는 그대로 두고 가게 이름과 핀을 바꿨다. 빨간 핀은 한식, 초록 핀은 양식이다.

<p align="center">
<a href="screens/07.png"><img src="screens/07.png" width="30%" alt="한식 탭과 빨간 한식 가게 핀"></a>　<a href="screens/08.png"><img src="screens/08.png" width="30%" alt="양식 탭과 초록 양식 가게 핀"></a>　<a href="screens/09.png"><img src="screens/09.png" width="30%" alt="전체보기 메뉴를 펼친 양식 지도"></a>
</p>

먹을 음식보다 **최근 문을 연 곳**이 궁금할 때도 있다. 그래서 지도 오른쪽 위의 ‘전체보기’에 ‘우리 동네 맛집’, ‘새로 오픈한 가게’, ‘요즘 핫한 가게’를 모았다. [기획서에서 지도 범위와 필터 읽기](slides/plan-67.png)

### 매번 자리를 옮기는 가게라면

[![최종 발표 64쪽. 이동식 트럭의 일정과 우리동네 게시판을 함께 소개한 장표](slides/final-64.png)](slides/final-64.png)

지도에서 ‘이동식 트럭’을 고르면 타코야키, 순대, 전기구이 통닭 트럭이 보인다. 트럭을 누르기 전에는 세 대가 어디에 서는지 비교할 수 있다. 타코야키 트럭을 누르면 그 위에 도착 일정이 뜬다.

<p align="center">
<a href="screens/10.png"><img src="screens/10.png" width="37%" alt="노란 트럭 세 대가 표시된 지도"></a>　<a href="screens/11.png"><img src="screens/11.png" width="37%" alt="타코야키 트럭을 누른 뒤 요일과 19시가 나타난 지도"></a>
</p>

## 오늘 뭘 먹을지 떠오르지 않을 때

지도를 더 열기 전에 아래로 눈을 돌리면 ‘이번주 안양시에서 가장 HOT한 가게는?’과 ‘안양시 숨겨진 맛집!’ 카드가 보인다. 카드 위의 로봇 아이콘을 누르면 **“음식 추천을 원하시나요?”**라는 말풍선이 뜬다. 시연에서는 대화를 시작하기 전까지의 화면을 만들었다.

<p align="center">
<a href="screens/05.png"><img src="screens/05.png" width="37%" alt="지도 아래 인기 가게와 숨겨진 맛집 카드"></a>　<a href="screens/06.png"><img src="screens/06.png" width="37%" alt="챗봇이 음식 추천을 제안하는 미리보기"></a>
</p>

[![최종 발표 63쪽. 안양시 동네소식과 챗봇 미리보기](slides/final-63.png)](slides/final-63.png)

## 지도에서 돌아와 아래로 스크롤하면

‘안양시 동네소식!’을 누르면 경기도와 안양시에서 제공하는 혜택이 나뉘어 펼쳐진다. 같은 탭을 아래로 스크롤하면 전통시장 반찬과 할인 품목, 그 아래에는 동네 사람들이 맛집을 소개하고 가게 주인이 새 소식을 올릴 수 있는 게시판이 나온다.

<p align="center">
<a href="screens/02.png"><img src="screens/02.png" width="30%" alt="경기도와 안양시가 제공하는 혜택"></a>　<a href="screens/03.png"><img src="screens/03.png" width="30%" alt="반찬 쇼핑, 시장 맛집과 할인 품목"></a>　<a href="screens/04.png"><img src="screens/04.png" width="30%" alt="전통시장 아래 HOT 게시판, 맛집게시판, 홍보게시판"></a>
</p>

[![발표본 22쪽. 동네 가게가 주민에게 소식을 전하는 커뮤니티 사례](slides/talk-22.png)](slides/talk-22.png)

## 발표 때는 이렇게 보여줬다

[![최종 발표 65쪽 시연 첫 장면. 누르면 61초 영상을 연다.](slides/final-65.png)](demo/walkthrough.mp4)

[3월 6일 시연 녹화](demo/walkthrough.mp4)에서 동네소식을 열고 지도를 누른 다음, 챗봇과 음식 카테고리, 트럭 일정을 차례로 살펴본다. 마지막에는 홈으로 돌아와 전통시장과 게시판까지 스크롤한다. 팀은 이 녹화를 3월 15일 최종 발표에 넣었다.

<details>
<summary><b>팀이 함께 제안한 주문 화면 변경 전후 보기</b></summary>

우리동네와 주문하기의 위치를 바꾸고, 픽업 혜택과 쿠폰 적용 가격을 결제 전에 읽을 수 있게 한 제안이다.

![하단바 메뉴의 이름, 아이콘, 배치 전후](slides/talk-18.png)

![주문 방법을 고를 때 보이는 픽업 할인](slides/talk-19.png)

![쿠폰을 적용한 메뉴 가격 비교](slides/talk-20.png)

![홈 화면 알림 개수 표시 전후](slides/talk-21.png)

</details>

---

[발표 장표 24장](slides/README.md)　 ·　 [기획서의 화면 설명 6쪽](slides/README.md#기획서)　 ·　 [원본 크기로 보기](screens/README.md)　 ·　 [데모 소스](demo/index.html)

<sub>2024년 InsightGraphy 1조의 배달특급 고객 다변화 전략 제안. 이 페이지의 가게와 이동식 트럭 일정은 프로토타입에 넣은 예시다.</sub>
