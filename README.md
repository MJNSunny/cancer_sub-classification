# 🧬 유전자 변이 기반 암종 분류

환자의 유전자 변이 기록만으로 **26개 암종**을 분류한 해커톤 프로젝트입니다.

**🥉 최종 3위 · Macro F1 0.47959** (1위 0.48924, 2위 0.48396) · 팀 '암 뿌셔' 4인 · 2026.11

> **In short:** We classified 26 cancer types from per-gene mutation records and placed 3rd (macro F1 0.47959). The submission pipeline is an XGBoost + logistic regression ensemble with mutation, hotspot and pathway features. Part of the competition score relies on duplicate patient records in the dataset, so it should not be read as clinical performance.

## 문제와 데이터

| 항목 | 내용 |
|---|---|
| 입력 | 유전자 4,384개의 변이 표기. 변이가 없으면 `WT`, 있으면 `R175H` 같은 단백질 변화 |
| 규모 | train 6,201건, test 2,546건 |
| 예측 대상 | 26개 암종 |
| 평가 지표 | Macro F1. 환자가 적은 암종도 같은 비중으로 평가 |

어려운 점은 세 가지였습니다.

- **희소한 데이터**: 대부분의 칸이 `WT`라 단서가 적은 환자가 많습니다.
- **겹치는 라벨**: KIPAN은 KIRC를, GBMLGG는 LGG를 포함하는 상위 묶음입니다. 변이 기록은 같은데 라벨만 다른 행이 있습니다.
- **train과 test의 표기 차이**: test의 879건(34.5%)에는 train에 없는 `R1450X` 형식의 표기가 있습니다.

## 최종 파이프라인

코드: [model_민정_v10Final.ipynb](https://github.com/MJNSunny/cancer_sub-classification/blob/77f605f/models/%EB%AF%BC%EC%A0%95/model_%EB%AF%BC%EC%A0%95_v10Final.ipynb)

1. **표기 통일**: `R1450X`와 `R1450*`처럼 같은 뜻의 표기를 맞추고, 한 칸 안의 중복을 제거합니다.
2. **피처 생성**: 유전자별 변이 여부, 변이 개수와 유형, 핫스팟, 아미노산 치환, 신호 경로, 동반 변이 조합을 만듭니다.
3. **앙상블**: XGBoost와 로지스틱 회귀의 확률을 0.4 : 0.6으로 섞습니다.
4. **중복 기록 규칙**: train과 변이 기록이 완전히 같은 test 행은 train에서 학습한 라벨 관계로 보정합니다.

### 교차검증 결과 (5-fold)

| 조건 | Macro F1 |
|---|---|
| 무작위 분할 | 0.4714 |
| 무작위 분할 + 중복 기록 규칙 | 0.5373 |
| **같은 변이 기록을 한 fold에 묶은 분할** | **0.4912** |

규칙으로 오른 점수는 **같은 환자가 두 라벨로 등록된 데이터 구조**에서 나옵니다. 새로운 환자에게는 이런 짝이 없으므로, 모델 자체의 성능은 마지막 행으로 보는 것이 맞습니다.

### 데이터 누수 점검

- 유전자·핫스팟 선택은 매 fold의 학습 데이터로만 했습니다.
- test의 암종 비율을 추정해 확률을 보정하는 방법은 쓰지 않았습니다.
- 클래스별 확률 조정은 중첩 검증에서 이득이 없어 적용하지 않았습니다.

## 팀원별 실험

| 폴더 | 접근 | 확인된 제출 점수 |
|---|---|---|
| 민정 (팀장) | XGBoost + 로지스틱 회귀, 도메인 피처, 중복 기록 규칙 · [버전별 변화](https://github.com/MJNSunny/cancer_sub-classification/blob/77f605f/progress_md/%EB%AF%BC%EC%A0%95/cancer_classification_model_evolution_report.md) | 0.4787 (v6) |
| [민준](models/민준) | LightGBM + 로지스틱 회귀, Geneformer 임베딩, 변이 시그니처 · [설명](progress_md/민준/v11_1111_설명.md) | 0.4475 (v11) |
| [혜진](models/혜진) | 분류기 14개를 9개로 줄인 경량 앙상블 · [설명](models/혜진/README.md) | 0.3918 (v29) |

## 배운 점

- **교차검증 순위와 제출 순위가 달랐습니다.** 민준 v11은 민정 v6보다 교차검증 점수가 높았지만(0.497, 0.473) 제출 점수는 낮았습니다. test의 표기 방식이 train과 다른 것이 주된 원인으로 보입니다.
- **작은 표기 차이가 점수를 바꿨습니다.** 민준 모델은 표기를 통일한 뒤 제출 점수가 0.417에서 0.448로 올랐습니다.

## 한계

- 외부 병원이나 새로운 환자 집단으로 검증하지 않았습니다. 진단에 사용할 수 없습니다.
- 변이 정보만으로는 KIRC와 KIPAN, LGG와 GBMLGG처럼 정의가 겹치는 암종을 구분하기 어렵습니다.

## 실행

대회 데이터는 저장소에 포함하지 않습니다. `train.csv`, `test.csv`, `sample_submission.csv`를 준비한 뒤, 노트북의 `CFG["DATA_DIR"]`을 해당 폴더로 바꾸고 위에서부터 실행하세요.

```bash
pip install numpy pandas scipy scikit-learn xgboost joblib
```

## 폴더 구조

```text
models/        팀원별 노트북과 실험 보고서
progress_md/   진행 기록과 버전별 설명
submission/    제출 파일
```
