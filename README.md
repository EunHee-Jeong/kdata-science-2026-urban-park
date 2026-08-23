# 사람은 많은데 공원은 부족한 곳

### 생활인구 수요유형과 보행 접근성을 활용한 부산 도시공원 공급 불균형 진단

**2026 K-DATA SCIENCE Conference**

정은희 · 권준호 · 박동주 · 백민규 · 신흥택 · 최호진
부산대학교 데이터사이언스전문대학원

[Project Page](https://eunhee-jeong.github.io/kdata-science-2026-urban-park/) · [Poster PDF](./poster.pdf) · [Paper PDF](./paper.pdf) · [Contact](mailto:202589726@pusan.ac.kr)

---

## Overview

도시공원 공급은 주로 주민등록인구와 행정구역 내부의 공원 수·면적으로 평가됩니다. 그러나 사람들은 주민등록지에만 머물지 않으며, 행정동 경계 밖의 공원도 이용할 수 있습니다. 반대로 가까운 공원이라도 도로·철도·하천과 제한된 진입점 때문에 실제 보행 접근성이 낮을 수 있습니다.

본 연구는 **생활인구의 상대적 수요 특성**과 **보행 네트워크 기반 공원 공급 접근성**을 결합하여 부산에서 **수요는 높지만 걸어서 접근 가능한 공원 공급은 낮은 지역**을 진단합니다.

정확한 생활인구 총량을 추정하거나 확정적인 취약지역 순위를 제시하기보다, 다양한 조건에서 수요와 공급의 불일치가 반복적으로 나타나는 지역을 **정책 우선검토 후보**로 식별하는 데 초점을 둡니다.

## Research Question

> 부산에서 상대적 생활인구 수요는 높지만 현재 이용 가능한 도시공원 공급과 보행 접근성이 낮은 행정동은 어디이며, 그 수요는 어떤 성·연령 및 시간 특성을 가지는가?

## Study Design

| Item                | Setting                      |
| ------------------- | ---------------------------- |
| Spatial unit        | 부산 행정동                       |
| Demand period       | 2025.01–12                   |
| Park reference date | 2026.01.01                   |
| Park set            | 현재 이용 가능한 공원                 |
| Demand              | 성·연령 상대수요, 월별 지속성, 시간대, 활동유형 |
| Accessibility       | OSM 보행 네트워크 기반 최단경로          |
| Walking thresholds  | 10 · 20 · 30분                |
| Park supply         | 전체면적 · 녹지면적 · 시설면적           |

## Analysis Pipeline

```text
생활인구 · 공원 · 보행망 자료 정제 / QA
                ↓
성·연령 · 시간대별 상대수요 산출
                ↓
10·20·30분 보행권 공원 공급 접근성 계산
                ↓
고수요 × 저공급 불균형 후보 판정
                ↓
토지이용 · 보행장벽 · 시설분포 기반 도시맥락 해석
                ↓
공급 · 접근성 · 기존 공간을 고려한 정책 대응 유형화
```

### 1. Living-population demand

생활인구 수요는 절대 인구수가 아닌 행정동 간 **상대 수요**로 해석합니다.

* `Q`: 월별 성·연령 상대수요 백분위의 중앙값
* `H`: 상대수요 상위 20%에 포함된 월의 비율
* `T`: 오전·주간·저녁·심야 시간대별 평균 비중
* 주거·직장·방문 구성비를 이용한 활동유형 해석

### 2. Walkable park supply

행정동 대표점에서 현재 이용 가능한 공원 대표점까지 **OSM 보행 네트워크 최단경로**를 계산하고, 공원 공급량과 거리감쇠를 결합하여 보행권 공급 접근성을 산출했습니다.

기본 분석 사양은 다음과 같습니다.

```text
Walking time     20 min
Walking speed    80 m/min
Supply measure   Total park area
Distance decay   Modified Gaussian
Network          OSM pedestrian network
```

보행시간, 보행속도, 공급차원, 거리감쇠 모형을 달리하여 총 **81개 분석 사양**을 비교했습니다.

## Key Results

기본 사양에서:

* **12개 행정동**이 고수요·저공급 우선검토 후보로 식별되었습니다.
* **133개 성·연령 후보쌍**이 식별되었습니다.
* 후보쌍 중 **남성 40–64세 27쌍**, **여성 15–39세 23쌍**이 상대적으로 많았습니다.
* 후보 행정동 12개 중 **11개가 주간형**이었습니다.
* 후보 행정동 12개 중 **10개가 주거 우세 유형**이었습니다.

### Sensitivity analysis

분석 사양에 따라 후보 행정동 수는 **0–33개**까지 달라졌습니다.

따라서 기본 사양의 후보는 확정적인 취약지역 순위가 아니라, 여러 조건을 함께 검토하기 위한 **정책 우선검토 대상**으로 해석합니다.

81개 분석 사양에서 반복적으로 선정된 일부 지역은 다음과 같습니다.

| Candidate area | Selection rate |
| -------------- | -------------: |
| 우제2동           |          77.8% |
| 하단제1동          |          77.8% |
| 하단제2동          |          77.8% |
| 부곡제3동          |          77.8% |
| 대저2동           |          76.5% |
| 일광읍            |          44.4% |
| 당감제1동          |          33.3% |

## Policy Interpretation

분석 결과는 단순히 공원을 새로 조성해야 할 지역을 순위화하기보다, 불균형의 원인에 따라 대응 방향을 구분하는 데 사용합니다.

**보행 연결 개선**

* 도로·철도·하천 등 보행장벽 점검
* 기존 공원까지의 접근 경로 개선

**기존 공간 보완**

* 기존 녹지·시설의 활용 가능성 검토
* 공동주택 내 공원 등 기존 공간의 역할 고려

**공급 검토**

* 여러 분석 조건에서 반복적으로 고수요·저공급으로 나타나는 지역의 신규 공급 검토

## Limitations

본 연구의 결과는 다음 범위 안에서 해석해야 합니다.

* 생활인구는 절대 인구가 아닌 **상대 수요 지표**입니다.
* 접근성은 행정동 대표점과 공원 대표점, 가정한 보행속도에 기반한 **모델값**입니다.
* 실제 공원 진입점과 개인별 출발 위치를 직접 반영하지 못했습니다.
* 경사, 횡단 지연 및 외부 경로에 대한 현장 검증은 분석에 포함되지 않았습니다.
* 분석 사양에 따라 후보 수와 순위가 달라질 수 있으므로, 결과는 확정적 취약지역 판정보다 **우선검토 후보 식별**에 적합합니다.

## Project Status

* [x] 공원·생활인구 데이터 구축 및 QA
* [x] 현재 이용 가능한 공원 분석대상 정리
* [x] 생활인구 상대수요 및 수요유형 산출
* [x] OSM 보행 네트워크 구축
* [x] 보행권 공원 공급 접근성 계산
* [x] 고수요·저공급 후보 지역 도출
* [x] 81개 분석 사양 민감도 분석
* [x] 후보집단 및 도시맥락 해석
* [x] 정책 대응 유형 정리
* [x] Conference paper 작성
* [x] Conference poster 제작
* [ ] Conference presentation
* [ ] 후속 분석 및 연구 확장

## Materials

* **Project Page**
  https://eunhee-jeong.github.io/kdata-science-2026-urban-park/

* **Poster — latest empirical results**
  [`poster.pdf`](./poster.pdf)

* **Paper / Abstract — earlier research design manuscript**
  [`paper.pdf`](./paper.pdf)

> The poster reflects the latest empirical analysis, while the paper PDF documents an earlier stage of the research design.

## Repository

```text
.
├── index.html      # GitHub Pages landing page
├── paper.pdf       # Conference paper / abstract
├── poster.pdf      # Conference poster
└── README.md
```

## Contact

**Eunhee Jeong**
Graduate School of Data Science
Pusan National University

[202589726@pusan.ac.kr](mailto:202589726@pusan.ac.kr)

---

*2026 K-DATA SCIENCE Conference*
