---
author: Chik0magenta
category: misc
challenge_name: Miss My School
ctf_name: LYKNCTF 2026
date: 2026-07-06
difficulty: easy
points: 100
tags:
- osint
- geolocation
- image-analysis
- phone-number
---

# Miss My School

## 문제 설명

> Talking about home makes me remember my old elementary school.
>
> Using either point B or point C from the previous challenge (miss my
> home) as the starting point, my elementary school is located within a
> 2 km radius of one of those two points.
>
> I am 18 years old now, and I started first grade in 2013. Find the
> elementary school I used to attend.

-   베트남의 한 초등학교 사진이 주어진다.
-   학교 이름을 소문자화하고 베트남어 부호를 제거한 뒤 공백을 `_`로
    치환한다.

## 풀이

### 분석

사진에는 베트남어 현수막과 학교 건물이 보였다. 현수막에는 2021년 5월
총선 관련 문구와 호찌민 소년선봉대 창립 80주년 기념 문구가 있어
베트남에서 촬영된 사진임을 확인할 수 있었다.

사진 상단의 전화번호 `(04) 38 750 348`이 눈에 띄었다. 학교 외형을 넓게
비교하기보다 전화번호를 직접 검색하는 편이 강한 식별 단서라고 판단했다.

### 취약점

학교 사진에 과거 전화번호가 그대로 노출되어 있었다.

`(04) 38 750 348 phone number`를 검색하자 `Trường Tiểu học Long Biên`이
나타났다. 한편 이미지 검색에서는 `Trường Tiểu học Bồ Đề`라는 상충하는
결과도 나왔으므로 추가 검증이 필요했다.

### 익스플로잇

`Long Bien Primary School`, `Trường Tiểu học Long Biên`을 기준으로
Google Maps의 장소 사진을 확인했다.

과거 정문 사진에서 다음 특징이 문제 사진과 일치했다.

-   전화번호 `38 750 348`
-   노란색 계열의 2층 학교 건물
-   정문과 담장의 구조
-   교문 안쪽 운동장 및 건물 배치

특히 간판의 전화번호와 교문 조형이 일치했으므로 학교를
`Trường Tiểu học Long Biên`으로 확정했다.

## 플래그

    LYKNCTF{REDACTED}

## 배운 점

OSINT 이미지에서 전화번호는 매우 강한 검색 키가 될 수 있다. 이미지 검색
결과가 충돌할 경우 자동 식별을 그대로 신뢰하지 않고 전화번호와 건물
구조처럼 독립적인 단서를 실제 장소 사진과 교차 검증하는 것이 중요하다.
