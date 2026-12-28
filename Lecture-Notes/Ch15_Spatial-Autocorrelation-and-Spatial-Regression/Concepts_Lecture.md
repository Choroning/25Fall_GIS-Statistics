# Chapter 15 — Spatial Autocorrelation and Spatial Regression

[Repository Guide](../../README.md) | [English](Concepts_Lecture.md) | [한국어](Concepts_Lecture.ko.md)

> **Last Updated:** 2026-12-29

> **Learning Objectives:**
> 1. Explain the meaning of spatial autocorrelation and build neighbor lists and spatial weights matrices
> 2. Compute global Moran's I and judge its significance with the normal approximation and a permutation test
> 3. Find clusters and outliers with the Moran scatterplot and local Moran's I, and adjust for multiple comparisons
> 4. Diagnose spatial autocorrelation in the residuals of a least squares regression and choose a spatial model with Rao score tests
> 5. Fit spatial lag and spatial error models in R and interpret their coefficients and their direct and indirect impacts

---

## Table of Contents

- [1. Spatial Autocorrelation](#1-spatial-autocorrelation)
  - [1.1 Data in Which Nearby Areas Resemble Each Other](#11-data-in-which-nearby-areas-resemble-each-other)
  - [1.2 Areal Data and Spatial Packages in R](#12-areal-data-and-spatial-packages-in-r)
- [2. Neighbors and Spatial Weights](#2-neighbors-and-spatial-weights)
  - [2.1 Contiguity Neighbors](#21-contiguity-neighbors)
  - [2.2 Spatial Weights Matrices and Spatial Lags](#22-spatial-weights-matrices-and-spatial-lags)
  - [2.3 Areas Without Neighbors and Other Neighbor Definitions](#23-areas-without-neighbors-and-other-neighbor-definitions)
- [3. Global Spatial Autocorrelation](#3-global-spatial-autocorrelation)
  - [3.1 The Columbus Crime Data](#31-the-columbus-crime-data)
  - [3.2 Definition of Moran's I](#32-definition-of-morans-i)
  - [3.3 Normal Approximation Test](#33-normal-approximation-test)
  - [3.4 Permutation Test](#34-permutation-test)
  - [3.5 The Moran Scatterplot](#35-the-moran-scatterplot)
- [4. Local Spatial Autocorrelation](#4-local-spatial-autocorrelation)
  - [4.1 Local Moran's I](#41-local-morans-i)
  - [4.2 Four Types](#42-four-types)
  - [4.3 Adjusting for Multiple Comparisons](#43-adjusting-for-multiple-comparisons)
- [5. Spatial Regression](#5-spatial-regression)
  - [5.1 Spatial Autocorrelation in Regression Residuals](#51-spatial-autocorrelation-in-regression-residuals)
  - [5.2 Spatial Lag and Spatial Error Models](#52-spatial-lag-and-spatial-error-models)
  - [5.3 Rao Score Tests](#53-rao-score-tests)
  - [5.4 Fitting and Comparing the Models](#54-fitting-and-comparing-the-models)
  - [5.5 Direct and Indirect Impacts](#55-direct-and-indirect-impacts)
  - [5.6 Analysis Workflow](#56-analysis-workflow)
- [6. Common Mistakes in Spatial Analysis](#6-common-mistakes-in-spatial-analysis)
- [Concept Applications](#concept-applications)
- [Summary](#summary)
- [Self-Check Questions](#self-check-questions)
- [References](#references)

---

<br>

## 1. Spatial Autocorrelation

### 1.1 Data in Which Nearby Areas Resemble Each Other

In data collected by area, such as states, counties, or census tracts, neighboring areas often have similar values. A high-income neighborhood tends to lie next to other high-income neighborhoods, and an infectious disease spreads to adjacent areas. Geography expresses this tendency as Tobler's first law of geography: "everything is related to everything else, but near things are more related than distant things."

> **Definition:** **Spatial autocorrelation** is the property that the values of a variable are correlated with one another according to the distance or adjacency between areas. If nearby areas have similar values, the spatial autocorrelation is positive; if high and low values alternate between neighbors like a checkerboard, it is negative.

Spatial autocorrelation carries the autocorrelation of Section 5 of Chapter 11 over to space. The autocorrelation of a time series was the correlation between the value at time $t$ and the values at earlier times. In space, "earlier" is not uniquely defined, so we first decide who the neighbors of each area are and then look at the relationship between the value of an area and the average of its neighbors' values. How to define neighbors is the subject of Section 2.

There are two reasons to examine spatial autocorrelation. First, the spatial pattern itself may be of interest. Knowing whether crime or disease is concentrated in certain areas, and if so where, shows where measures should be taken. Second, the inference of Chapters 10 and 14 assumes that the observations are independent. As seen in Section 1.3 of Chapter 14, when observations are positively correlated the variance of the sample mean is larger than $\sigma^2/n$, and as seen in Section 7.3 of Chapter 10, the standard errors of a regression are underestimated, so effects look more significant than they are. Neighboring areas share part of the same information, so data on 49 areas do not carry as much information as 49 independent observations.

> **[Probability and Statistics]** If $n$ observations all have variance $\sigma^2$ and the average correlation coefficient between two different observations is $\bar{\rho}$, the variance of the sample mean is $\mathrm{Var}(\bar{X}) = \frac{\sigma^2}{n}\{1 + (n-1)\bar{\rho}\}$. If $\bar{\rho} > 0$ this is larger than $\sigma^2/n$, so the formula that assumes independence understates the uncertainty.

### 1.2 Areal Data and Spatial Packages in R

Spatial data are usually divided into three types: **areal data**, with one value per area; **geostatistical data**, measured at some locations of a continuous space, such as temperatures at weather stations; and **point pattern data**, in which the locations of the events themselves are of interest, such as the crime locations of Section 7.1 of Chapter 9. The choropleth map of Section 7.3 of Chapter 9 and the state literacy rates of Section 7.1 of Chapter 10 are areal data, and this chapter covers spatial autocorrelation and regression for areal data.

| Package | Role |
|:--|:--|
| `sf` | Reads and handles spatial vector data made of points, lines, and polygons as data frames (Chapter 9, Section 7) |
| `spdep` | Builds neighbor lists and spatial weights and computes spatial autocorrelation statistics and tests such as Moran's I |
| `spatialreg` | Estimates spatial regression models such as the spatial lag model and the spatial error model |
| `spData` | Contains example data for spatial analysis |

*Table 1. R packages for spatial autocorrelation and spatial regression*

The functions that estimate spatial regression models were originally in `spdep`, but from version 1.2-1 of `spdep` and `spatialreg` they cannot be used in `spdep` and are found in `spatialreg` [1]. Functions such as `lagsarlm()` that older material presents as `spdep` functions are run by loading `spatialreg`. In addition, `rgdal`, `rgeos`, and `maptools`, which read spatial data and computed geometries, were archived on CRAN on 2023-10-16 and cannot be installed with `install.packages()`; CRAN advises using `sf` or `terra` instead [2], [3], [4]. How to migrate `sp`-based code that relied on these packages is described in [5]. The code in this chapter runs after installing the following packages.

```r
install.packages(c("sf", "spdep", "spatialreg", "spData"))
```

---

<br>

## 2. Neighbors and Spatial Weights

### 2.1 Contiguity Neighbors

To measure spatial autocorrelation we must first decide which areas are neighbors of which. For areal data made of polygons, the most common criterion is **contiguity**, which treats areas that share a boundary as neighbors. Contiguity has two criteria. The **queen criterion** treats areas as neighbors even if their boundaries meet at a single point, and the **rook criterion** requires the boundaries to touch along a line segment. The names come from the directions in which the queen and the rook move in chess. `poly2nb()` of `spdep` judges two polygons to be queen neighbors if at least one of their boundary points coincides within a very small distance (`snap`) and rook neighbors if at least two do, and the queen criterion is the default [6, Ch. 14].

We build neighbors under both criteria for the 49 continental US areas of Section 7.3 of Chapter 9.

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

`st_transform(5070)` converts the coordinates to the Albers equal-area projection for the continental United States (EPSG:5070) (Chapter 9, Section 7.6). The neighbors are the same as with longitude-latitude coordinates, but planar coordinates suit picking a representative point for each area and drawing it as in Figure 1. The neighbor list (`nb` object) returned by `poly2nb()` is a list holding, for each area, the numbers of its neighboring areas. There are 218 neighbor links among the 49 areas, and an area has 4.45 neighbors on average. The neighbor relation is symmetric, so 218 counts the 109 pairs of neighboring states from both sides, and 9.08% of the $49 \times 49 = 2401$ cells are neighbor cells.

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

`card()` returns the number of neighbors of each area. Maine has only New Hampshire as a neighbor, and Missouri and Tennessee have the most neighbors, 8 each. The only states whose results differ between the queen and rook criteria are Arizona, Colorado, New Mexico, and Utah at the Four Corners, where four states meet at a single point. Under the queen criterion the diagonally opposite pairs, Arizona and Colorado and Utah and New Mexico, become neighbors, so each of the four states has one more neighbor.

```r
centers <- st_point_on_surface(st_geometry(continentalUS))
nb_lines <- nb2lines(nb_queen, coords = centers, as_sf = TRUE)

ggplot() +
  geom_sf(data = continentalUS, fill = "grey95", color = "grey60") +
  geom_sf(data = nb_lines, color = "#2A78D6", linewidth = 0.4) +
  geom_sf(data = centers, size = 0.8) +
  theme_void()
```

![Figure 1. Queen contiguity neighbors of the 49 continental US areas](../../images/Ch15_US-Queen-Neighbors.png)

*Figure 1. Queen contiguity neighbors of the 49 continental US areas*

`st_point_on_surface()` finds one representative point that is guaranteed to lie inside each polygon, and `nb2lines()` turns the neighbor list into line segments between the representative points. In Figure 1 each segment is one neighbor link; the small eastern states have dense segments, and Maine has only one.

> **[Discrete Mathematics]** A neighbor list is an undirected graph whose vertices are the areas and whose edges are the neighbor relations. The number of neighbors of an area is the degree of its vertex, and `card()` returns the list of degrees. The sum of the degrees is twice the number of edges, so 109, the 218 neighbor links divided by 2, is the number of edges of the graph.

### 2.2 Spatial Weights Matrices and Spatial Lags

To use a neighbor list in computations we turn it into a matrix. The **spatial weights matrix** $W$ of $n$ areas is an $n \times n$ matrix with $w_{ij} > 0$ if area $j$ is a neighbor of area $i$ and $w_{ij} = 0$ otherwise, and its diagonal elements $w_{ii}$ are 0. The simplest binary weights (`style = "B"`) put 1 for a neighbor. The most widely used row standardization (`style = "W"`) divides the binary weights of each row by their sum, so that the weights of each area sum to 1.

```math
w_{ij} = \frac{b_{ij}}{\sum_{k} b_{ik}}, \qquad b_{ij} = \begin{cases} 1 & j \text{ is a neighbor of } i \\ 0 & \text{otherwise} \end{cases}
```

> **Definition:** The **spatial lag** is, for each area, the weighted sum of its neighbors' values $\sum_j w_{ij} x_j$, which in matrix form is $Wx$. With row-standardized weights it is the average of the neighbors' values.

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

`nb2listw()` builds a `listw` object that holds the neighbor list together with the weights, and `lag.listw()` computes the spatial lags of all areas at once. Colorado has 7 neighbors, so its row-standardized weights are all $1/7 = 0.1429$. The average of its 7 neighbors' values 201, 219, 222, 213, 208, 212, and 207, which is 211.71, is Colorado's spatial lag, about 9 points lower than Colorado's own value of 221.

Row standardization lets areas with many and few neighbors be compared on the same scale, but in an area with few neighbors it gives each neighbor a large weight. The spatial lag of Maine is the value of New Hampshire alone. As a result, areas with few neighbors, such as those at the edge of the study region, carry relatively more weight [6, Ch. 14]. Binary weights, conversely, give more weight to areas with many neighbors. Neither choice is the right answer, and changing the weights also changes the statistics of Section 3 (Section 3.4).

### 2.3 Areas Without Neighbors and Other Neighbor Definitions

Under contiguity, an area that shares no boundary with any other, such as an island, has no neighbors. If we include Hawaii and Alaska when building neighbors, the neighbor sets of these two states are empty, and `nb2listw()` raises an error.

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

`poly2nb()` also warns that some areas have no neighbors, and `card(nb_all) == 0` finds those areas. Giving `zero.policy = TRUE` allows areas without neighbors, and by convention their spatial lag becomes 0 [6, Ch. 14]. Zero is not the average of actual neighbors, so when there are areas without neighbors it is better to drop them from the analysis or use another neighbor definition. The maps of Chapters 9 and 10 also used the 49 continental areas without Hawaii and Alaska, so this chapter uses the same 49 areas.

Neighbors can also be defined by distance instead of contiguity. `knearneigh()` and `knn2nb()` make the $k$ areas whose representative points are closest the neighbors of each area, and `dnearneigh()` makes the areas within a given distance the neighbors [6, Ch. 14].

```r
pts <- st_centroid(st_geometry(allStates))
nb_knn <- knn2nb(knearneigh(pts, k = 4))
allStates$NAME[nb_knn[[which(allStates$NAME == "Hawaii")]]]
#> [1] "Oregon"     "Nevada"     "Washington" "California"
```

`st_centroid()` finds the centroids of the polygons, and when the points are in longitude-latitude coordinates `knearneigh()` finds the closest areas by great-circle distance. Under the $k$ nearest neighbors criterion every area gets exactly $k$ neighbors, so no area is left without neighbors. Instead, Hawaii gets as neighbors four western states whose centroids are about 4,000-4,400 km away, and whether these neighbors suit the purpose of the analysis must be judged separately. The neighbor relation under this criterion may also be asymmetric. Oregon is a neighbor of Hawaii, but the four states closest to Oregon are Idaho, Nevada, Washington, and California, so Hawaii is not a neighbor of Oregon.

---

<br>

## 3. Global Spatial Autocorrelation

### 3.1 The Columbus Crime Data

As an example with clear spatial autocorrelation we use the `columbus` data of the `spData` package. They are 1980 data on 49 neighborhoods of Columbus, Ohio, in the United States; `CRIME` is the number of residential burglaries and vehicle thefts per 1,000 households, `INC` is household income (in 1,000 dollars), and `HOVAL` is housing value (in 1,000 dollars). The data come from a table in Anselin's 1988 textbook on spatial econometrics [7].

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

`system.file()` returns the path of a file inside an installed package. The coordinates of these data are planar coordinates that belong to no geographic coordinate system, so the coordinate reference system is `Undefined Cartesian SRS`, and drawing the data as they are with `geom_sf()` makes ggplot2 attempt a coordinate transformation and fail with an error. `st_crs(columbus) <- NA` clears the coordinate reference system so that the coordinates are used as they are. Each neighborhood has 2-10 neighbors, 4.8 on average, and the crime rate is widely spread from 0.18 to 68.9.

```r
ggplot(columbus) +
  geom_sf(aes(fill = CRIME), color = "white") +
  scale_fill_distiller(palette = "Reds", direction = 1) +
  theme_void()
```

![Figure 2. Choropleth map of the crime rate in the 49 Columbus neighborhoods](../../images/Ch15_Columbus-Crime-Map.png)

*Figure 2. Choropleth map of the crime rate in the 49 Columbus neighborhoods*

`scale_fill_distiller(palette = "Reds", direction = 1)` uses a ColorBrewer sequential scale (Chapter 9, Section 7.5) that paints larger values in darker red. In Figure 2 the neighborhoods with high crime rates are gathered in the middle, and the outer neighborhoods to the southwest, the southeast, and the far north mostly have low crime rates.

### 3.2 Definition of Moran's I

The representative measure of global spatial autocorrelation is Moran's I.

> **Definition:** **Moran's I** is a measure of global spatial autocorrelation that summarizes in one number how much the values of neighboring areas lie on the same side of the mean.

```math
I = \frac{n}{S_0} \cdot \frac{\sum_{i}\sum_{j} w_{ij}(x_i - \bar{x})(x_j - \bar{x})}{\sum_{i}(x_i - \bar{x})^2}, \qquad S_0 = \sum_{i}\sum_{j} w_{ij}
```

The numerator adds up, with the weights, the products of the deviations of two neighboring areas. If two neighbors are both above or both below the mean the product is positive, and if one is above and the other below it is negative. The denominator is the sum of squared deviations, so, like the Pearson correlation coefficient of Section 6.1 of Chapter 14, $I$ divides the degree to which values move together by the size of the variation. With row-standardized weights each row sums to 1, so $S_0 = n$ and the leading factor $n/S_0$ is 1.

Without spatial autocorrelation, that is, when the values are placed on the areas at random, the expected value of $I$ is not 0 but $-1/(n-1)$. For $n = 49$ it is $-0.0208$, close to 0. An $I$ larger than this value indicates positive spatial autocorrelation, and a smaller one negative spatial autocorrelation.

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

`listw2mat()` turns a `listw` object into an ordinary matrix. `outer(z, z)` is the $49 \times 49$ matrix whose $(i, j)$ element is $z_i z_j$, and `W * outer(z, z)` multiplies elementwise, wiping out the cells that are not neighbors. Moran's I of the Columbus crime rate is 0.500, far larger than the expected value of -0.021.

### 3.3 Normal Approximation Test

Even if $I$ differs from its expected value, the difference may be due to chance, so a test is needed. The null hypothesis is that there is no spatial autocorrelation, that is, that the observed values were placed on the areas at random. `moran.test()` computes the expected value and variance of $I$ under this null hypothesis and compares the standardized value $(I - E[I])/\sqrt{\mathrm{Var}(I)}$ with the standard normal distribution.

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

`Moran I statistic standard deviate` is the standardized value, $(0.5002 + 0.0208)/\sqrt{0.008689} = 5.59$, and the p-value is $1.1 \times 10^{-8}$. The default alternative `greater` is the one-sided hypothesis that there is positive spatial autocorrelation (Chapter 14, Section 3.5). `under randomisation` means that the variance was computed for random rearrangements of the observed values without assuming a distribution for them; giving `randomisation = FALSE` uses the variance that assumes the values follow a normal distribution.

### 3.4 Permutation Test

The normal approximation may be inaccurate when there are few areas or the values are skewed. In that case we use a **permutation test**, which imitates the null hypothesis directly. Repeatedly shuffling the observed values among the areas at random and computing $I$ gives the distribution of $I$ when there is no spatial autocorrelation. How extreme the observed $I$ is in that distribution is the p-value.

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

`nsim = 999` means shuffling 999 times. For the Columbus crime rate, the observed value 0.500 is the largest of the 1,000 values including itself (`observed rank = 1000`), so the p-value is $1/1000 = 0.001$. Since 0.001 is the smallest p-value that 999 shuffles can give, this result is read as a p-value of 0.001 or less. For the state literacy rate `Rate` of Chapters 9 and 10, Moran's I is 0.034 and the p-value is 0.281. The observed value is 720th of the 1,000, so a value of this size is common even under random placement.

> **[Probability and Statistics]** The p-value of a permutation test is $(m + 1)/(R + 1)$, where $R$ is the number of shuffles and $m$ is the number of shuffled statistics that are at least as large as the observed one. Adding 1 to the numerator and denominator counts the observed arrangement as one of the arrangements that can arise under the null hypothesis, so the p-value never becomes 0.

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

![Figure 3. Distribution of Moran's I under random permutation and the observed value](../../images/Ch15_Moran-Permutation.png)

*Figure 3. Distribution of Moran's I under random permutation and the observed value*

`mc_crime$res` is a vector of length 1,000 with the observed value appended after the 999 permutation values, so `[1:999]` takes only the permutation values. In the upper panel of Figure 3 the observed value for the Columbus crime rate (orange line) lies far beyond even the right end of the permutation distribution, while in the lower panel the observed value for the literacy rate lies inside the distribution, slightly to the right of its middle. In Section 7.7 of Chapter 9 the literacy choropleth made the differences between states look large or small depending on how the classes were cut. Even if states of similar color appear to gather on a map, whether that gathering cannot be explained by random placement must be checked with a test like this one.

As seen in Section 2.2, changing the weights also changes Moran's I. Applying three kinds of weights to the literacy rate gives the following.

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

`sapply()` applies the function to each set of weights in the list and collects the results as columns. Moran's I varies from 0.034 to 0.080, but the p-value is above 0.1 for all three sets of weights, so the conclusion that there is no spatial autocorrelation is the same. In this way, check that the conclusion does not change with the choice of weights, and state the weights used.

### 3.5 The Moran Scatterplot

> **Definition:** The **Moran scatterplot** is a scatterplot with the standardized value $z_i$ on the horizontal axis and its spatial lag $\sum_j w_{ij} z_j$ on the vertical axis.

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

![Figure 4. Moran scatterplot of the Columbus crime rate](../../images/Ch15_Moran-Scatterplot.png)

*Figure 4. Moran scatterplot of the Columbus crime rate*

`scale()` standardizes the values by subtracting the mean and dividing by the standard deviation, and inside `tibble()` the column `z` created earlier can be used right away to compute a later column. With row-standardized weights, the slope of the least squares line of the Moran scatterplot equals Moran's I. Because the mean of the horizontal axis is 0, the slope is $\sum_i z_i (Wz)_i / \sum_i z_i^2$, which equals the definition of Section 3.2 when $S_0 = n$. The slope of 0.500 in the output matches the value computed directly in Section 3.2.

The four quadrants of the scatterplot divide the areas into types. The upper right holds areas that are high with high neighbors, and the lower left areas that are low with low neighbors; both contribute to positive spatial autocorrelation. The upper left and lower right hold areas whose values lie on the opposite side from their neighbors. In Figure 4 most points lie in the upper right and lower left. The point at the far upper left is a neighborhood whose crime rate is among the lowest while its neighbors' crime rates are high; it is the light-colored neighborhood in the northwest of Figure 2 that borders the center.

---

<br>

## 4. Local Spatial Autocorrelation

### 4.1 Local Moran's I

Global Moran's I is a single value summarizing the whole region, so it does not tell where the clusters are. Local Moran's I splits Moran's I by area and measures the relationship between the value of area $i$ and the values of its neighbors.

```math
I_i = \frac{z_i}{m_2} \sum_{j} w_{ij} z_j, \qquad z_i = x_i - \bar{x}, \qquad m_2 = \frac{1}{n}\sum_{k} z_k^2
```

A positive $I_i$ means that area $i$ lies on the same side as its neighbors (both above or both below the mean), and a negative one that it lies on the opposite side. With row-standardized weights $\sum_i I_i = nI$, that is, the average of local Moran's I is global Moran's I.

> **Definition:** **LISA**, short for local indicators of spatial association, are indicators of local spatial autocorrelation computed for each area whose sum or average is proportional to a global statistic. Local Moran's I is the representative LISA.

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

`localmoran()` returns a matrix holding, for each area, $I_i$ (`Ii`), its expected value (`E.Ii`) and variance (`Var.Ii`) under the null hypothesis, the standardized value (`Z.Ii`), and the two-sided p-value from the normal approximation (`Pr(z != E(Ii))`). The first neighborhood has $I_1 = 0.737$ and resembles its neighbors, but its p-value of 0.348 means that this can be explained by chance. The average 0.5002 of the `Ii` column equals the global Moran's I of Section 3.2. Instead of the normal approximation, there is also `localmoran_perm()`, which obtains p-values by conditional permutation, fixing the value of area $i$ and shuffling only the remaining values to draw its neighbors' values [6, Ch. 15].

### 4.2 Four Types

The result of `localmoran()` carries, as the `quadr` attribute, the quadrant of the Moran scatterplot in which each area lies, and its `mean` column gives the quadrants divided at the means.

| Type | Value of the area | Neighbors' values (spatial lag) | Interpretation |
|:--|:--|:--|:--|
| High-High | Above the mean | Above the mean | Cluster of high values (hot spot) |
| Low-Low | Below the mean | Below the mean | Cluster of low values (cold spot) |
| High-Low | Above the mean | Below the mean | High outlier surrounded by low neighbors |
| Low-High | Below the mean | Above the mean | Low outlier surrounded by high neighbors |

*Table 2. Four types of areas by local Moran's I*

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

Of the 49 neighborhoods, 21 are High-High and 20 are Low-Low, so most lie in the quadrants of positive spatial autocorrelation. The quadrant, however, shows only the sign of $I_i$ and says nothing about significance. Keeping only the neighborhoods with p-values below 0.05 leaves 11 High-High and 4 Low-Low.

### 4.3 Adjusting for Multiple Comparisons

Local Moran's I performs one test per area, 49 tests in all. As seen in Section 7.2 of Chapter 14, when many tests are performed some come out significant by chance even if all the null hypotheses are true. Performing 49 independent tests at the 0.05 significance level gives on average $49 \times 0.05 = 2.45$ significant results by chance. Moreover, the $I_i$ of neighboring areas share the same values, so they are not even independent. [6, Ch. 15] cites the study of Caldas de Castro and Singer (2006) for the view that p-values adjusted by the false discovery rate (FDR) give a better picture of interesting clusters than unadjusted p-values.

```r
p_fdr <- p.adjust(p, method = "fdr")
table(quad[p_fdr < 0.05])
#>
#>   Low-Low  High-Low  Low-High High-High
#>         0         0         0         4
```

`method = "fdr"` of `p.adjust()` is the Benjamini-Hochberg method, the same as `method = "BH"` of Section 7.2 of Chapter 14. Only 4 High-High neighborhoods have adjusted p-values below 0.05.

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

![Figure 5. Local Moran's I cluster maps before and after adjustment](../../images/Ch15_LISA-Cluster-Map.png)

*Figure 5. Local Moran's I cluster maps before and after adjustment*

`if_else()` keeps the type name only for significant neighborhoods and changes the rest to `"Not sig."`. `pivot_longer()` (Chapter 5, Section 3.2) gathers the columns of the two rules into one column so that `facet_wrap()` draws the two maps side by side, and when used on an sf object it also replicates the geometry column for each row. The left map of Figure 5 shows the High-High cluster in the middle and the Low-Low neighborhoods on the southwestern and eastern outskirts, but the adjusted map on the right keeps only the 4 High-High neighborhoods in the middle. The conclusion that a cluster of high crime rates lies in the middle holds after adjustment, while the low clusters in the outer neighborhoods cannot be distinguished from chance after adjustment.

---

<br>

## 5. Spatial Regression

### 5.1 Spatial Autocorrelation in Regression Residuals

The crime rate may be spatially clustered because variables related to it, such as income or housing value, are spatially clustered. If so, no spatial autocorrelation should remain in the residuals after regressing on those variables. We regress the crime rate on income and housing value with the least squares regression of Chapter 10.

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

A household income higher by 1,000 dollars goes with a crime rate lower by 1.60, and a housing value higher by 1,000 dollars with one lower by 0.27, and both coefficients are significant. `lm.morantest()` computes and tests Moran's I of the regression residuals. Moran's I of the residuals is 0.222, down from 0.500 for the original crime rate, but with a p-value of 0.0023 it is still significant. The expected value is -0.033 rather than -0.021 because the residuals are estimated to be orthogonal to the explanatory variables and are therefore not independent; `lm.morantest()` uses an expected value and variance that reflect the matrix of explanatory variables.

Positive spatial autocorrelation remains in the residuals even after adding the explanatory variables, so the independence assumption on the errors in Section 5.5 of Chapter 10 is violated. We draw the residuals on a map to check.

```r
columbus$resid <- residuals(ols)

ggplot(columbus) +
  geom_sf(aes(fill = resid), color = "white") +
  scale_fill_gradient2(low = "#2A78D6", mid = "white",
                       high = "#D7301F") +
  theme_void()
```

![Figure 6. Map of the least squares regression residuals](../../images/Ch15_OLS-Residual-Map.png)

*Figure 6. Map of the least squares regression residuals*

`scale_fill_gradient2()` is a diverging scale (Chapter 9, Section 7.5) that paints 0 white and negative and positive values in different colors. In Figure 6 the neighborhoods with positive residuals (red) gather in the middle and the east, and those with negative residuals (blue) on the southwestern outskirts and in the northwest, where the darkest blue is a single neighborhood (residual -34.4). The neighborhoods where the model underpredicts and overpredicts the crime rate each form clumps.

### 5.2 Spatial Lag and Spatial Error Models

There are two representative ways to bring the spatial autocorrelation of the residuals into the model. The **spatial lag model** (SLM, or SAR) holds that the neighbors' values of the dependent variable directly affect an area's own dependent variable.

```math
y = \rho W y + X\beta + \varepsilon
```

$Wy$ is the spatial lag of Section 2.2, that is, the average crime rate of the neighboring neighborhoods, and $\rho$ is the size of its influence. It represents the **spillover** of crime from neighboring neighborhoods into a neighborhood. The **spatial error model** (SEM) holds that there is no direct influence between values of the dependent variable but that the error term is spatially correlated.

```math
y = X\beta + u, \qquad u = \lambda W u + \varepsilon
```

If a variable left out of the model is spatially clustered, its influence enters the error term $u$ and makes neighbors similar. The spatial error model handles this spatial structure in the errors, and $\beta$ is interpreted as in least squares regression. In both models $\varepsilon$ is an independent error, and with $\rho = 0$ or $\lambda = 0$ the model reduces to least squares regression [6, Ch. 17].

The spatial lag model has $y$ on both sides, so solving for $y$ gives the following.

```math
y = (I - \rho W)^{-1} X\beta + (I - \rho W)^{-1}\varepsilon
```

> **[Linear Algebra]** If $W$ is row-standardized and the absolute value of $\rho$ is less than 1, $(I - \rho W)^{-1} = I + \rho W + \rho^2 W^2 + \cdots$. The $(i, j)$ element of $W^2$ adds up the weights of the paths that join $i$ and $j$ through a neighbor of a neighbor, so when an explanatory variable of one area changes, its influence spreads to the neighbors and the neighbors' neighbors, shrinking by a factor of $\rho$ at each step. The indirect impacts of Section 5.5 come from this expansion.

In addition, $Wy$ is correlated with $\varepsilon$, so estimating the spatial lag model by the least squares of `lm()` biases the coefficients. `spatialreg` estimates both models by maximum likelihood, like the logistic regression of Chapter 12.

### 5.3 Rao Score Tests

Which model to use is gauged with Rao score tests (also called Lagrange multiplier tests), computed from the residuals of the least squares regression. `lm.RStests()` computes five tests [8].

| Test | What it checks |
|:--|:--|
| `RSerr` | Spatial autocorrelation of the errors |
| `RSlag` | A spatial lag $Wy$ missing from the model |
| `adjRSerr` | Spatial autocorrelation of the errors, allowing for a possibly missing spatial lag |
| `adjRSlag` | A missing spatial lag, allowing for possible spatial autocorrelation of the errors |
| `SARMA` | A test that looks at both together (the sum of `RSerr` and `adjRSlag`) |

*Table 3. The five tests of `lm.RStests()`*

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

The simple tests `RSerr` (p = 0.023) and `RSlag` (p = 0.0029) are both significant. When one of the two is present the other test also tends to react, so we look at the adjusted tests, which allow for each other. `adjRSlag` is at the border with p = 0.053, and `adjRSerr` is not significant at all with p = 0.83. Once the spatial lag is allowed for, no autocorrelation of the errors remains, so we judge the spatial lag model to suit these data better. The `SARMA` statistic 8.94 is the sum of 5.21 for `RSerr` and 3.74 for `adjRSlag`. From spdep version 1.3-2 these tests are named Rao score (RS) tests rather than Lagrange multiplier (LM) tests, and older material shows them under the function name `lm.LMtests()` [8].

> **Caution:** Choosing a model step by step according to the test results is convenient, but all the tests take the least squares model as their reference, so they can also react to other misspecifications such as missing variables. [6, Ch. 17] prefers estimating and comparing more general models to relying on such pre-tests. Choose the model by weighing, together with the test results, whether the phenomenon is one in which the neighbors' dependent variable could actually spill over and whether a spatially clustered variable could be missing from the model.

### 5.4 Fitting and Comparing the Models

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

`lagsarlm()` estimates the spatial lag model. $\hat{\rho} = 0.423$, and the likelihood ratio test of $\rho = 0$ (`LR test`, Chapter 12, Section 4.7) has a p-value of 0.0022. In the model equation, a neighboring average crime rate higher by 10 means an own crime rate higher by about 4.2. The income coefficient of -1.05 differs from -1.60 in least squares regression, but as Section 5.5 shows, the coefficients of the spatial lag model mean something different from those of least squares regression, so we do not compare them directly. The AIC of 375.35 is smaller than 382.75 for least squares regression (Chapter 10, Section 6.4). The last line tests the spatial autocorrelation left in the residuals of the spatial lag model, and with p = 0.62 no autocorrelation remains.

```r
err_mod <- errorsarlm(f_crime, data = columbus, listw = lw_col)
round(coef(err_mod), 4)
#>      lambda (Intercept)         INC       HOVAL
#>      0.5468     60.2795     -0.9573     -0.3046
c(OLS = AIC(ols), lag = AIC(lag_mod), error = AIC(err_mod))
#>      OLS      lag    error
#> 382.7545 375.3479 377.4989
```

`errorsarlm()` estimates the spatial error model. $\hat{\lambda} = 0.547$, and the coefficients are -0.957 for income and -0.305 for housing value. The coefficients of the spatial error model mean the same as those of least squares regression and can be compared directly; the effect of income is estimated to be smaller than in least squares regression. Table 4 compares the three models.

| Model | Spatial coefficient | `INC` | `HOVAL` | AIC |
|:--|--:|--:|--:|--:|
| Least squares regression | None | -1.597 | -0.274 | 382.75 |
| Spatial lag model | $\rho = 0.423$ | -1.049 | -0.266 | 375.35 |
| Spatial error model | $\lambda = 0.547$ | -0.957 | -0.305 | 377.50 |

*Table 4. Estimates of three regression models for the Columbus crime rate*

The model with the smallest AIC is the spatial lag model, the same conclusion as the tests of Section 5.3. Both spatial models have an AIC at least 5 smaller than least squares regression, so bringing spatial autocorrelation into the model explains the data better.

### 5.5 Direct and Indirect Impacts

In the spatial lag model the coefficient $\beta_k$ cannot be read as "the change in $y$ when $x_k$ increases by 1". As in the expansion of Section 5.2, when the income of one neighborhood rises its crime rate falls, which lowers the neighbors' crime rates through the spatial lag, and that change comes back to the neighborhood itself. When the coefficient of the spatial lag is not zero, a single coefficient cannot represent the effect of an explanatory variable, so [6, Ch. 17] recommends reporting impacts instead of coefficients. The influence on $y$ of a change in $x_k$ is given by the matrix $S_k = (I - \rho W)^{-1}\beta_k$.

- The **direct impact** is the average of the diagonal elements of $S_k$, the effect of a neighborhood's own $x_k$ on its own $y$.
- The **indirect impact** is the average of the row sums of the off-diagonal elements, the effect of other neighborhoods' $x_k$ through spillover.
- The **total impact** is the sum of the two.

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

The direct impact of income, -1.10, is slightly larger in absolute value than the coefficient -1.05, because the part of a neighborhood's own change that returns through its neighbors is added. If the income of every neighborhood rises by 1,000 dollars, the crime rate falls by 1.82 on average, and 0.72 of that is the part that spills over from the income increases of neighboring neighborhoods. With row-standardized weights each row of $W$ sums to 1, so the total impact equals $\beta_k/(1 - \rho) = -1.049/(1 - 0.423)$, which the last line of code confirms.

### 5.6 Analysis Workflow

Figure 7 summarizes the workflow so far.

```mermaid
flowchart TD
    A["Map and Moran's I<br>moran.test(), moran.mc()"] --> B["Least squares regression<br>lm()"]
    B --> C["Moran's I of the residuals<br>lm.morantest()"]
    C -->|not significant| D["Interpret least squares regression"]
    C -->|significant| E["Rao score tests<br>lm.RStests()"]
    E --> F["Spatial lag model<br>lagsarlm()"]
    E --> G["Spatial error model<br>errorsarlm()"]
    F --> H["Impact decomposition<br>impacts()"]
    G --> I["Interpret coefficients as they are"]
```

*Figure 7. Workflow of spatial regression analysis for areal data*

Besides the spatial lag and spatial error models there are extended models such as the SLX model, which adds the spatial lag $WX$ of the explanatory variables, and the spatial Durbin model (SDM), which adds the spatial lags of both the dependent and the explanatory variables; they are estimated with `lmSLX()` and `lagsarlm(..., Durbin = TRUE)` of `spatialreg` [6, Ch. 17].

---

<br>

## 6. Common Mistakes in Spatial Analysis

- **Claiming clusters from the impression of a map alone.** The impression of a choropleth map changes with its classes and colors (Chapter 9, Section 7.7). The state literacy rate showed states of similar color gathering on the map, yet the p-value of Moran's I was 0.28, which could not be distinguished from random placement (Section 3.4).
- **Drawing conclusions after trying only one set of spatial weights.** Changing the weights changes the statistics. Moran's I of the state literacy rate varied from 0.034 to 0.080 with the weights (Section 3.4). Check that the conclusion does not change with the choice of weights, and state the weights used.
- **Allowing areas without neighbors without thinking.** Removing the error with `zero.policy = TRUE` sets the spatial lag of those areas to 0, which can distort the statistics (Section 2.3).
- **Reading the p-values of local tests without adjustment.** Because a test is performed for each area, some areas come out significant by chance. In Columbus the 15 significant neighborhoods before adjustment fell to 4 after the FDR adjustment (Section 4.3).
- **Taking a significant Moran's I to mean that areas interact.** Measures of spatial autocorrelation also react to other misspecifications such as missing variables or trends [6, Ch. 15]. Just as Moran's I of 0.500 for the Columbus crime rate fell to 0.222 in the residuals after regression, part of a spatial pattern is explained by explanatory variables.
- **Reporting the p-values of least squares regression without checking the residuals for spatial autocorrelation.** If the residuals are spatially autocorrelated, the standard errors are underestimated. Check with `lm.morantest()` and then consider spatial regression (Section 5.1).
- **Reading the coefficients of the spatial lag model as marginal effects.** Because of spillover, even the direct impact differs from the coefficient, and when $\rho$ is positive the total impact is larger in absolute value than the coefficient. Decompose and report the impacts with `impacts()` (Section 5.5).
- **Inferring about individuals from area-level results.** Carrying relationships between areas over to relationships between individuals is the ecological fallacy of Section 7.3 of Chapter 10. Also, even for the same data, statistics change when the units into which the region is divided (states, counties, tracts) or their boundaries change; this is called the **modifiable areal unit problem** (MAUP).

---

<br>

## Concept Applications

**True/False Check:**

| Statement | Judgment and Reason |
|:-----|:-----|
| Without spatial autocorrelation, the expected value of Moran's I is 0. | **F.** The expected value is $-1/(n-1)$, which is -0.021 for 49 areas. |
| With row-standardized weights, the slope of the least squares line of the Moran scatterplot equals Moran's I. | **T.** For the Columbus crime rate both the slope and Moran's I were 0.500. |
| Queen neighbors include all rook neighbors. | **T.** Two areas whose boundaries touch along a line segment also share boundary points. Pairs that meet only at a point, such as the diagonal pairs at the Four Corners, are added only under the queen criterion. |
| With `zero.policy = TRUE`, the spatial lag of an area without neighbors is filled with the overall mean. | **F.** By convention it becomes 0. |
| When local Moran's I tests 49 areas at the 0.05 significance level, significant areas can appear even without spatial autocorrelation. | **T.** Because many tests are performed, some areas come out significant by chance, and an adjustment such as FDR is needed. |
| If the dependent variable is spatially autocorrelated, the regression residuals keep spatial autocorrelation of the same size. | **F.** It shrinks when the explanatory variables explain part of the spatial pattern. For the Columbus crime rate, 0.500 fell to 0.222 in the residuals. |
| The coefficient $\beta_k$ of the spatial lag model is the average change in $y$ when $x_k$ increases by 1. | **F.** Because of spillover even the direct impact differs from $\beta_k$, and with row-standardized weights the total impact is $\beta_k/(1 - \rho)$. |
| The spatial error model holds that the error terms of neighbors are correlated. | **T.** It represents the spatial correlation of the errors with $u = \lambda W u + \varepsilon$, and its coefficients are interpreted as in least squares regression. |

---

<br>

## Summary

| Concept | Key Summary |
|------|------------|
| Spatial autocorrelation | The property that nearby areas have similar or alternating values, which breaks the independence assumption of inference. |
| Contiguity neighbors | Under the queen criterion areas are neighbors if they share just a point, under the rook criterion only if they share a boundary line, and `poly2nb()` builds them. |
| Spatial weights matrix | Represents the neighbor relations as $W$; row standardization (`W`) makes each row sum to 1, and binary weights (`B`) put 1 for each neighbor. |
| Spatial lag | $Wx$, which with row-standardized weights is the average of the neighbors' values. |
| Areas without neighbors | Allowing them with `zero.policy = TRUE` makes their spatial lag 0, so drop them or consider distance-based neighbors. |
| Global Moran's I | The products of the deviations of neighbors divided by the variation, with expected value $-1/(n-1)$ under random placement. |
| Normal approximation and permutation tests | `moran.test()` obtains the p-value by the normal approximation and `moran.mc()` from the distribution obtained by shuffling the values at random. |
| Moran scatterplot | A scatterplot of the standardized values against their spatial lags, whose least squares slope is Moran's I. |
| Local Moran's I | A LISA that measures each area's relationship with its neighbors and divides the areas into High-High, Low-Low, High-Low, and Low-High. |
| Multiple comparisons | Because a test is performed for each area, an adjustment such as FDR filters out areas that are significant by chance. |
| Spatial autocorrelation of residuals | Tested with `lm.morantest()`; if significant, the standard errors of least squares regression cannot be trusted. |
| Spatial lag model | $y = \rho W y + X\beta + \varepsilon$, representing a process in which the neighbors' dependent variable spills over. |
| Spatial error model | $y = X\beta + u$, $u = \lambda W u + \varepsilon$, representing the spatial correlation of the errors. |
| Rao score tests | The adjusted tests of `lm.RStests()` gauge which of a spatial lag and error autocorrelation remains. |
| Direct and indirect impacts | In the spatial lag model, interpret the direct, indirect, and total impacts of `impacts()` instead of the coefficients. |

---

<br>

## Self-Check Questions

1. **Spatial lag:** The neighbors of area A are B, C, and D, whose values are 10, 14, and 18. Find the spatial lag of A under row-standardized weights and under binary weights.

   <details>
   <summary>Answer</summary>

   Under row-standardized weights each neighbor has weight $1/3$, so the spatial lag is $(10 + 14 + 18)/3 = 14$, the average of the neighbors' values. Under binary weights each neighbor has weight 1, so the spatial lag is the sum $10 + 14 + 18 = 42$.

   </details>

2. **Queen and rook:** Nine square areas are arranged in 3 rows and 3 columns like a checkerboard. Find the number of neighbors of the center area and of a corner area under the queen criterion and under the rook criterion.

   <details>
   <summary>Answer</summary>

   Under the queen criterion all 8 surrounding areas are neighbors of the center area, while under the rook criterion only the 4 that share a side, above, below, left, and right, are neighbors. A corner area has 3 neighbors under the queen criterion (the 2 that share a side and the center area on the diagonal) and 2 under the rook criterion.

   </details>

3. **Expected value of Moran's I:** For data on 101 areas, find the expected value of Moran's I under the null hypothesis of no spatial autocorrelation. If the observed Moran's I is 0.01, can we say right away that there is positive spatial autocorrelation?

   <details>
   <summary>Answer</summary>

   The expected value is $-1/(101 - 1) = -0.01$. 0.01 is larger than the expected value, but whether the difference is of a size that commonly arises under random placement depends on the variance of $I$. We must judge by a p-value from `moran.test()` or `moran.mc()`; the fact that the value exceeds the expected value is not enough.

   </details>

4. **Permutation test:** Running `moran.mc()` with `nsim = 499` gave 4 shuffled values, out of 499, that were at least as large as the observed value. Find the p-value. What is the smallest p-value this setting can give?

   <details>
   <summary>Answer</summary>

   The p-value is $(4 + 1)/(499 + 1) = 0.01$. The p-value is smallest when no shuffled value is at least as large as the observed one, and that value is $(0 + 1)/500 = 0.002$.

   </details>

5. **Types of local Moran's I:** An area whose crime rate is far above the mean has neighbors whose crime rates are all below the mean. In which quadrant of the Moran scatterplot does this area lie, and what is the sign of $I_i$?

   <details>
   <summary>Answer</summary>

   Its own value is above the mean ($z_i > 0$) and its spatial lag is below the mean ($\sum_j w_{ij} z_j < 0$), so it is a High-Low area in the lower right quadrant. $I_i$ is proportional to the product of $z_i$ and $\sum_j w_{ij} z_j$, so it is negative, indicating a high outlier surrounded by low neighbors.

   </details>

6. **Residual diagnosis:** Applying `lm.morantest()` to the residuals of a regression of housing value on income gave a Moran's I of 0.35 with a p-value of 0.001. State what this result means for the standard errors and p-values of the regression coefficients, and propose the next steps of the analysis.

   <details>
   <summary>Answer</summary>

   The residuals have positive spatial autocorrelation, so the independence assumption on the errors is violated. The standard errors of least squares regression are underestimated, and the p-values can come out smaller than they should. As next steps, use the adjusted tests of `lm.RStests()` to see which of a spatial lag and error autocorrelation remains, fit a spatial model with `lagsarlm()` or `errorsarlm()`, and compare the models by AIC and by the spatial autocorrelation of their residuals.

   </details>

7. **Decomposing impacts:** In a spatial lag model with row-standardized weights, $\hat{\rho} = 0.5$ and the coefficient of an explanatory variable is $\hat{\beta} = -2$. Find the total impact of this variable. If the direct impact is -2.2, what is the indirect impact?

   <details>
   <summary>Answer</summary>

   With row-standardized weights the total impact is $\hat{\beta}/(1 - \hat{\rho}) = -2/(1 - 0.5) = -4$. The total impact is the sum of the direct and indirect impacts, so the indirect impact is $-4 - (-2.2) = -1.8$. If this variable increases by 1 in every area, the dependent variable falls by 4 on average, and 1.8 of that arises from spillover through the neighbors.

   </details>

---

<br>

## References

1. CRAN, "Package spdep." [Online]. Available: https://CRAN.R-project.org/package=spdep
2. CRAN, "Package rgdal." [Online]. Available: https://CRAN.R-project.org/package=rgdal
3. CRAN, "Package rgeos." [Online]. Available: https://CRAN.R-project.org/package=rgeos
4. CRAN, "Package maptools." [Online]. Available: https://CRAN.R-project.org/package=maptools
5. R. Bivand and E. Pebesma, "sp evolution status: Examples of migration from retiring packages," *r-spatial*, May 15, 2023. [Online]. Available: https://r-spatial.org/r/2023/05/15/evolution4.html
6. E. Pebesma and R. Bivand, *Spatial Data Science: With Applications in R*. Boca Raton, FL, USA: Chapman and Hall/CRC, 2023. [Online]. Available: https://r-spatial.org/book/
7. R. Bivand, J. Nowosad, and R. Lovelace, "Columbus OH spatial analysis data set," in *spData: Datasets for Spatial Analysis*, R package version 2.3.5. [Online]. Available: https://jakubnowosad.com/spData/reference/columbus.html
8. "Rao's score (a.k.a Lagrange multiplier) diagnostics for spatial dependence in linear models," in *spdep: Spatial Dependence: Weighting Schemes, Statistics*, reference manual. [Online]. Available: https://r-spatial.github.io/spdep/reference/lm.RStests.html
