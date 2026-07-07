---
author: Chik0magenta
category: misc
challenge_name: Far Away
ctf_name: LYKNCTF 2026
date: 2026-07-06
difficulty: easy
points: 100
tags:
- osint
- geolocation
- mountain
- google-earth
---

# Far Away

## 문제 설명

> I love looking out of the window whenever I'm stuck at my university.
>
> Far away, there is a mountain --- a really big mountain. I'm curious
> about the name of that mountain, and how high it is.

> HINT: Use Google Earth 3D and project the view from my university
> toward the mountain. The circled point is the university parking lot.

-   FPT University Hanoi 캠퍼스 배치도와 창밖의 산 사진이 주어진다.
-   산 이름과 해당 산의 최고봉 높이를 구한다.

## 풀이

### 분석

배치도에는 `BẢN ĐỒ TRƯỜNG ĐẠI HỌC FPT CƠ SỞ HÀ NỘI`라고 적혀 있어 촬영
장소가 FPT University Hanoi, Hòa Lạc 캠퍼스임을 알 수 있었다.

사진에는 멀리 여러 봉우리로 이루어진 큰 산괴가 보였다. 힌트는 Google
Earth 3D에서 대학 주차장을 기준으로 사진 촬영 방향을 투영하라고
안내한다.

### 취약점

캠퍼스 위치와 사진의 시야 방향이 주어졌기 때문에 대학 주변의 산을
무작위로 찾을 필요가 없었다.

Hòa Lạc 캠퍼스 주변의 주요 산을 조사하자 Ba Vì 산괴가 후보로 나타났고,
사진의 여러 봉우리 실루엣도 Ba Vì의 형태와 일치했다.

### 익스플로잇

FPT University Hòa Lạc 캠퍼스를 기준으로 Google Earth에서 산 방향을
확인했다.

주변 산을 검색한 결과 `Núi Ba Vì`, 즉 Ba Vì를 확인했다. Ba Vì는 여러
주요 봉우리로 이루어진 산괴이며 최고봉은 Vua Peak이다.

Ba Vì의 최고봉 높이는 `1,296 m`이다.

문제는 사진 속 특정 봉우리의 높이가 아니라
`height of the highest peak of that mountain`을 요구하므로 Ba Vì 산괴의
최고봉 높이를 사용했다.

## 플래그

    LYKNCTF{REDACTED}

## 배운 점

원거리 지형 식별에서는 산 실루엣만 이미지 검색하는 것보다 촬영 위치와
시야 방향을 먼저 확정하는 것이 효과적이다. Google Earth 3D를 이용하면
알려진 촬영 지점에서 특정 방향의 지형을 투영해 후보를 크게 줄일 수 있다.
