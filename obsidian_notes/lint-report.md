# 점검 보고서 — 2026-12-07

## 점검 범위
논문 페이지 158편, 주제 페이지 16편, overview.md, log.md, `data/skipped.json`(읽기만).
(Python 스크립트와 셸 반복문이 승인되지 않아 Grep 정규식 집계와 개별 열람으로 점검함. `data/papers.json`, `data/topics.json`, `website/`, `raw/`는 읽기 외에 건드리지 않음.)

## 바로 고친 것
- 없음. 기계적으로 고칠 문제가 발견되지 않았음.

## 점검 결과 — 이상 없음
- **메타데이터**: 158편 모두 필수 필드 14종(pmid·title·journal·authors·doi·url·topics·tags와 관련 주제 줄, 5개 섹션 제목 포함)이 형식대로 있음. `starred`·`evidence_basis`·`added_on`·`year`·`sample_size` 형식 정상. species·modality·system·study_type 값 전부 통제 어휘 안.
- **tags**: 이번 수집분 13편은 species+modality+system 합집합과 일치함을 개별 확인. 이전 점검(11-02)에서 확인한 기존 편과 11-02~11-30 수집분은 전수 재확인하지 못함.
- **양방향 연결**: 주제별 frontmatter `topics` 집계(합계 177건 = 158편 + 2주제 논문 19편)와 "관련 논문" 항목 수(177)가 일치하고, 16개 주제 모두 개수가 같음. 주제 페이지의 관련 논문 링크 대상은 모두 실제 논문 파일명과 일치함(끊어진 링크 없음). 신규 13편은 논문→주제, 주제→논문 링크 모두 확인.
- **overview.md**: 16개 주제의 논문 수가 실제와 일치(abdominal 13, musculoskeletal 21, cardiac 37, neuro 18, technique 8, AI 9, trauma 5, spinal 14, urogenital 10, sedation 4, thoracic 8, vascular 6, head-neck 9, oncologic 7, nuclear 4, endocrine 4 = 177).
- **주제 페이지 구조**: 16개 모두 `updated`와 "현재까지의 종합"·"남은 질문"·"관련 논문" 섹션이 있음. 본문 문장 중 `[[papers/...]]` 근거 표기가 없는 줄은 없음(제목·메타데이터 제외).
- **log.md**: 최신순 유지. `data/skipped.json`은 104건이며, 이번 수집 13편의 pmid는 건너뜀 목록에 없음(논문 페이지와 중복 없음).

## 한계
- 문장 단위의 의미 점검(미표시 상충 등)은 전수하지 못함. 근거 표기 유무만 패턴으로 확인함.
- `skipped.json` 항목의 키 형식(`pmid/title/reason/date`)은 전수 검증하지 못함(건수만 확인).
- 이전 점검(11-02) 이후 추가된 논문 중 이번 수집분 13편 외에는 tags 일치를 개별 확인하지 않음.

## 판단이 필요해 제안으로 남기는 것 (직접 바꾸지 않음)
1. **`2026-42876319-64cucl2-pet-ct-feline-mammary-carcinoma`를 `nuclear-medicine-imaging`에도 연결할지** (11-02 제안 유지). modality에 `nuclear-medicine`이 있으나 `topics`는 `oncologic-imaging` 하나뿐. 추가하면 핵의학 주제가 4→5편이 되고 64CuCl2 근거가 한곳에서 보임.
2. **`2026-42150942-ai-assisted-radiograph-interpretation`의 `species: []`** (11-02 제안 유지). 종 특정이 없는 종설이라 빈 값은 허용되나 웹사이트 종 필터에서 빠질 수 있음. 초록 확인 후 `dog`/`cat` 기입 여부 결정 필요.
3. **`2027-43109571-rt-planning-tracheostomy-cat-laryngotracheal`의 연도 2027.** PubMed 원자료의 `year`가 "2027"이라 파일명과 `year`를 그대로 따랐음(수집 기록 참고). 오늘(2026-12-07)보다 미래라 PubMed 쪽 입력 오류 또는 ahead-of-print 표기일 수 있음. 정정되면 파일명(`2026-...`)과 링크 변경이 필요하므로 사용자 확인 후 처리 권장.
4. **cardiac-imaging 소제목 정리.** 37편으로 가장 크고 MMVD, feline cardiomyopathy, heartworm, congenital 등 `###` 소제목이 계속 늘고 있음. 읽기 부담이 커지면 소제목 재배열(예: 후천성 판막질환 / 심근질환 / 선천성 / 기생충·중재)을 검토할 만함. 페이지 분할은 CLAUDE.md 주제 체계상 권하지 않음.
5. **"(아직 없음)" 자리표시자.** abdominal, musculoskeletal, neuro의 "## 상충되는 근거"에 적혀 있음. 스키마는 "있을 때만"이라 제목째 지워도 되나 의도된 표기일 수 있어 그대로 둠.
6. **논문 4~5편 주제**(endocrine, nuclear-medicine, sedation-restraint 각 4편, trauma 5편)는 모두 표의 공식 주제이고 범위가 겹치지 않아 병합하지 않음. 추이만 관찰 권장.
7. **DOI 공란 논문 41편.** PubMed 원자료의 DOI가 논문과 맞지 않아 `doi: ""`로 둔 경우가 많음. raw/는 수정 불가이므로 필요하면 사용자가 원문에서 확인해 채워야 함.
