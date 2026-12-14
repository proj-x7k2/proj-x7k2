# 변경 기록

## 2026-12-14 수집 (2차)
- `data/raw_papers.json` 9편(앞선 2026-12-14 수집 기록의 pmid와 다른 새 목록): 8편 처리, 1편 건너뜀. `raw/pdf/`가 없어 워크플로우 B(전문 반영) 해당 사항 없음.
- 건너뜀 (`data/skipped.json`에 기록): `43180218`(mast cell neoplasia·hemoperitoneum shock 증례, 영상은 부수적이라 애매하여 제외).
- 신규 논문 페이지 8편 생성 및 주제 통합:
  - `43173051`(VHS·VLAS로 stage B2 MMVD 예측, 후향적 n=896) → `cardiac-imaging`.
  - `43151069`(PDH 개 pituitary tumor FDG-PET/CT 추적, 증례보고 n=1) → `endocrine-imaging` + `nuclear-medicine-imaging`.
  - `43165587`(acute leukemia 개 subarachnoid hemorrhage MRI, 증례보고 n=1) → `neuro-imaging`.
  - `43172894`(토끼 sedation scale threshold, 기타) → `sedation-restraint-imaging`.
  - `43172893`(polyostotic osteomyelitis 2예, 증례보고 n=2) → `musculoskeletal-imaging`.
  - `43162139`(lung ultrasound 종설) → `thoracic-imaging`.
  - `43168952`(고양이 태아 LBWC prenatal US, 증례보고 n=1) → `urogenital-imaging`.
  - `43155764`(ARFI elastography 림프종, 전향적 n=36) → `oncologic-imaging`.
- 갱신된 주제(각 소제목 신설): cardiac 39→40, endocrine 4→5, nuclear-medicine 4→5, neuro 18→19, sedation-restraint 4→5, musculoskeletal 22→23, thoracic 8→9, urogenital 10→11, oncologic 7→8. 신설 주제 없음.
- 참고: PubMed 원자료의 DOI가 논문과 맞지 않는 `43151069`, `43165587`, `43168952`, `43155764`는 `doi`를 `""`로 두었음(원자료는 수정하지 않음). `43172894`는 표본 수가 초록에 없어 `sample_size`를 `""`로 둠.

## 2026-12-14 수집
- `data/raw_papers.json` 10편: 5편 처리, 5편 건너뜀. `raw/pdf/`가 없어 워크플로우 B(전문 반영) 해당 사항 없음.
- 건너뜀 (`data/skipped.json`에 기록): `43168709`(rat 실험동물 모델, 대상 종 아님), `43145050`(안과 OCT 각막 이식), `43171724`(French Bulldog 척추 기형 algometry, 영상 부수적), `43168493`(atlantoaxial 수술 성적), `43162455`(ARDS APRV 증례, CT는 추적 보조) — 영상이 부수적인 4편은 애매하여 제외.
- 신규 논문 페이지 5편 생성 및 주제 통합:
  - `43164101`(고양이 체지방과 조영 CT enhancement, 후향적 n=23), `43161241`(GBCA MRI 후 urinalysis, 전향적 n=30) → `imaging-technique-safety` (소제목 각 신설).
  - `43172684`(MPL 개의 CT femoral torsion, 후향적) → `musculoskeletal-imaging` (소제목 신설).
  - `43167265`(호흡기 질환 고양이 RV 기능, n=30), `43175789`(stage C HCM 고양이 예후 지표, 전향적 n=50) → `cardiac-imaging` (소제목 각 신설).
- 갱신된 주제: `imaging-technique-safety` 8→10, `musculoskeletal-imaging` 21→22, `cardiac-imaging` 37→39. 신설 주제 없음.
- 참고: PubMed 원자료의 DOI가 논문과 맞지 않는 `43175789`는 `doi`를 `""`로 두었음(원자료는 수정하지 않음). `43164101`·`43161241`은 PubMed 표기 연도(2027)를 그대로 사용.

## 2026-12-07 점검
- 논문 158편, 주제 16편 점검. 기계적 문제 없음(끊어진 링크·메타데이터·통제 어휘·양방향 링크·overview 논문 수 모두 정상, 주제-논문 연결 177건 일치). 직접 고친 것 없음.
- 제안 7건을 `lint-report.md`에 남김(핵의학 이중 연결, `species: []` 1편, 2027년 표기 논문, cardiac 소제목 정리, 자리표시자, 소규모 주제 관찰, DOI 공란).

## 2026-12-07 수집 (2차)
- `data/raw_papers.json` 10편(앞선 2026-12-07 수집 기록의 pmid와 다른 새 목록): 5편 처리, 5편 건너뜀. `raw/pdf/`가 없어 워크플로우 B(전문 반영) 해당 사항 없음.
- 건너뜀 (`data/skipped.json`에 기록, 모두 영상이 부수적이라 애매하여 제외): `43131663`(femoral artery ligation vs repair 수술 비교), `43129281`(TTP block 진통 기법, CT는 사체 분포 확인), `43118298`(omecamtiv·pimobendan 약리), `43118296`(hypophysectomy 후 전해질), `43127455`(SD-OCT 안과 증례).
- 신규 논문 페이지 5편 생성 및 주제 통합:
  - `43128341`(급성 stick injury CT, 후향적 n=30) → `head-neck-imaging` (소제목 신설).
  - `43110904`(parachute mitral valve 고양이 2마리, 증례보고 n=2), `43144579`(mirror-image ccTGA 고양이, 증례보고 n=1), `43118299`(French bulldog PS 생존 분석, 후향적 n=113) → `cardiac-imaging` (소제목 각 신설).
  - `43120305`(SBRT 후 간 CEUS, 실험 연구 n=4) → `abdominal-imaging` (소제목 신설).
- 갱신된 주제: `head-neck-imaging` 8→9, `cardiac-imaging` 34→37, `abdominal-imaging` 12→13. 신설 주제 없음.
- 참고: PubMed 원자료의 DOI가 논문과 맞지 않는 `43128341`, `43118299`, `43120305`와 확신할 수 없는 `43144579`는 `doi`를 `""`로 두었음(원자료는 수정하지 않음).

## 2026-12-07 수집
- `data/raw_papers.json` 10편: 8편 처리, 2편 건너뜀. `raw/pdf/`가 없어 워크플로우 B(전문 반영) 해당 사항 없음.
- 건너뜀 (`data/skipped.json`에 기록, 영상이 부수적이거나 애매): `43142482`(가축·야생동물 testicular FNAC 종설), `43110215`(phaeohyphomycosis 부검·배양 증례, 영상 소견 없음).
- 신규 논문 페이지 8편 생성 및 주제 통합:
  - `43140425`(VPT dental radiograph 추적, 후향적 n=68), `43109571`(기도 변형 고양이 RT 계획 CT, 증례보고 n=1) → `head-neck-imaging` (소제목 각 신설).
  - `43126158`(개 ureter 종양, 증례보고 n=1) → `urogenital-imaging`.
  - `43126440`(고양이 spinal cord CT 계측, 실험 연구 n=20), `43129643`(hemilaminectomy 후 악화 원인, 후향적 n=65), `43129702`(MWD paraspinal muscle CT, 전향적 n=16) → `spinal-imaging`.
  - `43128563`(NIME 아형 감별, 후향적 n=196) → `neuro-imaging`; `43128470`(고양이 LAE 방사선 지표, 후향적 n=86) → `cardiac-imaging`.
