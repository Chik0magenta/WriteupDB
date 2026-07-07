---
author: Chik0magenta
category: misc
challenge_name: Route to Nowhere
ctf_name: LYKNCTF 2026
date: 2026-07-06
difficulty: medium
points: 100
tags:
- osint
- geolocation
- bus
- vinbus
- street-view
---

# Route to Nowhere

## 문제 설명

> Sometimes, when I have free time, I just take random bus routes around
> the city. And route \### is my favorite one.
>
> There is something about this place that feels really interesting to
> me. The palm trees, the water, and the whole atmosphere make it look
> almost like a small tropical forest.
>
> Now, can you find the nearest bus stop to this place?

-   야자수와 물이 보이는 Google Street View 사진 2장과 버스 내부 사진
    1장이 주어진다.
-   가장 가까운 버스 정류장 이름을 VinBus 웹사이트 표기 기준으로 구한다.
-   인근 정류장이 여러 개라면 노선 양방향을 확인한다.

## 풀이

### 분석

세 번째 사진의 버스 내부 전방 상단에 빨간 원으로 `146`이 표시되어
있었다.

문제 설명의 `route ###`와 결합하면 출제자가 좋아하는 노선은 146번일
가능성이 높았다.

VinBus 노선 지도에서 Route 146의 전체 선형을 확인했다. 노선은 Hanoi
도심에서 Long Biên을 지나 Phù Đổng 방향으로 이어진다.

첫 번째와 두 번째 사진은 다음 특징을 공유했다.

-   좁은 회색 도로
-   적갈색 계열의 블록 보도
-   단순한 회색 가로등
-   일정 간격으로 식재된 가로수
-   도로 바로 옆의 갈색 수면
-   맞은편의 대규모 야자수 군락

두 사진은 동일한 연못 또는 길쭉한 수변 구간을 서로 다른 위치에서 촬영한
것으로 추정했다.

### 취약점

버스 내부 사진에 노선 번호 `146`이 노출되어 있었다.

따라서 Hanoi 전체에서 야자수와 연못을 찾는 대신 Route 146의 선형 주변만
조사할 수 있었다.

초기에는 Long Biên의 Đức Giang--Giang Biên 및 Đặng Vũ Hỷ 주변을
확인했다. 일부 구간은 보도블록과 가로등 형태가 유사했지만 문제 설명에서
직접 강조한 `palm trees, the water` 조건을 만족하지 않았다.

보도 규격은 여러 개발 구역에서 반복될 수 있으므로 탐색 우선순위를 다음과
같이 변경했다.

1.  Route 146 인접 여부
2.  실제 수면 존재
3.  맞은편의 대규모 야자수 군락
4.  도로와 보도 패턴 비교

### 익스플로잇

Route 146의 종점부인 Phù Đổng 주변을 Google Street View로 조사했다.

Phù Đổng 부근에서 사진과 유사한 좁은 도로, 적갈색 보도, 가로등, 수변
지형을 발견했다. 도로를 따라 Street View를 이동하자 문제 사진과 동일한
연못을 찾을 수 있었다.

다음 요소가 일치했다.

-   수면의 형태와 거리
-   맞은편에 열식된 야자수 군락
-   왼쪽의 키 큰 야자수 배치
-   수면 위로 낮게 뻗은 활엽수 수관
-   어린 가로수의 위치
-   회색 곡선 가로등
-   문제 사진과 동일한 2025 Google Street View 시기

위치를 확정한 뒤 VinBus Route 146의 양방향 정류장을 확인했다.

인근 후보는 다음 두 곳이었다.

-   `Điếm canh đê Phù Dực`
-   `Điếm canh đê Ninh Hiệp`

문제 사진의 연못 위치와 비교한 결과 `Điếm canh đê Phù Dực` 정류장이
확실히 더 가까웠다.

VinBus 표기의 정류장명에서 베트남어 부호를 제거하고 소문자로 변환한 뒤
공백을 `_`로 치환했다.

## 플래그

    LYKNCTF{REDACTED}

## 배운 점

교통 OSINT에서는 차량 내부의 노선 번호가 탐색 범위를 극적으로 줄여 준다.
또한 시각적으로 비슷한 보도블록이나 가로등은 지역 전체에서 반복될 수
있으므로 문제 설명에서 직접 강조된 지형 요소를 우선 필터로 사용해야
한다.

이번 문제에서는 야자수와 연못을 1차 조건으로 다시 설정한 뒤 Phù
Đổng 부근의 동일 Street View 프레임을 찾을 수 있었다. 최종 단계에서는
문제 안내대로 노선 양방향 정류장을 모두 확인하고 실제 장소와의 거리를
비교했다.
