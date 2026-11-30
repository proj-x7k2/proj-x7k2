---
title: "AI·정량 영상"
scope: "AI 판독, 정량 분석, 영상 기반 모델"
updated: 2026-11-30
---
# AI·정량 영상

## 현재까지의 종합
수의영상의학 분야에서 AI, 특히 딥러닝 기반 자동 판독 기술에 대한 관심과 연구가 빠르게 증가하고 있다. 2018-2025년 소동물 흉부 radiography 관련 AI 문헌 27편을 분석한 서지계량 연구에 따르면, 연구 출판은 연평균 10.41%씩 증가해 2023년 정점(8편)을 찍었고, 미국과 이탈리아가 주요 연구 생산국이었으며, 개의 cardiomegaly·pleural effusion·pulmonary disease에 대한 CNN(convolutional neural network)·deep learning 기반 자동 탐지가 초기 연구의 핵심 주제였다 ([[papers/2026-42593822-ai-bibliometric-thoracic-radiography|Canatan 2026]]; 기타/서지계량분석, n=27편). 다만 데이터셋의 이질성과 대상 종·품종의 다양성 부족이 표준화의 걸림돌로 지목되었다([[papers/2026-42593822-ai-bibliometric-thoracic-radiography|Canatan 2026]]; 기타/서지계량분석, n=27편). 이 분석은 개별 AI 알고리즘의 진단 정확도가 아니라 문헌 동향 자체를 다룬 것이라는 점에 유의해야 한다.

임상 적용 측면에서는, AI는 어디까지나 clinical judgment를 보조하는 decision support tool로 자리매김해야 하며 최종 진단과 치료 결정에 대한 책임은 여전히 수의사에게 있다는 점이 강조된다 ([[papers/2026-42150942-ai-assisted-radiograph-interpretation|Basran 2026]]; 종설). 보호자에게 AI의 작동 방식과 한계를 이해하기 쉽게 설명할 수 없다면 임상에 도입해서는 안 되며, 성공적인 도입을 위해서는 팀 교육, 전통적 판독 능력 유지, quality assurance 체계가 필요하다([[papers/2026-42150942-ai-assisted-radiograph-interpretation|Basran 2026]]; 종설). 이 권고는 정량적 검증 연구가 아니라 임상의 관점의 종설에 기반한 것으로, 원저 수준의 근거는 아니다.

### 영상 기반 정량 예측 모델
판독 보조를 넘어, 영상에서 추출한 정량 데이터를 머신러닝으로 예측에 활용하는 연구도 등장하고 있다. Appendicular osteosarcoma를 가진 개 16마리의 CT 영상에서 재구성한 뼈 모델로 FEA(Finite Element Analysis)·XFEM 시뮬레이션을 수행하고, 이 시뮬레이션 데이터(825건)로 여러 머신러닝 모델(MLP, SVR, RF, XGBoost, HistGBR)을 학습시켜 골절 하중을 예측한 연구에서는 XGBoost가 held-out 165건에서 평균 R²≈0.90, 정규화 평균절대오차 약 8%의 성능을 보였다 ([[papers/2026-42705596-ml-fracture-load-prediction-osteosarcoma-ct|Amirzade 2026]]; 실험 연구, n=16). 병변 부담(lesion burden)과 체중이 가장 중요한 예측 인자였으나, 저자들 스스로 이것이 proof-of-concept 단계이며 실제 임상 결과(치료된 개 6마리)는 서술적 참고일 뿐 공식 검증이 아니라고 명시했다 — 제한적 근거. 같은 맥락에서 canine glioma의 T2-FLAIR MRI radiomics(texture, shape, intensity) 특징을 human glioblastoma와 비교한 연구는 선별된 radiomic feature가 종양·비병변 조직을 AUC 80% 이상으로 구별했고, 개·사람 통합 SVM 모델이 80.33%의 정확도를 보여 translational 모델로서의 가치를 시사했다 ([[papers/2026-42746025-radiomics-canine-glioma-mri|Faustino 2026]]; 후향적 연구, n="" — 상세는 [[topics/neuro-imaging]] 참고). 다만 이 연구도 canine 단독 증례 수·진단 성능이 별도로 제시되지 않아 임상 진단 도구로 쓰기는 이르다.