- 갱신된 주제: `head-neck-imaging` 6→8, `urogenital-imaging` 9→10, `spinal-imaging` 11→14, `neuro-imaging` 17→18, `cardiac-imaging` 33→34. 신설 주제 없음.
- 참고: PubMed 원자료의 DOI가 논문과 맞지 않아 `43140425`, `43129702`, `43129643`, `43128563`, `43128470`은 `doi`를 `""`로 두었음(원자료는 수정하지 않음). `43109571`은 PubMed 원자료의 발행 연도가 2027이라 그대로 따랐음(파일명 `2027-...`).

## 2026-11-30 수집 (3차)
- `data/raw_papers.json` 9편: 5편 처리, 4편 건너뜀. `raw/pdf/`가 없어 워크플로우 B(전문 반영) 해당 사항 없음.
- 건너뜀 (`data/skipped.json`에 기록, 모두 영상이 부수적이라 애매하여 제외): `43104920`(MVP+LAA excision 증례군, ECG·수술 결과 중심), `43087563`(마취 중 PSV vs PCV 생리 비교, CT는 보조 지표), `43094654`(UBE 내시경 수술 술기), `43093972`(toceranib 부작용 증례).
- 신규 논문 페이지 5편 생성 및 주제 통합:
  - `43105759`(PD 개 MRI, 후향적 n=104) → `neuro-imaging` (소제목 신설).
  - `43101046`(토끼 thoracolumbar 척추 종양 CT, 증례보고 n=1) → `spinal-imaging` (소제목 신설).
  - `43104872`(iliopsoas 초음파 프로토콜·photobiomodulation, 전향적 n=17) → `musculoskeletal-imaging` (소제목 신설).
  - `43080578`(TVD pimobendan 우심 remodeling, 후향적 n=10), `43080212`(multicentric lymphoma tamponade, 증례보고 n=1) → `cardiac-imaging` (소제목 각 신설).
- 갱신된 주제: `neuro-imaging` 16→17, `spinal-imaging` 10→11, `musculoskeletal-imaging` 20→21, `cardiac-imaging` 31→33. 신설 주제 없음.
- 참고: PubMed 원자료의 DOI가 논문과 맞지 않아 처리한 5편 모두 `doi`를 `""`로 두었음(원자료는 수정하지 않음).

## 2026-11-30 수집 (2차)
- `data/raw_papers.json` 10편: 6편 처리, 4편 건너뜀. `raw/pdf/`에 PDF가 없어 워크플로우 B(전문 반영) 해당 사항 없음.
- 건너뜀 (`data/skipped.json`에 기록, 모두 영상이 부수적이거나 애매): `43084916`(IID bolt intramedullary nail 수술 성적), `43073020`(transtemporal 수술 접근 증례), `43070025`(총상 registry), `43088234`(SRS 치료 실행가능성).
- 신규 논문 페이지 6편 생성 및 주제 통합:
  - `43086096`(CBCT 종설) → `imaging-technique-safety`; `43081715`(leflunomide DILD 증례, n=1) → `thoracic-imaging`; `43072603`(급성 췌장염 위장관 초음파, 후향적 n=57) → `abdominal-imaging`.
  - `43070051`(CPR 후 tamponade 해소 의심, n=1), `43094008`(CCA-VTI vs Ao-VTI, 전향적 n=51) → `cardiac-imaging`; `43087581`(딥러닝 VHS·CTR 자동 측정) → `ai-imaging`, `cardiac-imaging`.
- 갱신된 주제: `imaging-technique-safety` 7→8, `thoracic-imaging` 7→8, `abdominal-imaging` 11→12, `cardiac-imaging` 28→31, `ai-imaging` 8→9. 신설 주제 없음.
- 참고: PubMed 원자료 DOI가 논문과 맞지 않는 `43094008`, `43087581`은 `doi`를 `""`로 두었음(원자료는 수정하지 않음).

## 2026-11-30 수집
- `data/raw_papers.json` 10편: 4편 처리, 6편 건너뜀. `raw/pdf/`가 없어 워크플로우 B(전문 반영) 해당 사항 없음.
- 건너뜀 (`data/skipped.json`에 기록): `43099868`(FISS 안구 전이 증례, 영상 부수적), `43094107`(코끼리 두개 해부, 대상 종 아님), `43073654`(안과 OCT·FA, 범위 밖), `43099914`(feline sacroiliac guide, CT는 계측 도구), `43099831`(companion pig elbow, 대상 종 아님), `43098316`(소변 miRNA, Doppler 부수적). 대부분 애매하여 제외.
- 신규 논문 페이지 4편 생성 및 주제 통합:
  - `43107667`(TPLO 후 파행 초음파, 증례군 n=30), `43101797`(Maltese erosive polyarthritis, 증례군 n=4), `43101536`(Brucella septic hip arthritis, 증례보고 n=1) → `musculoskeletal-imaging` (소제목 2개 신설).
  - `43106145`(고양이 pyothorax CT vs 수술 소견, 후향적 n=37) → `thoracic-imaging` (소제목 신설).
- 갱신된 주제: `musculoskeletal-imaging` 17→20, `thoracic-imaging` 6→7. 신설 주제 없음.

## 2026-11-23 수집 (3차)
- `data/raw_papers.json` 1편: 1편 처리, 0편 건너뜀. `raw/pdf/`에 PDF가 없어 워크플로우 B(전문 반영) 해당 사항 없음.
- 신규 논문 페이지: `43036475`(고양이 primary renal tumor ultrasound-guided microwave ablation, 증례보고 n=1) → `urogenital-imaging`, `vascular-imaging` (각 소제목 신설).
- 갱신된 주제: `urogenital-imaging` 8→9, `vascular-imaging` 5→6. 신설 주제 없음.

## 2026-11-23 수집 (2차)
- `data/raw_papers.json` 10편: 5편 처리, 5편 건너뜀. `raw/pdf/`에 PDF가 없어 워크플로우 B(전문 반영) 해당 사항 없음.
- 건너뜀 (`data/skipped.json`에 기록): `43042548`(snakebite hemocholecyst 증례, 영상 부수적; 애매), `43044230`(휴대폰 구강 사진 AI, 영상검사 아님; 애매), `43035099`(locking plate 골절 수술 성적), `43053572`(craniotomy flap 방사선 조사 증례, MRI/CT 추적용; 애매), `43040289`(TPO plate finite element 생체역학).
- 신규 논문 페이지 5편 생성 및 주제 통합:
  - `43041205`(hemophilia A 개 intramural tracheal hemorrhage, 증례보고 n=1) → `thoracic-imaging` (소제목 신설).
  - `43040794`(chylothorax ICG NIRF thoracic duct, 증례군 n=6) → `thoracic-imaging` (소제목 신설).
  - `43039220`(고양이 CT lymphography SLN mapping, 전향적 n=17) → `oncologic-imaging` (소제목 신설).
  - `43061543`(개 L7 초음파 유도 perineural injection 사체, 실험 연구 n=14 injections) → `spinal-imaging` (소제목 신설).
  - `43065036`(개 간 CT/US fusion, 실험 연구 n=10) → `abdominal-imaging` (소제목 신설).
- 갱신된 주제: `thoracic-imaging` 4→6, `oncologic-imaging` 6→7, `spinal-imaging` 9→10, `abdominal-imaging` 10→11. 신설 주제 없음.
- 참고: PubMed 원자료의 DOI가 논문과 맞지 않는 `43061543`, `43065036`은 논문 페이지의 `doi`를 `""`로 두었음(원자료는 수정하지 않음).

