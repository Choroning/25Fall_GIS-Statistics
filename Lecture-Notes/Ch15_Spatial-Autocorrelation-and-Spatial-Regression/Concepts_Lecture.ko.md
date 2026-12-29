# 15장 — 공간 자기상관과 공간 회귀

[레포지토리 안내](../../README.ko.md) | [English](Concepts_Lecture.md) | [한국어](Concepts_Lecture.ko.md)

> **최종 수정일:** 2026-12-29

> **학습 목표:**
> 1. 공간 자기상관의 뜻을 설명하고 이웃 목록과 공간 가중치 행렬을 만들 수 있다
> 2. 전역 Moran's I를 계산하고 정규 근사와 순열 검정으로 유의성을 판단할 수 있다
> 3. Moran 산점도와 국지적 Moran's I로 군집과 이상 지역을 찾고 다중 비교를 보정할 수 있다
> 4. 최소제곱 회귀의 잔차에서 공간 자기상관을 진단하고 Rao score 검정으로 공간 모형을 고를 수 있다
> 5. R로 공간 시차 모형과 공간 오차 모형을 적합하고 계수와 직접 효과, 간접 효과를 해석할 수 있다

---

## 목차

- [1. 공간 자기상관](#1-공간-자기상관)
  - [1.1 가까운 지역끼리 닮는 자료](#11-가까운-지역끼리-닮는-자료)
  - [1.2 면적 자료와 R의 공간 패키지](#12-면적-자료와-r의-공간-패키지)
- [2. 이웃과 공간 가중치](#2-이웃과-공간-가중치)
  - [2.1 인접 이웃](#21-인접-이웃)
  - [2.2 공간 가중치 행렬과 공간 시차](#22-공간-가중치-행렬과-공간-시차)
  - [2.3 이웃이 없는 지역과 다른 이웃 기준](#23-이웃이-없는-지역과-다른-이웃-기준)
- [3. 전역 공간 자기상관](#3-전역-공간-자기상관)
  - [3.1 콜럼버스 범죄 자료](#31-콜럼버스-범죄-자료)
  - [3.2 Moran's I의 정의](#32-morans-i의-정의)
  - [3.3 정규 근사 검정](#33-정규-근사-검정)
  - [3.4 순열 검정](#34-순열-검정)
  - [3.5 Moran 산점도](#35-moran-산점도)
- [4. 국지적 공간 자기상관](#4-국지적-공간-자기상관)
  - [4.1 국지적 Moran's I](#41-국지적-morans-i)
  - [4.2 네 가지 유형](#42-네-가지-유형)
  - [4.3 다중 비교의 보정](#43-다중-비교의-보정)
- [5. 공간 회귀](#5-공간-회귀)
  - [5.1 회귀 잔차의 공간 자기상관](#51-회귀-잔차의-공간-자기상관)
  - [5.2 공간 시차 모형과 공간 오차 모형](#52-공간-시차-모형과-공간-오차-모형)
  - [5.3 Rao score 검정](#53-rao-score-검정)
  - [5.4 모형의 적합과 비교](#54-모형의-적합과-비교)
  - [5.5 직접 효과와 간접 효과](#55-직접-효과와-간접-효과)
  - [5.6 분석 절차](#56-분석-절차)
- [6. 공간 분석의 흔한 실수](#6-공간-분석의-흔한-실수)
- [개념 적용](#개념-적용)
- [요약](#요약)
- [점검 문제](#점검-문제)
- [참고 문헌](#참고-문헌)

---

<br>

## 1. 공간 자기상관

### 1.1 가까운 지역끼리 닮는 자료

주, 시군구, 인구조사 구역처럼 지역을 단위로 모은 자료에서는 이웃한 지역끼리 값이 비슷한 경우가 많다. 소득이 높은 동네 옆에는 소득이 높은 동네가 있기 쉽고, 감염병은 인접한 지역으로 번진다. 지리학은 이 경향을 "모든 것은 다른 모든 것과 관련되어 있지만, 가까운 것은 먼 것보다 더 관련되어 있다"는 Tobler의 지리학 제1법칙으로 표현한다.

> **용어 정의:** **공간 자기상관(spatial autocorrelation)** 은 한 변수의 값이 지역 사이의 거리나 인접 관계에 따라 서로 상관되어 있는 성질이다. 가까운 지역끼리 값이 비슷하면 양의 공간 자기상관, 이웃끼리 높고 낮은 값이 바둑판처럼 엇갈리면 음의 공간 자기상관이라 한다.

공간 자기상관은 11장 5절의 자기상관을 공간으로 옮긴 것이다. 시계열의 자기상관은 시점 $t$의 값과 그보다 앞선 시점의 값 사이의 상관이었다. 공간에서는 "앞"이 하나로 정해지지 않으므로, 지역마다 이웃이 누구인지를 먼저 정하고 한 지역의 값과 이웃 값의 평균 사이의 관계를 본다. 이웃을 정하는 방법이 2절의 주제이다.

공간 자기상관을 따지는 이유는 둘이다. 첫째, 공간 패턴 자체가 관심의 대상일 수 있다. 범죄나 질병이 특정 지역에 몰려 있는지, 몰려 있다면 어디인지를 알면 대책을 세울 곳이 드러난다. 둘째, 10장과 14장의 추론은 관측값이 서로 독립이라고 가정한다. 14장 1.3절에서 본 것처럼 관측값이 양의 상관을 가지면 표본 평균의 분산은 $\sigma^2/n$보다 크고, 10장 7.3절에서 본 것처럼 회귀의 표준 오차가 실제보다 작게 추정되어 효과가 실제보다 유의하게 보인다. 이웃한 지역은 같은 정보를 일부 나누어 가지므로, 49개 지역의 자료는 서로 독립인 관측값 49개만큼의 정보를 담지 못한다.

> **[확률및통계]** $n$개의 관측값이 모두 분산 $\sigma^2$을 갖고 서로 다른 두 관측값 사이의 상관 계수의 평균이 $\bar{\rho}$이면, 표본 평균의 분산은 $\mathrm{Var}(\bar{X}) = \frac{\sigma^2}{n}\{1 + (n-1)\bar{\rho}\}$이다. $\bar{\rho} > 0$이면 이 값은 $\sigma^2/n$보다 크므로, 독립을 가정한 공식은 불확실성을 과소평가한다.

### 1.2 면적 자료와 R의 공간 패키지

공간 자료는 보통 세 유형으로 나눈다. 지역마다 값이 하나씩 있는 **면적 자료**(areal data), 기상 관측소의 기온처럼 연속된 공간의 일부 지점에서 잰 **지구통계 자료**(geostatistical data), 9장 7.1절의 범죄 발생 위치처럼 사건이 일어난 위치 자체가 관심인 **점 패턴 자료**(point pattern data)이다. 9장 7.3절의 단계구분도와 10장 7.1절의 주별 문해율은 면적 자료이며, 이 장은 면적 자료의 공간 자기상관과 회귀를 다룬다.

| 패키지 | 역할 |
|:--|:--|
| `sf` | 점, 선, 다각형으로 된 공간 벡터 자료를 데이터 프레임으로 읽고 다룬다(9장 7절) |
| `spdep` | 이웃 목록과 공간 가중치를 만들고, Moran's I 같은 공간 자기상관 통계량과 검정을 계산한다 |
| `spatialreg` | 공간 시차 모형, 공간 오차 모형 같은 공간 회귀 모형을 추정한다 |
| `spData` | 공간 분석의 예제 자료를 담는다 |

*표 1. 공간 자기상관과 공간 회귀에 쓰는 R 패키지*

공간 회귀 모형을 추정하는 함수는 원래 `spdep`에 있었으나, `spdep`과 `spatialreg`의 1.2-1판부터 `spdep`에서는 쓸 수 없고 `spatialreg`에 있다 [1]. 오래된 자료에서 `spdep`의 함수로 소개한 `lagsarlm()` 같은 함수는 `spatialreg`를 불러 실행한다. 또 공간 자료를 읽고 도형을 계산하던 `rgdal`, `rgeos`, `maptools`는 2023-10-16에 CRAN에서 보관되어 `install.packages()`로 설치할 수 없으며, CRAN은 그 대신 `sf`나 `terra`를 쓰도록 안내한다 [2], [3], [4]. 이 패키지들에 기대던 `sp` 기반의 코드를 옮기는 방법은 [5]에 정리되어 있다. 이 장의 코드는 다음 패키지를 설치해 두고 실행한다.

```r
install.packages(c("sf", "spdep", "spatialreg", "spData"))
```

---

<br>

## 2. 이웃과 공간 가중치

### 2.1 인접 이웃

공간 자기상관을 재려면 먼저 어느 지역이 어느 지역의 이웃인지를 정해야 한다. 다각형으로 된 면적 자료에서 가장 흔한 기준은 경계를 맞대는 지역을 이웃으로 보는 **인접**(contiguity)이다. 인접에는 두 기준이 있다. **queen 기준**은 경계가 한 점에서만 만나도 이웃으로 보고, **rook 기준**은 경계가 선분으로 맞닿아야 이웃으로 본다. 이름은 체스의 퀸과 룩이 움직이는 방향에서 왔다. `spdep`의 `poly2nb()`는 두 다각형의 경계점 가운데 하나 이상이 아주 가까운 거리(`snap`) 안에서 일치하면 queen 기준의 이웃, 둘 이상이 일치하면 rook 기준의 이웃으로 판정하며, 기본값은 queen 기준이다 [6, Ch. 14].

9장 7.3절의 미국 본토 49개 지역으로 두 기준의 이웃을 만든다.

```r
library(tidyverse)
library(sf)
library(spdep)

USMap <- st_read("data/cb_2024_us_state_5m.shp", quiet = TRUE)
litRates <- read.csv("data/us_literacy_rates_by_state_2025.csv")
continentalUS <- USMap %>%
  left_join(litRates, by = c("NAME" = "State")) %>%
  filter(NAME != "Hawaii" & NAME != "Alaska" &
         NAME != "Puerto Rico" & !is.na(Rate)) %>%
  st_transform(5070)
st_crs(continentalUS)$Name
#> [1] "NAD83 / Conus Albers"

nb_queen <- poly2nb(continentalUS, queen = TRUE)
nb_rook <- poly2nb(continentalUS, queen = FALSE)
nb_queen
#> Neighbour list object:
#> Number of regions: 49
#> Number of nonzero links: 218
#> Percentage nonzero weights: 9.07955
#> Average number of links: 4.44898
```

`st_transform(5070)`은 좌표를 미국 본토의 면적을 보존하는 Albers 정적 도법(EPSG:5070)으로 바꾼다(9장 7.6절). 이웃 판정 결과는 경위도 좌표에서와 같지만, 그림 1처럼 지역의 대표점을 잡아 그리려면 평면 좌표가 알맞다. `poly2nb()`가 돌려주는 이웃 목록(`nb` 객체)은 지역마다 이웃 지역의 번호를 담은 리스트이다. 49개 지역 사이에 이웃 관계가 218개 있고, 한 지역의 이웃은 평균 4.45개이다. 이웃 관계는 대칭이므로 218은 이웃인 주의 쌍 109개를 양쪽에서 센 수이며, $49 \times 49 = 2401$개의 칸 가운데 이웃인 칸의 비율이 9.08%이다.

```r
states <- continentalUS$NAME
states[card(nb_queen) == 1]
#> [1] "Maine"
states[nb_queen[[which(states == "Maine")]]]
#> [1] "New Hampshire"
states[card(nb_queen) == max(card(nb_queen))]
#> [1] "Missouri"  "Tennessee"
d <- card(nb_queen) != card(nb_rook)
data.frame(state = states[d], queen = card(nb_queen)[d],
           rook = card(nb_rook)[d])
#>        state queen rook
#> 1 New Mexico     5    4
#> 2       Utah     6    5
#> 3    Arizona     5    4
#> 4   Colorado     7    6
```

`card()`는 지역마다 이웃의 수를 돌려준다. 메인주는 뉴햄프셔주 하나만 이웃이고, 미주리주와 테네시주는 이웃이 8개로 가장 많다. queen 기준과 rook 기준의 결과가 다른 주는 네 주가 한 점에서 만나는 Four Corners의 애리조나, 콜로라도, 뉴멕시코, 유타뿐이다. queen 기준에서는 대각선으로 마주 보는 애리조나와 콜로라도, 유타와 뉴멕시코가 이웃이 되므로 네 주 모두 이웃이 하나씩 많다.

```r
centers <- st_point_on_surface(st_geometry(continentalUS))
nb_lines <- nb2lines(nb_queen, coords = centers, as_sf = TRUE)

ggplot() +
  geom_sf(data = continentalUS, fill = "grey95", color = "grey60") +
  geom_sf(data = nb_lines, color = "#2A78D6", linewidth = 0.4) +
  geom_sf(data = centers, size = 0.8) +
  theme_void()
```

![그림 1. 미국 본토 49개 지역의 queen 기준 인접 이웃](../../images/Ch15_US-Queen-Neighbors.png)

*그림 1. 미국 본토 49개 지역의 queen 기준 인접 이웃*

`st_point_on_surface()`는 다각형 안에 반드시 들어가는 대표점을 하나씩 구하고, `nb2lines()`는 이웃 목록을 대표점 사이의 선분으로 바꾼다. 그림 1에서 선분 하나가 이웃 관계 하나이며, 동부의 작은 주들은 선분이 촘촘하고 메인주는 선분이 하나뿐이다.

> **[이산수학]** 이웃 목록은 지역을 꼭짓점으로, 이웃 관계를 변으로 하는 무방향 그래프이다. 한 지역의 이웃 수는 그 꼭짓점의 차수이고, `card()`는 차수의 목록을 돌려준다. 차수의 합은 변의 수의 두 배이므로, 이웃 관계 218개를 2로 나눈 109가 그래프의 변의 수이다.

### 2.2 공간 가중치 행렬과 공간 시차

이웃 목록을 계산에 쓰려면 행렬로 바꾼다. $n$개 지역의 **공간 가중치 행렬**(spatial weights matrix) $W$는 $n \times n$ 행렬로, 지역 $j$가 지역 $i$의 이웃이면 $w_{ij} > 0$, 아니면 $w_{ij} = 0$이고, 대각 원소 $w_{ii}$는 0이다. 가장 단순한 이진 가중치(`style = "B"`)는 이웃이면 1을 둔다. 가장 많이 쓰는 행 표준화(`style = "W"`)는 이진 가중치를 행마다 그 합으로 나누어, 지역마다 가중치의 합이 1이 되게 한다.

```math
w_{ij} = \frac{b_{ij}}{\sum_{k} b_{ik}}, \qquad b_{ij} = \begin{cases} 1 & j \text{가 } i \text{의 이웃} \\ 0 & \text{그 밖} \end{cases}
```

> **용어 정의:** **공간 시차(spatial lag)** 는 지역마다 이웃 값의 가중합 $\sum_j w_{ij} x_j$를 구한 값이며, 행렬로는 $Wx$이다. 행 표준화한 가중치에서는 이웃 값의 평균이다.

```r
lw <- nb2listw(nb_queen, style = "W")
co <- which(states == "Colorado")
states[nb_queen[[co]]]
#> [1] "New Mexico" "Utah"       "Wyoming"    "Kansas"     "Arizona"
#> [6] "Nebraska"   "Oklahoma"
round(lw$weights[[co]], 4)
#> [1] 0.1429 0.1429 0.1429 0.1429 0.1429 0.1429 0.1429
continentalUS$Rate[nb_queen[[co]]]
#> [1] 201 219 222 213 208 212 207
lag_rate <- lag.listw(lw, continentalUS$Rate)
c(Colorado = continentalUS$Rate[co], lag = lag_rate[co])
#> Colorado      lag
#> 221.0000 211.7143
```

`nb2listw()`는 이웃 목록과 가중치를 함께 담은 `listw` 객체를 만들고, `lag.listw()`는 모든 지역의 공간 시차를 한꺼번에 구한다. 콜로라도주는 이웃이 7개이므로 행 표준화한 가중치가 모두 $1/7 = 0.1429$이다. 이웃 7개 주의 값 201, 219, 222, 213, 208, 212, 207의 평균 211.71이 콜로라도주의 공간 시차이며, 콜로라도주 자신의 값 221보다 9점쯤 낮다.

행 표준화는 이웃이 많은 지역과 적은 지역을 같은 척도로 비교하게 해 주지만, 이웃이 적은 지역에서는 이웃 하나하나에 큰 가중치를 준다. 메인주의 공간 시차는 뉴햄프셔주 하나의 값이다. 그래서 연구 지역의 가장자리처럼 이웃이 적은 지역의 비중이 상대적으로 커진다 [6, Ch. 14]. 이진 가중치는 반대로 이웃이 많은 지역에 큰 비중을 준다. 어느 쪽이 옳다는 정답은 없으며, 가중치를 바꾸면 3절의 통계량도 달라진다(3.4절).

### 2.3 이웃이 없는 지역과 다른 이웃 기준

인접 기준에서는 섬처럼 다른 지역과 경계를 맞대지 않는 지역에 이웃이 없다. 하와이주와 알래스카주를 넣어 이웃을 만들면 두 주의 이웃 집합이 비고, `nb2listw()`는 오류를 낸다.

```r
allStates <- USMap %>%
  left_join(litRates, by = c("NAME" = "State")) %>%
  filter(NAME != "Puerto Rico" & !is.na(Rate))
nb_all <- poly2nb(allStates)
allStates$NAME[card(nb_all) == 0]
#> [1] "Hawaii" "Alaska"
lw_all <- nb2listw(nb_all, style = "W")
#> Error in nb2listw(nb_all, style = "W") :
#>   Empty neighbour sets found (zero.policy: FALSE)
lw_all <- nb2listw(nb_all, style = "W", zero.policy = TRUE)
```

`poly2nb()`도 이웃이 없는 지역이 있다는 경고를 내며, `card(nb_all) == 0`으로 그 지역을 찾을 수 있다. `zero.policy = TRUE`를 주면 이웃이 없는 지역을 허용하고, 그 지역의 공간 시차는 관례에 따라 0이 된다 [6, Ch. 14]. 0은 실제 이웃의 평균이 아니므로, 이웃이 없는 지역이 있으면 그 지역을 분석에서 빼거나 다른 이웃 기준을 쓰는 편이 낫다. 9장과 10장의 지도도 하와이주와 알래스카주를 뺀 본토 49개 지역을 썼으므로, 이 장도 같은 49개 지역을 쓴다.

인접 대신 거리로 이웃을 정할 수도 있다. `knearneigh()`와 `knn2nb()`는 지역마다 대표점이 가장 가까운 $k$개 지역을 이웃으로 삼고, `dnearneigh()`는 정한 거리 안에 있는 지역을 이웃으로 삼는다 [6, Ch. 14].

```r
pts <- st_centroid(st_geometry(allStates))
nb_knn <- knn2nb(knearneigh(pts, k = 4))
allStates$NAME[nb_knn[[which(allStates$NAME == "Hawaii")]]]
#> [1] "Oregon"     "Nevada"     "Washington" "California"
```

`st_centroid()`는 다각형의 중심점을 구하며, 점이 경위도 좌표이면 `knearneigh()`는 대권 거리로 가까운 지역을 찾는다. $k$개 최근접 이웃 기준에서는 모든 지역에 이웃이 정확히 $k$개씩 생기므로 이웃이 없는 지역이 없다. 대신 하와이주는 중심점 사이의 거리가 약 4,000\~4,400 km인 서부의 네 주를 이웃으로 얻는데, 이것이 분석의 목적에 맞는 이웃인지는 따로 판단해야 한다. 또 이 기준의 이웃 관계는 대칭이 아닐 수 있다. 하와이주에게 오리건주는 이웃이지만, 오리건주의 가장 가까운 네 주는 아이다호, 네바다, 워싱턴, 캘리포니아주이므로 하와이주는 오리건주의 이웃이 아니다.

---

<br>

## 3. 전역 공간 자기상관

### 3.1 콜럼버스 범죄 자료

공간 자기상관이 뚜렷한 예로 `spData` 패키지의 `columbus` 자료를 쓴다. 미국 오하이오주 콜럼버스의 49개 동네(neighborhood)에 대한 1980년 자료로, `CRIME`은 가구 1,000곳당 주거 침입 절도와 차량 절도 건수, `INC`는 가구 소득(1,000달러), `HOVAL`은 주택 가격(1,000달러)이다. Anselin의 1988년 공간 계량경제학 교재의 표에서 온 자료이다 [7].

```r
library(spatialreg)

columbus <- st_read(system.file("shapes/columbus.gpkg",
                                package = "spData"), quiet = TRUE)
st_crs(columbus)$input
#> [1] "Undefined Cartesian SRS with unknown unit"
st_crs(columbus) <- NA
nb_col <- poly2nb(columbus, queen = TRUE)
lw_col <- nb2listw(nb_col, style = "W")
summary(card(nb_col))
#>    Min. 1st Qu.  Median    Mean 3rd Qu.    Max.
#>   2.000   3.000   4.000   4.816   6.000  10.000
summary(columbus$CRIME)
#>    Min. 1st Qu.  Median    Mean 3rd Qu.    Max.
#>  0.1783 20.0485 34.0008 35.1288 48.5855 68.8920
```

`system.file()`은 설치된 패키지 안에 든 파일의 경로를 돌려준다. 이 자료의 좌표는 어떤 지리 좌표계에도 속하지 않는 평면 좌표여서 좌표계가 `Undefined Cartesian SRS`로 되어 있고, 이대로 `geom_sf()`로 그리면 ggplot2가 좌표 변환을 시도하다 오류를 낸다. `st_crs(columbus) <- NA`는 좌표계 정보를 비워 좌표를 그대로 쓰게 한다. 동네마다 이웃은 2\~10개이고 평균 4.8개이며, 범죄율은 0.18에서 68.9까지 넓게 퍼져 있다.

```r
ggplot(columbus) +
  geom_sf(aes(fill = CRIME), color = "white") +
  scale_fill_distiller(palette = "Reds", direction = 1) +
  theme_void()
```

![그림 2. 콜럼버스 49개 동네의 범죄율 단계구분도](../../images/Ch15_Columbus-Crime-Map.png)

*그림 2. 콜럼버스 49개 동네의 범죄율 단계구분도*

`scale_fill_distiller(palette = "Reds", direction = 1)`은 ColorBrewer의 순차 척도(9장 7.5절)로 값이 클수록 진한 빨강을 칠한다. 그림 2에서 범죄율이 높은 동네는 가운데에 모여 있고, 남서쪽과 남동쪽, 북쪽 끝의 바깥 동네는 대체로 범죄율이 낮다.

### 3.2 Moran's I의 정의

전역 공간 자기상관의 대표적인 척도는 Moran's I이다.

> **용어 정의:** **Moran's I** 는 이웃한 지역의 값이 평균을 기준으로 같은 쪽에 있는 정도를 하나의 수로 요약한 전역 공간 자기상관의 척도이다.

```math
I = \frac{n}{S_0} \cdot \frac{\sum_{i}\sum_{j} w_{ij}(x_i - \bar{x})(x_j - \bar{x})}{\sum_{i}(x_i - \bar{x})^2}, \qquad S_0 = \sum_{i}\sum_{j} w_{ij}
```

분자는 이웃한 두 지역의 편차의 곱을 가중치로 더한 것이다. 이웃끼리 둘 다 평균보다 크거나 둘 다 작으면 곱이 양수이고, 하나는 크고 하나는 작으면 음수이다. 분모는 편차 제곱의 합이므로, $I$는 14장 6.1절의 Pearson 상관 계수처럼 함께 움직이는 정도를 변동의 크기로 나눈 값이다. 행 표준화한 가중치에서는 행마다 합이 1이므로 $S_0 = n$이고, 앞의 계수 $n/S_0$은 1이 된다.

공간 자기상관이 없으면, 곧 값이 지역에 무작위로 놓여 있으면 $I$의 기댓값은 0이 아니라 $-1/(n-1)$이다. $n = 49$이면 $-0.0208$로 0에 가깝다. $I$가 이 값보다 크면 양의 공간 자기상관을, 작으면 음의 공간 자기상관을 뜻한다.

```r
z <- columbus$CRIME - mean(columbus$CRIME)
W <- listw2mat(lw_col)
n <- length(z)
S0 <- sum(W)
I <- (n / S0) * sum(W * outer(z, z)) / sum(z^2)
c(I = I, expected = -1 / (n - 1))
#>           I    expected
#>  0.50018856 -0.02083333
```

`listw2mat()`은 `listw` 객체를 보통의 행렬로 바꾼다. `outer(z, z)`는 $z_i z_j$를 $(i, j)$ 원소로 하는 $49 \times 49$ 행렬이고, `W * outer(z, z)`는 원소끼리 곱해 이웃이 아닌 칸을 0으로 지운다. 콜럼버스 범죄율의 Moran's I는 0.500으로, 기댓값 -0.021보다 훨씬 크다.

### 3.3 정규 근사 검정

$I$가 기댓값과 다르더라도 그 차이는 우연일 수 있으므로 검정이 필요하다. 귀무가설은 공간 자기상관이 없다는 것, 곧 관측된 값들이 지역에 무작위로 배치되었다는 것이다. `moran.test()`는 이 귀무가설 아래에서 $I$의 기댓값과 분산을 계산하고, 표준화한 값 $(I - E[I])/\sqrt{\mathrm{Var}(I)}$를 표준 정규 분포와 비교한다.

```r
moran.test(columbus$CRIME, lw_col)
#>
#> 	Moran I test under randomisation
#>
#> data:  columbus$CRIME
#> weights: lw_col
#>
#> Moran I statistic standard deviate = 5.5894, p-value =
#> 1.139e-08
#> alternative hypothesis: greater
#> sample estimates:
#> Moran I statistic       Expectation          Variance
#>       0.500188557      -0.020833333       0.008689289
```

`Moran I statistic standard deviate`가 표준화한 값으로, $(0.5002 + 0.0208)/\sqrt{0.008689} = 5.59$이고 p값은 $1.1 \times 10^{-8}$이다. 기본 대립가설 `greater`는 양의 공간 자기상관이 있다는 단측 가설이다(14장 3.5절). `under randomisation`은 값들의 분포를 가정하지 않고 관측된 값들을 무작위로 재배치하는 상황을 기준으로 분산을 계산했다는 뜻이며, `randomisation = FALSE`를 주면 값이 정규 분포를 따른다고 가정한 분산을 쓴다.

### 3.4 순열 검정

정규 근사는 지역 수가 적거나 값이 치우쳐 있으면 정확하지 않을 수 있다. 이때는 귀무가설을 직접 흉내 내는 **순열 검정**(permutation test)을 쓴다. 관측된 값들을 지역에 무작위로 다시 섞어 놓고 $I$를 계산하는 일을 여러 번 되풀이하면, 공간 자기상관이 없을 때 $I$가 이루는 분포를 얻는다. 관측된 $I$가 그 분포에서 얼마나 극단적인지가 p값이다.

```r
set.seed(2026)
mc_crime <- moran.mc(columbus$CRIME, lw_col, nsim = 999)
mc_crime
#>
#> 	Monte-Carlo simulation of Moran I
#>
#> data:  columbus$CRIME
#> weights: lw_col
#> number of simulations + 1: 1000
#>
#> statistic = 0.50019, observed rank = 1000, p-value = 0.001
#> alternative hypothesis: greater
mc_rate <- moran.mc(continentalUS$Rate, lw, nsim = 999)
mc_rate
#>
#> 	Monte-Carlo simulation of Moran I
#>
#> data:  continentalUS$Rate
#> weights: lw
#> number of simulations + 1: 1000
#>
#> statistic = 0.033693, observed rank = 720, p-value = 0.281
#> alternative hypothesis: greater
```

`nsim = 999`는 999번 섞는다는 뜻이다. 콜럼버스 범죄율에서는 관측값 0.500이 관측값을 포함한 1,000개 가운데 가장 커서(`observed rank = 1000`) p값이 $1/1000 = 0.001$이다. 999번 섞어서 얻을 수 있는 가장 작은 p값이 0.001이므로, 이 결과는 p값이 0.001 이하라는 뜻으로 읽는다. 9장과 10장의 주별 문해율 `Rate`에서는 Moran's I가 0.034이고 p값이 0.281이다. 관측값이 1,000개 가운데 720번째이므로, 무작위 배치에서도 이 정도의 값은 흔히 나온다.

> **[확률및통계]** 순열 검정의 p값은 $(m + 1)/(R + 1)$이다. $R$은 섞은 횟수이고, $m$은 섞어서 얻은 통계량 가운데 관측값 이상인 것의 개수이다. 분자와 분모에 1을 더하는 것은 관측된 배치도 귀무가설 아래에서 나올 수 있는 배치 가운데 하나로 세기 때문이며, 그래서 p값이 0이 되지 않는다.

```r
perm <- bind_rows(
  tibble(data = "Columbus CRIME", I = mc_crime$res[1:999],
         obs = mc_crime$statistic),
  tibble(data = "US Rate", I = mc_rate$res[1:999],
         obs = mc_rate$statistic))

ggplot(perm, aes(x = I)) +
  geom_histogram(bins = 30, fill = "grey75") +
  geom_vline(aes(xintercept = obs), color = "#EB6834",
             linewidth = 1) +
  facet_wrap(~ data, ncol = 1) +
  labs(x = "Moran's I under random permutation", y = "Count") +
  theme_minimal()
```

![그림 3. 무작위 순열로 얻은 Moran's I의 분포와 관측값](../../images/Ch15_Moran-Permutation.png)

*그림 3. 무작위 순열로 얻은 Moran's I의 분포와 관측값*

`mc_crime$res`는 999번의 순열 값 뒤에 관측값을 붙인 길이 1,000의 벡터이므로, `[1:999]`로 순열 값만 꺼낸다. 그림 3의 위쪽에서 콜럼버스 범죄율의 관측값(주황 선)은 순열 분포의 오른쪽 끝보다도 훨씬 바깥에 있고, 아래쪽에서 문해율의 관측값은 분포 안쪽, 가운데에서 조금 오른쪽에 있다. 9장 7.7절에서 문해율 단계구분도는 구간을 나누는 방법에 따라 주 사이의 차이가 크게도 작게도 보였다. 지도에서 비슷한 색의 주가 모여 보이더라도, 그 모임이 무작위 배치로 설명되지 않는지는 이렇게 검정으로 확인해야 한다.

2.2절에서 본 것처럼 가중치를 바꾸면 Moran's I도 달라진다. 문해율에 세 가지 가중치를 적용하면 다음과 같다.

```r
lw_b <- nb2listw(nb_queen, style = "B")
lw_r <- nb2listw(nb_rook, style = "W")
sapply(list(queen_W = lw, queen_B = lw_b, rook_W = lw_r),
       function(w) {
         t <- moran.test(continentalUS$Rate, w)
         round(c(I = unname(t$estimate[1]), p = t$p.value), 3)
       })
#>   queen_W queen_B rook_W
#> I   0.034   0.061  0.080
#> p   0.285   0.179  0.149
```

`sapply()`는 리스트의 가중치마다 함수를 적용하고, 결과를 열로 모은다. Moran's I는 0.034에서 0.080까지 달라지지만, 세 가중치 모두에서 p값이 0.1보다 커서 공간 자기상관이 없다는 결론은 같다. 이렇게 결론이 가중치 선택에 따라 바뀌지 않는지 확인하고, 사용한 가중치를 함께 밝힌다.

### 3.5 Moran 산점도

> **용어 정의:** **Moran 산점도(Moran scatterplot)** 는 표준화한 값 $z_i$를 가로축에, 그 공간 시차 $\sum_j w_{ij} z_j$를 세로축에 놓은 산점도이다.

```r
mp <- tibble(z = as.numeric(scale(columbus$CRIME)),
             lag_z = lag.listw(lw_col, z))
coef(lm(lag_z ~ z, data = mp))
#>  (Intercept)            z
#> -0.004664824  0.500188557

ggplot(mp, aes(x = z, y = lag_z)) +
  geom_hline(yintercept = 0, color = "grey60") +
  geom_vline(xintercept = 0, color = "grey60") +
  geom_point() +
  geom_smooth(method = "lm", se = FALSE, color = "#2A78D6") +
  labs(x = "Standardized CRIME",
       y = "Spatial lag of standardized CRIME") +
  theme_minimal()
```

![그림 4. 콜럼버스 범죄율의 Moran 산점도](../../images/Ch15_Moran-Scatterplot.png)

*그림 4. 콜럼버스 범죄율의 Moran 산점도*

`scale()`은 평균을 빼고 표준 편차로 나누어 값을 표준화하며, `tibble()` 안에서는 앞에서 만든 열 `z`를 뒤의 열을 계산하는 데 바로 쓸 수 있다. 행 표준화한 가중치에서 Moran 산점도의 최소제곱 직선의 기울기는 Moran's I와 같다. 가로축의 평균이 0이므로 기울기는 $\sum_i z_i (Wz)_i / \sum_i z_i^2$이고, $S_0 = n$일 때 이것이 3.2절의 정의와 같기 때문이다. 출력의 기울기 0.500은 3.2절에서 직접 계산한 값과 일치한다.

산점도의 네 사분면은 지역의 유형을 나눈다. 오른쪽 위는 자신도 높고 이웃도 높은 지역, 왼쪽 아래는 자신도 낮고 이웃도 낮은 지역으로, 둘 다 양의 공간 자기상관에 기여한다. 왼쪽 위와 오른쪽 아래는 값이 이웃과 반대쪽에 있는 지역이다. 그림 4에서 점은 대부분 오른쪽 위와 왼쪽 아래에 있다. 왼쪽 위 끝의 점은 범죄율이 가장 낮은 축에 드는데 이웃의 범죄율은 높은 동네로, 그림 2의 북서쪽에서 도심과 맞닿은 옅은 색의 동네이다.

---

<br>

## 4. 국지적 공간 자기상관

### 4.1 국지적 Moran's I

전역 Moran's I는 지역 전체를 요약한 값 하나이므로, 군집이 어디에 있는지는 알려 주지 않는다. 국지적 Moran's I는 Moran's I를 지역마다 나누어 계산한 값으로, 지역 $i$의 값과 그 이웃 값의 관계를 잰다.

```math
I_i = \frac{z_i}{m_2} \sum_{j} w_{ij} z_j, \qquad z_i = x_i - \bar{x}, \qquad m_2 = \frac{1}{n}\sum_{k} z_k^2
```

$I_i$가 양수이면 지역 $i$가 이웃과 같은 쪽(둘 다 평균 위 또는 둘 다 평균 아래)에 있고, 음수이면 반대쪽에 있다. 행 표준화한 가중치에서는 $\sum_i I_i = nI$, 곧 국지적 Moran's I의 평균이 전역 Moran's I이다.

> **용어 정의:** **LISA(local indicators of spatial association)** 는 지역마다 계산하며 그 합이나 평균이 전역 통계량과 비례하는 국지적 공간 자기상관의 지표이다. 국지적 Moran's I가 대표적인 LISA이다.

```r
loc <- localmoran(columbus$CRIME, lw_col)
round(head(loc, 3), 4)
#>       Ii    E.Ii Var.Ii   Z.Ii Pr(z != E(Ii))
#> 1 0.7368 -0.0286 0.6661 0.9378         0.3483
#> 2 0.5288 -0.0203 0.3103 0.9857         0.3243
#> 3 0.0939 -0.0015 0.0176 0.7184         0.4725
mean(loc[, "Ii"])
#> [1] 0.5001886
```

`localmoran()`은 지역마다 $I_i$(`Ii`), 귀무가설 아래의 기댓값(`E.Ii`)과 분산(`Var.Ii`), 표준화한 값(`Z.Ii`), 정규 근사에 따른 양측 p값(`Pr(z != E(Ii))`)을 담은 행렬을 돌려준다. 첫째 동네는 $I_1 = 0.737$로 이웃과 비슷하지만, p값이 0.348이어서 우연으로 설명될 수 있다. `Ii` 열의 평균 0.5002는 3.2절의 전역 Moran's I와 같다. 정규 근사 대신, 지역 $i$의 값은 고정하고 나머지 값만 섞어 그 지역의 이웃 값을 뽑는 조건부 순열로 p값을 구하는 `localmoran_perm()`도 있다 [6, Ch. 15].

### 4.2 네 가지 유형

`localmoran()`의 결과에는 각 지역이 Moran 산점도의 어느 사분면에 있는지가 `quadr` 속성으로 붙어 있으며, 그 가운데 `mean` 열은 평균을 기준으로 나눈 사분면이다.

| 유형 | 지역의 값 | 이웃의 값(공간 시차) | 해석 |
|:--|:--|:--|:--|
| High-High | 평균보다 높음 | 평균보다 높음 | 높은 값의 군집(hot spot) |
| Low-Low | 평균보다 낮음 | 평균보다 낮음 | 낮은 값의 군집(cold spot) |
| High-Low | 평균보다 높음 | 평균보다 낮음 | 낮은 이웃에 둘러싸인 높은 이상 지역 |
| Low-High | 평균보다 낮음 | 평균보다 높음 | 높은 이웃에 둘러싸인 낮은 이상 지역 |

*표 2. 국지적 Moran's I에 따른 지역의 네 유형*

```r
quad <- attr(loc, "quadr")$mean
p <- loc[, "Pr(z != E(Ii))"]
table(quad)
#> quad
#>   Low-Low  High-Low  Low-High High-High
#>        20         3         5        21
table(quad[p < 0.05])
#>
#>   Low-Low  High-Low  Low-High High-High
#>         4         0         0        11
```

49개 동네 가운데 21개가 High-High, 20개가 Low-Low로, 대부분이 양의 공간 자기상관의 사분면에 있다. 그러나 사분면은 $I_i$의 부호만 나타낼 뿐 유의성은 따지지 않는다. p값이 0.05보다 작은 동네만 남기면 High-High 11개와 Low-Low 4개가 남는다.

### 4.3 다중 비교의 보정

국지적 Moran's I는 지역마다 검정을 한 번씩, 모두 49번 한다. 14장 7.2절에서 본 것처럼 검정을 여러 번 하면 귀무가설이 모두 참이어도 일부가 우연히 유의하게 나온다. 유의수준 0.05로 서로 독립인 검정을 49번 하면 평균 $49 \times 0.05 = 2.45$개가 우연히 유의하다. 게다가 이웃한 지역의 $I_i$는 같은 값을 나누어 쓰므로 서로 독립도 아니다. [6, Ch. 15]는 Caldas de Castro와 Singer(2006)의 연구를 들어, 보정하지 않은 p값보다 거짓 발견 비율(false discovery rate, FDR)로 보정한 p값이 흥미로운 군집을 더 잘 보여 준다고 소개한다.

```r
p_fdr <- p.adjust(p, method = "fdr")
table(quad[p_fdr < 0.05])
#>
#>   Low-Low  High-Low  Low-High High-High
#>         0         0         0         4
```

`p.adjust()`의 `method = "fdr"`은 14장 7.2절의 `method = "BH"`와 같은 Benjamini-Hochberg 방법이다. 보정한 p값이 0.05보다 작은 동네는 High-High 4개뿐이다.

```r
lisa <- columbus %>%
  mutate(raw = if_else(p < 0.05, as.character(quad), "Not sig."),
         fdr = if_else(p_fdr < 0.05, as.character(quad),
                       "Not sig.")) %>%
  pivot_longer(c(raw, fdr), names_to = "rule",
               values_to = "cluster") %>%
  mutate(rule = factor(rule, levels = c("raw", "fdr"),
                       labels = c("p < 0.05", "FDR < 0.05")))

ggplot(lisa) +
  geom_sf(aes(fill = cluster), color = "white") +
  facet_wrap(~ rule) +
  scale_fill_manual(values = c("High-High" = "#D7301F",
                               "Low-Low" = "#2A78D6",
                               "High-Low" = "#FDAE61",
                               "Low-High" = "#ABD9E9",
                               "Not sig." = "grey85")) +
  theme_void()
```

![그림 5. 보정 전과 보정 뒤의 국지적 Moran's I 군집 지도](../../images/Ch15_LISA-Cluster-Map.png)

*그림 5. 보정 전과 보정 뒤의 국지적 Moran's I 군집 지도*

`if_else()`는 유의한 동네에만 유형 이름을 남기고 나머지는 `"Not sig."`로 바꾼다. `pivot_longer()`(5장 3.2절)는 두 기준의 열을 한 열로 모아 `facet_wrap()`으로 두 지도를 나란히 그리게 하며, sf 객체에 쓰면 도형 열도 행마다 함께 복제된다. 그림 5의 왼쪽 지도에서는 가운데의 High-High 군집과 남서쪽, 동쪽 바깥의 Low-Low 동네가 보이지만, 오른쪽의 보정한 지도에는 가운데의 High-High 4개 동네만 남는다. 범죄율이 높은 군집이 가운데에 있다는 결론은 보정 뒤에도 유지되고, 바깥 동네의 낮은 군집은 보정 뒤에는 우연과 구별되지 않는다.

---

<br>

## 5. 공간 회귀

### 5.1 회귀 잔차의 공간 자기상관

범죄율이 공간적으로 모여 있는 것은 소득이나 주택 가격처럼 범죄율과 관련된 변수가 공간적으로 모여 있기 때문일 수 있다. 그렇다면 그 변수들로 회귀한 뒤의 잔차에는 공간 자기상관이 남지 않아야 한다. 10장의 최소제곱 회귀로 범죄율을 소득과 주택 가격에 회귀한다.

```r
f_crime <- CRIME ~ INC + HOVAL
ols <- lm(f_crime, data = columbus)
round(summary(ols)$coefficients, 4)
#>             Estimate Std. Error t value Pr(>|t|)
#> (Intercept)  68.6190     4.7355 14.4904   0.0000
#> INC          -1.5973     0.3341 -4.7805   0.0000
#> HOVAL        -0.2739     0.1032 -2.6544   0.0109
lm.morantest(ols, lw_col)
#>
#> 	Global Moran I for regression residuals
#>
#> data:
#> model: lm(formula = f_crime, data = columbus)
#> weights: lw_col
#>
#> Moran I statistic standard deviate = 2.8393, p-value = 0.00226
#> alternative hypothesis: greater
#> sample estimates:
#> Observed Moran I      Expectation         Variance
#>      0.222109407     -0.033418335      0.008099305
```

소득이 1,000달러 높으면 범죄율이 1.60건, 주택 가격이 1,000달러 높으면 0.27건 낮고, 두 계수 모두 유의하다. `lm.morantest()`는 회귀 잔차의 Moran's I를 계산하고 검정한다. 잔차의 Moran's I는 0.222로 원래 범죄율의 0.500보다 줄었지만, p값이 0.0023으로 여전히 유의하다. 기댓값이 -0.021이 아니라 -0.033인 것은 잔차가 설명 변수와 직교하도록 추정된 값이어서 서로 독립이 아니기 때문이며, `lm.morantest()`는 설명 변수의 행렬을 반영한 기댓값과 분산을 쓴다.

설명 변수를 넣은 뒤에도 잔차에 양의 공간 자기상관이 남았으므로, 10장 5.5절의 오차의 독립성 가정이 깨졌다. 잔차를 지도로 그려 확인한다.

```r
columbus$resid <- residuals(ols)

ggplot(columbus) +
  geom_sf(aes(fill = resid), color = "white") +
  scale_fill_gradient2(low = "#2A78D6", mid = "white",
                       high = "#D7301F") +
  theme_void()
```

![그림 6. 최소제곱 회귀 잔차의 지도](../../images/Ch15_OLS-Residual-Map.png)

*그림 6. 최소제곱 회귀 잔차의 지도*

`scale_fill_gradient2()`는 0을 흰색으로 두고 음수와 양수를 서로 다른 색으로 칠하는 발산 척도(9장 7.5절)이다. 그림 6에서 잔차가 양수인 동네(빨강)는 가운데와 동쪽에, 음수인 동네(파랑)는 남서쪽 바깥과 북서쪽에 모여 있으며, 가장 진한 파랑은 북서쪽의 한 동네(잔차 -34.4)이다. 모형이 범죄율을 과소 예측하는 동네와 과대 예측하는 동네가 각각 덩어리를 이루는 것이다.

### 5.2 공간 시차 모형과 공간 오차 모형

잔차의 공간 자기상관을 모형에 넣는 대표적인 방법은 둘이다. **공간 시차 모형**(spatial lag model, SLM 또는 SAR)은 이웃의 종속 변수 값이 자신의 종속 변수에 직접 영향을 준다고 본다.

```math
y = \rho W y + X\beta + \varepsilon
```

$Wy$는 2.2절의 공간 시차, 곧 이웃 동네 범죄율의 평균이고 $\rho$는 그 영향의 크기이다. 이웃 동네의 범죄가 자기 동네로 번지는 **파급 효과**(spillover)를 나타낸다. **공간 오차 모형**(spatial error model, SEM)은 종속 변수 사이의 직접 영향은 없고, 오차항이 공간적으로 상관되어 있다고 본다.

```math
y = X\beta + u, \qquad u = \lambda W u + \varepsilon
```

모형에 넣지 않은 변수가 공간적으로 모여 있으면 그 영향이 오차항 $u$에 들어가 이웃끼리 비슷해진다. 공간 오차 모형은 이런 공간 구조를 오차에서 처리하며, $\beta$의 해석은 최소제곱 회귀와 같다. 두 모형 모두 $\varepsilon$은 서로 독립인 오차이고, $\rho = 0$이나 $\lambda = 0$이면 최소제곱 회귀가 된다 [6, Ch. 17].

공간 시차 모형은 $y$가 양변에 있으므로, $y$에 대해 풀면 다음과 같다.

```math
y = (I - \rho W)^{-1} X\beta + (I - \rho W)^{-1}\varepsilon
```

> **[선형대수학]** $W$가 행 표준화되어 있고 $\rho$의 절댓값이 1보다 작으면 $(I - \rho W)^{-1} = I + \rho W + \rho^2 W^2 + \cdots$로 전개된다. $W^2$의 $(i, j)$ 원소는 이웃의 이웃을 거쳐 $i$와 $j$를 잇는 경로의 가중치를 더한 값이므로, 한 지역의 설명 변수가 바뀌면 그 영향이 이웃, 이웃의 이웃으로 $\rho$배씩 줄어들며 퍼진다. 5.5절의 간접 효과가 이 전개에서 나온다.

또한 $Wy$는 $\varepsilon$과 상관되어 있으므로, 공간 시차 모형을 `lm()`의 최소제곱법으로 추정하면 계수가 편향된다. `spatialreg`는 두 모형을 12장의 로지스틱 회귀처럼 최대 우도법으로 추정한다.

### 5.3 Rao score 검정

어느 모형을 쓸지는 최소제곱 회귀의 잔차로 계산하는 Rao score 검정(Lagrange 승수 검정이라고도 한다)으로 가늠한다. `lm.RStests()`는 다섯 가지 검정을 계산한다 [8].

| 검정 | 확인하는 것 |
|:--|:--|
| `RSerr` | 오차의 공간 자기상관 |
| `RSlag` | 모형에서 빠진 공간 시차 $Wy$ |
| `adjRSerr` | 공간 시차가 빠졌을 가능성을 감안한 오차의 공간 자기상관 |
| `adjRSlag` | 오차의 공간 자기상관이 있을 가능성을 감안한 빠진 공간 시차 |
| `SARMA` | 두 가지를 함께 보는 검정(`RSerr`와 `adjRSlag`의 합) |

*표 3. `lm.RStests()`의 다섯 가지 검정*

```r
summary(lm.RStests(ols, lw_col, test = "all"))
#> 	Rao's score (a.k.a Lagrange multiplier) diagnostics for
#> 	spatial dependence
#> data:
#> model: lm(formula = f_crime, data = columbus)
#> test weights: lw_col
#>
#>          statistic parameter  p.value
#> RSerr     5.206214         1 0.022506 *
#> RSlag     8.897999         1 0.002855 **
#> adjRSerr  0.043906         1 0.834029
#> adjRSlag  3.735691         1 0.053262 .
#> SARMA     8.941905         2 0.011436 *
#> ---
#> Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
```

단순 검정인 `RSerr`(p = 0.023)와 `RSlag`(p = 0.0029)는 둘 다 유의하다. 둘 중 하나가 있으면 다른 검정도 함께 반응하기 쉬우므로, 서로를 감안한 수정 검정을 본다. `adjRSlag`는 p = 0.053으로 경계에 있고, `adjRSerr`는 p = 0.83으로 전혀 유의하지 않다. 공간 시차를 감안하면 오차의 자기상관은 남지 않으므로, 이 자료에는 공간 시차 모형이 더 알맞다고 판단한다. `SARMA`의 통계량 8.94는 `RSerr`의 5.21과 `adjRSlag`의 3.74를 더한 값이다. 이 검정들은 spdep 1.3-2판부터 Lagrange 승수(LM) 검정 대신 Rao score(RS) 검정이라는 이름을 쓰며, 그전의 자료에는 `lm.LMtests()`라는 함수 이름으로 나온다 [8].

> **주의:** 검정 결과에 따라 모형을 차례로 고르는 방식은 편리하지만, 검정이 모두 최소제곱 모형을 기준으로 하므로 빠진 변수 같은 다른 잘못된 설정에도 반응할 수 있다. [6, Ch. 17]은 이런 사전 검정에 기대기보다 더 일반적인 모형을 추정해 비교하는 쪽을 택한다. 검정 결과와 함께, 이웃의 종속 변수가 실제로 파급될 만한 현상인지, 공간적으로 모인 변수가 모형에서 빠졌을 만한지를 따져 모형을 고른다.

### 5.4 모형의 적합과 비교

```r
lag_mod <- lagsarlm(f_crime, data = columbus, listw = lw_col)
summary(lag_mod)
#>
#> Call:lagsarlm(formula = f_crime, data = columbus, listw = lw_col)
#>
#> Residuals:
#>        Min         1Q     Median         3Q        Max
#> -37.652017  -5.334611   0.071473   6.107196  23.302617
#>
#> Type: lag
#> Coefficients: (asymptotic standard errors)
#>              Estimate Std. Error z value  Pr(>|z|)
#> (Intercept) 45.603248   7.257404  6.2837 3.306e-10
#> INC         -1.048728   0.307406 -3.4115  0.000646
#> HOVAL       -0.266335   0.089096 -2.9893  0.002796
#>
#> Rho: 0.42333, LR test value: 9.4065, p-value: 0.0021621
#> Asymptotic standard error: 0.11951
#>     z-value: 3.5422, p-value: 0.00039686
#> Wald statistic: 12.547, p-value: 0.00039686
#>
#> Log likelihood: -182.674 for lag model
#> ML residual variance (sigma squared): 96.857, (sigma: 9.8416)
#> Number of observations: 49
#> Number of parameters estimated: 5
#> AIC: 375.35, (AIC for lm: 382.75)
#> LM test for residual autocorrelation
#> test value: 0.24703, p-value: 0.61917
```

`lagsarlm()`은 공간 시차 모형을 추정한다. $\hat{\rho} = 0.423$이고, $\rho = 0$에 대한 우도비 검정(`LR test`, 12장 4.7절)의 p값은 0.0022이다. 모형의 식에서 이웃 동네 범죄율의 평균이 10건 높으면 자기 동네의 범죄율이 약 4.2건 높다는 뜻이다. 소득의 계수는 -1.05로 최소제곱 회귀의 -1.60과 다르지만, 공간 시차 모형의 계수는 5.5절에서 보듯 최소제곱 회귀의 계수와 뜻이 다르므로 바로 비교하지 않는다. AIC는 375.35로 최소제곱 회귀의 382.75보다 작다(10장 6.4절). 마지막 줄은 공간 시차 모형의 잔차에 남은 공간 자기상관을 검정한 것이며, p = 0.62로 남은 자기상관이 없다.

```r
err_mod <- errorsarlm(f_crime, data = columbus, listw = lw_col)
round(coef(err_mod), 4)
#>      lambda (Intercept)         INC       HOVAL
#>      0.5468     60.2795     -0.9573     -0.3046
c(OLS = AIC(ols), lag = AIC(lag_mod), error = AIC(err_mod))
#>      OLS      lag    error
#> 382.7545 375.3479 377.4989
```

`errorsarlm()`은 공간 오차 모형을 추정한다. $\hat{\lambda} = 0.547$이고, 계수는 소득 -0.957, 주택 가격 -0.305이다. 공간 오차 모형의 계수는 최소제곱 회귀의 계수와 같은 뜻이므로 바로 비교할 수 있으며, 소득의 효과가 최소제곱 회귀보다 작게 추정되었다. 세 모형을 비교하면 표 4와 같다.

| 모형 | 공간 계수 | `INC` | `HOVAL` | AIC |
|:--|--:|--:|--:|--:|
| 최소제곱 회귀 | 없음 | -1.597 | -0.274 | 382.75 |
| 공간 시차 모형 | $\rho = 0.423$ | -1.049 | -0.266 | 375.35 |
| 공간 오차 모형 | $\lambda = 0.547$ | -0.957 | -0.305 | 377.50 |

*표 4. 콜럼버스 범죄율에 대한 세 회귀 모형의 추정 결과*

AIC가 가장 작은 모형은 공간 시차 모형으로, 5.3절의 검정과 같은 결론이다. 두 공간 모형 모두 AIC가 최소제곱 회귀보다 5 이상 작으므로, 공간 자기상관을 모형에 넣으면 자료를 더 잘 설명한다.

### 5.5 직접 효과와 간접 효과

공간 시차 모형에서는 계수 $\beta_k$를 "$x_k$가 1 늘 때 $y$의 변화"로 읽을 수 없다. 5.2절의 전개처럼 한 동네의 소득이 늘면 그 동네의 범죄율이 줄고, 그것이 공간 시차를 통해 이웃의 범죄율을 줄이며, 그 변화가 다시 자기 동네로 돌아온다. 공간 시차의 계수가 0이 아니면 계수 하나로는 설명 변수의 효과를 나타낼 수 없으므로, [6, Ch. 17]은 계수 대신 효과(impacts)를 보고하도록 권한다. $x_k$가 바뀔 때 $y$가 받는 영향은 행렬 $S_k = (I - \rho W)^{-1}\beta_k$로 나타난다.

- **직접 효과**(direct impact)는 $S_k$의 대각 원소의 평균으로, 자기 동네의 $x_k$가 자기 동네의 $y$에 주는 효과이다.
- **간접 효과**(indirect impact)는 대각 밖 원소의 행 합의 평균으로, 다른 동네의 $x_k$가 파급을 거쳐 주는 효과이다.
- **총효과**(total impact)는 둘의 합이다.

```r
impacts(lag_mod, listw = lw_col)
#> Impact measures (lag, exact):
#>                 Direct   Indirect      Total
#> INC dy/dx   -1.1008955 -0.7176834 -1.8185788
#> HOVAL dy/dx -0.2795832 -0.1822627 -0.4618459
coef(lag_mod)["INC"] / (1 - lag_mod$rho)
#>       INC
#> -1.818579
```

소득의 직접 효과는 -1.10으로 계수 -1.05보다 절댓값이 조금 크다. 자기 동네의 변화가 이웃을 거쳐 되돌아오는 몫이 더해지기 때문이다. 모든 동네의 소득이 1,000달러씩 늘면 범죄율은 평균 1.82건 줄고, 그 가운데 0.72건은 이웃 동네의 소득 증가가 파급되어 생긴 몫이다. 행 표준화한 가중치에서는 $W$의 각 행의 합이 1이므로 총효과가 $\beta_k/(1 - \rho) = -1.049/(1 - 0.423)$과 같으며, 마지막 코드가 이를 확인한다.

### 5.6 분석 절차

지금까지의 절차를 정리하면 그림 7과 같다.

```mermaid
flowchart TD
    A["지도와 Moran's I<br>moran.test(), moran.mc()"] --> B["최소제곱 회귀<br>lm()"]
    B --> C["잔차의 Moran's I<br>lm.morantest()"]
    C -->|유의하지 않음| D["최소제곱 회귀로 해석"]
    C -->|유의함| E["Rao score 검정<br>lm.RStests()"]
    E --> F["공간 시차 모형<br>lagsarlm()"]
    E --> G["공간 오차 모형<br>errorsarlm()"]
    F --> H["효과 분해<br>impacts()"]
    G --> I["계수를 그대로 해석"]
```

*그림 7. 면적 자료의 공간 회귀 분석 절차*

공간 시차 모형과 공간 오차 모형 밖에도, 설명 변수의 공간 시차 $WX$를 넣는 SLX 모형, 종속 변수와 설명 변수의 공간 시차를 함께 넣는 공간 Durbin 모형(SDM) 같은 확장 모형이 있으며, `spatialreg`의 `lmSLX()`와 `lagsarlm(..., Durbin = TRUE)`로 추정한다 [6, Ch. 17].

---

<br>

## 6. 공간 분석의 흔한 실수

- **지도의 인상만으로 군집을 주장한다.** 단계구분도는 구간과 색에 따라 인상이 바뀐다(9장 7.7절). 주별 문해율은 지도에서 비슷한 색의 주가 모여 보여도 Moran's I의 p값이 0.28로, 무작위 배치와 구별되지 않았다(3.4절).
- **공간 가중치를 하나만 써 보고 결론을 낸다.** 가중치를 바꾸면 통계량이 달라진다. 주별 문해율의 Moran's I는 가중치에 따라 0.034에서 0.080까지 달라졌다(3.4절). 결론이 가중치 선택에 따라 바뀌지 않는지 확인하고, 사용한 가중치를 밝힌다.
- **이웃이 없는 지역을 무심코 허용한다.** `zero.policy = TRUE`로 오류를 없애면 그 지역의 공간 시차가 0이 되어 통계량이 왜곡될 수 있다(2.3절).
- **국지적 검정의 p값을 보정 없이 읽는다.** 지역마다 검정하므로 우연히 유의한 지역이 생긴다. 콜럼버스에서는 보정 전 15개였던 유의한 동네가 FDR 보정 뒤 4개로 줄었다(4.3절).
- **Moran's I가 유의하면 곧 지역 사이의 상호 작용이 있다고 본다.** 공간 자기상관의 척도는 빠진 변수나 추세 같은 다른 잘못된 설정에도 반응한다 [6, Ch. 15]. 콜럼버스 범죄율의 Moran's I 0.500이 회귀 뒤 잔차에서 0.222로 줄어든 것처럼, 공간 패턴의 일부는 설명 변수로 설명된다.
- **잔차의 공간 자기상관을 확인하지 않고 최소제곱 회귀의 p값을 보고한다.** 잔차에 공간 자기상관이 있으면 표준 오차가 과소 추정된다. `lm.morantest()`로 확인한 뒤 공간 회귀를 검토한다(5.1절).
- **공간 시차 모형의 계수를 한계 효과로 읽는다.** 파급 효과 때문에 직접 효과도 계수와 다르고, $\rho$가 양수이면 총효과의 절댓값은 계수보다 크다. `impacts()`로 효과를 나누어 보고한다(5.5절).
- **지역 단위의 결과로 개인을 추론한다.** 지역 사이의 관계를 개인 사이의 관계로 옮기는 것은 10장 7.3절의 생태학적 오류이다. 또 같은 자료라도 지역을 나누는 단위(주, 군, 구역)나 경계를 바꾸면 통계량이 달라지는데, 이를 **가변 공간 단위 문제**(modifiable areal unit problem, MAUP)라고 한다.

---

<br>

## 개념 적용

**T/F 점검:**

| 문장 | 판단과 근거 |
|:-----|:-----|
| 공간 자기상관이 없으면 Moran's I의 기댓값은 0이다. | **F.** 기댓값은 $-1/(n-1)$이며, 지역이 49개이면 -0.021이다. |
| 행 표준화한 가중치에서 Moran 산점도의 최소제곱 직선의 기울기는 Moran's I와 같다. | **T.** 콜럼버스 범죄율에서 기울기와 Moran's I가 모두 0.500이었다. |
| queen 기준의 이웃은 rook 기준의 이웃을 모두 포함한다. | **T.** 경계가 선분으로 맞닿은 두 지역은 경계점도 공유한다. Four Corners의 대각선 쌍처럼 한 점에서만 만나는 쌍이 queen 기준에만 더해진다. |
| `zero.policy = TRUE`를 주면 이웃이 없는 지역의 공간 시차는 전체 평균으로 채워진다. | **F.** 관례에 따라 0이 된다. |
| 국지적 Moran's I로 49개 지역을 유의수준 0.05에서 검정하면, 공간 자기상관이 없어도 유의한 지역이 나올 수 있다. | **T.** 검정을 여러 번 하므로 우연히 유의한 지역이 생기며, FDR 같은 보정이 필요하다. |
| 종속 변수에 공간 자기상관이 있으면 회귀 잔차에도 같은 크기의 공간 자기상관이 남는다. | **F.** 설명 변수가 공간 패턴의 일부를 설명하면 줄어든다. 콜럼버스 범죄율에서는 0.500이 잔차에서 0.222로 줄었다. |
| 공간 시차 모형의 계수 $\beta_k$는 $x_k$가 1 늘 때 $y$의 평균 변화량이다. | **F.** 파급 효과 때문에 직접 효과도 $\beta_k$와 다르고, 행 표준화한 가중치에서 총효과는 $\beta_k/(1 - \rho)$이다. |
| 공간 오차 모형은 오차항이 이웃끼리 상관되어 있다고 보는 모형이다. | **T.** $u = \lambda W u + \varepsilon$으로 오차의 공간 상관을 나타내며, 계수의 해석은 최소제곱 회귀와 같다. |

---

<br>

## 요약

| 개념 | 핵심 요약 |
|------|------------|
| 공간 자기상관 | 가까운 지역끼리 값이 비슷하거나 엇갈리는 성질이며, 추론의 독립성 가정을 깨뜨린다. |
| 인접 이웃 | queen 기준은 점만 공유해도, rook 기준은 경계선을 공유해야 이웃이며, `poly2nb()`로 만든다. |
| 공간 가중치 행렬 | 이웃 관계를 $W$로 나타내며, 행 표준화(`W`)는 행마다 합을 1로 하고 이진 가중치(`B`)는 이웃에 1을 둔다. |
| 공간 시차 | $Wx$이며, 행 표준화한 가중치에서는 이웃 값의 평균이다. |
| 이웃이 없는 지역 | `zero.policy = TRUE`로 허용하면 공간 시차가 0이 되므로, 제외하거나 거리 기반 이웃을 검토한다. |
| 전역 Moran's I | 이웃끼리의 편차의 곱을 변동으로 나눈 값이며, 무작위 배치에서의 기댓값은 $-1/(n-1)$이다. |
| 정규 근사와 순열 검정 | `moran.test()`는 정규 근사로, `moran.mc()`는 값을 무작위로 섞어 얻은 분포로 p값을 구한다. |
| Moran 산점도 | 표준화한 값과 그 공간 시차의 산점도이며, 최소제곱 직선의 기울기가 Moran's I이다. |
| 국지적 Moran's I | 지역마다 이웃과의 관계를 재는 LISA이며, 지역을 High-High, Low-Low, High-Low, Low-High로 나눈다. |
| 다중 비교 | 지역마다 검정하므로 FDR 같은 보정으로 우연히 유의한 지역을 걸러 낸다. |
| 잔차의 공간 자기상관 | `lm.morantest()`로 검정하며, 유의하면 최소제곱 회귀의 표준 오차를 믿을 수 없다. |
| 공간 시차 모형 | $y = \rho W y + X\beta + \varepsilon$이며, 이웃의 종속 변수가 파급되는 과정을 나타낸다. |
| 공간 오차 모형 | $y = X\beta + u$, $u = \lambda W u + \varepsilon$이며, 오차의 공간 상관을 나타낸다. |
| Rao score 검정 | `lm.RStests()`의 수정 검정으로 공간 시차와 오차의 자기상관 가운데 어느 쪽이 남는지 가늠한다. |
| 직접 효과와 간접 효과 | 공간 시차 모형에서는 계수 대신 `impacts()`의 직접 효과, 간접 효과, 총효과를 해석한다. |

---

<br>

## 점검 문제

1. **공간 시차:** 지역 A의 이웃이 B, C, D이고 세 지역의 값이 각각 10, 14, 18이다. 행 표준화한 가중치와 이진 가중치에서 A의 공간 시차를 각각 구하라.

   <details>
   <summary>정답</summary>

   행 표준화한 가중치에서는 이웃마다 가중치가 $1/3$이므로 공간 시차는 $(10 + 14 + 18)/3 = 14$로 이웃 값의 평균이다. 이진 가중치에서는 이웃마다 가중치가 1이므로 공간 시차는 합인 $10 + 14 + 18 = 42$이다.

   </details>

2. **queen과 rook:** 바둑판처럼 3행 3열로 놓인 정사각형 지역 9개가 있다. 가운데 지역과 꼭짓점에 있는 지역의 이웃 수를 queen 기준과 rook 기준으로 각각 구하라.

   <details>
   <summary>정답</summary>

   가운데 지역은 queen 기준에서 둘레의 8개 지역이 모두 이웃이고, rook 기준에서는 변을 맞댄 위, 아래, 왼쪽, 오른쪽의 4개만 이웃이다. 꼭짓점의 지역은 queen 기준에서 3개(변을 맞댄 2개와 대각선의 가운데 지역), rook 기준에서 2개가 이웃이다.

   </details>

3. **Moran's I의 기댓값:** 지역이 101개인 자료에서 공간 자기상관이 없다는 귀무가설 아래의 Moran's I의 기댓값을 구하라. 관측된 Moran's I가 0.01이면 양의 공간 자기상관이 있다고 바로 말할 수 있는가?

   <details>
   <summary>정답</summary>

   기댓값은 $-1/(101 - 1) = -0.01$이다. 0.01은 기댓값보다 크지만, 그 차이가 무작위 배치에서도 흔히 나오는 크기인지는 $I$의 분산에 달려 있다. `moran.test()`나 `moran.mc()`로 p값을 구해 판단해야 하며, 값이 기댓값보다 크다는 것만으로는 말할 수 없다.

   </details>

4. **순열 검정:** `moran.mc()`를 `nsim = 499`로 실행했더니, 섞어서 얻은 499개의 값 가운데 관측값 이상인 것이 4개였다. p값을 구하라. 이 설정에서 얻을 수 있는 가장 작은 p값은 얼마인가?

   <details>
   <summary>정답</summary>

   p값은 $(4 + 1)/(499 + 1) = 0.01$이다. 섞은 값 가운데 관측값 이상인 것이 하나도 없을 때 p값이 가장 작으며, 그 값은 $(0 + 1)/500 = 0.002$이다.

   </details>

5. **국지적 Moran's I의 유형:** 범죄율이 평균보다 크게 높은 지역의 이웃들이 모두 평균보다 낮은 범죄율을 보인다. 이 지역은 Moran 산점도의 어느 사분면에 있으며, $I_i$의 부호는 무엇인가?

   <details>
   <summary>정답</summary>

   자신의 값은 평균보다 높고($z_i > 0$) 공간 시차는 평균보다 낮으므로($\sum_j w_{ij} z_j < 0$) 오른쪽 아래 사분면의 High-Low 지역이다. $I_i$는 $z_i$와 $\sum_j w_{ij} z_j$의 곱에 비례하므로 음수이며, 낮은 이웃에 둘러싸인 높은 이상 지역을 뜻한다.

   </details>

6. **잔차 진단:** 주택 가격을 소득으로 회귀한 잔차에 `lm.morantest()`를 적용했더니 Moran's I가 0.35이고 p값이 0.001이었다. 이 결과가 회귀 계수의 표준 오차와 p값에 대해 뜻하는 것을 쓰고, 다음 분석 단계를 제시하라.

   <details>
   <summary>정답</summary>

   잔차에 양의 공간 자기상관이 있으므로 오차의 독립성 가정이 깨졌다. 최소제곱 회귀의 표준 오차는 과소 추정되어 p값이 실제보다 작게 나올 수 있다. 다음 단계로 `lm.RStests()`의 수정 검정으로 공간 시차와 오차의 자기상관 가운데 어느 쪽이 남는지 보고, `lagsarlm()`이나 `errorsarlm()`으로 공간 모형을 적합한 뒤 AIC와 잔차의 공간 자기상관으로 모형을 비교한다.

   </details>

7. **효과의 분해:** 행 표준화한 가중치를 쓴 공간 시차 모형에서 $\hat{\rho} = 0.5$이고, 어떤 설명 변수의 계수가 $\hat{\beta} = -2$이다. 이 변수의 총효과를 구하라. 직접 효과가 -2.2이면 간접 효과는 얼마인가?

   <details>
   <summary>정답</summary>

   행 표준화한 가중치에서 총효과는 $\hat{\beta}/(1 - \hat{\rho}) = -2/(1 - 0.5) = -4$이다. 총효과는 직접 효과와 간접 효과의 합이므로, 간접 효과는 $-4 - (-2.2) = -1.8$이다. 모든 지역에서 이 변수가 1씩 늘면 종속 변수가 평균 4 줄고, 그 가운데 1.8은 이웃을 거친 파급으로 생긴다.

   </details>

---

<br>

## 참고 문헌

1. CRAN, "Package spdep." [Online]. Available: https://CRAN.R-project.org/package=spdep
2. CRAN, "Package rgdal." [Online]. Available: https://CRAN.R-project.org/package=rgdal
3. CRAN, "Package rgeos." [Online]. Available: https://CRAN.R-project.org/package=rgeos
4. CRAN, "Package maptools." [Online]. Available: https://CRAN.R-project.org/package=maptools
5. R. Bivand and E. Pebesma, "sp evolution status: Examples of migration from retiring packages," *r-spatial*, May 15, 2023. [Online]. Available: https://r-spatial.org/r/2023/05/15/evolution4.html
6. E. Pebesma and R. Bivand, *Spatial Data Science: With Applications in R*. Boca Raton, FL, USA: Chapman and Hall/CRC, 2023. [Online]. Available: https://r-spatial.org/book/
7. R. Bivand, J. Nowosad, and R. Lovelace, "Columbus OH spatial analysis data set," in *spData: Datasets for Spatial Analysis*, R package version 2.3.5. [Online]. Available: https://jakubnowosad.com/spData/reference/columbus.html
8. "Rao's score (a.k.a Lagrange multiplier) diagnostics for spatial dependence in linear models," in *spdep: Spatial Dependence: Weighting Schemes, Statistics*, reference manual. [Online]. Available: https://r-spatial.github.io/spdep/reference/lm.RStests.html