### 영상변수 포함 임상데이터 기반 질환 선별 모델
영상에서 직접 추출한 정량 지표가 아니라, 영상 소견을 포함한 routine clinical data를 머신러닝 입력으로 결합해 특정 영상 진단(echocardiography)을 대체·보완하려는 시도도 나타났다. 개 387마리(non-stage B2 252마리, stage B2 135마리)를 대상으로 인구학적·혈액학적·혈청생화학적·요검사·흉부 방사선 변수를 결합한 gradient boosting 모델은 echocardiography로 확진한 stage B2 myxomatous mitral valve disease(MMVD)를 정확도 0.825, ROC AUC 0.922로 식별했다 ([[papers/2026-42798418-ml-stage-b2-mmvd-prediction|Nam 2026]]; 후향적 연구, n=387 — 상세는 [[topics/cardiac-imaging]] 참고). 단일 코호트 내부 검증이며 흉부 방사선 변수 각각의 기여도는 제시되지 않아, echocardiography 접근이 어려운 상황에서 의뢰 우선순위를 정하는 선별 도구 이상의 확진 도구로 보기는 이르다 — 제한적 근거.

### 영상 재구성 단계의 딥러닝 적용
판독·예측 모델뿐 아니라 영상 획득·재구성 단계에도 딥러닝이 적용되고 있다. 두개내 질환으로 진단된 개 25예의 brain MRI에서 deep learning-based reconstruction(DLR)을 conventional reconstruction과 비교한 연구는 DLR이 SNR·CNR·lesion edge sharpness와 판독자의 영상 품질·lesion conspicuity 점수를 유의하게 높이고 truncation artifact를 줄였으나, motion·pulsation artifact는 개선하지 못했고 pseudolesion·lesion masking도 관찰되지 않았다고 보고했다 ([[papers/2026-42813384-dlr-canine-brain-mri|Jin 2026]]; 후향적 연구, n=25 — 신경영상 맥락은 [[topics/neuro-imaging]] 참고). 이는 AI가 판독 보조를 넘어 영상 자체의 품질을 높이는 전처리 단계에도 쓰일 수 있음을 보여주지만, 실제 진단 성능(민감도·특이도)에 대한 검증은 아직 이루어지지 않았다.

### 영상 채점에서 LLM의 평가자 일치도
TPLO 후 8주 방사선 사진 100건(개 100마리)을 modified RUST로 채점한 연구에서 large language model(LLM), 외과의, 외과 resident의 점수는 fair 수준의 일치도(ICC 0.4504)를 보였고, 저자들은 LLM 채점이 가능성은 있으나 임상 적용에는 추가 개선이 필요하다고 결론지었다 ([[papers/2026-42903056-mrust-radiographic-healing-tplo-age-llm|Anderson 2026]]; 후향적 연구, n=100 — 상세는 [[topics/musculoskeletal-imaging]] 참고). 초록에는 LLM 종류와 평가자별 점수 분포가 제시되지 않았고, 인간 평가자 간 일치도 자체도 높지 않아 LLM 성능의 기준점이 불안정하다 — 제한적 근거.

### 개·고양이 딥러닝 연구의 체계적 문헌 검토
2021-2026년 개·고양이 대상 CNN·LSTM 기반 진단 지원 연구 57편을 PRISMA 2020 틀로 검토한 systematic review에서 근거는 oncology(28.1%), cardiology(15.8%), pulmonology(12.3%)에 집중되었고, CNN은 radiograph·초음파 등 영상에, LSTM은 시계열 신호에 쓰였다 ([[papers/2026-42991619-deep-learning-cnn-lstm-systematic-review|Guevara-Flores 2026]]; 종설, n=57편). Binary classification은 accuracy 최대 99%였으나 multi-class는 데이터 불균형으로 변동이 컸고, 데이터셋·평가지표·검증 프로토콜의 이질성과 고성능 연산 인프라 의존이 임상 적용 장벽으로 지목되었다. 위의 서지계량 연구(데이터셋 이질성)와 같은 문제를 지적하며, 전향적 외부 검증·공개 데이터셋·경량 모델이 필요하다는 결론이다. 영상 외 연구가 섞여 있고 초록에 영상 modality별 성능이 없어 영상의학 단독 결론으로 보기는 어렵다.