## 2026-11-23 수집
- `data/raw_papers.json` 10편: 6편 처리, 4편 건너뜀. `raw/pdf/`가 없어 워크플로우 B(전문 반영) 해당 사항 없음.
- 건너뜀 (`data/skipped.json`에 기록): `43057293`(개 UC 증상 기반 endpoint, 영상은 부수적; 애매), `43057291`(Beagle CT 기반 finite element 생체역학), `43046634`(uroabdomen 수술 예후 증례군, 영상 부수적; 애매), `43044532`(말 대상 정오표).
- 신규 논문 페이지 6편 생성 및 주제 통합:
  - `43067099`(개 urothelial·prostatic carcinoma intra-arterial vinblastine, 후향적 n=14) → `vascular-imaging` (소제목 신설).
  - `43064105`(CKCS MMVD 혈청 aldosterone과 echocardiography, n=84) → `cardiac-imaging` (소제목 신설).
  - `43044240`(PH 관련 right-sided CHF effusion 양상과 생존, 후향적 n=61) → `cardiac-imaging` (소제목 신설).
  - `43059157`(heartworm CPB beating-heart 제거, 증례군 n=3) → `cardiac-imaging` (소제목 신설).
  - `43057461`(개 간 fibrosis CT-ECV, 후향적 n=36) → `abdominal-imaging` (소제목 신설).
  - `43063984`(LCPD FHNO 후 방사선 변화, n=16) → `musculoskeletal-imaging` (소제목 신설).
- 갱신된 주제: `cardiac-imaging` 25→28, `abdominal-imaging` 9→10, `musculoskeletal-imaging` 16→17, `vascular-imaging` 4→5. 신설 주제 없음.
- 참고: 초록만으로 설계를 판단하기 어려운 `43064105`, `43063984`의 `study_type`은 `기타`로 두었음.

## 2026-11-16 수집 (2차)
- `data/raw_papers.json` 9편: 5편 처리, 4편 건너뜀. `raw/pdf/`에 PDF가 없어 워크플로우 B(전문 반영) 해당 사항 없음.
- 건너뜀 (`data/skipped.json`에 기록): `43027183`(Y-90 hydrogel 보조요법 증례, 영상 부수적; 애매), `43016731`(사체 슬관절 external fixator 생체역학), `43005072`(고양이 PSRF 수술 증례, 영상 부수적; 애매), `43015812`(soft palate leiomyosarcoma 수술·방사선치료 증례, CT 부수적).
- 신규 논문 페이지 5편 생성 및 주제 통합:
  - `43022916`(고양이 양측 parathyroid carcinoma, 증례보고 n=1) → `endocrine-imaging` (소제목 신설).
  - `43017042`(고양이 HCM atrial 종설) → `cardiac-imaging` (소제목 신설).
  - `43017014`(고양이 heartworm basket 제거, 증례보고 n=1) → `cardiac-imaging` (소제목 신설).
  - `43032204`(개 subcutaneous leiomyosarcoma FDG PET/CT, 증례보고 n=1) → `nuclear-medicine-imaging`, `oncologic-imaging` (소제목 신설).
  - `43005954`(고양이 nasopharyngeal polyp NPPE, 증례보고 n=1) → `thoracic-imaging` (소제목 신설).
- 갱신된 주제: `cardiac-imaging` 23→25, `endocrine-imaging` 3→4, `nuclear-medicine-imaging` 3→4, `oncologic-imaging` 5→6, `thoracic-imaging` 3→4. 신설 주제 없음.
- 참고: PubMed 원자료의 DOI가 논문과 맞지 않는 `43022916`, `43017042`, `43032204`, `43005954`는 논문 페이지의 `doi`를 `""`로 두었음(원자료는 수정하지 않음).

## 2026-11-16 수집
- `data/raw_papers.json` 10편: 5편 처리, 5편 건너뜀. `raw/pdf/`가 없어 워크플로우 B(전문 반영) 해당 사항 없음.
- 건너뜀 (`data/skipped.json`에 기록): `43025060`(FIC 항생제 사용, 초음파는 선별 항목일 뿐), `43020466`(electrochemotherapy 증례, 영상 서술 없음), `43007979`(iliac plate, 방사선은 추적용), `43027217`(신경조직학 종설), `43021591`(dachshund KN 번식 유전학). 애매한 건은 제외.
- 신규 논문 페이지 5편 생성 및 주제 통합:
  - `43025055`(경추 PNST fluorescein-guided 절제, 증례군 n=3) → `spinal-imaging` (소제목 신설).
  - `43013978`(개 spontaneous intracranial hemorrhagic stroke MRI, 후향적 n=25) → `neuro-imaging` (소제목 신설).
  - `43027238`(개 mammary tumour CT modified BI-RADS, 후향적 n=34) → `oncologic-imaging` (소제목 신설).
  - `43021594`(MMVD intrarenal Doppler VTIc·VII, 전향적 n=142) → `cardiac-imaging` (소제목 신설).
  - `43008072`(고양이 CKD 초음파 renal dimension, 후향적 n=259) → `urogenital-imaging` (소제목 신설).
- 갱신된 주제: `cardiac-imaging` 22→23, `neuro-imaging` 15→16, `spinal-imaging` 8→9, `urogenital-imaging` 7→8, `oncologic-imaging` 4→5. 신설 주제 없음.
- 참고: PubMed 원자료의 DOI가 논문과 맞지 않는 `43027238`, `43021594`, `43008072`는 논문 페이지의 `doi`를 `""`로 두었음(원자료는 수정하지 않음).

## 2026-11-09 수집 (2차)
- `data/raw_papers.json` 7편: 3편 처리, 4편 건너뜀. `raw/pdf/`에 PDF가 없어 워크플로우 B(전문 반영) 해당 사항 없음.
- 건너뜀 (`data/skipped.json`에 기록): `42991084`(osteocrin biomarker, 랫드 모델 포함), `42985444`(ETT 크기 decision tree, 방사선은 예측 변수 중 하나; 애매), `42983507`(개 IMT 증례, 구체적 영상 서술 없음), `42972342`(고양이 고환 치료용 초음파 노출 연구, 진단 영상 아님).
- 신규 논문 페이지 3편 생성 및 주제 통합:
  - `42995017`(MMVD M-mode LVIDd/LVIDs 측정 시점, 후향적 n=154) → `cardiac-imaging` (소제목 신설).
  - `42977613`(MAD + MMVD + PS + VSD 개 증례, n=1) → `cardiac-imaging` (소제목 신설).
  - `42968180`(개 meningioma ICG fluorescence-guided surgery, 증례군 n=6) → `neuro-imaging` (소제목 신설).
- 갱신된 주제: `cardiac-imaging` 20→22, `neuro-imaging` 14→15. 신설 주제 없음.
- 참고: PubMed 원자료의 DOI가 논문과 맞지 않는 `42968180`은 논문 페이지의 `doi`를 `""`로 두었음(원자료는 수정하지 않음).

