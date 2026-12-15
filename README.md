# 주택 판매 가격 예측 (House Price Prediction)

## 프로젝트 소개

주택의 다양한 특성을 바탕으로 판매 가격(SalePrice)을 예측하는 머신러닝 프로젝트입니다.

데이터 전처리 과정을 거친 후 CatBoost, LightGBM, XGBoost를 개별 모델로 사용하고, Stacking Regressor를 통해 여러 모델의 예측 결과를 결합하여 성능을 비교·개선하고자 하였습니다.

## 데이터셋

- 데이터: 주택 판매 가격 및 주택 특성 데이터
- 데이터 파일: `train (1).csv`
- 데이터 개수: 1,460개
- 입력 특성: 80개
- 예측 대상: `SalePrice`

## 사용 기술

- Python
- Pandas
- NumPy
- Scikit-learn
- CatBoost
- LightGBM
- XGBoost

## 데이터 전처리

1. **입력 데이터와 정답 데이터 분리**
   - 주택 특성 데이터를 입력값 `X`로 설정
   - 판매 가격(`SalePrice`)을 정답값 `y`로 분리

2. **결측치 확인 및 처리**
   - 데이터의 결측치와 자료형 확인
   - 평균값을 이용하여 결측치 처리

3. **범주형 데이터 처리**
   - One-Hot Encoding을 적용하여 문자열 형태의 범주형 데이터를 수치형 데이터로 변환
   - 전처리 후 총 288개의 특성으로 구성

4. **이상치 처리**
   - IQR(Interquartile Range)을 이용하여 이상치 범위 계산
   - 범위를 벗어나는 값은 상한값 또는 하한값으로 조정

5. **학습 데이터와 테스트 데이터 분리**
   - 학습 데이터 80%
   - 테스트 데이터 20%
   - `random_state=42` 적용

## 사용한 머신러닝 모델

### 1. CatBoost Regressor
범주형 데이터를 포함한 데이터 처리에 활용할 수 있는 그래디언트 부스팅 기반 회귀 모델입니다.

### 2. LightGBM Regressor
트리 기반 그래디언트 부스팅 모델로, 비교적 빠른 학습과 예측을 목표로 사용하였습니다.

### 3. XGBoost Regressor
이전 모델의 예측 오차를 보완하는 방식으로 학습하는 그래디언트 부스팅 기반 모델입니다.

### 4. Stacking Regressor
CatBoost, LightGBM, XGBoost를 기본 모델로 구성하고, Ridge 회귀 모델을 최종 모델로 사용하였습니다.

각 기본 모델의 예측 결과를 결합하여 최종 판매 가격을 예측하도록 구성하였습니다.

- 기본 모델: CatBoost, LightGBM, XGBoost
- 최종 모델: Ridge Regression
- 교차 검증: 6-Fold (`cv=6`)

## 모델 평가

평가 지표로 **MAE(Mean Absolute Error, 평균 절대 오차)**를 사용하였습니다.

| 평가 항목 | 결과 |
|---|---:|
| MAE | 15,319.59 |

MAE는 실제 판매 가격과 모델이 예측한 가격 사이의 절대 오차 평균을 나타냅니다. 따라서 값이 작을수록 예측 오차가 작다는 의미입니다.

## 실행 환경

Google Colab 또는 Python 환경에서 실행할 수 있습니다.

필요한 라이브러리:

```bash
pip install pandas numpy scikit-learn catboost xgboost lightgbm
```

데이터 파일 `train (1).csv`를 노트북에서 지정한 경로에 배치한 후 실행합니다.

## 프로젝트 결과

CatBoost, LightGBM, XGBoost를 개별 모델로 사용하는 대신 Stacking Regressor를 구성하여 여러 모델의 예측 결과를 결합하였습니다.

최종적으로 테스트 데이터에서 **MAE 15,319.59**를 기록하였습니다.
