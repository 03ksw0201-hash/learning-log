# learning-log

AICE Associate를 준비하며 공부한 데이터 분석·AI 모델링 코드 모음입니다.
탐색적 분석(EDA) → 전처리 → 모델링 → 성능 향상 → 실전 모의고사 순서로 정리했습니다.

- **자격:** AICE Associate 취득
- **사용 도구:** Python, pandas, NumPy, matplotlib, seaborn, Plotly, scikit-learn, XGBoost, TensorFlow/Keras

---

## 01_EDA — 탐색적 데이터 분석

| 노트북 | 내용 |
|---|---|
| EDA(상관분석) | 피어슨 상관계수 행렬과 히트맵으로 변수 간 관계 파악 |
| EDA(교차분석) | `pd.crosstab`으로 범주형 변수 교차표, 행·열 기준 비율 계산 |
| EDA(그래프들) | 히스토그램, 박스플롯, 선 그래프 등 기본 분포 시각화 |
| EDA(matplotlib pyplot) | matplotlib으로 실제 데이터(heart) 시각화 |
| EDA(seaborn), EDA(sns) | seaborn 그래프 종류별 실습 |
| EDA(Pandas Plot) | pandas 내장 plot으로 간단한 추이 그래프 |
| EDA(Plotly) | Plotly로 인터랙티브 산점도 (gapminder 데이터) |
| EDA(시각화,글꼴 변경,plt) | 한글 폰트 설정과 경고 메시지 처리 |

## 02_데이터전처리

| 노트북 | 내용 |
|---|---|
| 데이터 병합 | `pd.merge`로 inner/outer/cross 조인 비교 |
| 데이터 추가 | `pd.concat`으로 데이터프레임 이어 붙이기 |
| 다중인덱스,칼럼 | `groupby` 다중 인덱스 집계 |
| heart 테이블 | 컬럼명 한글화, `pivot_table`로 그룹별 평균 비교 |

## 03_AI모델링

**지도학습** — 같은 데이터(heart)로 여러 분류 모델을 학습시키고 정확도·혼동행렬로 비교

| 노트북 | 내용 |
|---|---|
| 회귀분석 | 선형회귀로 와인 품질 예측, MSE·R² 평가 |
| 로지스틱회귀분석 | 이진 분류 기본 모델 |
| 의사결정나무 | 트리 깊이 제한과 트리 구조 시각화 |
| KNN | 최근접 이웃 분류 |
| SVM | 선형 커널 서포트 벡터 머신 |
| 랜덤포레스트 | 앙상블(배깅) 분류와 classification report |
| 보팅,배깅,부스팅 | 앙상블 기법 세 가지 비교 |
| 그래디언트 부스팅 | MNIST 손글씨 데이터에 그래디언트 부스팅 적용 |

**비지도학습**

| 노트북 | 내용 |
|---|---|
| K-means 군집화 | 생성 데이터로 K-means 군집, 엘보 기법으로 군집 수 선택 |
| DBSCAN | 원형 데이터처럼 K-means가 어려운 구조에서의 밀도 기반 군집 |
| PCA | 유방암 데이터 표준화 후 주성분 분석으로 차원 축소 |

**딥러닝**

| 노트북 | 내용 |
|---|---|
| 텐서플로 | Keras `Sequential`로 단순 선형 관계 학습 |
| 심층신경망 | 심혈관질환 데이터 원-핫 인코딩 → DNN 분류, EarlyStopping 적용 |

## 04_모델성능향상

| 노트북 | 내용 |
|---|---|
| 하이퍼파라미터튜닝 | 항공권 가격 데이터로 Ridge·Lasso 규제 강도 비교 |

## 05_모의고사 — AICE Associate 실전 연습

각 회차마다 데이터 로드 → EDA → 결측치 처리 → 인코딩·스케일링 → 머신러닝(RandomForest, XGBoost)·딥러닝(Keras) 모델 학습 → 평가의 전 과정을 한 번에 풀었습니다.

| 회차 | 데이터 |
|---|---|
| 1회 | 장바구니 이탈 (cart_abandon) |
| 2회 | 배달 소요시간 (delivery_time) |
| 3회 | 교육 서비스 이용자 (edu_users) |
| 4회 | 자동차 연비 (auto_mpg) |
| 5회 | 직원 이탈 (employee_churn) |

---

### 참고
- 데이터셋 파일은 용량과 출처 문제로 저장소에 포함하지 않았습니다.
- 직접 실행하려면 저장소 최상위에 `datasets` 폴더를 만들고 CSV 파일을 넣어 주세요. 노트북은 이 폴더를 상대경로로 읽습니다.