## 2026-11-09 수집
- `data/raw_papers.json` 10편: 4편 처리, 6편 건너뜀. `raw/pdf/`가 없어 워크플로우 B(전문 반영) 해당 사항 없음.
- 건너뜀 (`data/skipped.json`에 기록): `42978243`(총상 개 forensic 부검, 방사선은 탄환 확인용), `42993774`(말 mitral regurgitation, 대상 종 아님), `42988773`(복부대동맥 chemodectoma 병리 증례, 구체적 영상 서술 없음), `42977705`(primary erythrocytosis 증례, 초음파는 혈전 확인용), `42968221`(고양이 elbow luxation 외고정술, 방사선은 추적용), `42981672`(고양이 심장 부검 계측, 영상 없음). 애매한 건은 제외.
- 신규 논문 페이지 4편 생성 및 주제 통합:
  - `42994409`(성장기 개 tibial tuberosity avulsion 후 implant 제거, 증례군 n=5) → `musculoskeletal-imaging` (소제목 신설).
  - `42987508`(advanced heartworm 우심계 remodeling 심초음파, 후향적 n=44) → `cardiac-imaging` (기존 heartworm 소제목에 통합).
  - `42997290`(whippet CT CVC/Ao, 후향적 n=68) → `cardiac-imaging` (소제목 신설).
  - `42991619`(개·고양이 CNN/LSTM 체계적 검토, 57편) → `ai-imaging` (소제목 신설).
- 갱신된 주제: `musculoskeletal-imaging` 15→16, `cardiac-imaging` 18→20, `ai-imaging` 7→8. 신설 주제 없음.
- 참고: PubMed 원자료의 DOI가 논문과 맞지 않는 `42997290`, `42991619`는 논문 페이지의 `doi`를 `""`로 두었음(원자료는 수정하지 않음).

## 2026-11-02 점검
- 논문 101편·주제 16편 점검. 링크, 양방향 연결, overview 논문 수, 통제 어휘, tags 모두 이상 없음.
- 수정: `sedation-restraint-imaging` 종합 첫 문장에 근거 표기 추가, 남은 질문 목록의 빈 줄 제거.
- 제안(`lint-report.md`): 64CuCl2 논문의 핵의학 주제 추가 연결, `ai-assisted-radiograph-interpretation`의 빈 `species`, 소규모 주제 관찰, DOI 공란 논문.

## 2026-11-02 수집 (3차)
- `data/raw_papers.json`이 신규 4편으로 교체되어 재실행. 3편 처리, 1편 건너뜀. `raw/pdf/`에 PDF가 없어 워크플로우 B(전문 반영) 해당 사항 없음.
- 건너뜀 (`data/skipped.json`에 기록): `42947099`(Syrian hamster VHS, 대상 종 아님).
- 신규 논문 페이지 3편 생성 및 주제 통합:
  - `42955828`(건강한 개·고양이 VFSS 종간 비교, 전향적 n=25) → `abdominal-imaging` (소제목 신설).
  - `42955826`(개 intraspinal Spirocerca lupi 증례) → `spinal-imaging` (소제목 신설).
  - `42932827`(개 SNA 합병 pneumocephalus 증례) → `head-neck-imaging` (소제목 신설).
- 갱신된 주제: `abdominal-imaging` 8→9, `spinal-imaging` 7→8, `head-neck-imaging` 5→6. 신설 주제 없음.
- 참고: PubMed 원자료의 DOI가 논문과 맞지 않는 값인 3편은 논문 페이지의 `doi`를 `""`로 두었음(원자료는 수정하지 않음).

## 2026-11-02 수집 (2차)
- `data/raw_papers.json`이 신규 10편으로 교체되어 재실행. 4편 처리, 6편 건너뜀. `raw/pdf/`에 PDF가 없어 워크플로우 B(전문 반영) 해당 사항 없음.
- 건너뜀 (모두 `data/skipped.json`에 기록): `42959708`(gelatin foam 치주 치료, CR·CBCT는 부수적 — 애매하여 제외), `42948621`(LISTEN 청진 연구, echo는 기준 진단용 — 애매하여 제외), `42948389`(mealworm 식이 FRE 증례), `42948017`(ESP block 사체 연구, 초음파·CT는 기법 도구 — 애매하여 제외), `42948705`(canine brain bank), `42936481`(고양이 장 협착 증례, 구체적 영상 소견 없음 — 애매하여 제외).
- 신규 논문 페이지 4편 생성 및 주제 통합:
  - `42939169`(heartworm 개 VRHi, 대조군 포함 진단 연구 n=54) → `cardiac-imaging`.
  - `42952495`(ITP 개 subdural hemorrhage MRI 증례) → `neuro-imaging`.
  - `42939121`(고양이 lymphovenous communication CT, 증례군 n=3) → `vascular-imaging`.
  - `42944152`(discospondylitis 추적 CT, 후향적 n=32) → `spinal-imaging`.
- 갱신된 주제: `cardiac-imaging` 17→18, `neuro-imaging` 13→14, `vascular-imaging` 3→4, `spinal-imaging` 6→7. 신설 주제 없음.
- 참고: PubMed 원자료의 DOI가 논문과 맞지 않는 값인 4편은 논문 페이지의 `doi`를 `""`로 두었음(원자료는 수정하지 않음).

## 2026-11-02 수집
- `data/raw_papers.json` 10편 모두 처리, 0편 건너뜀. `raw/pdf/`에 PDF가 없어 워크플로우 B(전문 반영) 해당 사항 없음.
- 신규 논문 페이지 10편 생성 및 주제 통합:
  - `42963938`(토끼 isoflurane 마취 후 barium 위장관 통과, 실험 n=5) → `sedation-restraint-imaging` + `abdominal-imaging`.
  - `42928047`(개 CTR 삽입 후 UBM, 전향적 n=23 eyes) → `head-neck-imaging`.
  - `42950426`(TPLO monocortical screw 방사선 추적, 후향적 n=117), `42934855`(고양이 Exvet ESF, 후향적 n=35; 영상이 부수적이나 애매하여 포함) → `musculoskeletal-imaging`.
  - `42934851`(고양이 head trauma plain vs contrast CT, 후향적 n=41), `42939195`(Jindo dog 총상 PMCT 증례) → `trauma-forensic-imaging`.
  - `42939247`(고양이 IAT 연령 연관 MRI, 후향적 n=112) → `neuro-imaging`.
  - `42960181`(개 sepsis FDG PET/CT 증례), `42951719`(개·고양이 핵의학 evidence map 종설) → `nuclear-medicine-imaging`.
  - `42964095`(개 AGASACA PET/CT 증례) → `nuclear-medicine-imaging` + `oncologic-imaging`.
- 주제 신설: `nuclear-medicine-imaging`(핵의학 영상). 사유: PET/CT 증례 2편과 핵의학 종설 1편이 한 번에 들어왔고(기존 64CuCl2 PET/CT 논문까지 계속 나오는 영역), 기존 주제 어디에도 맞지 않음. `CLAUDE.md` 주제 표에 행 추가.
- `overview.md` 논문 수 갱신: `abdominal-imaging` 7→8, `musculoskeletal-imaging` 13→15, `neuro-imaging` 12→13, `sedation-restraint-imaging` 3→4, `trauma-forensic-imaging` 3→5, `head-neck-imaging` 4→5, `oncologic-imaging` 3→4, `nuclear-medicine-imaging` 신설 3편.
- 참고: PubMed 원자료의 DOI가 논문과 맞지 않는 값인 3편(`42939247`, `42964095`, `42939195`)은 논문 페이지의 `doi`를 `""`로 두었음(원자료는 수정하지 않음). `42960181`은 원자료에 DOI 없음.