### 흉부 방사선 심장 크기 자동 측정
Lateral radiograph에서 RSMF-DeepLabV3+ segmentation으로 VHS를, VD/DV radiograph에서 YOLOv11-Pose landmark 검출로 CTR을 자동 산출하는 multi-view 시스템이 독립 test set에서 수동 측정 대비 VHS Pearson 0.8767·ICC 0.8744, CTR 0.8557·ICC 0.7928을 보였다 ([[papers/2026-43087581-deep-learning-vhs-ctr-canine-radiographs|Qin 2026]]; 모델 개발 연구, n=초록에 없음 — 심장 맥락은 [[topics/cardiac-imaging]] 참고). 앞선 문헌 검토들이 지적한 대로 외부 검증과 데이터셋 구성이 초록에 없어 임상 도입 전 검증이 필요하다 — 제한적 근거.

## 남은 질문
- 자동 VHS·CTR 모델이 다른 기관 장비·촬영 자세·견종·심장병 환자에서도 수동 측정과의 일치도를 유지하는지는 알 수 없다.
- 실제 임상에서 사용 가능한 개별 AI 판독 도구의 민감도·특이도를 종·품종별로 검증한 원저 연구는 이 위키에 아직 없다.
- AI 보조진단 도구의 quality assurance 체계를 실제 2차 동물병원 워크플로우에 어떻게 통합할지에 대한 구체적 지침은 부족하다.
- CT-FEA-ML 기반 골절 하중 예측, radiomics 기반 종양 판별 모두 proof-of-concept 단계로, 전향적·다기관 임상 검증이 아직 없다.
- Stage B2 MMVD 선별 모델의 외부 코호트 검증과 흉부 방사선 변수의 개별 기여도는 아직 확인되지 않았다.
- DLR 기반 영상 재구성이 실제 진단 성능(병변 검출 민감도·특이도)을 향상시키는지는 아직 검증되지 않았다.

- 체계적 검토에서 보고된 높은 binary accuracy가 외부 병원 자료와 prospective 환경에서 유지되는지, 영상 modality별(radiograph vs 초음파) 성능이 어떤지는 아직 알 수 없다.
- 범용 LLM으로 방사선 사진을 채점할 때 어떤 모델·프롬프트가 인간 평가자와 얼마나 일치하는지, 명확한 reference standard 대비 정확도는 어떤지는 알 수 없다.

## 관련 논문
- [[papers/2026-43087581-deep-learning-vhs-ctr-canine-radiographs]] — Multi-view 딥러닝 자동 VHS·CTR 측정, 수동 대비 ICC 0.874·0.793 (모델 개발 연구)
- [[papers/2026-42593822-ai-bibliometric-thoracic-radiography]] — 2018-2025년 소동물 흉부 radiography AI 문헌 27편 서지계량 분석, CNN 기반 자동탐지가 주요 초점 (기타/서지계량분석, n=27편)
- [[papers/2026-42150942-ai-assisted-radiograph-interpretation]] — AI는 의사결정 보조도구이며 최종 책임은 수의사에게 있다는 임상 관점의 모범사례 (종설)
- [[papers/2026-42705596-ml-fracture-load-prediction-osteosarcoma-ct]] — CT-FEA-ML로 osteosarcoma 골절 하중 예측, proof-of-concept (실험 연구, n=16)
- [[papers/2026-42746025-radiomics-canine-glioma-mri]] — T2-FLAIR radiomics로 canine glioma·human glioblastoma 종양 조직 판별 (후향적 연구, n="")
- [[papers/2026-42798418-ml-stage-b2-mmvd-prediction]] — 흉부 방사선 포함 routine clinical data 기반 gradient boosting이 stage B2 MMVD를 ROC AUC 0.922로 식별 (후향적 연구, n=387)
- [[papers/2026-42813384-dlr-canine-brain-mri]] — Deep learning 기반 재구성(DLR)이 brain MRI 영상 품질·lesion conspicuity 향상 (후향적 연구, n=25)
- [[papers/2026-42903056-mrust-radiographic-healing-tplo-age-llm]] — TPLO 후 mRUST 채점에서 LLM·외과의·resident 일치도 fair (ICC 0.4504) (후향적 연구, n=100)
- [[papers/2026-42991619-deep-learning-cnn-lstm-systematic-review]] — 개·고양이 CNN/LSTM 진단지원 57편 체계적 검토, 이질성·외부 검증 부족 지적 (종설, n=57편)
