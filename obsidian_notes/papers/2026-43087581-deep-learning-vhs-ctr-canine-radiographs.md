---
pmid: "43087581"
title: "From Anatomical Representation to Quantitative Measurement: A Deep Learning-Based Multi-View Framework for Automated Cardiac Size Assessment in Canine Thoracic Radiographs."
journal: "Animals"
year: "2026"
authors: ["Rui Qin", "Jing Chang", "Xingye Ze", "Huijie Jiang", "Tianyi Wang", "Xue Ding"]
doi: ""
url: "https://pubmed.ncbi.nlm.nih.gov/43087581/"
study_type: "기타"
sample_size: ""
species: ["dog"]
modality: ["radiography"]
system: ["thorax", "cardiovascular", "AI"]
topics: ["ai-imaging", "cardiac-imaging"]
tags: ["dog", "radiography", "thorax", "cardiovascular", "AI"]
evidence_basis: "abstract"
added_on: 2026-11-30
starred: false
---
# From Anatomical Representation to Quantitative Measurement: A Deep Learning-Based Multi-View Framework for Automated Cardiac Size Assessment in Canine Thoracic Radiographs.

**Animals (2026)** · 기타(딥러닝 모델 개발), n=초록에 없음 · [PubMed](https://pubmed.ncbi.nlm.nih.gov/43087581/) · DOI: 없음(PubMed 원자료 DOI가 논문과 맞지 않아 비워 둠)
관련 주제: [[topics/ai-imaging]], [[topics/cardiac-imaging]]

## 국문 요약
개 thoracic radiograph에서 심장 크기를 자동 정량하는 multi-view 딥러닝 시스템을 개발했다. Lateral radiograph에서는 RSMF-DeepLabV3+로 cardiac silhouette와 thoracic vertebra를 segmentation해 Vertebral Heart Size(VHS)를 자동 계산하며, VHS의 기하학적 요건에 맞춰 cardiac short axis를 정하는 cross-sectional search 전략을 도입했다. VD/DV radiograph에서는 YOLOv11-Pose로 landmark를 찾아 cardiothoracic ratio(CTR)를 추정했다. 독립 test set에서 수동 측정 대비 VHS는 Pearson 0.8767·ICC 0.8744, CTR은 0.8557·ICC 0.7928이었다.

## English summary
The authors developed a multi-view deep learning pipeline for canine thoracic radiographs: RSMF-DeepLabV3+ segmentation for automated VHS on lateral views and YOLOv11-Pose landmark detection for CTR on VD/DV views. On independent test sets, agreement with manual measurement was Pearson 0.8767/ICC 0.8744 for VHS and 0.8557/0.7928 for CTR, supporting feasibility of automated cardiac size quantification.

## 임상 시사점
자동 VHS·CTR 측정은 판독 표준화에 도움이 될 수 있으나, ICC 0.79~0.87 수준이라 수동 측정을 대체하기보다 참고용 보조로 보는 것이 적절하다. 현재 진료에서 바로 쓸 수 있는 공개 도구인지는 초록에서 알 수 없다.

## 연구 설계와 한계
모델 개발·내부 test set 평가 연구로, 데이터 수·견종 구성·기관 수·외부 검증은 초록에 없다. 수동 기준값의 판독자 수와 질환 유무별 성능도 알 수 없으며, 특히 CTR의 ICC(0.79)는 상대적으로 낮다.

## 원문 초록
Accurate and reproducible quantitative assessment of cardiac size from thoracic radiographs remains challenging because conventional measurements require manual identification of multiple anatomical structures and geometric relationships. This study develops an automated multi-view image analysis system for quantitative cardiac measurement in canine thoracic radiographs. The proposed system integrates anatomical segmentation, keypoint localization, geometric measurement, and quantitative agreement analysis into a unified computational workflow. For lateral radiographs, an RSMF-DeepLabV3+ network was developed to segment the cardiac silhouette and thoracic vertebral structures for automated Vertebral Heart Size (VHS) calculation. A cross-sectional search strategy was introduced to constrain cardiac short-axis determination according to the geometric requirements of VHS measurement. For ventrodorsal/dorsoventral radiographs, YOLOv11-Pose was employed to localize predefined anatomical landmarks for automated cardiothoracic ratio (CTR) estimation. On the independent test sets, the automated VHS measurement achieved a Pearson correlation coefficient of 0.8767 and an ICC of 0.8744 with manual reference measurements, while the corresponding values for CTR were 0.8557 and 0.7928, respectively. Bland-Altman analysis was additionally used to characterize the agreement and measurement differences between automated and manual results. These findings demonstrate the feasibility of integrating deep learning-based anatomical analysis and geometric measurement for automated cardiac size quantification from complementary radiographic views. The proposed framework provides a computer-aided approach for standardized multi-view quantitative assessment of cardiac size in veterinary thoracic radiography.