## 2026-10-26 수집 (2차)
- `data/raw_papers.json`이 신규 6편으로 교체되어 재실행. 2편 처리, 4편 건너뜀. `raw/pdf/` 폴더가 없어 워크플로우 B(전문 반영) 해당 사항 없음.
- 건너뜀 (모두 `data/skipped.json`에 기록): `42914770`(QLB vs IP bupivacaine 진통제 소비량, 초음파는 차단 유도용), `42918707`(MMVD·MD 판막 조직병리/IHC, 영상 평가 없음), `42921832`(빈혈 고양이 murmur·gallop 청진 연구, echo는 부수적 — 애매하여 제외), `42907999`(CAP+PBM 창상 치유, 초음파는 여러 지표 중 하나 — 애매하여 제외).
- 신규 논문 2편 페이지 생성 및 주제 통합:
  - `42925847`(개 마취 후 lung ultrasound, 전향적 n=44) → `thoracic-imaging` (소제목 신설).
  - `42894990`(개 mammary tumor Doppler·SWE, 전향적 n=64) → `oncologic-imaging` (소제목 신설).
- `overview.md` 논문 수 갱신: `thoracic-imaging` 2→3편, `oncologic-imaging` 2→3편.
- 참고: `42921832`(JVIM)와 `42907999`(BMC Vet Res)의 PubMed 원자료 DOI가 저널과 맞지 않는 값이나 두 편 모두 건너뜀.

## 2026-10-26 수집
- `data/raw_papers.json` 10편 중 4편 처리, 6편 건너뜀. `raw/pdf/` 폴더가 없어 워크플로우 B(전문 반영) 해당 사항 없음.
- 건너뜀 (모두 `data/skipped.json`에 기록): `42926012`(개 OA collagen hydrolysate 식이 RCT, 방사선은 선별용), `42912822`(개 대퇴골 nanoindentation·FEA 방법론), `42908145`(개 endodontic 레이저 증례, 방사선은 추적용), `42921406`(MUO vs glioma 임상 변수 분석, MRI 소견 자체는 분석 대상 아님 — 애매하여 제외), `42908898`(Korean raccoon dog 심기형 증례, 대상 종 아님), `42904074`(개 HCC 다학제 치료·AFP 증례, 영상은 부수적).
- 신규 논문 4편 페이지 생성 및 주제 통합:
  - `42897728`(개·고양이 안와·안구내 병변 CEUS, 후향적 n=30) → `head-neck-imaging` (소제목 신설).
  - `42921401`(고양이 pituitary apoplexy 3예, hypophysectomy) → `endocrine-imaging` (소제목 신설).
  - `42914951`(고양이 LVWT contrast-enhanced echocardiography, 전향적 n=50) → `cardiac-imaging` (소제목 신설).
  - `42903056`(TPLO 후 mRUST 연령 비교·LLM 채점, 후향적 n=100) → `musculoskeletal-imaging` + `ai-imaging`.
- `overview.md` 논문 수 갱신: `head-neck-imaging` 3→4편, `endocrine-imaging` 2→3편, `cardiac-imaging` 16→17편, `musculoskeletal-imaging` 12→13편, `ai-imaging` 6→7편.
- 참고: `42897728`(Veterinary ophthalmology), `42921401`(Frontiers, 도서 챕터 형식)의 PubMed 원자료 DOI가 저널과 맞지 않는 값이라 원자료 그대로 기재함 — 확인 필요. `42921401`의 study_type은 3예 증례군으로 판단.

## 2026-10-19 수집
- `data/raw_papers.json` 10편 중 4편 처리, 6편 건너뜀. `raw/pdf/` 폴더가 없어 워크플로우 B(전문 반영) 해당 사항 없음.
- 건너뜀 (모두 `data/skipped.json`에 기록): `42893846`(doxorubicin 심독성 종설, echo는 부수적), `42878630`(고양이 급성 CHF pimobendan, 방사선은 반응 지표), `42890363`(랫드 골절 모델), `42889477`(고양이 갑상선기능항진증 RAIT 역학), `42877635`(간 보호제 pilot, 초음파 부수적), `42877521`(사람 질환용 토끼 간 pseudotumor 모델).
- 신규 논문 4편 페이지 생성 및 주제 통합:
  - `42876319`(고양이 mammary carcinoma 64CuCl2 PET/CT, n=8) → `oncologic-imaging` (소제목 신설).
  - `42883089`(소동물 image-guided surgery XR 종설) → `imaging-technique-safety` (소제목 신설).
  - `42873828`(고양이 idiopathic facial neuropathy MRI, n=13) → `neuro-imaging`.
  - `42877668`(CKCS Chiari-like malformation·syringomyelia VP shunt 증례) → `neuro-imaging` + `spinal-imaging`.
- `overview.md` 논문 수 갱신: `neuro-imaging` 10→12편, `imaging-technique-safety` 6→7편, `spinal-imaging` 5→6편, `oncologic-imaging` 1→2편.
- 참고: `42873828`(JVIM)과 `42877668`(Frontiers)의 PubMed 원자료 DOI가 저널과 맞지 않는 값(각각 NEJM 형식, Cureus 형식)이라 원자료 그대로 기재함 — 확인 필요.

## 2026-10-14 수집 (2차)
- `data/raw_papers.json`이 신규 6편으로 교체되어 재실행. 4편 처리, 2편 건너뜀. `raw/pdf/` 폴더 자체가 없어 워크플로우 B(전문 반영) 해당 사항 없음.
- 건너뜀 (모두 `data/skipped.json`에 기록):
  - `42840741`(개 occipital condyle fracture, CNC-milled titanium implant 수술) — MRI·CT는 골절 진단·implant 위치 확인에만 부수적 사용, 저자가 기여점이 implant 설계·가공 workflow임을 직접 명시.
  - `42840619`(토끼 재발성 inguinal hernia, fascia lata autograft 재건) — CT·ultrasonography는 진단·재발 확인에만 부수적 사용, 핵심은 수술 재건 기법.
- 신규 논문 4편 페이지 생성 및 주제 통합:
  - `42858358`(4개월령 개 primary hyperparathyroidism, CT·neck ultrasonography로 진단) → `endocrine-imaging` (신설 소제목).
  - `42855434`(개·고양이 pneumorrhachis 125예, IVDD와 가장 흔히 동반) → `spinal-imaging` (신설 소제목).
  - `42858360`(Doberman stage B1 DCM에서 GLS가 subclinical systolic dysfunction 포착) → `cardiac-imaging`.
  - `42842764`(고양이 aortic dissection, echocardiography로 진단 후 지연성 bacterial endarteritis로 사망) → `cardiac-imaging`.
- `overview.md` 주제 목록·논문 수를 갱신: `cardiac-imaging` 14→16편, `spinal-imaging` 4→5편, `endocrine-imaging` 1→2편.

## 2026-10-14 수집
- `data/raw_papers.json`의 논문 10편 중 8편 처리, 2편 건너뜀. `raw/pdf/` 폴더 자체가 없어 워크플로우 B(전문 반영) 해당 사항 없음.
- 건너뜀 (모두 `data/skipped.json`에 기록):
  - `42838284`(고양이 Cat Stress Score·hair cortisol과 subclinical HCM 연관성) — echocardiography는 HCM 분류 기준으로만 부수적 사용, 핵심은 스트레스 지표와 HCM 연관성.
  - `42846592`(암컷 개 uterine tube adenoma 조직병리 증례) — ultrasonography·CT는 종괴 발견에만 부수적 사용, 핵심은 조직병리·면역조직화학 확진.
