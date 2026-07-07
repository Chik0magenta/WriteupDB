---
author: Chik0magenta
category: misc
challenge_name: "Miss My Home D:"
ctf_name: LYKNCTF 2026
date: 2026-07-06
difficulty: easy
points: 100
tags:
- osint
- geolocation
- google-maps
- coordinates
---

# Miss My Home D:

## 문제 설명

> I miss my home way too much because my university is so far away from
> it. There are three places around my home that I really love.
>
> Place a point exactly on the Google Maps pin of each location. Use the
> three pinned locations as points A, B, and C.
>
> Draw the altitude AH from point A to side BC. Since triangle ABC is
> isosceles at A, AH is also the median of BC. Therefore, H is the
> midpoint of BC.
>
> The coordinate of point H is the flag.

-   장소 사진 3장이 주어진다.
-   세 장소의 Google Maps 핀을 A, B, C로 사용한다.
-   H는 BC의 중점이다.
-   위도와 경도를 소수점 셋째 자리까지 반올림한다.

## 풀이

### 분석

첫 번째 사진에서는 `AEON MALL`, 여러 브랜드 로고와 `A1` 주차 구역 표지를
확인했다.

두 번째 사진은 베트남 전통 사당이었다. Google Lens 검색으로 `Đình Nha`
후보를 얻고 실제 Street View 및 장소 사진과 정면 구조를 비교했다.

세 번째 사진은 주유소였다. 간판의 Long Biên 관련 문구와 Google Maps에
등록된 동일 사진을 통해 장소를 확인했다.

### 취약점

핵심은 촬영 좌표가 아니라 **Google Maps의 장소 핀 좌표**를 사용한다는
점이었다.

사진 촬영 지점과 POI 핀 위치가 미묘하게 달랐고, 특히 사당과 쇼핑몰은
사진 구도를 기준으로 임의 좌표를 잡으면 최종 반올림 결과가 달라질 수
있었다.

### 익스플로잇

사진과 Google Maps를 대조하여 세 장소를 식별했다.

문제 조건에서 H는 BC의 중점이므로 A의 좌표는 최종 H 계산에 직접 사용되지
않는다. B와 C의 Google Maps 핀 좌표를 기준으로 중점을 계산하고 소수점
셋째 자리까지 반올림했다.

초기에는 촬영 위치에 가까운 좌표를 사용하면서 여러 후보를 계산했으나
정답과 일치하지 않았다. 장소 핀과 촬영 지점의 차이를 다시 확인하고 최종
좌표 주변의 반올림 경계를 점검했다.

결과적으로 H의 좌표는 다음과 같았다.

    21.021, 105.896

## 플래그

    LYKNCTF{REDACTED}

## 배운 점

좌표 문제에서는 문제 문구가 요구하는 기준점이 촬영 위치인지, 건물
중심인지, Google Maps의 POI 핀인지 정확히 구분해야 한다. 소수점 셋째
자리 반올림을 요구하고 결과가 경계에 가까운 경우 인접한 `0.001` 단위
후보를 점검하는 것도 유효하다.