- 신규 논문 8편 페이지 생성 및 주제 통합:
  - `42853250`(brachycephalic 개 68마리 CBCT 기반 상악 canine·PM4·M1 root surface area 비율, PM4+M1 결합 anchorage 지지) → `head-neck-imaging` (치아·근관 소제목에 신설 소제목 추가).
  - `42849778`(BIPS contrast radiography에서 enema가 gastric emptying을 지연, 필수 전처치 아님) → `abdominal-imaging` (위장관 통과시간 소제목 신설).
  - `42849777`(hyperthyroid 고양이에서 left atrial dysfunction이 subclinical·CHF 구분의 가장 강력한 echocardiography 지표) → `cardiac-imaging`.
  - `42843445`(doxorubicin 투여 개에서 MAPSE·TAPSE·TMAD로 확인된 subclinical 양심실 수축기능 저하) → `cardiac-imaging`.
  - `42838285`(orthopedic radiography 진정에서 SC medetomidine-vatinoxan-butorphanol vs IM 비교, vatinoxan 혈류 보호 효과 SC에서도 유지) → `sedation-restraint-imaging`.
  - `42869270`(NFC urethral bulking agent 시술 후 MRI·vaginourethrography 추적, implant flattening이 재발과 관련 가능) → `urogenital-imaging`.
  - `42866543`(개 prostatic carcinoma PAE 후 900일 CT·US 추적, ischemic·cavitary remodeling 확인) → `urogenital-imaging` + `vascular-imaging` (2개 주제).
  - `42857113`(CT로 진단한 개 asymmetric bilateral uterine horn torsion, bilateral whirl sign 첫 보고) → `urogenital-imaging`.
- `overview.md` 주제 목록·논문 수를 갱신: `abdominal-imaging` 6→7편, `cardiac-imaging` 12→14편, `sedation-restraint-imaging` 2→3편, `urogenital-imaging` 4→7편, `vascular-imaging` 2→3편, `head-neck-imaging` 2→3편. 더불어 중복 기재되어 있던 `endocrine-imaging` 항목(2줄)을 1줄로 정리.

## 2026-10-07 점검
- 논문 페이지 62편·주제 페이지 15편 전체의 링크 정합성(논문↔주제 양방향), 메타데이터 통제 어휘, overview.md 주제 목록·논문 수, 주제 종합 문단의 근거 표기·상충 근거 표시 여부를 점검.
- 기계적 오류 1건 수정: overview.md "주요 주제" 목록에서 빠져 있던 `[[topics/endocrine-imaging]]` (논문 1편) 항목을 추가.
- 끊어진 링크·한쪽만 걸린 링크·통제 어휘 위반·근거 표기 누락은 발견되지 않음.
- 판단 필요 사항은 구조 변경 없이 제안으로만 `obsidian_notes/lint-report.md`에 남김: 논문 1편뿐인 `endocrine-imaging`·`oncologic-imaging`은 계통 교차형 주제라 병합하지 않고 추이를 지켜보자는 관찰 메모.
- `data/papers.json`, `data/topics.json`, `website/`, `raw/`는 변경하지 않음.

## 2026-10-06 수집 (2)
- `data/raw_papers.json`의 논문 7편 중 4편 처리, 3편 건너뜀. `raw/pdf/` 폴더 자체가 없어 워크플로우 B(전문 반영) 해당 사항 없음.
- 건너뜀 (모두 `data/skipped.json`에 기록):
  - `42828555`(고양이 nasal phaeohyphomycosis, *Cladophialophora boppii*) — CT·rhinoscopy는 병변 확인 도구로만 부수적 사용, 핵심은 신종 진균 동정·치료 경과.
  - `42823068`(어린 개의 presumptive propriospinal myoclonus 표현형, n=27) — MRI는 구조적 원인 배제(대부분 정상)에만 사용, 핵심은 myoclonus 임상 표현형.
  - `42815455`(Golden Retriever의 Marfan-like syndrome) — 방사선은 임상 소견 확인에만 부수적 언급, 핵심은 WGS 기반 FBN1 유전자 변이 진단.
- 신규 논문 4편 페이지 생성 및 주제 통합:
  - `42807202`(발치 치아 micro-CT 기반 machine-driven vs manual Ni-Ti instrumentation 비교, CBCT radiolucent zone은 artifact로 확인) → `head-neck-imaging` (치아·근관 소제목 신설).
  - `42825365`(개 peri-anesthetic global brain ischemia 의증 1예, conventional MRI 애매했으나 ASL·DSC·TOF MRA·DTI가 진단 뒷받침) → `neuro-imaging`.
  - `42820725`(고양이 LVWT 측정 시 endocardial border 조합에 따라 최대 1.2mm 차이, HCM 분류에 영향 가능) → `cardiac-imaging`.
  - `42807023`(개 color-flow Doppler로 PAPVD 발견 증례) → `cardiac-imaging`.
- `overview.md` 주제 목록·논문 수를 갱신: `head-neck-imaging` 1→2편, `neuro-imaging` 9→10편, `cardiac-imaging` 10→12편.

## 2026-10-06 수집
- `data/raw_papers.json`의 논문 10편 중 8편 처리, 2편 건너뜀. `raw/pdf/`에 PDF가 없어 워크플로우 B(전문 반영) 해당 사항 없음.
- 건너뜀 (모두 `data/skipped.json`에 기록):
  - `42826746`(고양이 척추 fracture/luxation 수술 후 8주 내 보행 회복) — 방사선은 손상 위치·안정성 확인용으로만 부수적 사용, 핵심은 수술적 안정화와 신경학적 회복 결과.
  - `42807956`(Doberman DCM에서 Vcheck NT-proBNP·cTnI point-of-care 진단성능) — 혈액 biomarker 면역측정 연구이며 echocardiography는 질병 단계 분류에만 부수적으로 사용.
- 신규 논문 8편 페이지 생성 및 주제 통합:
  - `42813384`(개 brain MRI에서 deep learning-based reconstruction이 SNR·CNR·lesion conspicuity 향상, motion artifact는 미개선) → `neuro-imaging` + `ai-imaging` (2개 주제).
  - `42833390`(DLSS 개에서 foraminal stenosis·L7 nerve root 비후가 임상 증상과 유의하게 연관) → `spinal-imaging`.
  - `42827366`(Stage B1 HCM 고양이에서 2D-STE 기반 LA reservoir strain이 건강 대조군보다 유의하게 낮음) → `cardiac-imaging`.
  - `42826750`(수술로 확진된 개·고양이 penetrating thoracic trauma, CT가 방사선보다 많은 손상 확인) → `trauma-forensic-imaging`.
  - `42822806`(CKCS MMVD stage 간 흉부 방사선 geometric morphometric 심장 형태 차이) → `cardiac-imaging`.
  - `42815534`(CT perfusion의 T-peak·AF가 개 pheochromocytoma와 adrenocortical tumor 감별에 도움) → 신규 주제 `endocrine-imaging` 생성.
  - `42813598`(POCUS probe 위치·방향에 따라 흉막삼출 검출률 차이, Calgary PLUS 변형 기법 우수) → `imaging-technique-safety` + `thoracic-imaging` (2개 주제).
  - `42828236`(고양이 두개내 전이성 hemangiosarcoma 증례) → `neuro-imaging`.
- 신설 주제: `endocrine-imaging` (CLAUDE.md 기존 주제 체계 표에 있던 항목, 이번에 첫 논문 유입).
- `overview.md` 주제 목록·논문 수를 갱신: `neuro-imaging` 7→9편, `ai-imaging` 5→6편, `spinal-imaging` 3→4편, `cardiac-imaging` 8→10편, `trauma-forensic-imaging` 2→3편, `imaging-technique-safety` 5→6편, `thoracic-imaging` 1→2편, `endocrine-imaging` 신설 1편.

## 2026-09-30 수집 (2)
- `data/raw_papers.json`의 논문 6편 중 4편 처리, 2편 건너뜀.
- 건너뜀 (모두 `data/skipped.json`에 기록):
  - `42797913`(KLH 기반 다중요법을 받은 개 추정 urothelial carcinoma 2예 장기 추적) — CT·초음파는 치료 경과 추적 모니터링 지표로만 부수적 사용.
  - `42797899`(토끼 median sternotomy에서 초음파 유도 양측 TTP block) — 초음파는 신경차단 시행 보조 도구로만 사용.
- 신규 논문 4편 페이지 생성 및 주제 통합:
  - `42801331`(개 idiopathic cholesterol pericarditis, echocardiography·CT로 종양·감염 원인 배제 후 확진) → `cardiac-imaging`.
  - `42775486`(개 iliosacral lymph node 정상 CT 참고치, RECIST v1.1 적용 시 MinTD 권장) → 신규 주제 `oncologic-imaging` 생성.
  - `42797900`(건강한 Beagle의 작은 voxel SVS vs MVS proton MRS 비교, SVS가 촬영시간 단축) → `neuro-imaging`.
  - `42797884`(MRI 정상인 idiopathic epilepsy 고양이의 interictal 1H-MRS, 우측 temporal lobe NAA/tCr 저하) → `neuro-imaging`.
- 신설 주제: `oncologic-imaging` (CLAUDE.md 기존 주제 체계 표에 있던 항목, 이번에 첫 논문 유입).
- `raw/pdf/` 폴더 자체가 없어 워크플로우 B(전문 반영) 해당 사항 없음.
- `overview.md` 주제 목록·논문 수를 갱신: `cardiac-imaging` 7→8편, `neuro-imaging` 5→7편, `oncologic-imaging` 신설 1편.

## 2026-09-30 수집
- `data/raw_papers.json`의 논문 10편 중 6편 처리, 4편 건너뜀.
- 건너뜀 (모두 `data/skipped.json`에 기록):
  - `42797985`(개 응급 개복술 시 초음파 유도 국소마취 블록 비교) — 초음파는 신경차단 시행 보조 도구로만 사용.
  - `42797984`(고양이 척추 외상의 진단적 해부 소견과 치료·회복) — 방사선은 병변 국소화·수술 계획용으로만 부수적 사용, 핵심은 임플란트 선택과 수술 결과.
  - `42787157`(TPLO+ACS 병합요법의 개 CCLR 기능회복·OA 진행 억제) — 방사선 OA 등급은 여러 평가지표 중 하나로 부수적 사용.
  - `42791690`(개 전립선비대증 등급화 설문·웹 기반 증상지수 개발) — 초음파는 언급 수준, 핵심은 증상지수(ZSI) 개발.
- 신규 논문 6편 페이지 생성 및 주제 통합:
  - `42797990`(고양이 TMJ static vs kinematic MRI, dislocation 시 inclination angle 유의 변화) → 신규 주제 `head-neck-imaging` 생성.
  - `42798418`(routine clinical data+흉부 방사선 기반 gradient boosting으로 stage B2 MMVD 식별, AUC 0.922) → `ai-imaging` + `cardiac-imaging` (2개 주제).
  - `42791713`(강아지 ulna aneurysmal bone cyst, 임상 호전에도 방사선상 진행 후 재수술) → `musculoskeletal-imaging`.
  - `42791699`(CTA·echocardiography 기반 환자맞춤형 CFD로 개 pulmonic stenosis 폐동맥 혈류역학 분석) → `cardiac-imaging`.
  - `42781373`(고양이 cervical vertebral vascular hamartoma, 반복 영상·수술로 재성장 확인) → `spinal-imaging` + `vascular-imaging` (2개 주제).
  - `42791684`(개 acute prostatitis 35예 초음파 소견, abscess 71%에서 확인) → `urogenital-imaging`.
- 신설 주제: `head-neck-imaging` (CLAUDE.md 기존 주제 체계 표에 있던 항목, 이번에 첫 논문 유입).
- 이전 실행(2026-09-29)에서 페이지만 생성되고 미커밋 상태였던 4편(`42803120`, `42786736`, `42770669`, `42772030`)은 주제 페이지 통합·역링크가 이미 완료되어 있어 추가 작업 없음.
- `raw/pdf/` 폴더 자체가 없어 워크플로우 B(전문 반영) 해당 사항 없음.
- `overview.md` 주제 목록·논문 수를 갱신: `musculoskeletal-imaging` 11→12편, `cardiac-imaging` 5→7편, `ai-imaging` 4→5편, `spinal-imaging` 2→3편, `urogenital-imaging` 3→4편, `vascular-imaging` 1→2편, `head-neck-imaging` 신설 1편.

## 2026-09-29 수집
- `data/raw_papers.json`의 논문 10편 중 4편 처리, 6편 건너뜀.
- 건너뜀 (모두 `data/skipped.json`에 기록):
  - `42806563`(고양이 AS-OCT Descemet's membrane detachment 증례) — 안과 OCT 영상, modality(OCT)·주제 체계(안과) 모두 범위 밖.
  - `42804870`(개·고양이 비수술적 남성 피임 전략 종설) — 영상의학과 무관.
  - `42800182`(aglepristone 자궁축농증 치료 다기관 임상연구) — 경복부 초음파는 치료반응 모니터링 지표로만 부수적 사용.
  - `42779179`(고양이 undenatured type II collagen 보충제의 기동성 개선 RCT) — 방사선검사는 DJD 진단 확인용으로만 부수적 사용.
  - `42798028`(개 hemilaminectomy 시 ESP vs RM block 진통 요구량 비교) — 초음파는 신경차단 시행 보조 도구로만 사용.
  - `42791785`(Vitcone vs Vi 잠금판 시스템 요골·척골 골절 고정 비교) — 방사선 유합평가는 여러 평가지표 중 하나로 부수적 사용.
- 신규 논문 4편 페이지 생성 및 주제 통합:
  - `42803120`(고양이 200마리 중 99.5%에서 left ventricular band 확인) → `cardiac-imaging`.
  - `42786736`(고양이 meningioma 4예의 pseudocystic fluid accumulation, microcystic형 첫 보고) → `neuro-imaging`.
  - `42770669`(CVC 침범 HCC 개 2마리, staged CVC occlusion 후 en bloc hepatectomy) → 신규 주제 `vascular-imaging` 생성 + `abdominal-imaging` (2개 주제).
  - `42772030`(건강한 고양이 고환 2D-SWE 기준값) → `urogenital-imaging`.
- 신설 주제: `vascular-imaging` (CLAUDE.md 기존 주제 체계 표에 있던 항목, 이번에 첫 논문 유입).
- `raw/pdf/` 폴더 자체가 없어 워크플로우 B(전문 반영) 해당 사항 없음.
- `overview.md` 주제 목록·논문 수를 갱신: `abdominal-imaging` 5→6편, `cardiac-imaging` 4→5편, `neuro-imaging` 4→5편, `urogenital-imaging` 2→3편, `vascular-imaging` 신설 1편.

## 2026-09-22 수집 (2)
- `data/raw_papers.json`의 논문 9편 중 8편 처리, 1편 건너뜀.
- 건너뜀: `42738489`(사쿠비트릴/발사르탄+hydrochlorothiazide로 고양이 refractory cardiogenic pleural effusion 장기 조절 증례) — echocardiography는 기저 심장병 서술에만 부수적으로 사용되고 연구 핵심은 약물 치료 경과라 제외, `data/skipped.json`에 기록.
- 신규 논문 8편 페이지 생성 및 주제 통합:
  - `42757221`(외상 의심 vaginal atresia에 의한 hydrocolpos, CT·vaginoscopy·retrograde cystography로 진단) → `urogenital-imaging`.
  - `42738496`(조영 CT 후 순차적 지연영상에서 중증 조영제 과민반응 진행) → `imaging-technique-safety`.
  - `42725102`(흉수 압박성 낭성 병변이 염증성 meningoproliferative disorder로 확인된 첫 증례) → 신규 주제 `spinal-imaging` 생성.
  - `42722611`(mitral-to-aortic VTI ratio로 개 MMVD의 MR 중증도 평가) → `cardiac-imaging`.
  - `42760156`(개 MMVD 1108마리의 mitral valve leaflet 형태학적 분류와 stage 연관성) → `cardiac-imaging`.
  - `42710340`(토끼 propofol 단독 vs propofol+dextroketamine 유도의 심초음파·혈압 효과) → `cardiac-imaging` + `sedation-restraint-imaging` (2개 주제).
  - `42724435`(FISS 유사 sarcoma의 perineural spread를 통한 척수 침범 첫 증례) → `spinal-imaging`.
  - `42765741`(고양이 EEG-fMRI로 epileptogenic zone 국소화 방법론 pilot study) → `neuro-imaging`.
- 신설 주제: `spinal-imaging` (CLAUDE.md 기존 주제 체계 표에 있던 항목, 이번에 첫 논문 유입).
- `raw/pdf/` 폴더 자체가 없어 워크플로우 B(전문 반영) 해당 사항 없음.
- `overview.md` 주제 목록·논문 수를 갱신: `cardiac-imaging` 1→4편, `imaging-technique-safety` 4→5편, `neuro-imaging` 3→4편, `urogenital-imaging` 1→2편, `sedation-restraint-imaging` 1→2편, `spinal-imaging` 신설 2편.

## 2026-09-22 수집
- 논문 10편 처리, 건너뜀 0편.
- `data/raw_papers.json`의 10편 중 5편(42705596, 42710191, 42746025, 42759150, 42761083)은 이미 논문 페이지가 있었으나 `topics` 프론트매터의 주제 페이지 통합·역링크가 빠져 있어 마무리함:
  - `ai-imaging`에 42705596(CT-FEA-ML 골절 하중 예측)·42746025(canine glioma radiomics) 통합 — "영상 기반 정량 예측 모델" 소제목 신설.
  - `imaging-technique-safety`에 42761083(elbow CT 체위 비교) 통합 — "환자 체위와 영상 품질" 소제목 신설.
  - 신규 주제 페이지 2개 생성(첫 논문 프론트매터에는 있었으나 파일이 없었음): `thoracic-imaging`(42710191), `urogenital-imaging`(42759150).
- 신규 논문 5편 페이지 생성 및 주제 통합:
  - `42750099`(동맥혈 채혈법에 따른 흉부 CT atelectasis 차이) → `imaging-technique-safety`.
  - `42735743`(성장기 소형견 심초음파 allometric 참고치) → 신규 주제 `cardiac-imaging` 생성.
  - `42738595`(대규모 동물 방임 현장 forensic MNI 감정, postmortem radiography 포함) → `trauma-forensic-imaging`.
  - `42767266`(고양이 Zurich Mini cementless THR, 방사선 추적 결과) → `musculoskeletal-imaging`.
  - `42765932`(3D 프린팅 hepatic artery 팬텀 CT bolus tracking 훈련) → `imaging-technique-safety`.
- 신설 주제: `cardiac-imaging`, `thoracic-imaging`, `urogenital-imaging` (모두 CLAUDE.md 기존 주제 체계 표에 있던 항목).
- `raw/pdf/`에 PDF 없어 워크플로우 B(전문 반영) 해당 사항 없음.
- `overview.md` 주제 목록·논문 수를 실제 상태(주제 10개, 총 33개 논문-주제 연결)에 맞춰 전면 갱신.

## 2026-09-21 v2 전환
- 위키 전체를 v1 형식에서 CLAUDE.md v2 스키마로 전환. 기존 요약 내용은 보존하고 형식·구조만 변경.
- 논문 페이지 5편 전체를 `{year}-{pmid}-{short-slug}.md` 파일명으로 재생성하고, `raw/pubmed/{pmid}.json`을 참고해 메타데이터(species, modality, system, study_type, sample_size 등 통제 어휘)를 채움. 본문 속 `#태그` 줄 삭제, "연구 설계와 한계" 섹션 신설.
  - `2026-42522404-ssde-canine-abdominal-ct` (SSDE 개 abdominal CT 선량 추정): `raw/pubmed/42522404.json`에 원문 초록 전체가 확보되어 있어, 기존에 "초록이 잘렸다"고 기록했던 국문/영문 요약과 임상 시사점을 전체 초록 기준 수치(R²=0.94, CTDIvol 50% 과소평가, SSDE 75th percentile 21 mGy 등)로 보강함.
- 주제 페이지를 v2 주제 체계로 재편 및 근거 표기(저자·연도, 연구 유형, n) 추가:
  - `ai-veterinary-imaging` → `ai-imaging`
  - `ct-dose-estimation` → `imaging-technique-safety` (### CT 방사선 선량 추정 소제목)
  - `conscious-imaging-restraint` → `sedation-restraint-imaging` (### 토끼 CT의 물리적 보정 소제목)
  - `forensic-imaging` → `trauma-forensic-imaging`
  - 각 주제 페이지에 "남은 질문" 섹션 신설.
- `overview.md`를 v2 형식(주요 주제 + 논문 수, 질의 기록)으로 재작성. 과거 "최근 업데이트" 이력은 이 log.md로 이관.
- `data/papers.json`, `data/topics.json`, `website/`, `raw/`는 변경하지 않음 (빌드 스크립트가 자동 생성).

## 2026-09-13 수집
- 논문 4편 처리. 신규 주제 3개 생성 — 의식 하 영상검사 보정 기법(토끼 CT 번니 부리토), CT 방사선 선량 추정(개 복부 CT SSDE), 수의영상의학 AI 활용(서지계량 분석 + 임상 모범사례, 2편 통합).

## 2026-09-13 점검
- 순수 영상의학 주제가 아닌 topic(자궁축농증 수술 예후, 항생제 내성, 방광 이행상피암 스크리닝, 면역관문억제제 항암치료, 전기화학요법)과 관련 논문 페이지, `data/papers.json` 항목을 정리. 법수의학 영상진단(forensic-imaging)만 유지.

## 2026-09-13 수집
- 논문 7편 처리. 신규 주제 6개 생성 — 법수의학 영상진단, 자궁축농증 수술 예후, 항생제 내성, 방광 이행상피암 스크리닝, 면역관문억제제 항암치료, 전기화학요법(2편 통합).
