**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 데이터 사이언티스트를 위한 베이지안 통계학 — 연구실 해설

![박사, 조수(하루), 초파리 연구원, 주판봇이 밝은 연구실에서 개념 지도를 가리키는 시리즈 표지](assets/og_series.jpg)

> 처음 믿음에서 출발해, 증거가 올 때마다 고쳐 가는 법을 숫자로 배울 수 있을까?

강의 원고 「데이터 사이언티스트를 위한 베이지안 통계학」 1~13회차를 **비전공 독자용 연구실 해설 페이지**로 다시 만든 시리즈입니다. 박사 · 조수(하루) · 초파리 연구원 · 주판봇이 진행하고, 대결에서는 인턴 시아·모아가 심판을, 아직 공개되지 않은 식구 X1·X2·X3가 방청석을 맡습니다(모든 쪽의 "연구실 식구" 소개에 아홉 식구가 나오며, X1~X3는 🔒 버튼을 눌러야 보입니다).   모든 실험을 브라우저에서 직접 돌려 볼 수 있습니다.

- **바로 보기:** https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html) |
<!-- /i18n:langtable -->

## 건물 보기 — P&E 글로벌 본사 타워 (3D)

회차 쪽의 맨 첫 화면은 가상의 다국적 기업 **P&E 글로벌(Prior & Evidence Global)** 서울 본사 타워입니다. 회차 하나가 부서 하나, 부서 하나가 한 층입니다.

- **목차(index):** 첫 화면은 베이지안 통계 해설입니다(사전확률 × 우도 → 사후확률, 직접 해 보는 믿음 고치기 실험, 빈도주의와의 비교, 회차별 목차 카드). 건물은 머리말 썸네일 모자이크의 **건물** 칸과 「건물로 둘러보기」 썸네일 카드로 연결됩니다.
- **건물 보기([tower.html](tower.html), 로비):** 건물 전체를 3D로 보여 줍니다. 층을 누르면 부서 안내 카드가 열리고, 오른쪽 **층별 안내판**(엘리베이터 안내판)과 세계 지사 시각(서울·런던·뉴욕·싱가포르)으로 바로 올라갈 수 있어요.
- **회차 쪽:** 건물에서 그 층이 빛난 뒤 밖으로 꺼내져 **층 평면**이 됩니다. 방이 곧 그 쪽의 칸이에요(안내 데스크=3줄 요약, 회의실 ①②③=칸, 상황실=대시보드, 대결 홀, 정리 데스크, 자료실). 걷는 사람이 둘러보는 순서를 따라 움직이고, 방을 누르면 그 칸으로 내려갑니다. 아래쪽 엘리베이터 버튼으로 위·아래층(앞·뒤 회차)과 로비(목차)로 옮겨 가요.

| 층 | 부서 (협업 지사) | 쪽 |
|---|---|---|
| R | 옥상 전망대 | 기말 요약정리 및 퀴즈 |
| 13F | 경영전략실 · 이사회 (서울 본사) | 13 종합 프로젝트 |
| 12F | 글로벌 매장운영본부 (두바이) | 12 계층적 베이지안 |
| 11F | 미디어·비전 AI랩 (파리) | 11 컴퓨터 비전 |
| 10F | 글로벌 VOC센터 (도쿄) | 10 자연어 처리 |
| 9F | 고객경험 인과분석실 (토론토) | 09 베이지안 네트워크 |
| 8F | 공급망·전략기획실 (로테르담) | 08 몬테카를로 |
| 7M | 중간 점검 라운지 | 중간 요약정리 및 퀴즈 |
| 7F | 고객여정·CRM센터 (시드니) | 07 마르코프 체인 |
| 6F | 여신·리스크관리본부 (런던) | 06 금융 리스크 |
| 5F | 개인화 추천팀 (싱가포르) | 05 추천시스템 |
| 4F | 그로스 마케팅본부 (샌프란시스코) | 04 A/B 테스트 |
| 3F | 신뢰·보안센터 (더블린) | 03 베이지안 사고 |
| 2F | 투자전략실 (뉴욕) | 02 확률 |
| 1F | 글로벌 시장조사센터 (서울 · 뉴욕) | 01 통계학 |
| L | 로비 · 안내 데스크 | 건물 보기(tower.html) · 목차 |

3D는 three.js(jsdelivr CDN)로 그립니다. 불러오지 못하면 오른쪽 안내판만으로 그대로 이동할 수 있어요. 회사·지사 설정은 설명용 가상 설정입니다.

## 구성 (15쪽 + 목차)

| 쪽 | 제목 | 직접 해 보는 것 | 대결 |
|---|---|---|---|
| [index](index.html) | 목차 · **베이지안 통계란?**(사전·우도·사후, 믿음 고치기 실험, 빈도주의 비교) · 표지 모자이크(15쪽 + 건물) · 회차별 목차 카드 · **건물로 둘러보기 썸네일 → [tower.html](tower.html)** · 한 줄 핵심 모음(39) · 종합 대시보드 · 개념 흐름 | — | — |
| [01](01_what_is_statistics.html) | 통계학이 뭐죠? — 일상 속 데이터 이야기 | 타율의 표준편차·변동계수, 여론조사 100번, 보험 가입자 수 | 무작위 1,000명 vs 자발적 2만 명 |
| [02](02_probability.html) | 확률이란? — 동전던지기부터 주식투자까지 | 카드 조건부 확률, 상관계수와 포트폴리오, 동전 1,000번 | 도박꾼의 오류 |
| [03](03_bayesian_thinking.html) | 베이지안 사고방식 — 업데이트하는 지혜 | 1만 명 점 격자, 스팸 나이브 베이즈, 가짜뉴스 증거 사슬 | 기저율 |
| [04](04_ab_test.html) | 고객 데이터 분석 — A/B 테스트 마스터하기 | 구매 깔때기, 베이지안 평균, 베타 분포 P(B>A) | 첫날 결정 vs 충분한 표본 |
| [05](05_recommender.html) | 추천시스템의 비밀 — 개인화의 과학 | 연관 규칙, 클릭 vs 시청시간, 코사인 협업 필터링 | 인기순 vs 협업 필터링 |
| [06](06_financial_risk.html) | 금융 리스크 분석 — 불확실성을 다루는 법 | 대출 우도비, 가상 뉴스, 포트폴리오 | 분산 vs 집중(조건부) |
| [07](07_markov_chain.html) | 마르코프 체인 — 상태 변화의 예측 | 정상분포, 페이지랭크, 고객 생애가치 | 지금 매출 vs 유지율 |
| [07m](07m_midterm_review.html) | **중간 요약정리 및 퀴즈** (1~7회차) | 교안 문항 32개, 업무 계산 7문제, 회차별 점수 | — |
| [08](08_monte_carlo.html) | 몬테카를로 시뮬레이션 — 복잡한 문제의 해법 | 가치 P10·P50·P90, 공급망, π, MCMC | 100번 vs 1만 번 |
| [09](09_bayesian_network.html) | 베이지안 네트워크 — 인과관계 찾기 | 이메일 퍼널, 진단 PPV, 만족 요인 그물 | 교란 요인 |
| [10](10_nlp_bayes.html) | 자연어 처리 — 텍스트 데이터의 베이지안 분석 | 리뷰 감성, 여론 비율 신용구간, 토픽 판정 | 한 단어 규칙 vs 나이브 베이즈 |
| [11](11_bayesian_vision.html) | 이미지 & 미디어 — 베이지안 컴퓨터 비전 | 해시태그 사후확률, X-ray 2×2, MC 드롭아웃 | 한 번 예측 vs 흔들림 보기 |
| [12](12_hierarchical_bayes.html) | 기업 데이터 분석 — 계층적 베이지안 모델 | 포아송, 매장·지역 수축, 평가자 보정 | 따로 vs 계층 |
| [13](13_capstone.html) | 종합 프로젝트 — 실전 데이터 사이언스 | 디리클레 세분화, 앱 A/B, 시나리오 | 바로 적용 vs 단계적(조건부) |
| [13f](13f_final_review.html) | **기말 요약정리 및 퀴즈** (8~13회차) | 교안 문항 30개, 업무 계산 6문제, 회차별 점수 | — |

대결 결과는 초파리 승 7 · 주판봇 승 4 · 조건부 2로, "의심만 하면 이긴다"는 오해가 생기지 않게 나눴습니다.

## 각 회차 페이지의 구조 (비전공자판)

**3D 본사 타워(이 층 평면과 둘러보는 순서)** → 표지 → 히어로 → **처음 오신 분께 — 이 페이지를 3줄로**(읽는 길 안내 · 접힌 내용 모두 펼치기) → 등장인물 → 왜 이 주제인가 → 큰 그림 → 칸 ①②③ → **한눈에 보는 대시보드** → 대결 → 정리 → 아웃트로 → 지식 색인 → 온톨로지·서지 꾸러미 → 바닥글.

칸마다(2026-11-11 초보자 읽기 개정): **이 칸에서 가져갈 한 가지**(한 줄 핵심) · **왜 이 방법을 쓰나**(문제 상황 → 앞 방법의 한계 → 해법 → 쉽게 말하면) · **수학 수식을 어려워하는 조수가 대신 물어봅니다**(학교 수학 단원 → 식 조각 표 → 숫자로 한 번 해 보기) · 일상으로 치면 | 통계로는 · 칸 대화 · 실험 패널 · 풀이와 이 칸의 한계 · (코드가 있는 칸만) 접어 둔 파이썬 코드 · 확인 퀴즈 2문항.

**동적 대시보드:** 1~13회차 페이지마다 그 회차의 핵심 모형을 한 화면에 모은 대시보드가 있습니다(슬라이더 · ▶ 재생 · 숫자 카드 4개 · 그림 2개 · 해석). 목차의 종합 대시보드에서는 회차 버튼으로 13개를 바꿔 가며 볼 수 있어요. 화면은 모두 흰 배경입니다.

각 페이지는 한 파일이며 외부 파일 없이 열립니다(글꼴만 Google Fonts). 내려받아 더블클릭해도 됩니다.

## 데이터와 정확성

- 모든 실험·대결의 데이터는 **시드를 고정한 설명용 모형**이며 실제 데이터가 아닙니다. 그림마다 "예시값", "설명용 모형" 도장이 있습니다.
- 교안이 인용한 기업·플랫폼 수치 중 출처를 확인하지 못한 것은 쓰지 않거나 "교안 인용"으로 표시했습니다.
- 금융 회차(2·6·8)와 요약 페이지는 **교육용이며 투자 자문이 아닙니다.**
- 숫자는 모두 다시 계산했고, 원자료와 다른 곳은 각 페이지 바닥글의 **"원자료와 다르게 쓴 곳"**에 "원자료의 A를 이 페이지에서는 B로 바꿉니다"로 적었습니다. 주요 항목:

| 회차 | 원자료 | 이 시리즈 |
|---|---|---|
| 1·10 | 학습목표·학습내용이 다른 과정/회차 문구 | 본문 내용으로 바꿈 |
| 3 | 두 단어 스팸 확률 94.8% | 76.8% (나이브 베이즈 계산) |
| 4 | P(B>A) 98.7% | 99.1% (베타 분포 재계산), "신뢰구간" → "신용구간" |
| 6 | 대출 연체 확률 1.8%, 승인 | 2.5%, 기준 초과 → 추가 심사 |
| 6 | ρ = −0.5 두 자산 위험 "약 10%" | 7.5% |
| 7 | 날씨 정상분포 45·35·20% | 1/3씩 (이중확률행렬) |
| 7 | CLV 183,000원 | 141,900원 (전이 표를 밝혀 재계산) |
| 8 | 연 매출 평균 $1.6M | $1.83M |
| 9 | PPV(유병률 10%) 68.7% | 67.9% |
| 11 | "95% 신뢰구간 = 참값이 있을 확률 95%" | 빈도주의 신뢰구간과 베이지안 신용구간을 구분 |
| 5·6·7 | 문제풀기가 다른 회차 문항과 같음 | 회차 본문으로 새 문항 |

## 파일

```
index.html                      목차
01_…html ~ 13_…html             회차 해설 (한 파일, 그림·데이터·코드 포함)
07m_midterm_review.html         중간 요약정리 및 퀴즈
13f_final_review.html           기말 요약정리 및 퀴즈
KG_00_registry.json             시리즈 지식 그래프 등록부 (개념 ID · 한영 이름)
assets/og_series.jpg            시리즈 공유 미리보기(목차 표지 1200×630)
assets/og/cover_*.jpg           페이지별 공유 미리보기 16장
docs/IMG_PROMPTS_all.md         그림 지시문 전체 70장 (시리즈 대표 표지 · 개별 표지 16 · 칸 그림 39 · 대결 그림 13, Genspark용)
docs/COVER_PROMPTS_series.md    표지 16장만 따로 모은 지시문
docs/IMG_00_index.md            이미지 제작 명세서와 매니페스트
src/                            페이지 데이터(pages/*.py)와 빌드 도구(build/, 대시보드는 build/dash.js)
src/build/tower.py·tower.js·tower.css  3D 본사 타워 첫 화면(층·부서·방 데이터와 그리기)
src/build/add_tower.py          빌드된 회차 HTML에 타워 블록만 넣거나 갈아 끼우기
src/build/home.py               목차 첫 화면(베이지안 해설·목차 카드·건물 썸네일)과 tower.html
```

## 다시 빌드하기

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# fruitfly-lab-expressions 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 16쪽 생성
python3 src/build/add_tower.py        # (선택) 이미 빌드된 회차 HTML의 3D 타워 블록만 갈아 끼우기
python3 src/build/patch_home.py       # (선택) 이미 빌드된 index.html 첫 화면 고치기 + tower.html 만들기
python3 src/build/make_docs.py        # docs/ 생성 (src 기준 경로에 맞게 조정)
node src/build/check.js out/*.html    # 390·1280px 가로 넘침·콘솔 오류 점검 (Playwright)
```

## 출처

- 안상선 (2025). 데이터 사이언티스트를 위한 베이지안 통계학 1~13회차 강의 원고 v2.1. 각 페이지의 주 자료.
- 회차별 배경 문헌(Bayes 1763, Metropolis 1953, Page·Brin 1999, Blei 2003, Gal·Ghahramani 2016 등)은 각 페이지의 꾸러미에 CSL-JSON·BibTeX·RIS로 들어 있으며, 서지 세부는 "확인 필요"로 표시했습니다.

---

글 · 안상선 ([www.ahnboat.xyz](https://www.ahnboat.xyz)) · (주)M-Robo 대표

캐릭터(박사 · 조수(하루) · 초파리 연구원 · 주판봇)의 이름·설정·그림의 저작권은 안상선(개인)에게 있으며 허락 없이 쓸 수 없습니다. 그림: 캐릭터 팩 1.3 (fruitfly-lab-expressions @ 5269662), 인턴 시아·모아와 방청객 X1~X3 (@ 86d04ac).

---

<a id="en"></a>

# Bayesian Statistics for Data Scientists — Lab Commentary

![Series cover: Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot in a bright lab pointing at a concept map](assets/og_series.jpg)

> Can we learn to start from a prior belief and revise it, using numbers, each time new evidence arrives?

This series remakes the lecture manuscripts "Bayesian Statistics for Data Scientists," Sessions 1–13, as **lab guide pages for non-specialist readers**. The Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot guide you; in the showdowns, interns Sia and Moa act as judges, and the not-yet-revealed members X1, X2, and X3 sit in the gallery (all pages' "lab members" introductions feature nine members, and X1–X3 appear only when you press the 🔒 button). Every experiment can be run directly in your browser.

- **Open now:** https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html

## Languages

This series is available in the Korean original and six foreign-language editions.

- How to choose: Pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Automatic switching: On your first visit to a Korean page, if your browser language is supported, you are moved to that language edition. If you enter through a translated address, it opens as is.
- Append `?lang=en` to the end of the address to open directly in that language.
- Language edition files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open now |
|---|---|---|
| 한국어 | `index.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.html) |
| English | `index.en.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html) |
| 中文 | `index.zh.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html) |
| 日本語 | `index.ja.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html) |
| Русский | `index.ru.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html) |
<!-- /i18n:langtable -->

## Building view — P&E Global headquarters tower (3D)

The first screen of each session page is the Seoul headquarters tower of the fictional multinational **P&E Global (Prior & Evidence Global)**. One session is one department, and one department is one floor.

- **Contents (index):** The first screen is the Bayesian statistics guide (prior × likelihood → posterior, a hands-on belief-revision experiment, comparison with frequentism, and session index cards). The building is linked from the **Building** tile in the header thumbnail mosaic and the "Tour the building" thumbnail card.
- **Building view ([tower.html](tower.en.html), lobby):** Shows the whole building in 3D. Tap a floor to open its department guide card, and use the **floor directory** on the right (like an elevator panel) and the overseas office times (Seoul, London, New York, Singapore) to go straight to any floor.
- **Round page:** Once that floor lights up in the building, it's pulled out as a **floor plan**. Each room is a section of that round (the info desk = 3-line summary, meeting rooms ①②③ = sections, the situation room = dashboard, the showdown hall, the wrap-up desk, the archive). You move in the order a visitor would look around, and tapping a room takes you down into that section. The elevator buttons at the bottom move you up or down a floor (the previous and next rounds) or back to the lobby (the table of contents).

| Floor | Department (partner branch) | Page |
|---|---|---|
| R | Rooftop observatory | Final review summary and quiz |
| 13F | Strategy office & Board (Seoul HQ) | 13 Capstone project |
| 12F | Global store operations (Dubai) | 12 Hierarchical Bayes |
| 11F | Media & vision AI lab (Paris) | 11 Computer vision |
| 10F | Global VOC center (Tokyo) | 10 Natural language processing |
| 9F | Customer experience causal analysis (Toronto) | 09 Bayesian networks |
| 8F | Supply chain & strategy planning (Rotterdam) | 08 Monte Carlo |
| 7M | Midterm check lounge | Midterm summary and quiz |
| 7F | Customer journey & CRM center (Sydney) | 07 Markov chains |
| 6F | Credit & risk management (London) | 06 Financial risk |
| 5F | Personalized recommendation team (Singapore) | 05 Recommender systems |
| 4F | Growth marketing (San Francisco) | 04 A/B testing |
| 3F | Trust & security center (Dublin) | 03 Bayesian thinking |
| 2F | Investment strategy office (New York) | 02 Probability |
| 1F | Global market research center (Seoul · New York) | 01 Statistics |
| L | Lobby · info desk | Building view (tower.html) · table of contents |

The 3D view is drawn with three.js (jsdelivr CDN). If it fails to load, you can still navigate using the sign on the right. The company and branch settings are fictional examples for explanation.

## Structure (15 pages + table of contents)

| Page | Title | Try it yourself | Showdown |
|---|---|---|---|
| [index](index.en.html) | Table of contents · **What is Bayesian statistics?** (prior, likelihood, posterior; belief-updating experiment; comparison with frequentism) · cover mosaic (15 pages + building) · per-round contents cards · **building walkthrough thumbnail → [tower.html](tower.en.html)** · one-line key takeaways (39) · overall dashboard · concept flow | — | — |
| [01](01_what_is_statistics.en.html) | What is statistics? A story about data in everyday life | Standard deviation and coefficient of variation of batting averages, 100 opinion polls, number of insurance customers | Random 1,000 people vs 20,000 volunteers |
| [02](02_probability.en.html) | What is probability? From coin tossing to stock investing | Conditional probability with cards, correlation and portfolios, 1,000 coin flips | Gambler's fallacy |
| [03](03_bayesian_thinking.en.html) | The Bayesian way of thinking — the wisdom of updating | A 10,000-point grid, Naive Bayes for spam, a chain of evidence for fake news | Base rate |
| [04](04_ab_test.en.html) | Customer data analysis — mastering A/B testing | Purchase funnel, Bayesian averages, Beta distribution P(B>A) | Deciding on day one vs enough sample |
| [05](05_recommender.en.html) | The secret of recommender systems — the science of personalization | Association rules, clicks vs watch time, cosine collaborative filtering | Popularity ranking vs collaborative filtering |
| [06](06_financial_risk.en.html) | Financial risk analysis — how to handle uncertainty | Likelihood ratio for loans, hypothetical news, portfolios | Diversification vs concentration (conditional) |
| [07](07_markov_chain.en.html) | Markov chains: predicting state changes | Stationary distribution, PageRank, customer lifetime value | Current sales vs retention rate |
| [07m](07m_midterm_review.en.html) | **Midterm summary and quiz** (rounds 1 to 7) | 32 textbook questions, 7 practical calculation problems, scores per round | — |
| [08](08_monte_carlo.en.html) | Monte Carlo simulation — a solution for complex problems | Value P10, P50, P90, supply chain, π, MCMC | 100 times vs 10,000 times |
| [09](09_bayesian_network.en.html) | Bayesian networks — finding causal relationships | Email funnel, diagnostic PPV, a web of satisfaction factors | Confounding factor |
| [10](10_nlp_bayes.en.html) | Natural language processing — Bayesian analysis of text data | Review sentiment, credible intervals for opinion shares, topic judgment | Single-word rules vs Naive Bayes |
| [11](11_bayesian_vision.en.html) | Images & media: Bayesian computer vision | Posterior probability of hashtags, X-ray 2×2, MC dropout | One prediction vs watching the fluctuation |
| [12](12_hierarchical_bayes.en.html) | Corporate data analysis — hierarchical Bayesian models | Poisson, shrinkage across stores and regions, rater calibration | Separately vs hierarchically |
| [13](13_capstone.en.html) | Capstone project — practical data science | Dirichlet segmentation, app A/B, scenarios | Apply right away vs step by step (conditional) |
| [13f](13f_final_review.en.html) | **Final summary and quiz** (rounds 8 to 13) | 30 textbook questions, 6 practical calculation problems, scores per round | — |

The showdown results are split into Fruit Fly wins 7 · AbaBot wins 4 · conditional 2, so no one walks away thinking "just doubting always wins."

## Structure of each round page (for non-specialists)

**3D headquarters tower (this floor plan and the walkthrough order)** → cover → hero → **For first-time visitors: this page in 3 lines** (reading guide · expand all folded content) → characters → why this topic → the big picture → sections ①②③ → **dashboard at a glance** → showdown → wrap-up → outro → knowledge index → ontology & bibliography package → footer.

For each section (beginner-reader revision of 2026-11-11): **one thing to take from this section** (one-line takeaway) · **why this method** (the problem → the limits of the previous method → the solution → in plain words) · **the Assistant asks on behalf of anyone who struggles with math formulas** (school math unit → table of formula pieces → try it once with numbers) · everyday analogy | in statistics · section dialogue · experiment panel · worked solution and this section's limits · (only for sections with code) folded Python code · two check questions.

**Dynamic dashboards:** each round page from 1 to 13 has a dashboard that gathers that round's core model on one screen (sliders · ▶ play · four number cards · two charts · interpretation). In the overall dashboard in the table of contents, you can switch among the 13 rounds with round buttons. All screens have a white background.

Each page is a single file that opens without any external files (only the fonts come from Google Fonts). You can also download it and double-click to open.

## Data and accuracy

- All experiment and showdown data are **explanatory models with fixed seeds** and are not real data. Every chart carries an "example values" or "explanatory model" stamp.
- For company and platform figures cited in the textbook whose sources I could not confirm, I either left them out or marked them "cited in textbook."
- The finance rounds (2, 6, 8) and the summary pages are **for education only and are not investment advice.**
- All figures were recalculated, and where they differ from the source, the footer of each page carries a **"where this differs from the source"** note stating "the source's A is changed to B on this page." Key items:

| Round | Source | This series |
|---|---|---|
| 1·10 | Learning objectives and content wording from other courses/rounds | Changed to match the body content |
| 3 | Two-word spam probability 94.8% | 76.8% (Naive Bayes calculation) |
| 4 | P(B>A) 98.7% | 99.1% (recalculated with Beta distribution), "confidence interval" → "credible interval" |
| 6 | Loan default probability 1.8%, approved | 2.5%, above threshold → additional review |
| 6 | ρ = −0.5, two-asset risk "about 10%" | 7.5% |
| 7 | Weather stationary distribution 45·35·20% | 1/3 each (doubly stochastic matrix) |
| 7 | CLV 183,000 won | 141,900 won (recalculated after revealing the transition table) |
| 8 | Average annual sales $1.6M | $1.83M |
| 9 | PPV (prevalence 10%) 68.7% | 67.9% |
| 11 | "95% confidence interval = 95% probability the true value is inside" | Distinguish frequentist confidence intervals from Bayesian credible intervals |
| 5·6·7 | Problem-solving matched questions from other rounds | New questions written from the round body |

## Files

```
index.html                      목차
01_…html ~ 13_…html             회차 해설 (한 파일, 그림·데이터·코드 포함)
07m_midterm_review.html         중간 요약정리 및 퀴즈
13f_final_review.html           기말 요약정리 및 퀴즈
KG_00_registry.json             시리즈 지식 그래프 등록부 (개념 ID · 한영 이름)
assets/og_series.jpg            시리즈 공유 미리보기(목차 표지 1200×630)
assets/og/cover_*.jpg           페이지별 공유 미리보기 16장
docs/IMG_PROMPTS_all.md         그림 지시문 전체 70장 (시리즈 대표 표지 · 개별 표지 16 · 칸 그림 39 · 대결 그림 13, Genspark용)
docs/COVER_PROMPTS_series.md    표지 16장만 따로 모은 지시문
docs/IMG_00_index.md            이미지 제작 명세서와 매니페스트
src/                            페이지 데이터(pages/*.py)와 빌드 도구(build/, 대시보드는 build/dash.js)
src/build/tower.py·tower.js·tower.css  3D 본사 타워 첫 화면(층·부서·방 데이터와 그리기)
src/build/add_tower.py          빌드된 회차 HTML에 타워 블록만 넣거나 갈아 끼우기
src/build/home.py               목차 첫 화면(베이지안 해설·목차 카드·건물 썸네일)과 tower.html
```

## Rebuild

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# fruitfly-lab-expressions 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 16쪽 생성
python3 src/build/add_tower.py        # (선택) 이미 빌드된 회차 HTML의 3D 타워 블록만 갈아 끼우기
python3 src/build/patch_home.py       # (선택) 이미 빌드된 index.html 첫 화면 고치기 + tower.html 만들기
python3 src/build/make_docs.py        # docs/ 생성 (src 기준 경로에 맞게 조정)
node src/build/check.js out/*.html    # 390·1280px 가로 넘침·콘솔 오류 점검 (Playwright)
```

## Sources

- Ahn Sangsun (2025). Lecture manuscript v2.1 for Bayesian Statistics for Data Scientists, Rounds 1 to 13. The main source for each page.
- 회차별 배경 문헌(Bayes 1763, Metropolis 1953, Page·Brin 1999, Blei 2003, Gal·Ghahramani 2016 등)은 각 페이지의 꾸러미에 CSL-JSON·BibTeX·RIS로 들어 있으며, 서지 세부는 "확인 필요"로 표시했습니다.

---

Written by Ahn Sangsun ([www.ahnboat.xyz](https://www.ahnboat.xyz)) · CEO, M-Robo Inc.

The names, settings, and artwork of the characters (the Doctor · the Assistant (Haru) · the Fruit Fly Researcher · AbaBot) are copyrighted by Ahn Sangsun (individual) and may not be used without permission. Artwork: Character Pack 1.3 (fruitfly-lab-expressions @ 5269662), Intern Sia and Moa and audience members X1 to X3 (@ 86d04ac).

---

<a id="zh"></a>

# 数据科学家的贝叶斯统计学 — 研究室解说

![博士、助手（Haru）、果蝇研究员、算盘宝在明亮的实验室中指着概念图的系列封面](assets/og_series.jpg)

> 能否从初始信念出发，学会用数字来逐步修正——每当新证据到来？

这是将讲义原稿《面向数据科学家的贝叶斯统计学》第1~13讲重新制作成**面向非专业读者的实验室解说页面**的系列。由博士、助手（Haru）、果蝇研究员和算盘宝主持；在对决中，实习生西娅、茉雅担任裁判，尚未公开的成员 X1、X2、X3 坐在观众席（每页的“实验室成员”介绍中会出现这九位成员，X1~X3 需按 🔒 按钮才能看到）。所有实验都可以在浏览器中直接操作。

- **直接访问：** https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html

## 语言

本系列提供韩语原版和6种外语版本。

- 选择方法：在页面顶部菜单的🌐语言选择框，或右下角的🌐横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为支持的语言，则会切换到该语言版本。通过译文地址访问时则直接打开。
- 在地址末尾添加 `?lang=en` 等参数即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接访问 |
|---|---|---|
| 한국어 | `index.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.html) |
| English | `index.en.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html) |
| 中文 | `index.zh.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html) |
| 日本語 | `index.ja.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html) |
| Русский | `index.ru.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html) |
<!-- /i18n:langtable -->

## 大楼视图——P&E 全球总部大楼（3D）

每讲页面的首屏是虚构跨国企业 **P&E Global（Prior & Evidence Global）** 的首尔总部大楼。一讲对应一个部门，一个部门对应一层。

- **目录（index）：** 首屏为贝叶斯统计解说（先验概率 × 似然 → 后验概率、亲自体验修正信念的实验、与频率学派的比较、各讲目录卡片）。大楼视图可通过首页缩略图拼贴中的**大楼**栏目及“以大楼浏览”缩略图卡片进入。
- **大楼视图（[tower.html](tower.zh.html)，大堂）：** 以3D展示整栋大楼。点击楼层即可打开部门说明卡，右侧**楼层导览牌**（电梯指示牌）与全球分公司时间（首尔、伦敦、纽约、新加坡）可直接上楼。
- **回次页面：** 从楼里点亮该层后被取出，成为**层平面图**。每个房间就是该页的一个区块（咨询台=3行摘要，会议室①②③=区块，指挥室=仪表盘，对决厅，整理台，资料室）。沿着行走者观看的顺序移动，点击房间即可下到该区块。下方电梯按钮可切换到上下楼层（前后回次）和大堂（目录）。

| 层 | 部门（协作分公司） | 页 |
|---|---|---|
| R | 楼顶观景台 | 期末总结与测验 |
| 13F | 经营战略室 · 董事会（首尔总部） | 13 综合项目 |
| 12F | 全球门店运营本部（迪拜） | 12 分层贝叶斯 |
| 11F | 媒体·视觉AI实验室（巴黎） | 11 计算机视觉 |
| 10F | 全球VOC中心（东京） | 10 自然语言处理 |
| 9F | 客户体验因果分析室（多伦多） | 09 贝叶斯网络 |
| 8F | 供应链·战略规划室（鹿特丹） | 08 蒙特卡洛 |
| 7M | 中期检查休息室 | 中期总结与测验 |
| 7F | 客户旅程·CRM中心（悉尼） | 07 马尔可夫链 |
| 6F | 信贷·风险管理本部（伦敦） | 06 金融风险 |
| 5F | 个性化推荐组（新加坡） | 05 推荐系统 |
| 4F | 增长营销本部（旧金山） | 04 A/B测试 |
| 3F | 信任·安全中心（都柏林） | 03 贝叶斯思维 |
| 2F | 投资战略室（纽约） | 02 概率 |
| 1F | 全球市场调研中心（首尔 · 纽约） | 01 统计学 |
| L | 大堂 · 咨询台 | 楼宇视图（tower.html） · 目录 |

3D 由 three.js（jsdelivr CDN）绘制。若无法加载，仅凭右侧指示牌也能完整移动。公司与分公司设置为说明用虚构设定。

## 构成（15页 + 目录）

| 页 | 标题 | 亲自动手 | 对决 |
|---|---|---|---|
| [index](index.zh.html) | 目录 · **什么是贝叶斯统计？**（先验·似然·后验，改变信念实验，与频率学派对比） · 封面拼贴（15页 + 楼宇） · 各回次目录卡片 · **楼宇导览缩略图 → [tower.html](tower.zh.html)** · 一句话核心汇总（39） · 综合仪表盘 · 概念流程 | — | — |
| [01](01_what_is_statistics.zh.html) | 什么是统计学？——日常数据的故事 | 击球率的标准差与变异系数、民调100次、保险投保人数 | 随机1,000人 vs 自愿2万人 |
| [02](02_probability.zh.html) | 什么是概率？——从抛硬币到股票投资 | 抽牌条件概率、相关系数与投资组合、抛硬币1,000次 | 赌徒谬误 |
| [03](03_bayesian_thinking.zh.html) | 贝叶斯思维方式——更新的智慧 | 1万人点阵、垃圾邮件朴素贝叶斯、假新闻证据链 | 基础比率 |
| [04](04_ab_test.zh.html) | 客户数据分析 — 精通A/B测试 | 购买漏斗、贝叶斯平均、Beta分布 P(B>A) | 第一天决策 vs 充足样本 |
| [05](05_recommender.zh.html) | 推荐系统的秘密——个性化的科学 | 关联规则、点击 vs 观看时长、余弦协同过滤 | 热门排序 vs 协同过滤 |
| [06](06_financial_risk.zh.html) | 金融风险分析——应对不确定性 | 贷款似然比、假新闻、投资组合 | 分散 vs 集中（条件） |
| [07](07_markov_chain.zh.html) | 马尔可夫链 — 状态变化的预测 | 平稳分布、PageRank、客户生命周期价值 | 当前销售额 vs 留存率 |
| [07m](07m_midterm_review.zh.html) | **期中总结与测验**（第1~7回） | 讲义题目32道、业务计算7题、各回次得分 | — |
| [08](08_monte_carlo.zh.html) | 蒙特卡洛模拟——复杂问题的解法 | 价值 P10·P50·P90、供应链、π、MCMC | 100次 vs 1万次 |
| [09](09_bayesian_network.zh.html) | 贝叶斯网络 — 寻找因果关系 | 邮件漏斗、诊断阳性预测值、满意度因素网络 | 混杂因素 |
| [10](10_nlp_bayes.zh.html) | 自然语言处理 — 文本数据的贝叶斯分析 | 评论情感、舆论比例可信区间、主题判定 | 单词规则 vs 朴素贝叶斯 |
| [11](11_bayesian_vision.zh.html) | 图像与媒体——贝叶斯计算机视觉 | 话题标签后验概率、X光2×2、MC Dropout | 单次预测 vs 观察波动 |
| [12](12_hierarchical_bayes.zh.html) | 企业数据分析 — 层次贝叶斯模型 | 泊松、门店·地区收缩、评分者校正 | 分别估计 vs 分层 |
| [13](13_capstone.zh.html) | 综合项目 — 实战数据科学 | 狄利克雷细分、应用A/B、情景 | 立即应用 vs 分阶段（条件） |
| [13f](13f_final_review.zh.html) | **期末总结与测验**（第8~13回） | 讲义题目30道、业务计算6题、各回次得分 | — |

对决结果为果蝇胜 7 · 算盘宝胜 4 · 有条件 2，为避免"只要怀疑就能赢"的误解而分开列出。

## 各回次页面的结构（非专业版）

**3D总部大楼（本层平面及观看顺序）** → 封面 → 首屏 → **致初次访问者——本页3行说明**（阅读指引 · 展开全部折叠内容） → 登场人物 → 为何是这个主题 → 大图景 → 区块①②③ → **一览仪表盘** → 对决 → 总结 → 结语 → 知识索引 → 本体·文献包 → 页脚。

每个区块（2026-11-11 新手阅读修订）：**本区块要带走的一点**（一句话核心） · **为什么用这个方法**（问题情境 → 前一方法的局限 → 解法 → 简单说） · **数学公式让助手替您问**（学校数学单元 → 公式拆解表 → 用数字算一遍） · 用日常比喻 | 统计学角度 · 区块对话 · 实验面板 · 解答与本区块局限 · （仅有代码的区块）折叠的 Python 代码 · 确认测验2题。

**动态仪表盘：** 第1~13回每页都有将该回核心模型汇集于一屏的仪表盘（滑块 · ▶ 播放 · 4个数字卡片 · 2张图 · 解读）。在目录的综合仪表盘中，可通过回次按钮逐一切换这13个。页面均为白色背景。

每页都是单一文件，无需外部文件即可打开（仅字体来自 Google Fonts）。下载后双击即可使用。

## 数据与准确性

- 所有实验与对决的数据均为**固定种子的说明用模型**，并非真实数据。每张图都标有"示例值"与"说明用模型"标记。
- 讲义引用的企业·平台数据中，未能确认出处的未予采用，或标注为"讲义引用"。
- 金融相关回次（2·6·8）与总结页**仅供教育用途，不构成投资建议。**
- 所有数字均已重新计算；与原始资料不同之处，已在各页页脚的**"与原始资料不同之处"**中注明"原始资料的A在本页改为B"。主要项目：

| 回次 | 原始资料 | 本系列 |
|---|---|---|
| 1·10 | 学习目标·学习内容中与其他课程/回次不同的表述 | 改为正文内容 |
| 3 | 两词垃圾邮件概率 94.8% | 76.8%（朴素贝叶斯计算） |
| 4 | P(B>A) 98.7% | 99.1%（Beta分布重新计算），"置信区间" → "可信区间" |
| 6 | 贷款违约概率 1.8%，批准 | 2.5%，超过基准 → 追加审查 |
| 6 | ρ = −0.5 两资产风险"约10%" | 7.5% |
| 7 | 天气平稳分布 45·35·20% | 各1/3（双随机矩阵） |
| 7 | CLV 183,000韩元 | 141,900韩元（说明转移表后重新计算） |
| 8 | 年销售额平均 $1.6M | $1.83M |
| 9 | PPV（患病率10%）68.7% | 67.9% |
| 11 | "95%置信区间 = 真值落在其中的概率为95%" | 区分频率学派置信区间与贝叶斯可信区间 |
| 5·6·7 | 习题与其他回次题目相同 | 依据回次正文新出题 |

## 文件

```
index.html                      목차
01_…html ~ 13_…html             회차 해설 (한 파일, 그림·데이터·코드 포함)
07m_midterm_review.html         중간 요약정리 및 퀴즈
13f_final_review.html           기말 요약정리 및 퀴즈
KG_00_registry.json             시리즈 지식 그래프 등록부 (개념 ID · 한영 이름)
assets/og_series.jpg            시리즈 공유 미리보기(목차 표지 1200×630)
assets/og/cover_*.jpg           페이지별 공유 미리보기 16장
docs/IMG_PROMPTS_all.md         그림 지시문 전체 70장 (시리즈 대표 표지 · 개별 표지 16 · 칸 그림 39 · 대결 그림 13, Genspark용)
docs/COVER_PROMPTS_series.md    표지 16장만 따로 모은 지시문
docs/IMG_00_index.md            이미지 제작 명세서와 매니페스트
src/                            페이지 데이터(pages/*.py)와 빌드 도구(build/, 대시보드는 build/dash.js)
src/build/tower.py·tower.js·tower.css  3D 본사 타워 첫 화면(층·부서·방 데이터와 그리기)
src/build/add_tower.py          빌드된 회차 HTML에 타워 블록만 넣거나 갈아 끼우기
src/build/home.py               목차 첫 화면(베이지안 해설·목차 카드·건물 썸네일)과 tower.html
```

## 重新构建

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# fruitfly-lab-expressions 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 16쪽 생성
python3 src/build/add_tower.py        # (선택) 이미 빌드된 회차 HTML의 3D 타워 블록만 갈아 끼우기
python3 src/build/patch_home.py       # (선택) 이미 빌드된 index.html 첫 화면 고치기 + tower.html 만들기
python3 src/build/make_docs.py        # docs/ 생성 (src 기준 경로에 맞게 조정)
node src/build/check.js out/*.html    # 390·1280px 가로 넘침·콘솔 오류 점검 (Playwright)
```

## 出处

- 安尚宣（2025）。面向数据科学家的贝叶斯统计学第1~13回讲义稿 v2.1。各页的主要资料。
- 회차별 배경 문헌(Bayes 1763, Metropolis 1953, Page·Brin 1999, Blei 2003, Gal·Ghahramani 2016 등)은 각 페이지의 꾸러미에 CSL-JSON·BibTeX·RIS로 들어 있으며, 서지 세부는 "확인 필요"로 표시했습니다.

---

作者 · 安尚宣（[www.ahnboat.xyz](https://www.ahnboat.xyz)） · M-Robo 公司 CEO

角色（博士 · 助手（Haru） · 果蝇研究员 · 算盘宝）的名称、设定与绘图版权归安尚宣（个人）所有，未经许可不得使用。图像：角色包 1.3（fruitfly-lab-expressions @ 5269662），实习生西娅、茉雅及旁听者 X1~X3（@ 86d04ac）。

---

<a id="ja"></a>

# データサイエンティストのためのベイズ統計学 — 研究室解説

![博士、助手（ハル）、ショウジョウバエ研究員、アバボットが明るい研究室で概念マップを指している、シリーズの表紙](assets/og_series.jpg)

> 事前の信念から始めて、証拠が来るたびに直していく方法を、数字で学べるだろうか？

講義原稿『データサイエンティストのためのベイズ統計学』第1〜13回を**専門知識のない読者向けの研究室解説ページ**として作り直したシリーズです。博士・助手（ハル）・ショウジョウバエ研究員・アバボットが進行し、対決ではインターンのシア・モアが審判を、まだ公開されていない仲間X1・X2・X3が傍聴席を務めます（すべてのページの「研究室の仲間」紹介には9人が出てきて、X1〜X3は🔒ボタンを押すと見えます）。すべての実験をブラウザで直接動かせます。

- **すぐ見る:** https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html

## 言語

このシリーズは韓国語の原本と外国語版6種で読めます。

- 選び方：画面上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて来たとき、ブラウザの言語が対応言語であればその言語版へ移ります。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html) |
<!-- /i18n:langtable -->

## 建物を見る — P&E グローバル本社タワー（3D）

各回ページの最初の画面は、架空の多国籍企業**P&E グローバル（Prior & Evidence Global）**のソウル本社タワーです。1回が1部署、1部署が1フロアです。

- **目次（index）：** 最初の画面はベイズ統計の解説です（事前確率 × 尤度 → 事後確率、自分で試す信念の更新実験、頻度主義との比較、回ごとの目次カード）。建物はトップのサムネイルモザイクの**建物**欄と「建物で見て回る」サムネイルカードからつながっています。
- **建物を見る（[tower.html](tower.ja.html)、ロビー）：** 建物全体を3Dで示します。フロアを押すと部署の案内カードが開き、右の**フロア案内板**（エレベーターの案内板）と世界の支社の時刻（ソウル・ロンドン・ニューヨーク・シンガポール）からそのまま上がれます。
- **回の階：** 建物でその階が光ったあと外に取り出されて**フロア平面**になります。部屋がそのまま区画です（案内デスク＝3行要約、会議室①②③＝区画、状況室＝ダッシュボード、対決ホール、整理デスク、資料室）。歩く人が見回す順番に動き、部屋を押すとその区画へ降りていきます。下のエレベーターボタンで上下の階（前後の回）とロビー（目次）へ移動できます。

| 階 | 部署（協業支社） | ページ |
|---|---|---|
| R | 屋上展望台 | 期末まとめと小テスト |
| 13F | 経営戦略室・取締役会（ソウル本社） | 13 総合プロジェクト |
| 12F | グローバル店舗運営本部（ドバイ） | 12 階層ベイズ |
| 11F | メディア・ビジョンAIラボ（パリ） | 11 コンピュータビジョン |
| 10F | グローバルVOCセンター（東京） | 10 自然言語処理 |
| 9F | 顧客体験因果分析室（トロント） | 09 ベイジアンネットワーク |
| 8F | サプライチェーン・戦略企画室（ロッテルダム） | 08 モンテカルロ |
| 7M | 中間点検ラウンジ | 中間まとめとクイズ |
| 7F | 顧客ジャーニー・CRMセンター（シドニー） | 07 マルコフ連鎖 |
| 6F | 与信・リスク管理本部（ロンドン） | 06 金融リスク |
| 5F | パーソナライズ推薦チーム（シンガポール） | 05 推薦システム |
| 4F | グロース・マーケティング本部（サンフランシスコ） | 04 A/Bテスト |
| 3F | 信頼・セキュリティセンター（ダブリン） | 03 ベイズ的思考 |
| 2F | 投資戦略室（ニューヨーク） | 02 確率 |
| 1F | グローバル市場調査センター（ソウル・ニューヨーク） | 01 統計学 |
| L | ロビー・案内デスク | 建物を見る（tower.html）・目次 |

3Dは three.js（jsdelivr CDN）で描画します。読み込めない場合も右の案内パネルだけで移動できます。会社・支社の設定は説明用の架空の設定です。

## 構成（15ページ＋目次）

| ページ | タイトル | 自分でやってみること | 対決 |
|---|---|---|---|
| [index](index.ja.html) | 目次・**ベイズ統計とは？**（事前・尤度・事後、信念を更新する実験、頻度論との比較）・表紙モザイク（15ページ＋建物）・回ごとの目次カード・**建物で見て回るサムネイル → [tower.html](tower.ja.html)**・一行要点集（39）・総合ダッシュボード・概念の流れ | — | — |
| [01](01_what_is_statistics.ja.html) | 統計学とは？ — 日常のデータの話 | 打率の標準偏差・変動係数、世論調査100回、保険加入者数 | 無作為1,000人 vs 自発的2万人 |
| [02](02_probability.ja.html) | 確率とは？ — コイン投げから株式投資まで | カードの条件付き確率、相関係数とポートフォリオ、コイン1,000回 | ギャンブラーの誤謬 |
| [03](03_bayesian_thinking.ja.html) | ベイズ的な考え方 — 更新する知恵 | 1万人の点格子、スパムのナイーブベイズ、フェイクニュースの証拠連鎖 | 基準率 |
| [04](04_ab_test.ja.html) | 顧客データ分析 — A/Bテストをマスターしよう | 購買ファネル、ベイズ平均、ベータ分布 P(B>A) | 初日の判断 vs 十分な標本 |
| [05](05_recommender.ja.html) | 推薦システムの秘密 — パーソナライズの科学 | アソシエーション規則、クリック vs 視聴時間、コサイン協調フィルタリング | 人気順 vs 協調フィルタリング |
| [06](06_financial_risk.ja.html) | 金融リスク分析 — 不確実性を扱う方法 | 融資の尤度比、仮想ニュース、ポートフォリオ | 分散 vs 集中（条件付き） |
| [07](07_markov_chain.ja.html) | マルコフ連鎖 — 状態変化の予測 | 定常分布、PageRank、顧客生涯価値 | 今の売上 vs 継続率 |
| [07m](07m_midterm_review.ja.html) | **中間まとめと小テスト**（1〜7回） | 講義問題32問、業務計算7問、回ごとのスコア | — |
| [08](08_monte_carlo.ja.html) | モンテカルロ・シミュレーション — 複雑な問題の解法 | 価値 P10・P50・P90、サプライチェーン、π、MCMC | 100回 vs 1万回 |
| [09](09_bayesian_network.ja.html) | ベイジアンネットワーク — 因果関係を探す | メールのファネル、診断のPPV、満足要因のネット | 交絡要因 |
| [10](10_nlp_bayes.ja.html) | 自然言語処理 — テキストデータのベイズ分析 | レビューの感情、世論比率の信用区間、トピック判定 | 単語一つの規則 vs ナイーブベイズ |
| [11](11_bayesian_vision.ja.html) | 画像とメディア — ベイジアンコンピュータビジョン | ハッシュタグの事後確率、X線の2×2、MCドロップアウト | 一度の予測 vs 揺らぎを見る |
| [12](12_hierarchical_bayes.ja.html) | 企業データ分析 — 階層ベイズモデル | ポアソン、店舗・地域の縮約、評価者の補正 | 別々 vs 階層 |
| [13](13_capstone.ja.html) | 総合プロジェクト — 実践データサイエンス | ディリクレ分割、アプリのA/B、シナリオ | すぐ適用 vs 段階的（条件付き） |
| [13f](13f_final_review.ja.html) | **期末まとめと小テスト**（8〜13回） | 講義問題30問、業務計算6問、回ごとのスコア | — |

対決の結果はショウジョウバエの勝ち7・アバボットの勝ち4・条件付き2で、「疑うだけで勝てる」という誤解が生じないように分けました。

## 各回ページの構成（非専攻者向け）

**3D本社タワー（この階の平面と見て回る順番）** → 表紙 → ヒーロー → **初めての方へ — このページを3行で**（読む道しるべ・折りたたみ内容をすべて開く）→ 登場人物 → なぜこのテーマか → 全体像 → 区画①②③ → **一目でわかるダッシュボード** → 対決 → 整理 → アウトロ → 知識索引 → オントロジー・書誌パッケージ → フッター。

区画ごとに（2026-11-11 初心者向け改訂）：**この区画で持ち帰る一つのこと**（一行の要点）・**なぜこの方法を使うのか**（問題状況 → 前の方法の限界 → 解決 → やさしく言えば）・**数式が苦手な助手が代わりに聞きます**（学校の数学の単元 → 式の部品表 → 数字で一度やってみる）・日常でいえば | 統計では・区画の会話・実験パネル・解き方とこの区画の限界・（コードのある区画だけ）折りたたんだPythonコード・確認クイズ2問。

**動的ダッシュボード：** 1〜13回の各ページには、その回の核心モデルを一画面にまとめたダッシュボードがあります（スライダー・▶再生・数値カード4つ・図2つ・解釈）。目次の総合ダッシュボードでは回のボタンで13個を切り替えられます。画面はすべて白背景です。

各ページは一つのファイルで、外部ファイルなしで開けます（フォントのみ Google Fonts）。ダウンロードしてダブルクリックするだけでも大丈夫です。

## データと正確性

- すべての実験・対決のデータは**シードを固定した説明用モデル**で、実データではありません。図には毎回「例示値」「説明用モデル」の印があります。
- 講義が引用した企業・プラットフォームの数値のうち、出典を確認できなかったものは使わないか「講義引用」と表示しました。
- 金融の回（2・6・8）と要約ページは**教育用であり、投資助言ではありません。**
- 数値はすべて計算し直し、原資料と異なる箇所は各ページのフッターの**「原資料と異なる書き方」**に「原資料のAをこのページではBに変えます」と記しました。主な項目：

| 回 | 原資料 | このシリーズ |
|---|---|---|
| 1·10 | 学習目標・学習内容と異なる課程・回の文言 | 本文の内容に合わせて変更 |
| 3 | 二語スパムの確率 94.8% | 76.8%（ナイーブベイズで計算） |
| 4 | P(B>A) 98.7% | 99.1%（ベータ分布で再計算）、「信頼区間」→「信用区間」 |
| 6 | 融資の延滞確率 1.8%、承認 | 2.5%、基準超過 → 追加審査 |
| 6 | ρ = −0.5 の二資産リスク「約10%」 | 7.5% |
| 7 | 天気の定常分布 45・35・20% | 各1/3（二重確率行列） |
| 7 | CLV 183,000ウォン | 141,900ウォン（遷移表を明示して再計算） |
| 8 | 年間売上の平均 $1.6M | $1.83M |
| 9 | PPV（有病率10%）68.7% | 67.9% |
| 11 | 「95%信頼区間 = 真の値がある確率95%」 | 頻度論の信頼区間とベイズの信用区間を区別 |
| 5·6·7 | 問題演習が他の回の問題と同じ | 回の本文から新しい問題を作成 |

## ファイル

```
index.html                      목차
01_…html ~ 13_…html             회차 해설 (한 파일, 그림·데이터·코드 포함)
07m_midterm_review.html         중간 요약정리 및 퀴즈
13f_final_review.html           기말 요약정리 및 퀴즈
KG_00_registry.json             시리즈 지식 그래프 등록부 (개념 ID · 한영 이름)
assets/og_series.jpg            시리즈 공유 미리보기(목차 표지 1200×630)
assets/og/cover_*.jpg           페이지별 공유 미리보기 16장
docs/IMG_PROMPTS_all.md         그림 지시문 전체 70장 (시리즈 대표 표지 · 개별 표지 16 · 칸 그림 39 · 대결 그림 13, Genspark용)
docs/COVER_PROMPTS_series.md    표지 16장만 따로 모은 지시문
docs/IMG_00_index.md            이미지 제작 명세서와 매니페스트
src/                            페이지 데이터(pages/*.py)와 빌드 도구(build/, 대시보드는 build/dash.js)
src/build/tower.py·tower.js·tower.css  3D 본사 타워 첫 화면(층·부서·방 데이터와 그리기)
src/build/add_tower.py          빌드된 회차 HTML에 타워 블록만 넣거나 갈아 끼우기
src/build/home.py               목차 첫 화면(베이지안 해설·목차 카드·건물 썸네일)과 tower.html
```

## 再ビルド

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# fruitfly-lab-expressions 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 16쪽 생성
python3 src/build/add_tower.py        # (선택) 이미 빌드된 회차 HTML의 3D 타워 블록만 갈아 끼우기
python3 src/build/patch_home.py       # (선택) 이미 빌드된 index.html 첫 화면 고치기 + tower.html 만들기
python3 src/build/make_docs.py        # docs/ 생성 (src 기준 경로에 맞게 조정)
node src/build/check.js out/*.html    # 390·1280px 가로 넘침·콘솔 오류 점검 (Playwright)
```

## 出典

- 安尚宣（2025）。データサイエンティストのためのベイズ統計学 第1〜13回 講義原稿 v2.1。各ページの主な資料。
- 회차별 배경 문헌(Bayes 1763, Metropolis 1953, Page·Brin 1999, Blei 2003, Gal·Ghahramani 2016 등)은 각 페이지의 꾸러미에 CSL-JSON·BibTeX·RIS로 들어 있으며, 서지 세부는 "확인 필요"로 표시했습니다.

---

文 · 安尚宣（[www.ahnboat.xyz](https://www.ahnboat.xyz)）· (株)M-Robo 代表

キャラクター（博士・助手（ハル）・ショウジョウバエ研究員・アバボット）の名前・設定・絵の著作権は安尚宣（個人）にあり、許可なく使用できません。絵：キャラクターパック 1.3（fruitfly-lab-expressions @ 5269662）、インターンのシア・モアと傍聴者X1〜X3（@ 86d04ac）。

---

<a id="uz"></a>

# Maʼlumot olimlari uchun Bayes statistikasi — tadqiqot sharhi

![Doktor, Yordamchi (Haru), Meva pashshasi tadqiqotchisi va AbaBot yorugʻ laboratoriyada tushuncha xaritasini koʻrsatmoqda — seriya muqovasi](assets/og_series.jpg)

> Oldindan ishonchdan boshlab, har bir yangi dalil kelganda uni qanday o'zgartirishni raqamlar bilan o'rganish mumkinmi?

«Maʼlumot fanchilari uchun Bayes statistikasi» ma'ruza matnining 1–13-darslarini **noxassislar uchun laboratoriya sharhi sahifalari** shaklida qayta yaratilgan seriya. Doktor, Yordamchi (Haru), Meva pashshasi tadqiqotchisi va AbaBot olib boradi; bellashuvlarda stajyor Sia va Moa hakam, hali oshkor etilmagan X1, X2, X3 esa tomoshabin boʻlib oʻtiradi (har bir sahifadagi «Laboratoriya aʼzolari» boʻlimida toʻqqiz aʼzo koʻrsatilgan, X1–X3 esa 🔒 tugmasini bosgandan keyin koʻrinadi). Barcha tajribalarni brauzerda oʻzingiz ishga tushirishingiz mumkin.

- **Bevosita koʻrish:** https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html

## Til

Bu seriyani koʻrib chiqish mumkin: asl koreys tilida va 6 ta chet tilida.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katakchasidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi kirganda, brauzer tili qoʻllab-quvvatlangan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tilli fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html) |
<!-- /i18n:langtable -->

## Binoni koʻrish — P&E global bosh ofis minorasi (3D)

Darslar sahifasining birinchi ekrani uydirma koʻp millatli kompaniya **P&E global (Prior & Evidence Global)** Seul bosh ofis minorasidir. Bir dars — bir boʻlim, bir boʻlim — bir qavat.

- **Mundarija (index):** birinchi ekran Bayes statistikasi sharhidir (apriori ehtimollik × oʻxshashlik → aposteriori ehtimollik, oʻzingiz sinab koʻradigan ishonchni yangilash tajribasi, chastotachilik bilan solishtirish, darslar boʻyicha kartalar). Bino bosh sahifadagi mozaikaning «Bino» katagi va «Bino boʻylab sayr» kartasi orqali ochiladi.
- **Binoni koʻrish ([tower.html](tower.uz.html), lobbi):** butun binoni 3D da koʻrsatadi. Qavatni bosganda boʻlim izoh kartasi ochiladi, oʻng tomondagi **qavat koʻrsatkichi** (lift taxtasi) va jahon filiallari vaqti (Seul, London, Nyu-York, Singapur) orqali bevosita yuqoriga chiqish mumkin.
- **Qavat sahifasi:** Binoda bu qavat yoritilgach, tashqariga olinib **qavat rejasi**ga aylanadi. Xona shu sahifaning boʻlimi boʻladi (axborot stoli=3 qatorli xulosa, yigʻilish xonalari ①②③=boʻlimlar, vaziyat xonasi=boshqaruv paneli, bellashuv zali, tartiblash stoli, arxiv). Yurgan odam koʻrib chiqqan tartibda harakat qiladi, xonani bossangiz oʻsha boʻlimga tushasiz. Pastdagi lift tugmalari bilan yuqori va pastki qavatlar (oldingi va keyingi boʻlimlar) hamda lobbiga (mundarijaga) oʻtasiz.

| qavat | boʻlim (hamkor filial) | sahifa |
|---|---|---|
| R | tomdagi kuzatuv maydoni | Yakuniy xulosa va test |
| 13F | Strategiya boshqarmasi · Direktorlar kengashi (Seul bosh ofisi) | 13 Yakuniy loyiha |
| 12F | Global doʻkon boshqaruvi boshqarmasi (Dubay) | 12 Ierarxik Bayes |
| 11F | Media va koʻrish AI laboratoriyasi (Parij) | 11 Kompyuter koʻrishi |
| 10F | Global VOC markazi (Tokio) | 10 Tabiiy tilni qayta ishlash |
| 9F | Mijoz tajribasi sabab-oqibat tahlili boʻlimi (Toronto) | 09 Bayes tarmogʻi |
| 8F | Taʼminot zanjiri va strategik rejalashtirish boʻlimi (Rotterdam) | 08 Monte-Karlo |
| 7M | Oraliq tekshiruv lounji | Oraliq xulosa va test |
| 7F | Mijoz safari va CRM markazi (Sidney) | 07 Markov zanjiri |
| 6F | Kredit va risk boshqaruvi boshqarmasi (London) | 06 Moliyaviy risk |
| 5F | Shaxsiylashtirilgan tavsiya jamoasi (Singapur) | 05 Tavsiya tizimlari |
| 4F | Oʻsish marketingi boshqarmasi (San-Fransisko) | 04 A/B test |
| 3F | Ishonch va xavfsizlik markazi (Dublin) | 03 Bayes tafakkuri |
| 2F | Investitsiya strategiyasi boʻlimi (Nyu-York) | 02 Ehtimollik |
| 1F | Global bozor tadqiqoti markazi (Seul · Nyu-York) | 01 Statistika |
| L | Lobbi · axborot stoli | Binoni koʻrish (tower.html) · mundarija |

3D three.js (jsdelivr CDN) bilan chiziladi. Yuklanmasa ham oʻng tomondagi yoʻriqnoma orqali oddiygina harakatlanishingiz mumkin. Kompaniya va filial sozlamalari tushuntirish uchun oʻylab topilgan.

## Tuzilishi (15 sahifa + mundarija)

| sahifa | Sarlavha | Oʻzingiz qiling | Bellashuv |
|---|---|---|---|
| [index](index.uz.html) | Mundarija · **Bayes statistikasi nima?** (oldingi, ehtimollik, keyingi; ishonchni oʻzgartirish tajribasi; chastotachilik bilan solishtirish) · muqova mozaikasi (15 sahifa + bino) · har bir qavatning mundarija kartochkasi · **binoni koʻrish miniatyurasi → [tower.html](tower.uz.html)** · bir qatorli asosiy fikrlar toʻplami (39) · umumiy boshqaruv paneli · tushunchalar oqimi | — | — |
| [01](01_what_is_statistics.uz.html) | Statistika nima? — kundalik hayotdagi ma’lumotlar haqida hikoya | Zarbalar oʻrtacha oʻzgaruvchanligi va variatsiya koeffitsienti, 100 marta saylov soʻrovi, sugʻurta mijozlari soni | Tasodifiy 1 000 kishi va ixtiyoriy 20 000 kishi |
| [02](02_probability.uz.html) | Ehtimollik nima? — tanga tashlashdan aktsiya investitsiyasigacha | Karta shartli ehtimoli, korrelyatsiya va portfel, tanga 1 000 marta | Qimorbozning xatosi |
| [03](03_bayesian_thinking.uz.html) | Bayes tafakkuri — yangilanuvchi donolik | 10 000 kishilik nuqta toʻri, spam naiv Bayes, soxta xabar dalil zanjiri | Asosiy stavka |
| [04](04_ab_test.uz.html) | Mijoz ma'lumotlarini tahlil qilish — A/B testni o'zlashtirish | Xarid voronkasi, Bayes oʻrtachasi, Beta taqsimoti P(B>A) | Birinchi kunlik qaror va yetarli namuna |
| [05](05_recommender.uz.html) | Tavsiya tizimining siri — shaxsiylashtirish fani | Assotsiatsiya qoidalari, bosish va koʻrish vaqti, kosinus hamkorlikdagi filtrlash | Mashhurlik boʻyicha va hamkorlikdagi filtrlash |
| [06](06_financial_risk.uz.html) | Moliyaviy xavf tahlili — noaniqlik bilan ishlash | Kredit olish nisbati, soxta yangiliklar, portfel | Diversifikatsiya va konsentratsiya (shartli) |
| [07](07_markov_chain.uz.html) | Markov zanjiri — holat oʻzgarishini bashorat qilish | Normal taqsimot, PageRank, mijozning umr boʻyi qiymati | Hozirgi savdo va saqlanish darajasi |
| [07m](07m_midterm_review.uz.html) | **Oraliq xulosa va test** (1–7 boʻlim) | Darslikda 32 ta savol, 7 ta amaliy hisob masalasi, boʻlimlar boʻyicha ball | — |
| [08](08_monte_carlo.uz.html) | Monte-Karlo simulyatsiyasi — murakkab muammolar yechimi | Qiymat P10·P50·P90, taʼminot zanjiri, π, MCMC | 100 marta va 10 000 marta |
| [09](09_bayesian_network.uz.html) | Bayes tarmogʻi — sabab-oqibatni topish | Elektron pochta voronkasi, tashxis PPV, qanoatlanish omillari toʻri | Chalgʻituvchi omillar |
| [10](10_nlp_bayes.uz.html) | Tabiiy tilni qayta ishlash — matn maʼlumotlarining Bayes tahlili | Sharhlar hissiyoti, fikr ulushi ishonch oraligʻi, mavzuni aniqlash | Bitta soʻz qoidasi va naiv Bayes |
| [11](11_bayesian_vision.uz.html) | Tasvir va media — Bayes kompyuter koʻrishi | Xeshteg keyingi ehtimoli, X-ray 2×2, MC dropout | Bir marta bashorat va tebranishni koʻrish |
| [12](12_hierarchical_bayes.uz.html) | Korporativ maʼlumotlar tahlili — ierarxik Bayes modeli | Puasson, doʻkon va hudud siljishi, baholovchini tuzatish | Alohida va ierarxik |
| [13](13_capstone.uz.html) | Yakuniy loyiha — amaliy data science | Dirixle segmentatsiyasi, ilova A/B, stsenariylar | Darhol qoʻllash va bosqichma-bosqich (shartli) |
| [13f](13f_final_review.uz.html) | **Yakuniy xulosa va test** (8–13 boʻlim) | Darslikda 30 ta savol, 6 ta amaliy hisob masalasi, boʻlimlar boʻyicha ball | — |

Bellashuv natijalari: Pashsha gʻolib 7 · AbaBot gʻolib 4 · shartli 2 — «faqat shubha qilsang yutasan» degan noto‘g‘ri tushuncha paydo boʻlmasligi uchun ajratilgan.

## Har bir boʻlim sahifasining tuzilishi (boshlovchilar uchun)

**3D bosh ofis binosi (bu qavat rejasi va koʻrish tartibi)** → muqova → kirish → **Birinchi marta kelganlarga — bu sahifa 3 qatorda**(oʻqish yoʻli · yashirin mazmunni ochish) → qahramonlar → nega bu mavzu → umumiy rasm → xonalar ①②③ → **bir qarashda boshqaruv paneli** → bellashuv → xulosa → xotima → bilimlar indeksi → ontologiya va bibliografiya toʻplami → pastki qism.

Har bir xonada (2026-11-11, boshlovchilar uchun qayta koʻrib chiqilgan): **bu xonadan olinadigan bitta narsa** (bir qatorli asosiy fikr) · **nega shu usul kerak** (muammo → oldingi usulning chegarasi → yechim → oddiy tilda) · **matematik formulalardan qoʻrqadigan yordamchi oʻrniga soʻraydi** (maktab matematikasi mavzusi → formula boʻlaklari jadvali → sonlarda bir marta hisoblash) · kundalik hayotda | statistikada · xona suhbati · tajriba paneli · yechim va bu xonaning chegaralari · (faqat kodli xonalarda) yigʻilgan Python kodi · tekshiruv testi, 2 savol.

**Dinamik boshqaruv paneli:** 1–13 boʻlim sahifalarining har birida oʻsha boʻlimning asosiy modeli bir ekranda jamlangan boshqaruv paneli bor (slayderlar · ▶ ijro · 4 ta raqamli karta · 2 ta rasm · izoh). Mundarijadagi umumiy boshqaruv panelida boʻlim tugmalari bilan 13 tasini almashtirib koʻrish mumkin. Ekranlar hammasi oq fonda.

Har bir sahifa bitta fayl boʻlib, tashqi fayllarsiz ochiladi (faqat shriftlar Google Fonts). Yuklab olib ikki marta bosish ham mumkin.

## Maʼlumotlar va aniqlik

- Barcha tajriba va bellashuvlarning maʼlumotlari **urugʻi qat’iy belgilangan tushuntirish modellari** boʻlib, haqiqiy maʼlumot emas. Har bir rasmda «Misol qiymatlar», «Tushuntirish modeli» belgisi bor.
- Darslikda keltirilgan kompaniya va platforma koʻrsatkichlaridan manbasi tekshirilmagani yozilmagan yoki «darslik keltirgan» deb belgilangan.
- Moliyaviy boʻlimlar (2·6·8) va xulosa sahifalari **faqat taʼlim maqsadida, investitsiya maslahati emas.**
- Barcha raqamlar qayta hisoblangan; asl maʼlumotdan farq qiladigan joylar har bir sahifa pastidagi **«Asl maʼlumotdan farqli joylar»**da «asl maʼlumotdagi A bu sahifada B bilan almashtiriladi» shaklida yozilgan. Asosiy bandlar:

| Boʻlim | Asl maʼlumot | Bu seriyada |
|---|---|---|
| 1·10 | Oʻquv maqsadi/mazmuni boshqa kurs/boʻlim matni boʻlgan joyda | Asosiy matn mazmuniga almashtirildi |
| 3 | Ikki soʻzli spam ehtimoli 94.8% | 76.8% (naiv Bayes hisobi) |
| 4 | P(B>A) 98.7% | 99.1% (Beta taqsimoti qayta hisoblandi), «ishonch oraligʻi» → «ishonch oraligʻi (kredit)» |
| 6 | Kredit qarzdorlik ehtimoli 1.8%, tasdiqlandi | 2.5%, chegaradan oshdi → qoʻshimcha tekshiruv |
| 6 | ρ = −0.5 ikki aktiv xavfi «taxminan 10%» | 7.5% |
| 7 | Ob-havo normal taqsimoti 45·35·20% | Har biri 1/3 (ikki tomonlama ehtimollik matritsasi) |
| 7 | CLV 183 000 won | 141 900 won (o‘tish jadvali ochilib qayta hisoblangan) |
| 8 | Yillik savdo oʻrtacha $1.6M | $1.83M |
| 9 | PPV (kasallik tarqalishi 10%) 68.7% | 67.9% |
| 11 | «95% ishonch oraligʻi = haqiqiy qiymat boʻlish ehtimoli 95%» | Chastotachilik ishonch oraligʻi va Bayes ishonch oraligʻi farqlandi |
| 5·6·7 | Masala yechimi boshqa boʻlim savollari bilan bir xil | Boʻlim matni asosida yangi savollar |

## Fayllar

```
index.html                      목차
01_…html ~ 13_…html             회차 해설 (한 파일, 그림·데이터·코드 포함)
07m_midterm_review.html         중간 요약정리 및 퀴즈
13f_final_review.html           기말 요약정리 및 퀴즈
KG_00_registry.json             시리즈 지식 그래프 등록부 (개념 ID · 한영 이름)
assets/og_series.jpg            시리즈 공유 미리보기(목차 표지 1200×630)
assets/og/cover_*.jpg           페이지별 공유 미리보기 16장
docs/IMG_PROMPTS_all.md         그림 지시문 전체 70장 (시리즈 대표 표지 · 개별 표지 16 · 칸 그림 39 · 대결 그림 13, Genspark용)
docs/COVER_PROMPTS_series.md    표지 16장만 따로 모은 지시문
docs/IMG_00_index.md            이미지 제작 명세서와 매니페스트
src/                            페이지 데이터(pages/*.py)와 빌드 도구(build/, 대시보드는 build/dash.js)
src/build/tower.py·tower.js·tower.css  3D 본사 타워 첫 화면(층·부서·방 데이터와 그리기)
src/build/add_tower.py          빌드된 회차 HTML에 타워 블록만 넣거나 갈아 끼우기
src/build/home.py               목차 첫 화면(베이지안 해설·목차 카드·건물 썸네일)과 tower.html
```

## Qayta qurish

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# fruitfly-lab-expressions 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 16쪽 생성
python3 src/build/add_tower.py        # (선택) 이미 빌드된 회차 HTML의 3D 타워 블록만 갈아 끼우기
python3 src/build/patch_home.py       # (선택) 이미 빌드된 index.html 첫 화면 고치기 + tower.html 만들기
python3 src/build/make_docs.py        # docs/ 생성 (src 기준 경로에 맞게 조정)
node src/build/check.js out/*.html    # 390·1280px 가로 넘침·콘솔 오류 점검 (Playwright)
```

## Manba

- Ahn Sangsun (2025). Maʼlumotlar olimi uchun Bayes statistikasi, 1–13 boʻlim ma’ruza matni v2.1. Har bir sahifaning asosiy manbasi.
- 회차별 배경 문헌(Bayes 1763, Metropolis 1953, Page·Brin 1999, Blei 2003, Gal·Ghahramani 2016 등)은 각 페이지의 꾸러미에 CSL-JSON·BibTeX·RIS로 들어 있으며, 서지 세부는 "확인 필요"로 표시했습니다.

---

Muallif · Ahn Sangsun ([www.ahnboat.xyz](https://www.ahnboat.xyz)) · M-Robo kompaniyasi rahbari

Qahramonlarning (Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot) ismlari, sozlamalari va rasmlarining mualliflik huquqi Ahn Sangsunga (shaxsan) tegishli va ruxsatsiz foydalanib boʻlmaydi. Rasmlar: qahramonlar toʻplami 1.3 (fruitfly-lab-expressions @ 5269662), stajyor Sia va Moa hamda tomoshabinlar X1–X3 (@ 86d04ac).

---

<a id="ru"></a>

# Байесовская статистика для специалистов по данным — лабораторный разбор

![Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот в светлой лаборатории указывают на карту понятий — обложка серии](assets/og_series.jpg)

> Можно ли научиться в числах тому, как, начав с исходного убеждения, менять его по мере поступления новых доказательств?

Серия — это «лабораторный разбор» конспектов «Байесовская статистика для специалистов по данным» (уроки 1–13), переработанный для читателей без технического бэкграунда. Ведут Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот; в поединках судьями выступают стажёры Сия и Моа, а девять сотрудников лаборатории, включая секретных X1, X2, X3 (откроются по кнопке 🔒), сидят в зрительном зале (все они представлены в разделе «Знакомство с сотрудниками» на каждой странице). Все эксперименты можно запустить в браузере.

- **Открыть сразу:** https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html

## Язык

Серия доступна на корейском (оригинал) и шести переводах.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на переводную версию. Если вы открыли переводной адрес напрямую, он откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу, например, `?lang=en`.
- Файлы переводов имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html) |
<!-- /i18n:langtable -->

## Осмотр здания — головной офис P&E Global (3D)

Первый экран страниц уроков — это вымышленный головной офис **P&E Global (Prior & Evidence Global)**, международной компании. Один урок — один отдел, один отдел — один этаж.

- **Оглавление (index):** первый экран — это обзор байесовской статистики (априорная вероятность × правдоподобие → апостериорная вероятность, интерактивный эксперимент с пересмотром убеждений, сравнение с частотным подходом, карточки уроков). Здание открывается через плитку «Здание» в мозаике вступления и через миниатюру «Осмотр здания».
- **Осмотр здания ([tower.html](tower.ru.html), холл):** показывает всё здание в 3D. Нажмите на этаж — откроется карточка отдела; справа **табличка этажей** (как в лифте) и время в мировых филиалах (Сеул, Лондон, Нью-Йорк, Сингапур) помогут быстро подняться.
- **Страница этажа:** после того как этаж здания засиял, его выносят наружу и он становится **планом этажа**. Каждая комната — это отдельная секция (стойка ресепшн = сводка в 3 строках, переговорные ①②③ = секции, пульт = дашборд, зал поединков, стол итогов, архив). Ходите по ним в том порядке, в каком их осматривает посетитель; нажмите на комнату — и вы спуститесь в эту секцию. Кнопки лифта внизу переносят на этаж выше и ниже (предыдущая и следующая глава) и в вестибюль (оглавление).

| этаж | Отдел (отделение-партнёр) | стр. |
|---|---|---|
| R | Смотровая площадка на крыше | Итоговое резюме и тест |
| 13F | Стратегический отдел · Совет директоров (головной офис, Сеул) | 13 Комплексный проект |
| 12F | Глобальный отдел управления магазинами (Дубай) | 12 Иерархический байесовский анализ |
| 11F | Лаборатория медиа и ИИ для зрения (Париж) | 11 Компьютерное зрение |
| 10F | Глобальный центр VOC (Токио) | 10 Обработка естественного языка |
| 9F | Лаборатория причинного анализа клиентского опыта (Торонто) | 09 Байесовские сети |
| 8F | Отдел цепочек поставок и стратегического планирования (Роттердам) | 08 Монте-Карло |
| 7M | Лаунж промежуточной проверки | Промежуточное резюме и квиз |
| 7F | Центр клиентского пути и CRM (Сидней) | 07 Марковские цепи |
| 6F | Управление кредитами и рисками (Лондон) | 06 Финансовый риск |
| 5F | Команда персонализированных рекомендаций (Сингапур) | 05 Рекомендательные системы |
| 4F | Блок growth-маркетинга (Сан-Франциско) | 04 A/B-тесты |
| 3F | Центр доверия и безопасности (Дублин) | 03 Байесовское мышление |
| 2F | Отдел инвестиционной стратегии (Нью-Йорк) | 02 Вероятность |
| 1F | Глобальный центр маркетинговых исследований (Сеул · Нью-Йорк) | 01 Статистика |
| L | Вестибюль · стойка ресепшн | Просмотр здания (tower.html) · оглавление |

3D рисуется с помощью three.js (CDN jsdelivr). Если его не удаётся загрузить, перемещаться можно и только по указателю справа. Настройки компании и отделений — вымышленные, для объяснения.

## Состав (15 страниц + оглавление)

| стр. | Название | Попробуйте сами | Поединок |
|---|---|---|---|
| [index](index.ru.html) | Оглавление · **Что такое байесовская статистика?** (априорное, правдоподобие, апостериорное; эксперимент с исправлением убеждений; сравнение с частотным подходом) · мозаика обложки (15 страниц + здание) · карточки оглавления по главам · **миниатюра обзора здания → [tower.html](tower.ru.html)** · сборник ключевых мыслей в одну строку (39) · сводный дашборд · схема понятий | — | — |
| [01](01_what_is_statistics.ru.html) | Что такое статистика? — истории из повседневных данных | Стандартное отклонение и коэффициент вариации средних бэттинга, 100 опросов, число застрахованных | 1 000 случайных людей против 20 000 добровольцев |
| [02](02_probability.ru.html) | Что такое вероятность? — от бросания монеты до инвестиций в акции | Условная вероятность по картам, корреляция и портфель, 1 000 бросков монеты | Ошибка игрока |
| [03](03_bayesian_thinking.ru.html) | Байесовский подход — мудрость обновления | Точечная сетка на 10 000 человек, наивный байес для спама, цепочка улик фейковых новостей | Базовая частота |
| [04](04_ab_test.ru.html) | Анализ клиентских данных — освоение A/B-тестов | Воронка покупок, байесовское среднее, бета-распределение P(B>A) | Решение в первый день против достаточной выборки |
| [05](05_recommender.ru.html) | Секрет рекомендательных систем — наука персонализации | Правила ассоциаций, клик против времени просмотра, коллаборативная фильтрация по косинусу | По популярности против коллаборативной фильтрации |
| [06](06_financial_risk.ru.html) | Анализ финансовых рисков — как работать с неопределённостью | Отношение правдоподобий для кредита, гипотетические новости, портфель | Диверсификация против концентрации (условная) |
| [07](07_markov_chain.ru.html) | Цепь Маркова — прогноз изменения состояний | Стационарное распределение, PageRank, пожизненная ценность клиента | Текущая выручка против удержания |
| [07m](07m_midterm_review.ru.html) | **Промежуточное резюме и тест** (главы 1–7) | 32 вопроса из учебного пособия, 7 рабочих расчётов, баллы по главам | — |
| [08](08_monte_carlo.ru.html) | Монте-Карло-симуляция — решение сложных задач | Ценность P10·P50·P90, цепочка поставок, π, MCMC | 100 раз против 10 000 раз |
| [09](09_bayesian_network.ru.html) | Байесовская сеть — поиск причинных связей | Воронка email-рассылки, диагностический PPV, сеть факторов удовлетворённости | Смешивающий фактор |
| [10](10_nlp_bayes.ru.html) | Обработка естественного языка — байесовский анализ текстовых данных | Тональность отзывов, доверительный интервал доли мнений, определение темы | Правило по одному слову против наивного байеса |
| [11](11_bayesian_vision.ru.html) | Изображения и медиа — байесовское компьютерное зрение | Апостериорная вероятность хэштега, 2×2 для рентгена, MC-dropout | Одно предсказание против просмотра разброса |
| [12](12_hierarchical_bayes.ru.html) | Анализ бизнес-данных — иерархическая байесовская модель | Пуассон, сжатие по магазинам и регионам, калибровка оценщиков | Отдельно против иерархии |
| [13](13_capstone.ru.html) | Итоговый проект — практическая наука о данных | Сегментация по Дирихле, A/B для приложения, сценарии | Сразу применить против пошагового (условная) |
| [13f](13f_final_review.ru.html) | **Итоговое резюме и тест** (главы 8–13) | 30 вопросов из учебного пособия, 6 рабочих расчётов, баллы по главам | — |

Итоги поединка: дрозофила победила 7 раз, АбаБот — 4, условных — 2, поэтому разделено так, чтобы не возникло ошибочного вывода, что «достаточно сомневаться, чтобы выиграть».

## Структура страницы каждой главы (для неспециалистов)

**3D-башня головного офиса (план этого этажа и порядок осмотра)** → обложка → вступление → **Тем, кто здесь впервые — эта страница в 3 строках** (путеводитель по чтению · раскрыть всё) → персонажи → почему эта тема → общая картина → секции ①②③ → **дашборд одним взглядом** → поединок → итоги → финал → индекс знаний → пакет онтологии и библиографии → подвал.

В каждой секции (обновление 2026-11-11 для начинающих): **одна вещь, которую стоит забрать из этой секции** (ключевая мысль в одну строку) · **зачем нужен этот метод** (проблема → ограничение предыдущего метода → решение → проще говоря) · **ассистент, которому трудно с формулами, спрашивает за вас** (тема школьной математики → таблица частей формулы → разбор на числах) · В быту | В статистике · диалог секции · панель экспериментов · разбор и ограничения секции · (только для секций с кодом) свёрнутый код Python · 2 вопроса для проверки.

**Динамические дашборды:** на каждой странице глав 1–13 есть дашборд с ключевыми моделями главы на одном экране (ползунки · ▶ воспроизведение · 4 числовые карточки · 2 графика · интерпретация). В сводном дашборде оглавления кнопками глав можно переключаться между 13 вариантами. Все экраны на белом фоне.

Каждая страница — один файл, открывается без внешних файлов (только шрифты Google Fonts). Можно скачать и открыть двойным щелчком.

## Данные и точность

- Данные всех экспериментов и поединков — **модели для объяснения с фиксированным seed**, а не реальные данные. На каждом графике стоит пометка «примерные значения», «модель для объяснения».
- Числа о компаниях и платформах из учебного пособия, источник которых не удалось проверить, не использованы или помечены «цитата из пособия».
- Финансовые главы (2·6·8) и итоговые страницы — **для обучения, не инвестиционная консультация.**
- Все числа пересчитаны заново; места, где текст отличается от исходника, записаны в подвале каждой страницы под заголовком **«Где я отошёл от исходника»** в виде «в исходнике A, на этой странице — B». Основные пункты:

| Урок | Исходник | В этой серии |
|---|---|---|
| 1·10 | Фразы о целях и содержании обучения из другого курса/главы | Заменено на содержание основного текста |
| 3 | Вероятность спама для двух слов 94,8% | 76,8% (расчёт наивного байеса) |
| 4 | P(B>A) 98.7% | 99,1% (пересчёт бета-распределением), «доверительный интервал» → «кредитный интервал» |
| 6 | Вероятность просрочки кредита 1,8%, одобрено | 2,5%, выше порога → дополнительная проверка |
| 6 | ρ = −0,5, риск двух активов «около 10%» | 7.5% |
| 7 | Нормальное распределение погоды 45·35·20% | По 1/3 (дважды стохастическая матрица) |
| 7 | CLV 183 000 вон | 141 900 вон (пересчитано с раскрытием таблицы переходов) |
| 8 | Средняя годовая выручка $1,6M | $1.83M |
| 9 | PPV (распространённость 10%) 68,7% | 67.9% |
| 11 | «95% доверительный интервал = вероятность 95%, что истинное значение внутри» | Различение частотного доверительного интервала и байесовского кредитного интервала |
| 5·6·7 | Решение задач совпадает с вопросами других глав | Новые вопросы на основе текста главы |

## Файлы

```
index.html                      목차
01_…html ~ 13_…html             회차 해설 (한 파일, 그림·데이터·코드 포함)
07m_midterm_review.html         중간 요약정리 및 퀴즈
13f_final_review.html           기말 요약정리 및 퀴즈
KG_00_registry.json             시리즈 지식 그래프 등록부 (개념 ID · 한영 이름)
assets/og_series.jpg            시리즈 공유 미리보기(목차 표지 1200×630)
assets/og/cover_*.jpg           페이지별 공유 미리보기 16장
docs/IMG_PROMPTS_all.md         그림 지시문 전체 70장 (시리즈 대표 표지 · 개별 표지 16 · 칸 그림 39 · 대결 그림 13, Genspark용)
docs/COVER_PROMPTS_series.md    표지 16장만 따로 모은 지시문
docs/IMG_00_index.md            이미지 제작 명세서와 매니페스트
src/                            페이지 데이터(pages/*.py)와 빌드 도구(build/, 대시보드는 build/dash.js)
src/build/tower.py·tower.js·tower.css  3D 본사 타워 첫 화면(층·부서·방 데이터와 그리기)
src/build/add_tower.py          빌드된 회차 HTML에 타워 블록만 넣거나 갈아 끼우기
src/build/home.py               목차 첫 화면(베이지안 해설·목차 카드·건물 썸네일)과 tower.html
```

## Пересобрать

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# fruitfly-lab-expressions 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 16쪽 생성
python3 src/build/add_tower.py        # (선택) 이미 빌드된 회차 HTML의 3D 타워 블록만 갈아 끼우기
python3 src/build/patch_home.py       # (선택) 이미 빌드된 index.html 첫 화면 고치기 + tower.html 만들기
python3 src/build/make_docs.py        # docs/ 생성 (src 기준 경로에 맞게 조정)
node src/build/check.js out/*.html    # 390·1280px 가로 넘침·콘솔 오류 점검 (Playwright)
```

## Источник

- Ан Сансун (2025). Курс лекций по байесовской статистике для специалистов по данным, главы 1–13, версия v2.1. Основной источник каждой страницы.
- 회차별 배경 문헌(Bayes 1763, Metropolis 1953, Page·Brin 1999, Blei 2003, Gal·Ghahramani 2016 등)은 각 페이지의 꾸러미에 CSL-JSON·BibTeX·RIS로 들어 있으며, 서지 세부는 "확인 필요"로 표시했습니다.

---

Автор · Ан Сансун ([www.ahnboat.xyz](https://www.ahnboat.xyz)) · генеральный директор M-Robo

Имена, настройки и изображения персонажей (Доктор · ассистент (Хару) · Исследователь-дрозофила · АбаБот) принадлежат Ан Сансуну (физическому лицу) и не могут использоваться без разрешения. Изображения: набор персонажей 1.3 (fruitfly-lab-expressions @ 5269662), стажёрки Сия и Моа и зрители X1–X3 (@ 86d04ac).

---

<a id="vi"></a>

# Thống kê Bayes cho nhà khoa học dữ liệu — giải thích phòng thí nghiệm

![Tiến sĩ, trợ lý (Haru), Nhà nghiên cứu Ruồi giấm và AbaBot đang chỉ bản đồ khái niệm trong phòng thí nghiệm sáng sủa — ảnh bìa chuỗi](assets/og_series.jpg)

> Có thể học bằng con số cách bắt đầu từ niềm tin ban đầu và sửa dần khi bằng chứng đến không?

Chuỗi này dựng lại bản thảo bài giảng "Thống kê Bayes cho nhà khoa học dữ liệu" Chương 1–13 thành **trang giải thích phòng nghiên cứu dành cho độc giả không chuyên**. Tiến sĩ · trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt; trong các đối đầu, thực tập sinh Sia·Moa làm trọng tài, còn các thành viên X1·X2·X3 chưa công bố ngồi ở khán đài (mục "Các thành viên phòng nghiên cứu" ở mọi trang giới thiệu đủ chín thành viên; X1~X3 chỉ hiện khi nhấn nút 🔒).   Mọi thí nghiệm đều có thể chạy trực tiếp trên trình duyệt.

- **Xem ngay:** https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html

## Ngôn ngữ

Chuỗi này có sẵn bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html) |
<!-- /i18n:langtable -->

## Xem tòa nhà — Trụ sở P&E Global (3D)

Trang đầu của mỗi chương là trụ sở P&E Global ở Seoul của tập đoàn đa quốc gia giả định **P&E Global (Prior & Evidence Global)**. Mỗi chương là một phòng ban, và mỗi phòng ban là một tầng.

- **Mục lục (index):** Trang đầu là phần giải thích thống kê Bayes (xác suất tiên nghiệm × khả năng → xác suất hậu nghiệm, thí nghiệm tự sửa niềm tin, so sánh với thống kê tần suất, thẻ mục lục theo chương). Tòa nhà được liên kết qua ô **Tòa nhà** trong ảnh thu nhỏ ở phần mở đầu và thẻ ảnh "Tham quan tòa nhà".
- **Xem tòa nhà ([tower.html](tower.vi.html), sảnh):** Hiển thị toàn bộ tòa nhà ở dạng 3D. Nhấn tầng sẽ mở thẻ giới thiệu phòng ban; bảng chỉ dẫn từng tầng bên phải (như bảng thang máy) và giờ các chi nhánh (Seoul·London·New York·Singapore) giúp bạn lên tầng ngay.
- **Trang theo tầng:** Sau khi tầng đó sáng lên trong tòa nhà, nó được lấy ra ngoài và trở thành **mặt bằng tầng**. Mỗi phòng chính là một ô của tầng đó (quầy lễ tân = tóm tắt 3 dòng, phòng họp ①②③ = ô, phòng điều hành = bảng điều khiển, sảnh đối đầu, quầy tổng kết, phòng tài liệu). Người đi bộ di chuyển theo thứ tự quan sát, và nhấn vào phòng để đi xuống ô đó. Các nút thang máy ở dưới giúp chuyển sang tầng trên/dưới (trang trước/sau) và sảnh (mục lục).

| tầng | Phòng ban (chi nhánh hợp tác) | trang |
|---|---|---|
| R | Đài quan sát trên mái | Tóm tắt cuối kỳ và câu đố |
| 13F | Phòng chiến lược kinh doanh · Hội đồng quản trị (trụ sở Seoul) | 13 Dự án tổng hợp |
| 12F | Bộ phận vận hành cửa hàng toàn cầu (Dubai) | 12 Bayes phân cấp |
| 11F | Phòng AI truyền thông·thị giác (Paris) | 11 Thị giác máy tính |
| 10F | Trung tâm VOC toàn cầu (Tokyo) | 10 Xử lý ngôn ngữ tự nhiên |
| 9F | Phòng phân tích nhân quả trải nghiệm khách hàng (Toronto) | 09 Mạng Bayes |
| 8F | Chuỗi cung ứng·Lập kế hoạch chiến lược (Rotterdam) | 08 Monte Carlo |
| 7M | Sảnh kiểm tra giữa kỳ | Tóm tắt giữa kỳ và câu đố |
| 7F | Trung tâm hành trình khách hàng·CRM (Sydney) | 07 Chuỗi Markov |
| 6F | Bộ phận tín dụng·quản trị rủi ro (London) | 06 Rủi ro tài chính |
| 5F | Nhóm gợi ý cá nhân hóa (Singapore) | 05 Hệ thống gợi ý |
| 4F | Bộ phận tăng trưởng marketing (San Francisco) | 04 Kiểm định A/B |
| 3F | Trung tâm tin cậy·bảo mật (Dublin) | 03 Tư duy Bayes |
| 2F | Phòng chiến lược đầu tư (New York) | 02 Xác suất |
| 1F | Trung tâm nghiên cứu thị trường toàn cầu (Seoul · New York) | 01 Thống kê |
| L | Sảnh · Quầy lễ tân | Xem tòa nhà (tower.html) · Mục lục |

Phần 3D được vẽ bằng three.js (CDN jsdelivr). Nếu không tải được, bạn vẫn có thể di chuyển bằng bảng chỉ dẫn bên phải. Cấu hình công ty và chi nhánh chỉ là thiết lập minh họa.

## Cấu trúc (15 trang + mục lục)

| trang | Tiêu đề | Tự tay thử | Đối đầu |
|---|---|---|---|
| [index](index.vi.html) | Mục lục · **Thống kê Bayes là gì?** (tiên nghiệm·khả năng·hậu nghiệm, thí nghiệm sửa niềm tin, so sánh với thống kê tần suất) · Khảm bìa (15 trang + tòa nhà) · Thẻ mục lục theo từng buổi · **Ảnh thu nhỏ xem tòa nhà → [tower.html](tower.vi.html)** · Tập hợp điểm chính một dòng (39) · Bảng điều khiển tổng hợp · Sơ đồ khái niệm | — | — |
| [01](01_what_is_statistics.vi.html) | Thống kê học là gì? — Câu chuyện dữ liệu hằng ngày | Độ lệch chuẩn và hệ số biến thiên của tỷ lệ đánh bóng, 100 lần thăm dò ý kiến, số người mua bảo hiểm | 1.000 người ngẫu nhiên so với 20.000 người tự nguyện |
| [02](02_probability.vi.html) | Xác suất là gì? — Từ tung đồng xu đến đầu tư chứng khoán | Xác suất có điều kiện với bộ bài, hệ số tương quan và danh mục đầu tư, tung đồng xu 1.000 lần | Ngụy biện của con bạc |
| [03](03_bayesian_thinking.vi.html) | Tư duy Bayes — Trí tuệ của sự cập nhật | Lưới điểm 10.000 người, Naive Bayes cho thư rác, chuỗi bằng chứng tin giả | Tỷ lệ cơ sở |
| [04](04_ab_test.vi.html) | Phân tích dữ liệu khách hàng — Làm chủ kiểm định A/B | Phễu mua hàng, trung bình Bayes, phân phối Beta P(B>A) | Quyết định ngày đầu vs mẫu đủ lớn |
| [05](05_recommender.vi.html) | Bí mật của hệ thống gợi ý — Khoa học cá nhân hóa | Luật kết hợp, lượt nhấp vs thời gian xem, lọc cộng tác bằng cosine | Theo độ phổ biến vs lọc cộng tác |
| [06](06_financial_risk.vi.html) | Phân tích rủi ro tài chính — cách xử lý bất định | Tỷ số khả năng khoản vay, tin tức giả định, danh mục | Phân tán vs tập trung (có điều kiện) |
| [07](07_markov_chain.vi.html) | Chuỗi Markov — dự đoán biến đổi trạng thái | Phân phối chuẩn dừng, PageRank, giá trị vòng đời khách hàng | Doanh thu hiện tại vs tỷ lệ giữ chân |
| [07m](07m_midterm_review.vi.html) | **Tóm tắt giữa kỳ và câu đố** (buổi 1–7) | 32 câu hỏi trong giáo trình, 7 bài tính nghiệp vụ, điểm theo từng buổi | — |
| [08](08_monte_carlo.vi.html) | Mô phỏng Monte Carlo — Lời giải cho bài toán phức tạp | Giá trị P10·P50·P90, chuỗi cung ứng, π, MCMC | 100 lần so với 10.000 lần |
| [09](09_bayesian_network.vi.html) | Mạng Bayes — tìm quan hệ nhân quả | Phễu email, PPV chẩn đoán, lưới yếu tố hài lòng | Yếu tố gây nhiễu |
| [10](10_nlp_bayes.vi.html) | Xử lý ngôn ngữ tự nhiên — Phân tích Bayes cho dữ liệu văn bản | Cảm xúc đánh giá, khoảng tín dụng tỷ lệ dư luận, phán định chủ đề | Quy tắc một từ vs Naive Bayes |
| [11](11_bayesian_vision.vi.html) | Hình ảnh & truyền thông — Thị giác máy tính Bayes | Hậu xác suất hashtag, ma trận 2×2 X-ray, MC dropout | Dự đoán một lần vs xem độ dao động |
| [12](12_hierarchical_bayes.vi.html) | Phân tích dữ liệu doanh nghiệp — Mô hình Bayes phân cấp | Poisson, co lại theo cửa hàng·khu vực, hiệu chỉnh người đánh giá | Riêng lẻ vs phân cấp |
| [13](13_capstone.vi.html) | Dự án tổng hợp — Khoa học dữ liệu thực chiến | Phân khúc Dirichlet, A/B ứng dụng, kịch bản | Áp dụng ngay vs theo từng bước (có điều kiện) |
| [13f](13f_final_review.vi.html) | **Tóm tắt cuối kỳ và câu đố** (buổi 8–13) | 30 câu hỏi trong giáo trình, 6 bài tính nghiệp vụ, điểm theo từng buổi | — |

Kết quả đối đầu là Ruồi giấm thắng 7 · AbaBot thắng 4 · có điều kiện 2, được phân chia để không gây hiểu lầm rằng "cứ nghi ngờ là thắng".

## Cấu trúc của trang mỗi buổi (cho người không chuyên)

**Tòa nhà trụ sở 3D (đường đi tham quan theo mặt bằng tầng này)** → Bìa → Phần mở đầu → **Gửi người mới — trang này trong 3 dòng** (hướng dẫn đọc · mở rộng toàn bộ nội dung gấp) → Nhân vật → Vì sao chủ đề này → Bức tranh lớn → Ô ①②③ → **Bảng điều khiển nhìn nhanh** → Đối đầu → Tổng kết → Kết → Chỉ mục tri thức → Gói bản thể học·thư mục → Chân trang.

Mỗi ô (bản cập nhật 2026-11-11 cho người mới đọc): **Một điều cần mang đi từ ô này** (điểm chính một dòng) · **Vì sao dùng phương pháp này** (tình huống → hạn chế của phương pháp trước → lời giải → nói dễ hiểu) · **Trợ lý Haru hỏi thay bạn về công thức toán** (đơn nguyên toán phổ thông → bảng các mảnh công thức → thử một lần bằng số) · Trong đời thường | Theo thống kê · hội thoại trong ô · bảng thí nghiệm · lời giải và giới hạn của ô · (chỉ ô có mã) mã Python gấp lại · 2 câu hỏi kiểm tra.

**Bảng điều khiển động:** Mỗi trang buổi 1–13 có một bảng điều khiển tập hợp mô hình cốt lõi của buổi đó trên một màn hình (thanh trượt · ▶ phát · 4 thẻ số · 2 hình vẽ · diễn giải). Trong bảng điều khiển tổng hợp ở mục lục, bạn có thể chuyển qua 13 buổi bằng các nút. Toàn bộ nền màn hình là màu trắng.

Mỗi trang là một tệp và mở được mà không cần tệp ngoài (chỉ phông chữ từ Google Fonts). Bạn cũng có thể tải về và nhấp đúp để mở.

## Dữ liệu và độ chính xác

- Dữ liệu của mọi thí nghiệm·đối đầu là **mô hình minh họa đã cố định hạt giống** và không phải dữ liệu thật. Mỗi hình có con dấu "Giá trị ví dụ" và "Mô hình minh họa".
- Trong các con số về doanh nghiệp·nền tảng mà giáo trình trích dẫn, những số không xác minh được nguồn thì không được dùng, hoặc được đánh dấu "trích từ giáo trình".
- Các buổi tài chính (2·6·8) và trang tóm tắt **chỉ mang tính giáo dục và không phải tư vấn đầu tư.**
- Mọi con số đều đã được tính lại, và những chỗ khác với dữ liệu gốc được ghi ở chân trang mỗi trang với nội dung **"Chỗ dùng khác dữ liệu gốc"**, dạng "A trong dữ liệu gốc được đổi thành B trên trang này". Các mục chính:

| Buổi | Dữ liệu gốc | Trong loạt này |
|---|---|---|
| 1·10 | Câu chữ mục tiêu·nội dung học thuộc khóa/buổi khác | Đổi theo nội dung bài |
| 3 | Xác suất thư rác hai từ 94.8% | 76.8% (tính theo Naive Bayes) |
| 4 | P(B>A) 98.7% | 99.1% (tính lại theo phân phối Beta), "khoảng tin cậy" → "khoảng tín dụng" |
| 6 | Xác suất vỡ nợ khoản vay 1.8%, duyệt | 2.5%, vượt chuẩn → thẩm định thêm |
| 6 | ρ = −0.5 rủi ro hai tài sản "khoảng 10%" | 7.5% |
| 7 | Phân phối chuẩn thời tiết 45·35·20% | Mỗi loại 1/3 (ma trận xác suất kép) |
| 7 | CLV 183.000 won | 141.900 won (tính lại làm rõ bảng chuyển trạng thái) |
| 8 | Doanh thu năm trung bình $1.6M | $1.83M |
| 9 | PPV (tỷ lệ mắc 10%) 68.7% | 67.9% |
| 11 | "Khoảng tin cậy 95% = xác suất 95% chứa giá trị thật" | Phân biệt khoảng tin cậy tần suất và khoảng tín dụng Bayes |
| 5·6·7 | Bài giải trùng với câu hỏi của buổi khác | Câu hỏi mới lấy từ nội dung buổi |

## Tệp

```
index.html                      목차
01_…html ~ 13_…html             회차 해설 (한 파일, 그림·데이터·코드 포함)
07m_midterm_review.html         중간 요약정리 및 퀴즈
13f_final_review.html           기말 요약정리 및 퀴즈
KG_00_registry.json             시리즈 지식 그래프 등록부 (개념 ID · 한영 이름)
assets/og_series.jpg            시리즈 공유 미리보기(목차 표지 1200×630)
assets/og/cover_*.jpg           페이지별 공유 미리보기 16장
docs/IMG_PROMPTS_all.md         그림 지시문 전체 70장 (시리즈 대표 표지 · 개별 표지 16 · 칸 그림 39 · 대결 그림 13, Genspark용)
docs/COVER_PROMPTS_series.md    표지 16장만 따로 모은 지시문
docs/IMG_00_index.md            이미지 제작 명세서와 매니페스트
src/                            페이지 데이터(pages/*.py)와 빌드 도구(build/, 대시보드는 build/dash.js)
src/build/tower.py·tower.js·tower.css  3D 본사 타워 첫 화면(층·부서·방 데이터와 그리기)
src/build/add_tower.py          빌드된 회차 HTML에 타워 블록만 넣거나 갈아 끼우기
src/build/home.py               목차 첫 화면(베이지안 해설·목차 카드·건물 썸네일)과 tower.html
```

## Dựng lại

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# fruitfly-lab-expressions 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 16쪽 생성
python3 src/build/add_tower.py        # (선택) 이미 빌드된 회차 HTML의 3D 타워 블록만 갈아 끼우기
python3 src/build/patch_home.py       # (선택) 이미 빌드된 index.html 첫 화면 고치기 + tower.html 만들기
python3 src/build/make_docs.py        # docs/ 생성 (src 기준 경로에 맞게 조정)
node src/build/check.js out/*.html    # 390·1280px 가로 넘침·콘솔 오류 점검 (Playwright)
```

## Nguồn

- Ahn Sangsun (2025). Bản thảo bài giảng Thống kê Bayes cho nhà khoa học dữ liệu, buổi 1–13 v2.1. Nguồn chính của mỗi trang.
- 회차별 배경 문헌(Bayes 1763, Metropolis 1953, Page·Brin 1999, Blei 2003, Gal·Ghahramani 2016 등)은 각 페이지의 꾸러미에 CSL-JSON·BibTeX·RIS로 들어 있으며, 서지 세부는 "확인 필요"로 표시했습니다.

---

Tác giả · Ahn Sangsun ([www.ahnboat.xyz](https://www.ahnboat.xyz)) · Giám đốc điều hành M-Robo

Tên, thiết lập và bản quyền hình vẽ của các nhân vật (Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot) thuộc về Ahn Sangsun (cá nhân) và không được dùng khi chưa có phép. Hình vẽ: Bộ nhân vật 1.3 (fruitfly-lab-expressions @ 5269662), thực tập sinh Sia·Moa và khán giả X1~X3 (@ 86d04ac).

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Bayesian Statistics for Data Scientists — Lab Commentary

![Series cover: Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot in a bright lab pointing at a concept map](assets/og_series.jpg)

> Can we learn to start from a prior belief and revise it, using numbers, each time new evidence arrives?

This series remakes the lecture manuscripts "Bayesian Statistics for Data Scientists," Sessions 1–13, as **lab guide pages for non-specialist readers**. The Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot guide you; in the showdowns, interns Sia and Moa act as judges, and the not-yet-revealed members X1, X2, and X3 sit in the gallery (all pages' "lab members" introductions feature nine members, and X1–X3 appear only when you press the 🔒 button). Every experiment can be run directly in your browser.

- **Open now:** https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html

## Languages

This series is available in the Korean original and six foreign-language editions.

- How to choose: Pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Automatic switching: On your first visit to a Korean page, if your browser language is supported, you are moved to that language edition. If you enter through a translated address, it opens as is.
- Append `?lang=en` to the end of the address to open directly in that language.
- Language edition files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open now |
|---|---|---|
| 한국어 | `index.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.html) |
| English | `index.en.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html) |
| 中文 | `index.zh.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html) |
| 日本語 | `index.ja.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html) |
| Русский | `index.ru.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html) |
<!-- /i18n:langtable -->

## Building view — P&E Global headquarters tower (3D)

The first screen of each session page is the Seoul headquarters tower of the fictional multinational **P&E Global (Prior & Evidence Global)**. One session is one department, and one department is one floor.

- **Contents (index):** The first screen is the Bayesian statistics guide (prior × likelihood → posterior, a hands-on belief-revision experiment, comparison with frequentism, and session index cards). The building is linked from the **Building** tile in the header thumbnail mosaic and the "Tour the building" thumbnail card.
- **Building view ([tower.html](tower.en.html), lobby):** Shows the whole building in 3D. Tap a floor to open its department guide card, and use the **floor directory** on the right (like an elevator panel) and the overseas office times (Seoul, London, New York, Singapore) to go straight to any floor.
- **Round page:** Once that floor lights up in the building, it's pulled out as a **floor plan**. Each room is a section of that round (the info desk = 3-line summary, meeting rooms ①②③ = sections, the situation room = dashboard, the showdown hall, the wrap-up desk, the archive). You move in the order a visitor would look around, and tapping a room takes you down into that section. The elevator buttons at the bottom move you up or down a floor (the previous and next rounds) or back to the lobby (the table of contents).

| Floor | Department (partner branch) | Page |
|---|---|---|
| R | Rooftop observatory | Final review summary and quiz |
| 13F | Strategy office & Board (Seoul HQ) | 13 Capstone project |
| 12F | Global store operations (Dubai) | 12 Hierarchical Bayes |
| 11F | Media & vision AI lab (Paris) | 11 Computer vision |
| 10F | Global VOC center (Tokyo) | 10 Natural language processing |
| 9F | Customer experience causal analysis (Toronto) | 09 Bayesian networks |
| 8F | Supply chain & strategy planning (Rotterdam) | 08 Monte Carlo |
| 7M | Midterm check lounge | Midterm summary and quiz |
| 7F | Customer journey & CRM center (Sydney) | 07 Markov chains |
| 6F | Credit & risk management (London) | 06 Financial risk |
| 5F | Personalized recommendation team (Singapore) | 05 Recommender systems |
| 4F | Growth marketing (San Francisco) | 04 A/B testing |
| 3F | Trust & security center (Dublin) | 03 Bayesian thinking |
| 2F | Investment strategy office (New York) | 02 Probability |
| 1F | Global market research center (Seoul · New York) | 01 Statistics |
| L | Lobby · info desk | Building view (tower.html) · table of contents |

The 3D view is drawn with three.js (jsdelivr CDN). If it fails to load, you can still navigate using the sign on the right. The company and branch settings are fictional examples for explanation.

## Structure (15 pages + table of contents)

| Page | Title | Try it yourself | Showdown |
|---|---|---|---|
| [index](index.en.html) | Table of contents · **What is Bayesian statistics?** (prior, likelihood, posterior; belief-updating experiment; comparison with frequentism) · cover mosaic (15 pages + building) · per-round contents cards · **building walkthrough thumbnail → [tower.html](tower.en.html)** · one-line key takeaways (39) · overall dashboard · concept flow | — | — |
| [01](01_what_is_statistics.en.html) | What is statistics? A story about data in everyday life | Standard deviation and coefficient of variation of batting averages, 100 opinion polls, number of insurance customers | Random 1,000 people vs 20,000 volunteers |
| [02](02_probability.en.html) | What is probability? From coin tossing to stock investing | Conditional probability with cards, correlation and portfolios, 1,000 coin flips | Gambler's fallacy |
| [03](03_bayesian_thinking.en.html) | The Bayesian way of thinking — the wisdom of updating | A 10,000-point grid, Naive Bayes for spam, a chain of evidence for fake news | Base rate |
| [04](04_ab_test.en.html) | Customer data analysis — mastering A/B testing | Purchase funnel, Bayesian averages, Beta distribution P(B>A) | Deciding on day one vs enough sample |
| [05](05_recommender.en.html) | The secret of recommender systems — the science of personalization | Association rules, clicks vs watch time, cosine collaborative filtering | Popularity ranking vs collaborative filtering |
| [06](06_financial_risk.en.html) | Financial risk analysis — how to handle uncertainty | Likelihood ratio for loans, hypothetical news, portfolios | Diversification vs concentration (conditional) |
| [07](07_markov_chain.en.html) | Markov chains: predicting state changes | Stationary distribution, PageRank, customer lifetime value | Current sales vs retention rate |
| [07m](07m_midterm_review.en.html) | **Midterm summary and quiz** (rounds 1 to 7) | 32 textbook questions, 7 practical calculation problems, scores per round | — |
| [08](08_monte_carlo.en.html) | Monte Carlo simulation — a solution for complex problems | Value P10, P50, P90, supply chain, π, MCMC | 100 times vs 10,000 times |
| [09](09_bayesian_network.en.html) | Bayesian networks — finding causal relationships | Email funnel, diagnostic PPV, a web of satisfaction factors | Confounding factor |
| [10](10_nlp_bayes.en.html) | Natural language processing — Bayesian analysis of text data | Review sentiment, credible intervals for opinion shares, topic judgment | Single-word rules vs Naive Bayes |
| [11](11_bayesian_vision.en.html) | Images & media: Bayesian computer vision | Posterior probability of hashtags, X-ray 2×2, MC dropout | One prediction vs watching the fluctuation |
| [12](12_hierarchical_bayes.en.html) | Corporate data analysis — hierarchical Bayesian models | Poisson, shrinkage across stores and regions, rater calibration | Separately vs hierarchically |
| [13](13_capstone.en.html) | Capstone project — practical data science | Dirichlet segmentation, app A/B, scenarios | Apply right away vs step by step (conditional) |
| [13f](13f_final_review.en.html) | **Final summary and quiz** (rounds 8 to 13) | 30 textbook questions, 6 practical calculation problems, scores per round | — |

The showdown results are split into Fruit Fly wins 7 · AbaBot wins 4 · conditional 2, so no one walks away thinking "just doubting always wins."

## Structure of each round page (for non-specialists)

**3D headquarters tower (this floor plan and the walkthrough order)** → cover → hero → **For first-time visitors: this page in 3 lines** (reading guide · expand all folded content) → characters → why this topic → the big picture → sections ①②③ → **dashboard at a glance** → showdown → wrap-up → outro → knowledge index → ontology & bibliography package → footer.

For each section (beginner-reader revision of 2026-11-11): **one thing to take from this section** (one-line takeaway) · **why this method** (the problem → the limits of the previous method → the solution → in plain words) · **the Assistant asks on behalf of anyone who struggles with math formulas** (school math unit → table of formula pieces → try it once with numbers) · everyday analogy | in statistics · section dialogue · experiment panel · worked solution and this section's limits · (only for sections with code) folded Python code · two check questions.

**Dynamic dashboards:** each round page from 1 to 13 has a dashboard that gathers that round's core model on one screen (sliders · ▶ play · four number cards · two charts · interpretation). In the overall dashboard in the table of contents, you can switch among the 13 rounds with round buttons. All screens have a white background.

Each page is a single file that opens without any external files (only the fonts come from Google Fonts). You can also download it and double-click to open.

## Data and accuracy

- All experiment and showdown data are **explanatory models with fixed seeds** and are not real data. Every chart carries an "example values" or "explanatory model" stamp.
- For company and platform figures cited in the textbook whose sources I could not confirm, I either left them out or marked them "cited in textbook."
- The finance rounds (2, 6, 8) and the summary pages are **for education only and are not investment advice.**
- All figures were recalculated, and where they differ from the source, the footer of each page carries a **"where this differs from the source"** note stating "the source's A is changed to B on this page." Key items:

| Round | Source | This series |
|---|---|---|
| 1·10 | Learning objectives and content wording from other courses/rounds | Changed to match the body content |
| 3 | Two-word spam probability 94.8% | 76.8% (Naive Bayes calculation) |
| 4 | P(B>A) 98.7% | 99.1% (recalculated with Beta distribution), "confidence interval" → "credible interval" |
| 6 | Loan default probability 1.8%, approved | 2.5%, above threshold → additional review |
| 6 | ρ = −0.5, two-asset risk "about 10%" | 7.5% |
| 7 | Weather stationary distribution 45·35·20% | 1/3 each (doubly stochastic matrix) |
| 7 | CLV 183,000 won | 141,900 won (recalculated after revealing the transition table) |
| 8 | Average annual sales $1.6M | $1.83M |
| 9 | PPV (prevalence 10%) 68.7% | 67.9% |
| 11 | "95% confidence interval = 95% probability the true value is inside" | Distinguish frequentist confidence intervals from Bayesian credible intervals |
| 5·6·7 | Problem-solving matched questions from other rounds | New questions written from the round body |

## Files

```
index.html                      목차
01_…html ~ 13_…html             회차 해설 (한 파일, 그림·데이터·코드 포함)
07m_midterm_review.html         중간 요약정리 및 퀴즈
13f_final_review.html           기말 요약정리 및 퀴즈
KG_00_registry.json             시리즈 지식 그래프 등록부 (개념 ID · 한영 이름)
assets/og_series.jpg            시리즈 공유 미리보기(목차 표지 1200×630)
assets/og/cover_*.jpg           페이지별 공유 미리보기 16장
docs/IMG_PROMPTS_all.md         그림 지시문 전체 70장 (시리즈 대표 표지 · 개별 표지 16 · 칸 그림 39 · 대결 그림 13, Genspark용)
docs/COVER_PROMPTS_series.md    표지 16장만 따로 모은 지시문
docs/IMG_00_index.md            이미지 제작 명세서와 매니페스트
src/                            페이지 데이터(pages/*.py)와 빌드 도구(build/, 대시보드는 build/dash.js)
src/build/tower.py·tower.js·tower.css  3D 본사 타워 첫 화면(층·부서·방 데이터와 그리기)
src/build/add_tower.py          빌드된 회차 HTML에 타워 블록만 넣거나 갈아 끼우기
src/build/home.py               목차 첫 화면(베이지안 해설·목차 카드·건물 썸네일)과 tower.html
```

## Rebuild

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# fruitfly-lab-expressions 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 16쪽 생성
python3 src/build/add_tower.py        # (선택) 이미 빌드된 회차 HTML의 3D 타워 블록만 갈아 끼우기
python3 src/build/patch_home.py       # (선택) 이미 빌드된 index.html 첫 화면 고치기 + tower.html 만들기
python3 src/build/make_docs.py        # docs/ 생성 (src 기준 경로에 맞게 조정)
node src/build/check.js out/*.html    # 390·1280px 가로 넘침·콘솔 오류 점검 (Playwright)
```

## Sources

- Ahn Sangsun (2025). Lecture manuscript v2.1 for Bayesian Statistics for Data Scientists, Rounds 1 to 13. The main source for each page.
- Background literature for each episode (Bayes 1763, Metropolis 1953, Page & Brin 1999, Blei 2003, Gal & Ghahramani 2016, etc.) is included in each page's bundle as CSL-JSON, BibTeX, and RIS. Bibliographic details are marked "needs checking."

---

Written by Ahn Sangsun ([www.ahnboat.xyz](https://www.ahnboat.xyz)) · CEO, M-Robo Inc.

The names, settings, and artwork of the characters (the Doctor · the Assistant (Haru) · the Fruit Fly Researcher · AbaBot) are copyrighted by Ahn Sangsun (individual) and may not be used without permission. Artwork: Character Pack 1.3 (fruitfly-lab-expressions @ 5269662), Intern Sia and Moa and audience members X1 to X3 (@ 86d04ac).

---

<a id="en"></a>

# Bayesian Statistics for Data Scientists — Lab Commentary

![Series cover: Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot in a bright lab pointing at a concept map](assets/og_series.jpg)

> Can we learn to start from a prior belief and revise it, using numbers, each time new evidence arrives?

This series remakes the lecture manuscripts "Bayesian Statistics for Data Scientists," Sessions 1–13, as **lab guide pages for non-specialist readers**. The Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot guide you; in the showdowns, interns Sia and Moa act as judges, and the not-yet-revealed members X1, X2, and X3 sit in the gallery (all pages' "lab members" introductions feature nine members, and X1–X3 appear only when you press the 🔒 button). Every experiment can be run directly in your browser.

- **Open now:** https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html

## Languages

This series is available in the Korean original and six foreign-language editions.

- How to choose: Pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Automatic switching: On your first visit to a Korean page, if your browser language is supported, you are moved to that language edition. If you enter through a translated address, it opens as is.
- Append `?lang=en` to the end of the address to open directly in that language.
- Language edition files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open now |
|---|---|---|
| 한국어 | `index.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.html) |
| English | `index.en.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html) |
| 中文 | `index.zh.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html) |
| 日本語 | `index.ja.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html) |
| Русский | `index.ru.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html) |
<!-- /i18n:langtable -->

## Building view — P&E Global headquarters tower (3D)

The first screen of each session page is the Seoul headquarters tower of the fictional multinational **P&E Global (Prior & Evidence Global)**. One session is one department, and one department is one floor.

- **Contents (index):** The first screen is the Bayesian statistics guide (prior × likelihood → posterior, a hands-on belief-revision experiment, comparison with frequentism, and session index cards). The building is linked from the **Building** tile in the header thumbnail mosaic and the "Tour the building" thumbnail card.
- **Building view ([tower.html](tower.en.html), lobby):** Shows the whole building in 3D. Tap a floor to open its department guide card, and use the **floor directory** on the right (like an elevator panel) and the overseas office times (Seoul, London, New York, Singapore) to go straight to any floor.
- **Round page:** Once that floor lights up in the building, it's pulled out as a **floor plan**. Each room is a section of that round (the info desk = 3-line summary, meeting rooms ①②③ = sections, the situation room = dashboard, the showdown hall, the wrap-up desk, the archive). You move in the order a visitor would look around, and tapping a room takes you down into that section. The elevator buttons at the bottom move you up or down a floor (the previous and next rounds) or back to the lobby (the table of contents).

| Floor | Department (partner branch) | Page |
|---|---|---|
| R | Rooftop observatory | Final review summary and quiz |
| 13F | Strategy office & Board (Seoul HQ) | 13 Capstone project |
| 12F | Global store operations (Dubai) | 12 Hierarchical Bayes |
| 11F | Media & vision AI lab (Paris) | 11 Computer vision |
| 10F | Global VOC center (Tokyo) | 10 Natural language processing |
| 9F | Customer experience causal analysis (Toronto) | 09 Bayesian networks |
| 8F | Supply chain & strategy planning (Rotterdam) | 08 Monte Carlo |
| 7M | Midterm check lounge | Midterm summary and quiz |
| 7F | Customer journey & CRM center (Sydney) | 07 Markov chains |
| 6F | Credit & risk management (London) | 06 Financial risk |
| 5F | Personalized recommendation team (Singapore) | 05 Recommender systems |
| 4F | Growth marketing (San Francisco) | 04 A/B testing |
| 3F | Trust & security center (Dublin) | 03 Bayesian thinking |
| 2F | Investment strategy office (New York) | 02 Probability |
| 1F | Global market research center (Seoul · New York) | 01 Statistics |
| L | Lobby · info desk | Building view (tower.html) · table of contents |

The 3D view is drawn with three.js (jsdelivr CDN). If it fails to load, you can still navigate using the sign on the right. The company and branch settings are fictional examples for explanation.

## Structure (15 pages + table of contents)

| Page | Title | Try it yourself | Showdown |
|---|---|---|---|
| [index](index.en.html) | Table of contents · **What is Bayesian statistics?** (prior, likelihood, posterior; belief-updating experiment; comparison with frequentism) · cover mosaic (15 pages + building) · per-round contents cards · **building walkthrough thumbnail → [tower.html](tower.en.html)** · one-line key takeaways (39) · overall dashboard · concept flow | — | — |
| [01](01_what_is_statistics.en.html) | What is statistics? A story about data in everyday life | Standard deviation and coefficient of variation of batting averages, 100 opinion polls, number of insurance customers | Random 1,000 people vs 20,000 volunteers |
| [02](02_probability.en.html) | What is probability? From coin tossing to stock investing | Conditional probability with cards, correlation and portfolios, 1,000 coin flips | Gambler's fallacy |
| [03](03_bayesian_thinking.en.html) | The Bayesian way of thinking — the wisdom of updating | A 10,000-point grid, Naive Bayes for spam, a chain of evidence for fake news | Base rate |
| [04](04_ab_test.en.html) | Customer data analysis — mastering A/B testing | Purchase funnel, Bayesian averages, Beta distribution P(B>A) | Deciding on day one vs enough sample |
| [05](05_recommender.en.html) | The secret of recommender systems — the science of personalization | Association rules, clicks vs watch time, cosine collaborative filtering | Popularity ranking vs collaborative filtering |
| [06](06_financial_risk.en.html) | Financial risk analysis — how to handle uncertainty | Likelihood ratio for loans, hypothetical news, portfolios | Diversification vs concentration (conditional) |
| [07](07_markov_chain.en.html) | Markov chains: predicting state changes | Stationary distribution, PageRank, customer lifetime value | Current sales vs retention rate |
| [07m](07m_midterm_review.en.html) | **Midterm summary and quiz** (rounds 1 to 7) | 32 textbook questions, 7 practical calculation problems, scores per round | — |
| [08](08_monte_carlo.en.html) | Monte Carlo simulation — a solution for complex problems | Value P10, P50, P90, supply chain, π, MCMC | 100 times vs 10,000 times |
| [09](09_bayesian_network.en.html) | Bayesian networks — finding causal relationships | Email funnel, diagnostic PPV, a web of satisfaction factors | Confounding factor |
| [10](10_nlp_bayes.en.html) | Natural language processing — Bayesian analysis of text data | Review sentiment, credible intervals for opinion shares, topic judgment | Single-word rules vs Naive Bayes |
| [11](11_bayesian_vision.en.html) | Images & media: Bayesian computer vision | Posterior probability of hashtags, X-ray 2×2, MC dropout | One prediction vs watching the fluctuation |
| [12](12_hierarchical_bayes.en.html) | Corporate data analysis — hierarchical Bayesian models | Poisson, shrinkage across stores and regions, rater calibration | Separately vs hierarchically |
| [13](13_capstone.en.html) | Capstone project — practical data science | Dirichlet segmentation, app A/B, scenarios | Apply right away vs step by step (conditional) |
| [13f](13f_final_review.en.html) | **Final summary and quiz** (rounds 8 to 13) | 30 textbook questions, 6 practical calculation problems, scores per round | — |

The showdown results are split into Fruit Fly wins 7 · AbaBot wins 4 · conditional 2, so no one walks away thinking "just doubting always wins."

## Structure of each round page (for non-specialists)

**3D headquarters tower (this floor plan and the walkthrough order)** → cover → hero → **For first-time visitors: this page in 3 lines** (reading guide · expand all folded content) → characters → why this topic → the big picture → sections ①②③ → **dashboard at a glance** → showdown → wrap-up → outro → knowledge index → ontology & bibliography package → footer.

For each section (beginner-reader revision of 2026-11-11): **one thing to take from this section** (one-line takeaway) · **why this method** (the problem → the limits of the previous method → the solution → in plain words) · **the Assistant asks on behalf of anyone who struggles with math formulas** (school math unit → table of formula pieces → try it once with numbers) · everyday analogy | in statistics · section dialogue · experiment panel · worked solution and this section's limits · (only for sections with code) folded Python code · two check questions.

**Dynamic dashboards:** each round page from 1 to 13 has a dashboard that gathers that round's core model on one screen (sliders · ▶ play · four number cards · two charts · interpretation). In the overall dashboard in the table of contents, you can switch among the 13 rounds with round buttons. All screens have a white background.

Each page is a single file that opens without any external files (only the fonts come from Google Fonts). You can also download it and double-click to open.

## Data and accuracy

- All experiment and showdown data are **explanatory models with fixed seeds** and are not real data. Every chart carries an "example values" or "explanatory model" stamp.
- For company and platform figures cited in the textbook whose sources I could not confirm, I either left them out or marked them "cited in textbook."
- The finance rounds (2, 6, 8) and the summary pages are **for education only and are not investment advice.**
- All figures were recalculated, and where they differ from the source, the footer of each page carries a **"where this differs from the source"** note stating "the source's A is changed to B on this page." Key items:

| Round | Source | This series |
|---|---|---|
| 1·10 | Learning objectives and content wording from other courses/rounds | Changed to match the body content |
| 3 | Two-word spam probability 94.8% | 76.8% (Naive Bayes calculation) |
| 4 | P(B>A) 98.7% | 99.1% (recalculated with Beta distribution), "confidence interval" → "credible interval" |
| 6 | Loan default probability 1.8%, approved | 2.5%, above threshold → additional review |
| 6 | ρ = −0.5, two-asset risk "about 10%" | 7.5% |
| 7 | Weather stationary distribution 45·35·20% | 1/3 each (doubly stochastic matrix) |
| 7 | CLV 183,000 won | 141,900 won (recalculated after revealing the transition table) |
| 8 | Average annual sales $1.6M | $1.83M |
| 9 | PPV (prevalence 10%) 68.7% | 67.9% |
| 11 | "95% confidence interval = 95% probability the true value is inside" | Distinguish frequentist confidence intervals from Bayesian credible intervals |
| 5·6·7 | Problem-solving matched questions from other rounds | New questions written from the round body |

## Files

```
index.html                      목차
01_…html ~ 13_…html             회차 해설 (한 파일, 그림·데이터·코드 포함)
07m_midterm_review.html         중간 요약정리 및 퀴즈
13f_final_review.html           기말 요약정리 및 퀴즈
KG_00_registry.json             시리즈 지식 그래프 등록부 (개념 ID · 한영 이름)
assets/og_series.jpg            시리즈 공유 미리보기(목차 표지 1200×630)
assets/og/cover_*.jpg           페이지별 공유 미리보기 16장
docs/IMG_PROMPTS_all.md         그림 지시문 전체 70장 (시리즈 대표 표지 · 개별 표지 16 · 칸 그림 39 · 대결 그림 13, Genspark용)
docs/COVER_PROMPTS_series.md    표지 16장만 따로 모은 지시문
docs/IMG_00_index.md            이미지 제작 명세서와 매니페스트
src/                            페이지 데이터(pages/*.py)와 빌드 도구(build/, 대시보드는 build/dash.js)
src/build/tower.py·tower.js·tower.css  3D 본사 타워 첫 화면(층·부서·방 데이터와 그리기)
src/build/add_tower.py          빌드된 회차 HTML에 타워 블록만 넣거나 갈아 끼우기
src/build/home.py               목차 첫 화면(베이지안 해설·목차 카드·건물 썸네일)과 tower.html
```

## Rebuild

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# fruitfly-lab-expressions 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 16쪽 생성
python3 src/build/add_tower.py        # (선택) 이미 빌드된 회차 HTML의 3D 타워 블록만 갈아 끼우기
python3 src/build/patch_home.py       # (선택) 이미 빌드된 index.html 첫 화면 고치기 + tower.html 만들기
python3 src/build/make_docs.py        # docs/ 생성 (src 기준 경로에 맞게 조정)
node src/build/check.js out/*.html    # 390·1280px 가로 넘침·콘솔 오류 점검 (Playwright)
```

## Sources

- Ahn Sangsun (2025). Lecture manuscript v2.1 for Bayesian Statistics for Data Scientists, Rounds 1 to 13. The main source for each page.
- Background literature for each episode (Bayes 1763, Metropolis 1953, Page & Brin 1999, Blei 2003, Gal & Ghahramani 2016, etc.) is included in each page's bundle as CSL-JSON, BibTeX, and RIS. Bibliographic details are marked "needs checking."

---

Written by Ahn Sangsun ([www.ahnboat.xyz](https://www.ahnboat.xyz)) · CEO, M-Robo Inc.

The names, settings, and artwork of the characters (the Doctor · the Assistant (Haru) · the Fruit Fly Researcher · AbaBot) are copyrighted by Ahn Sangsun (individual) and may not be used without permission. Artwork: Character Pack 1.3 (fruitfly-lab-expressions @ 5269662), Intern Sia and Moa and audience members X1 to X3 (@ 86d04ac).

---

<a id="zh"></a>

# 数据科学家的贝叶斯统计学 — 研究室解说

![博士、助手（Haru）、果蝇研究员、算盘宝在明亮的实验室中指着概念图的系列封面](assets/og_series.jpg)

> 能否从初始信念出发，学会用数字来逐步修正——每当新证据到来？

这是将讲义原稿《面向数据科学家的贝叶斯统计学》第1~13讲重新制作成**面向非专业读者的实验室解说页面**的系列。由博士、助手（Haru）、果蝇研究员和算盘宝主持；在对决中，实习生西娅、茉雅担任裁判，尚未公开的成员 X1、X2、X3 坐在观众席（每页的“实验室成员”介绍中会出现这九位成员，X1~X3 需按 🔒 按钮才能看到）。所有实验都可以在浏览器中直接操作。

- **直接访问：** https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html

## 语言

本系列提供韩语原版和6种外语版本。

- 选择方法：在页面顶部菜单的🌐语言选择框，或右下角的🌐横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为支持的语言，则会切换到该语言版本。通过译文地址访问时则直接打开。
- 在地址末尾添加 `?lang=en` 等参数即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接访问 |
|---|---|---|
| 한국어 | `index.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.html) |
| English | `index.en.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html) |
| 中文 | `index.zh.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html) |
| 日本語 | `index.ja.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html) |
| Русский | `index.ru.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html) |
<!-- /i18n:langtable -->

## 大楼视图——P&E 全球总部大楼（3D）

每讲页面的首屏是虚构跨国企业 **P&E Global（Prior & Evidence Global）** 的首尔总部大楼。一讲对应一个部门，一个部门对应一层。

- **目录（index）：** 首屏为贝叶斯统计解说（先验概率 × 似然 → 后验概率、亲自体验修正信念的实验、与频率学派的比较、各讲目录卡片）。大楼视图可通过首页缩略图拼贴中的**大楼**栏目及“以大楼浏览”缩略图卡片进入。
- **大楼视图（[tower.html](tower.zh.html)，大堂）：** 以3D展示整栋大楼。点击楼层即可打开部门说明卡，右侧**楼层导览牌**（电梯指示牌）与全球分公司时间（首尔、伦敦、纽约、新加坡）可直接上楼。
- **回次页面：** 从楼里点亮该层后被取出，成为**层平面图**。每个房间就是该页的一个区块（咨询台=3行摘要，会议室①②③=区块，指挥室=仪表盘，对决厅，整理台，资料室）。沿着行走者观看的顺序移动，点击房间即可下到该区块。下方电梯按钮可切换到上下楼层（前后回次）和大堂（目录）。

| 层 | 部门（协作分公司） | 页 |
|---|---|---|
| R | 楼顶观景台 | 期末总结与测验 |
| 13F | 经营战略室 · 董事会（首尔总部） | 13 综合项目 |
| 12F | 全球门店运营本部（迪拜） | 12 分层贝叶斯 |
| 11F | 媒体·视觉AI实验室（巴黎） | 11 计算机视觉 |
| 10F | 全球VOC中心（东京） | 10 自然语言处理 |
| 9F | 客户体验因果分析室（多伦多） | 09 贝叶斯网络 |
| 8F | 供应链·战略规划室（鹿特丹） | 08 蒙特卡洛 |
| 7M | 中期检查休息室 | 中期总结与测验 |
| 7F | 客户旅程·CRM中心（悉尼） | 07 马尔可夫链 |
| 6F | 信贷·风险管理本部（伦敦） | 06 金融风险 |
| 5F | 个性化推荐组（新加坡） | 05 推荐系统 |
| 4F | 增长营销本部（旧金山） | 04 A/B测试 |
| 3F | 信任·安全中心（都柏林） | 03 贝叶斯思维 |
| 2F | 投资战略室（纽约） | 02 概率 |
| 1F | 全球市场调研中心（首尔 · 纽约） | 01 统计学 |
| L | 大堂 · 咨询台 | 楼宇视图（tower.html） · 目录 |

3D 由 three.js（jsdelivr CDN）绘制。若无法加载，仅凭右侧指示牌也能完整移动。公司与分公司设置为说明用虚构设定。

## 构成（15页 + 目录）

| 页 | 标题 | 亲自动手 | 对决 |
|---|---|---|---|
| [index](index.zh.html) | 目录 · **什么是贝叶斯统计？**（先验·似然·后验，改变信念实验，与频率学派对比） · 封面拼贴（15页 + 楼宇） · 各回次目录卡片 · **楼宇导览缩略图 → [tower.html](tower.zh.html)** · 一句话核心汇总（39） · 综合仪表盘 · 概念流程 | — | — |
| [01](01_what_is_statistics.zh.html) | 什么是统计学？——日常数据的故事 | 击球率的标准差与变异系数、民调100次、保险投保人数 | 随机1,000人 vs 自愿2万人 |
| [02](02_probability.zh.html) | 什么是概率？——从抛硬币到股票投资 | 抽牌条件概率、相关系数与投资组合、抛硬币1,000次 | 赌徒谬误 |
| [03](03_bayesian_thinking.zh.html) | 贝叶斯思维方式——更新的智慧 | 1万人点阵、垃圾邮件朴素贝叶斯、假新闻证据链 | 基础比率 |
| [04](04_ab_test.zh.html) | 客户数据分析 — 精通A/B测试 | 购买漏斗、贝叶斯平均、Beta分布 P(B>A) | 第一天决策 vs 充足样本 |
| [05](05_recommender.zh.html) | 推荐系统的秘密——个性化的科学 | 关联规则、点击 vs 观看时长、余弦协同过滤 | 热门排序 vs 协同过滤 |
| [06](06_financial_risk.zh.html) | 金融风险分析——应对不确定性 | 贷款似然比、假新闻、投资组合 | 分散 vs 集中（条件） |
| [07](07_markov_chain.zh.html) | 马尔可夫链 — 状态变化的预测 | 平稳分布、PageRank、客户生命周期价值 | 当前销售额 vs 留存率 |
| [07m](07m_midterm_review.zh.html) | **期中总结与测验**（第1~7回） | 讲义题目32道、业务计算7题、各回次得分 | — |
| [08](08_monte_carlo.zh.html) | 蒙特卡洛模拟——复杂问题的解法 | 价值 P10·P50·P90、供应链、π、MCMC | 100次 vs 1万次 |
| [09](09_bayesian_network.zh.html) | 贝叶斯网络 — 寻找因果关系 | 邮件漏斗、诊断阳性预测值、满意度因素网络 | 混杂因素 |
| [10](10_nlp_bayes.zh.html) | 自然语言处理 — 文本数据的贝叶斯分析 | 评论情感、舆论比例可信区间、主题判定 | 单词规则 vs 朴素贝叶斯 |
| [11](11_bayesian_vision.zh.html) | 图像与媒体——贝叶斯计算机视觉 | 话题标签后验概率、X光2×2、MC Dropout | 单次预测 vs 观察波动 |
| [12](12_hierarchical_bayes.zh.html) | 企业数据分析 — 层次贝叶斯模型 | 泊松、门店·地区收缩、评分者校正 | 分别估计 vs 分层 |
| [13](13_capstone.zh.html) | 综合项目 — 实战数据科学 | 狄利克雷细分、应用A/B、情景 | 立即应用 vs 分阶段（条件） |
| [13f](13f_final_review.zh.html) | **期末总结与测验**（第8~13回） | 讲义题目30道、业务计算6题、各回次得分 | — |

对决结果为果蝇胜 7 · 算盘宝胜 4 · 有条件 2，为避免"只要怀疑就能赢"的误解而分开列出。

## 各回次页面的结构（非专业版）

**3D总部大楼（本层平面及观看顺序）** → 封面 → 首屏 → **致初次访问者——本页3行说明**（阅读指引 · 展开全部折叠内容） → 登场人物 → 为何是这个主题 → 大图景 → 区块①②③ → **一览仪表盘** → 对决 → 总结 → 结语 → 知识索引 → 本体·文献包 → 页脚。

每个区块（2026-11-11 新手阅读修订）：**本区块要带走的一点**（一句话核心） · **为什么用这个方法**（问题情境 → 前一方法的局限 → 解法 → 简单说） · **数学公式让助手替您问**（学校数学单元 → 公式拆解表 → 用数字算一遍） · 用日常比喻 | 统计学角度 · 区块对话 · 实验面板 · 解答与本区块局限 · （仅有代码的区块）折叠的 Python 代码 · 确认测验2题。

**动态仪表盘：** 第1~13回每页都有将该回核心模型汇集于一屏的仪表盘（滑块 · ▶ 播放 · 4个数字卡片 · 2张图 · 解读）。在目录的综合仪表盘中，可通过回次按钮逐一切换这13个。页面均为白色背景。

每页都是单一文件，无需外部文件即可打开（仅字体来自 Google Fonts）。下载后双击即可使用。

## 数据与准确性

- 所有实验与对决的数据均为**固定种子的说明用模型**，并非真实数据。每张图都标有"示例值"与"说明用模型"标记。
- 讲义引用的企业·平台数据中，未能确认出处的未予采用，或标注为"讲义引用"。
- 金融相关回次（2·6·8）与总结页**仅供教育用途，不构成投资建议。**
- 所有数字均已重新计算；与原始资料不同之处，已在各页页脚的**"与原始资料不同之处"**中注明"原始资料的A在本页改为B"。主要项目：

| 回次 | 原始资料 | 本系列 |
|---|---|---|
| 1·10 | 学习目标·学习内容中与其他课程/回次不同的表述 | 改为正文内容 |
| 3 | 两词垃圾邮件概率 94.8% | 76.8%（朴素贝叶斯计算） |
| 4 | P(B>A) 98.7% | 99.1%（Beta分布重新计算），"置信区间" → "可信区间" |
| 6 | 贷款违约概率 1.8%，批准 | 2.5%，超过基准 → 追加审查 |
| 6 | ρ = −0.5 两资产风险"约10%" | 7.5% |
| 7 | 天气平稳分布 45·35·20% | 各1/3（双随机矩阵） |
| 7 | CLV 183,000韩元 | 141,900韩元（说明转移表后重新计算） |
| 8 | 年销售额平均 $1.6M | $1.83M |
| 9 | PPV（患病率10%）68.7% | 67.9% |
| 11 | "95%置信区间 = 真值落在其中的概率为95%" | 区分频率学派置信区间与贝叶斯可信区间 |
| 5·6·7 | 习题与其他回次题目相同 | 依据回次正文新出题 |

## 文件

```
index.html                      목차
01_…html ~ 13_…html             회차 해설 (한 파일, 그림·데이터·코드 포함)
07m_midterm_review.html         중간 요약정리 및 퀴즈
13f_final_review.html           기말 요약정리 및 퀴즈
KG_00_registry.json             시리즈 지식 그래프 등록부 (개념 ID · 한영 이름)
assets/og_series.jpg            시리즈 공유 미리보기(목차 표지 1200×630)
assets/og/cover_*.jpg           페이지별 공유 미리보기 16장
docs/IMG_PROMPTS_all.md         그림 지시문 전체 70장 (시리즈 대표 표지 · 개별 표지 16 · 칸 그림 39 · 대결 그림 13, Genspark용)
docs/COVER_PROMPTS_series.md    표지 16장만 따로 모은 지시문
docs/IMG_00_index.md            이미지 제작 명세서와 매니페스트
src/                            페이지 데이터(pages/*.py)와 빌드 도구(build/, 대시보드는 build/dash.js)
src/build/tower.py·tower.js·tower.css  3D 본사 타워 첫 화면(층·부서·방 데이터와 그리기)
src/build/add_tower.py          빌드된 회차 HTML에 타워 블록만 넣거나 갈아 끼우기
src/build/home.py               목차 첫 화면(베이지안 해설·목차 카드·건물 썸네일)과 tower.html
```

## 重新构建

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# fruitfly-lab-expressions 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 16쪽 생성
python3 src/build/add_tower.py        # (선택) 이미 빌드된 회차 HTML의 3D 타워 블록만 갈아 끼우기
python3 src/build/patch_home.py       # (선택) 이미 빌드된 index.html 첫 화면 고치기 + tower.html 만들기
python3 src/build/make_docs.py        # docs/ 생성 (src 기준 경로에 맞게 조정)
node src/build/check.js out/*.html    # 390·1280px 가로 넘침·콘솔 오류 점검 (Playwright)
```

## 出处

- 安尚宣（2025）。面向数据科学家的贝叶斯统计学第1~13回讲义稿 v2.1。各页的主要资料。
- Background literature for each episode (Bayes 1763, Metropolis 1953, Page & Brin 1999, Blei 2003, Gal & Ghahramani 2016, etc.) is included in each page's bundle as CSL-JSON, BibTeX, and RIS. Bibliographic details are marked "needs checking."

---

作者 · 安尚宣（[www.ahnboat.xyz](https://www.ahnboat.xyz)） · M-Robo 公司 CEO

角色（博士 · 助手（Haru） · 果蝇研究员 · 算盘宝）的名称、设定与绘图版权归安尚宣（个人）所有，未经许可不得使用。图像：角色包 1.3（fruitfly-lab-expressions @ 5269662），实习生西娅、茉雅及旁听者 X1~X3（@ 86d04ac）。

---

<a id="ja"></a>

# データサイエンティストのためのベイズ統計学 — 研究室解説

![博士、助手（ハル）、ショウジョウバエ研究員、アバボットが明るい研究室で概念マップを指している、シリーズの表紙](assets/og_series.jpg)

> 事前の信念から始めて、証拠が来るたびに直していく方法を、数字で学べるだろうか？

講義原稿『データサイエンティストのためのベイズ統計学』第1〜13回を**専門知識のない読者向けの研究室解説ページ**として作り直したシリーズです。博士・助手（ハル）・ショウジョウバエ研究員・アバボットが進行し、対決ではインターンのシア・モアが審判を、まだ公開されていない仲間X1・X2・X3が傍聴席を務めます（すべてのページの「研究室の仲間」紹介には9人が出てきて、X1〜X3は🔒ボタンを押すと見えます）。すべての実験をブラウザで直接動かせます。

- **すぐ見る:** https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html

## 言語

このシリーズは韓国語の原本と外国語版6種で読めます。

- 選び方：画面上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて来たとき、ブラウザの言語が対応言語であればその言語版へ移ります。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html) |
<!-- /i18n:langtable -->

## 建物を見る — P&E グローバル本社タワー（3D）

各回ページの最初の画面は、架空の多国籍企業**P&E グローバル（Prior & Evidence Global）**のソウル本社タワーです。1回が1部署、1部署が1フロアです。

- **目次（index）：** 最初の画面はベイズ統計の解説です（事前確率 × 尤度 → 事後確率、自分で試す信念の更新実験、頻度主義との比較、回ごとの目次カード）。建物はトップのサムネイルモザイクの**建物**欄と「建物で見て回る」サムネイルカードからつながっています。
- **建物を見る（[tower.html](tower.ja.html)、ロビー）：** 建物全体を3Dで示します。フロアを押すと部署の案内カードが開き、右の**フロア案内板**（エレベーターの案内板）と世界の支社の時刻（ソウル・ロンドン・ニューヨーク・シンガポール）からそのまま上がれます。
- **回の階：** 建物でその階が光ったあと外に取り出されて**フロア平面**になります。部屋がそのまま区画です（案内デスク＝3行要約、会議室①②③＝区画、状況室＝ダッシュボード、対決ホール、整理デスク、資料室）。歩く人が見回す順番に動き、部屋を押すとその区画へ降りていきます。下のエレベーターボタンで上下の階（前後の回）とロビー（目次）へ移動できます。

| 階 | 部署（協業支社） | ページ |
|---|---|---|
| R | 屋上展望台 | 期末まとめと小テスト |
| 13F | 経営戦略室・取締役会（ソウル本社） | 13 総合プロジェクト |
| 12F | グローバル店舗運営本部（ドバイ） | 12 階層ベイズ |
| 11F | メディア・ビジョンAIラボ（パリ） | 11 コンピュータビジョン |
| 10F | グローバルVOCセンター（東京） | 10 自然言語処理 |
| 9F | 顧客体験因果分析室（トロント） | 09 ベイジアンネットワーク |
| 8F | サプライチェーン・戦略企画室（ロッテルダム） | 08 モンテカルロ |
| 7M | 中間点検ラウンジ | 中間まとめとクイズ |
| 7F | 顧客ジャーニー・CRMセンター（シドニー） | 07 マルコフ連鎖 |
| 6F | 与信・リスク管理本部（ロンドン） | 06 金融リスク |
| 5F | パーソナライズ推薦チーム（シンガポール） | 05 推薦システム |
| 4F | グロース・マーケティング本部（サンフランシスコ） | 04 A/Bテスト |
| 3F | 信頼・セキュリティセンター（ダブリン） | 03 ベイズ的思考 |
| 2F | 投資戦略室（ニューヨーク） | 02 確率 |
| 1F | グローバル市場調査センター（ソウル・ニューヨーク） | 01 統計学 |
| L | ロビー・案内デスク | 建物を見る（tower.html）・目次 |

3Dは three.js（jsdelivr CDN）で描画します。読み込めない場合も右の案内パネルだけで移動できます。会社・支社の設定は説明用の架空の設定です。

## 構成（15ページ＋目次）

| ページ | タイトル | 自分でやってみること | 対決 |
|---|---|---|---|
| [index](index.ja.html) | 目次・**ベイズ統計とは？**（事前・尤度・事後、信念を更新する実験、頻度論との比較）・表紙モザイク（15ページ＋建物）・回ごとの目次カード・**建物で見て回るサムネイル → [tower.html](tower.ja.html)**・一行要点集（39）・総合ダッシュボード・概念の流れ | — | — |
| [01](01_what_is_statistics.ja.html) | 統計学とは？ — 日常のデータの話 | 打率の標準偏差・変動係数、世論調査100回、保険加入者数 | 無作為1,000人 vs 自発的2万人 |
| [02](02_probability.ja.html) | 確率とは？ — コイン投げから株式投資まで | カードの条件付き確率、相関係数とポートフォリオ、コイン1,000回 | ギャンブラーの誤謬 |
| [03](03_bayesian_thinking.ja.html) | ベイズ的な考え方 — 更新する知恵 | 1万人の点格子、スパムのナイーブベイズ、フェイクニュースの証拠連鎖 | 基準率 |
| [04](04_ab_test.ja.html) | 顧客データ分析 — A/Bテストをマスターしよう | 購買ファネル、ベイズ平均、ベータ分布 P(B>A) | 初日の判断 vs 十分な標本 |
| [05](05_recommender.ja.html) | 推薦システムの秘密 — パーソナライズの科学 | アソシエーション規則、クリック vs 視聴時間、コサイン協調フィルタリング | 人気順 vs 協調フィルタリング |
| [06](06_financial_risk.ja.html) | 金融リスク分析 — 不確実性を扱う方法 | 融資の尤度比、仮想ニュース、ポートフォリオ | 分散 vs 集中（条件付き） |
| [07](07_markov_chain.ja.html) | マルコフ連鎖 — 状態変化の予測 | 定常分布、PageRank、顧客生涯価値 | 今の売上 vs 継続率 |
| [07m](07m_midterm_review.ja.html) | **中間まとめと小テスト**（1〜7回） | 講義問題32問、業務計算7問、回ごとのスコア | — |
| [08](08_monte_carlo.ja.html) | モンテカルロ・シミュレーション — 複雑な問題の解法 | 価値 P10・P50・P90、サプライチェーン、π、MCMC | 100回 vs 1万回 |
| [09](09_bayesian_network.ja.html) | ベイジアンネットワーク — 因果関係を探す | メールのファネル、診断のPPV、満足要因のネット | 交絡要因 |
| [10](10_nlp_bayes.ja.html) | 自然言語処理 — テキストデータのベイズ分析 | レビューの感情、世論比率の信用区間、トピック判定 | 単語一つの規則 vs ナイーブベイズ |
| [11](11_bayesian_vision.ja.html) | 画像とメディア — ベイジアンコンピュータビジョン | ハッシュタグの事後確率、X線の2×2、MCドロップアウト | 一度の予測 vs 揺らぎを見る |
| [12](12_hierarchical_bayes.ja.html) | 企業データ分析 — 階層ベイズモデル | ポアソン、店舗・地域の縮約、評価者の補正 | 別々 vs 階層 |
| [13](13_capstone.ja.html) | 総合プロジェクト — 実践データサイエンス | ディリクレ分割、アプリのA/B、シナリオ | すぐ適用 vs 段階的（条件付き） |
| [13f](13f_final_review.ja.html) | **期末まとめと小テスト**（8〜13回） | 講義問題30問、業務計算6問、回ごとのスコア | — |

対決の結果はショウジョウバエの勝ち7・アバボットの勝ち4・条件付き2で、「疑うだけで勝てる」という誤解が生じないように分けました。

## 各回ページの構成（非専攻者向け）

**3D本社タワー（この階の平面と見て回る順番）** → 表紙 → ヒーロー → **初めての方へ — このページを3行で**（読む道しるべ・折りたたみ内容をすべて開く）→ 登場人物 → なぜこのテーマか → 全体像 → 区画①②③ → **一目でわかるダッシュボード** → 対決 → 整理 → アウトロ → 知識索引 → オントロジー・書誌パッケージ → フッター。

区画ごとに（2026-11-11 初心者向け改訂）：**この区画で持ち帰る一つのこと**（一行の要点）・**なぜこの方法を使うのか**（問題状況 → 前の方法の限界 → 解決 → やさしく言えば）・**数式が苦手な助手が代わりに聞きます**（学校の数学の単元 → 式の部品表 → 数字で一度やってみる）・日常でいえば | 統計では・区画の会話・実験パネル・解き方とこの区画の限界・（コードのある区画だけ）折りたたんだPythonコード・確認クイズ2問。

**動的ダッシュボード：** 1〜13回の各ページには、その回の核心モデルを一画面にまとめたダッシュボードがあります（スライダー・▶再生・数値カード4つ・図2つ・解釈）。目次の総合ダッシュボードでは回のボタンで13個を切り替えられます。画面はすべて白背景です。

各ページは一つのファイルで、外部ファイルなしで開けます（フォントのみ Google Fonts）。ダウンロードしてダブルクリックするだけでも大丈夫です。

## データと正確性

- すべての実験・対決のデータは**シードを固定した説明用モデル**で、実データではありません。図には毎回「例示値」「説明用モデル」の印があります。
- 講義が引用した企業・プラットフォームの数値のうち、出典を確認できなかったものは使わないか「講義引用」と表示しました。
- 金融の回（2・6・8）と要約ページは**教育用であり、投資助言ではありません。**
- 数値はすべて計算し直し、原資料と異なる箇所は各ページのフッターの**「原資料と異なる書き方」**に「原資料のAをこのページではBに変えます」と記しました。主な項目：

| 回 | 原資料 | このシリーズ |
|---|---|---|
| 1·10 | 学習目標・学習内容と異なる課程・回の文言 | 本文の内容に合わせて変更 |
| 3 | 二語スパムの確率 94.8% | 76.8%（ナイーブベイズで計算） |
| 4 | P(B>A) 98.7% | 99.1%（ベータ分布で再計算）、「信頼区間」→「信用区間」 |
| 6 | 融資の延滞確率 1.8%、承認 | 2.5%、基準超過 → 追加審査 |
| 6 | ρ = −0.5 の二資産リスク「約10%」 | 7.5% |
| 7 | 天気の定常分布 45・35・20% | 各1/3（二重確率行列） |
| 7 | CLV 183,000ウォン | 141,900ウォン（遷移表を明示して再計算） |
| 8 | 年間売上の平均 $1.6M | $1.83M |
| 9 | PPV（有病率10%）68.7% | 67.9% |
| 11 | 「95%信頼区間 = 真の値がある確率95%」 | 頻度論の信頼区間とベイズの信用区間を区別 |
| 5·6·7 | 問題演習が他の回の問題と同じ | 回の本文から新しい問題を作成 |

## ファイル

```
index.html                      목차
01_…html ~ 13_…html             회차 해설 (한 파일, 그림·데이터·코드 포함)
07m_midterm_review.html         중간 요약정리 및 퀴즈
13f_final_review.html           기말 요약정리 및 퀴즈
KG_00_registry.json             시리즈 지식 그래프 등록부 (개념 ID · 한영 이름)
assets/og_series.jpg            시리즈 공유 미리보기(목차 표지 1200×630)
assets/og/cover_*.jpg           페이지별 공유 미리보기 16장
docs/IMG_PROMPTS_all.md         그림 지시문 전체 70장 (시리즈 대표 표지 · 개별 표지 16 · 칸 그림 39 · 대결 그림 13, Genspark용)
docs/COVER_PROMPTS_series.md    표지 16장만 따로 모은 지시문
docs/IMG_00_index.md            이미지 제작 명세서와 매니페스트
src/                            페이지 데이터(pages/*.py)와 빌드 도구(build/, 대시보드는 build/dash.js)
src/build/tower.py·tower.js·tower.css  3D 본사 타워 첫 화면(층·부서·방 데이터와 그리기)
src/build/add_tower.py          빌드된 회차 HTML에 타워 블록만 넣거나 갈아 끼우기
src/build/home.py               목차 첫 화면(베이지안 해설·목차 카드·건물 썸네일)과 tower.html
```

## 再ビルド

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# fruitfly-lab-expressions 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 16쪽 생성
python3 src/build/add_tower.py        # (선택) 이미 빌드된 회차 HTML의 3D 타워 블록만 갈아 끼우기
python3 src/build/patch_home.py       # (선택) 이미 빌드된 index.html 첫 화면 고치기 + tower.html 만들기
python3 src/build/make_docs.py        # docs/ 생성 (src 기준 경로에 맞게 조정)
node src/build/check.js out/*.html    # 390·1280px 가로 넘침·콘솔 오류 점검 (Playwright)
```

## 出典

- 安尚宣（2025）。データサイエンティストのためのベイズ統計学 第1〜13回 講義原稿 v2.1。各ページの主な資料。
- Background literature for each episode (Bayes 1763, Metropolis 1953, Page & Brin 1999, Blei 2003, Gal & Ghahramani 2016, etc.) is included in each page's bundle as CSL-JSON, BibTeX, and RIS. Bibliographic details are marked "needs checking."

---

文 · 安尚宣（[www.ahnboat.xyz](https://www.ahnboat.xyz)）· (株)M-Robo 代表

キャラクター（博士・助手（ハル）・ショウジョウバエ研究員・アバボット）の名前・設定・絵の著作権は安尚宣（個人）にあり、許可なく使用できません。絵：キャラクターパック 1.3（fruitfly-lab-expressions @ 5269662）、インターンのシア・モアと傍聴者X1〜X3（@ 86d04ac）。

---

<a id="uz"></a>

# Maʼlumot olimlari uchun Bayes statistikasi — tadqiqot sharhi

![Doktor, Yordamchi (Haru), Meva pashshasi tadqiqotchisi va AbaBot yorugʻ laboratoriyada tushuncha xaritasini koʻrsatmoqda — seriya muqovasi](assets/og_series.jpg)

> Oldindan ishonchdan boshlab, har bir yangi dalil kelganda uni qanday o'zgartirishni raqamlar bilan o'rganish mumkinmi?

«Maʼlumot fanchilari uchun Bayes statistikasi» ma'ruza matnining 1–13-darslarini **noxassislar uchun laboratoriya sharhi sahifalari** shaklida qayta yaratilgan seriya. Doktor, Yordamchi (Haru), Meva pashshasi tadqiqotchisi va AbaBot olib boradi; bellashuvlarda stajyor Sia va Moa hakam, hali oshkor etilmagan X1, X2, X3 esa tomoshabin boʻlib oʻtiradi (har bir sahifadagi «Laboratoriya aʼzolari» boʻlimida toʻqqiz aʼzo koʻrsatilgan, X1–X3 esa 🔒 tugmasini bosgandan keyin koʻrinadi). Barcha tajribalarni brauzerda oʻzingiz ishga tushirishingiz mumkin.

- **Bevosita koʻrish:** https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html

## Til

Bu seriyani koʻrib chiqish mumkin: asl koreys tilida va 6 ta chet tilida.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katakchasidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi kirganda, brauzer tili qoʻllab-quvvatlangan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tilli fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html) |
<!-- /i18n:langtable -->

## Binoni koʻrish — P&E global bosh ofis minorasi (3D)

Darslar sahifasining birinchi ekrani uydirma koʻp millatli kompaniya **P&E global (Prior & Evidence Global)** Seul bosh ofis minorasidir. Bir dars — bir boʻlim, bir boʻlim — bir qavat.

- **Mundarija (index):** birinchi ekran Bayes statistikasi sharhidir (apriori ehtimollik × oʻxshashlik → aposteriori ehtimollik, oʻzingiz sinab koʻradigan ishonchni yangilash tajribasi, chastotachilik bilan solishtirish, darslar boʻyicha kartalar). Bino bosh sahifadagi mozaikaning «Bino» katagi va «Bino boʻylab sayr» kartasi orqali ochiladi.
- **Binoni koʻrish ([tower.html](tower.uz.html), lobbi):** butun binoni 3D da koʻrsatadi. Qavatni bosganda boʻlim izoh kartasi ochiladi, oʻng tomondagi **qavat koʻrsatkichi** (lift taxtasi) va jahon filiallari vaqti (Seul, London, Nyu-York, Singapur) orqali bevosita yuqoriga chiqish mumkin.
- **Qavat sahifasi:** Binoda bu qavat yoritilgach, tashqariga olinib **qavat rejasi**ga aylanadi. Xona shu sahifaning boʻlimi boʻladi (axborot stoli=3 qatorli xulosa, yigʻilish xonalari ①②③=boʻlimlar, vaziyat xonasi=boshqaruv paneli, bellashuv zali, tartiblash stoli, arxiv). Yurgan odam koʻrib chiqqan tartibda harakat qiladi, xonani bossangiz oʻsha boʻlimga tushasiz. Pastdagi lift tugmalari bilan yuqori va pastki qavatlar (oldingi va keyingi boʻlimlar) hamda lobbiga (mundarijaga) oʻtasiz.

| qavat | boʻlim (hamkor filial) | sahifa |
|---|---|---|
| R | tomdagi kuzatuv maydoni | Yakuniy xulosa va test |
| 13F | Strategiya boshqarmasi · Direktorlar kengashi (Seul bosh ofisi) | 13 Yakuniy loyiha |
| 12F | Global doʻkon boshqaruvi boshqarmasi (Dubay) | 12 Ierarxik Bayes |
| 11F | Media va koʻrish AI laboratoriyasi (Parij) | 11 Kompyuter koʻrishi |
| 10F | Global VOC markazi (Tokio) | 10 Tabiiy tilni qayta ishlash |
| 9F | Mijoz tajribasi sabab-oqibat tahlili boʻlimi (Toronto) | 09 Bayes tarmogʻi |
| 8F | Taʼminot zanjiri va strategik rejalashtirish boʻlimi (Rotterdam) | 08 Monte-Karlo |
| 7M | Oraliq tekshiruv lounji | Oraliq xulosa va test |
| 7F | Mijoz safari va CRM markazi (Sidney) | 07 Markov zanjiri |
| 6F | Kredit va risk boshqaruvi boshqarmasi (London) | 06 Moliyaviy risk |
| 5F | Shaxsiylashtirilgan tavsiya jamoasi (Singapur) | 05 Tavsiya tizimlari |
| 4F | Oʻsish marketingi boshqarmasi (San-Fransisko) | 04 A/B test |
| 3F | Ishonch va xavfsizlik markazi (Dublin) | 03 Bayes tafakkuri |
| 2F | Investitsiya strategiyasi boʻlimi (Nyu-York) | 02 Ehtimollik |
| 1F | Global bozor tadqiqoti markazi (Seul · Nyu-York) | 01 Statistika |
| L | Lobbi · axborot stoli | Binoni koʻrish (tower.html) · mundarija |

3D three.js (jsdelivr CDN) bilan chiziladi. Yuklanmasa ham oʻng tomondagi yoʻriqnoma orqali oddiygina harakatlanishingiz mumkin. Kompaniya va filial sozlamalari tushuntirish uchun oʻylab topilgan.

## Tuzilishi (15 sahifa + mundarija)

| sahifa | Sarlavha | Oʻzingiz qiling | Bellashuv |
|---|---|---|---|
| [index](index.uz.html) | Mundarija · **Bayes statistikasi nima?** (oldingi, ehtimollik, keyingi; ishonchni oʻzgartirish tajribasi; chastotachilik bilan solishtirish) · muqova mozaikasi (15 sahifa + bino) · har bir qavatning mundarija kartochkasi · **binoni koʻrish miniatyurasi → [tower.html](tower.uz.html)** · bir qatorli asosiy fikrlar toʻplami (39) · umumiy boshqaruv paneli · tushunchalar oqimi | — | — |
| [01](01_what_is_statistics.uz.html) | Statistika nima? — kundalik hayotdagi ma’lumotlar haqida hikoya | Zarbalar oʻrtacha oʻzgaruvchanligi va variatsiya koeffitsienti, 100 marta saylov soʻrovi, sugʻurta mijozlari soni | Tasodifiy 1 000 kishi va ixtiyoriy 20 000 kishi |
| [02](02_probability.uz.html) | Ehtimollik nima? — tanga tashlashdan aktsiya investitsiyasigacha | Karta shartli ehtimoli, korrelyatsiya va portfel, tanga 1 000 marta | Qimorbozning xatosi |
| [03](03_bayesian_thinking.uz.html) | Bayes tafakkuri — yangilanuvchi donolik | 10 000 kishilik nuqta toʻri, spam naiv Bayes, soxta xabar dalil zanjiri | Asosiy stavka |
| [04](04_ab_test.uz.html) | Mijoz ma'lumotlarini tahlil qilish — A/B testni o'zlashtirish | Xarid voronkasi, Bayes oʻrtachasi, Beta taqsimoti P(B>A) | Birinchi kunlik qaror va yetarli namuna |
| [05](05_recommender.uz.html) | Tavsiya tizimining siri — shaxsiylashtirish fani | Assotsiatsiya qoidalari, bosish va koʻrish vaqti, kosinus hamkorlikdagi filtrlash | Mashhurlik boʻyicha va hamkorlikdagi filtrlash |
| [06](06_financial_risk.uz.html) | Moliyaviy xavf tahlili — noaniqlik bilan ishlash | Kredit olish nisbati, soxta yangiliklar, portfel | Diversifikatsiya va konsentratsiya (shartli) |
| [07](07_markov_chain.uz.html) | Markov zanjiri — holat oʻzgarishini bashorat qilish | Normal taqsimot, PageRank, mijozning umr boʻyi qiymati | Hozirgi savdo va saqlanish darajasi |
| [07m](07m_midterm_review.uz.html) | **Oraliq xulosa va test** (1–7 boʻlim) | Darslikda 32 ta savol, 7 ta amaliy hisob masalasi, boʻlimlar boʻyicha ball | — |
| [08](08_monte_carlo.uz.html) | Monte-Karlo simulyatsiyasi — murakkab muammolar yechimi | Qiymat P10·P50·P90, taʼminot zanjiri, π, MCMC | 100 marta va 10 000 marta |
| [09](09_bayesian_network.uz.html) | Bayes tarmogʻi — sabab-oqibatni topish | Elektron pochta voronkasi, tashxis PPV, qanoatlanish omillari toʻri | Chalgʻituvchi omillar |
| [10](10_nlp_bayes.uz.html) | Tabiiy tilni qayta ishlash — matn maʼlumotlarining Bayes tahlili | Sharhlar hissiyoti, fikr ulushi ishonch oraligʻi, mavzuni aniqlash | Bitta soʻz qoidasi va naiv Bayes |
| [11](11_bayesian_vision.uz.html) | Tasvir va media — Bayes kompyuter koʻrishi | Xeshteg keyingi ehtimoli, X-ray 2×2, MC dropout | Bir marta bashorat va tebranishni koʻrish |
| [12](12_hierarchical_bayes.uz.html) | Korporativ maʼlumotlar tahlili — ierarxik Bayes modeli | Puasson, doʻkon va hudud siljishi, baholovchini tuzatish | Alohida va ierarxik |
| [13](13_capstone.uz.html) | Yakuniy loyiha — amaliy data science | Dirixle segmentatsiyasi, ilova A/B, stsenariylar | Darhol qoʻllash va bosqichma-bosqich (shartli) |
| [13f](13f_final_review.uz.html) | **Yakuniy xulosa va test** (8–13 boʻlim) | Darslikda 30 ta savol, 6 ta amaliy hisob masalasi, boʻlimlar boʻyicha ball | — |

Bellashuv natijalari: Pashsha gʻolib 7 · AbaBot gʻolib 4 · shartli 2 — «faqat shubha qilsang yutasan» degan noto‘g‘ri tushuncha paydo boʻlmasligi uchun ajratilgan.

## Har bir boʻlim sahifasining tuzilishi (boshlovchilar uchun)

**3D bosh ofis binosi (bu qavat rejasi va koʻrish tartibi)** → muqova → kirish → **Birinchi marta kelganlarga — bu sahifa 3 qatorda**(oʻqish yoʻli · yashirin mazmunni ochish) → qahramonlar → nega bu mavzu → umumiy rasm → xonalar ①②③ → **bir qarashda boshqaruv paneli** → bellashuv → xulosa → xotima → bilimlar indeksi → ontologiya va bibliografiya toʻplami → pastki qism.

Har bir xonada (2026-11-11, boshlovchilar uchun qayta koʻrib chiqilgan): **bu xonadan olinadigan bitta narsa** (bir qatorli asosiy fikr) · **nega shu usul kerak** (muammo → oldingi usulning chegarasi → yechim → oddiy tilda) · **matematik formulalardan qoʻrqadigan yordamchi oʻrniga soʻraydi** (maktab matematikasi mavzusi → formula boʻlaklari jadvali → sonlarda bir marta hisoblash) · kundalik hayotda | statistikada · xona suhbati · tajriba paneli · yechim va bu xonaning chegaralari · (faqat kodli xonalarda) yigʻilgan Python kodi · tekshiruv testi, 2 savol.

**Dinamik boshqaruv paneli:** 1–13 boʻlim sahifalarining har birida oʻsha boʻlimning asosiy modeli bir ekranda jamlangan boshqaruv paneli bor (slayderlar · ▶ ijro · 4 ta raqamli karta · 2 ta rasm · izoh). Mundarijadagi umumiy boshqaruv panelida boʻlim tugmalari bilan 13 tasini almashtirib koʻrish mumkin. Ekranlar hammasi oq fonda.

Har bir sahifa bitta fayl boʻlib, tashqi fayllarsiz ochiladi (faqat shriftlar Google Fonts). Yuklab olib ikki marta bosish ham mumkin.

## Maʼlumotlar va aniqlik

- Barcha tajriba va bellashuvlarning maʼlumotlari **urugʻi qat’iy belgilangan tushuntirish modellari** boʻlib, haqiqiy maʼlumot emas. Har bir rasmda «Misol qiymatlar», «Tushuntirish modeli» belgisi bor.
- Darslikda keltirilgan kompaniya va platforma koʻrsatkichlaridan manbasi tekshirilmagani yozilmagan yoki «darslik keltirgan» deb belgilangan.
- Moliyaviy boʻlimlar (2·6·8) va xulosa sahifalari **faqat taʼlim maqsadida, investitsiya maslahati emas.**
- Barcha raqamlar qayta hisoblangan; asl maʼlumotdan farq qiladigan joylar har bir sahifa pastidagi **«Asl maʼlumotdan farqli joylar»**da «asl maʼlumotdagi A bu sahifada B bilan almashtiriladi» shaklida yozilgan. Asosiy bandlar:

| Boʻlim | Asl maʼlumot | Bu seriyada |
|---|---|---|
| 1·10 | Oʻquv maqsadi/mazmuni boshqa kurs/boʻlim matni boʻlgan joyda | Asosiy matn mazmuniga almashtirildi |
| 3 | Ikki soʻzli spam ehtimoli 94.8% | 76.8% (naiv Bayes hisobi) |
| 4 | P(B>A) 98.7% | 99.1% (Beta taqsimoti qayta hisoblandi), «ishonch oraligʻi» → «ishonch oraligʻi (kredit)» |
| 6 | Kredit qarzdorlik ehtimoli 1.8%, tasdiqlandi | 2.5%, chegaradan oshdi → qoʻshimcha tekshiruv |
| 6 | ρ = −0.5 ikki aktiv xavfi «taxminan 10%» | 7.5% |
| 7 | Ob-havo normal taqsimoti 45·35·20% | Har biri 1/3 (ikki tomonlama ehtimollik matritsasi) |
| 7 | CLV 183 000 won | 141 900 won (o‘tish jadvali ochilib qayta hisoblangan) |
| 8 | Yillik savdo oʻrtacha $1.6M | $1.83M |
| 9 | PPV (kasallik tarqalishi 10%) 68.7% | 67.9% |
| 11 | «95% ishonch oraligʻi = haqiqiy qiymat boʻlish ehtimoli 95%» | Chastotachilik ishonch oraligʻi va Bayes ishonch oraligʻi farqlandi |
| 5·6·7 | Masala yechimi boshqa boʻlim savollari bilan bir xil | Boʻlim matni asosida yangi savollar |

## Fayllar

```
index.html                      목차
01_…html ~ 13_…html             회차 해설 (한 파일, 그림·데이터·코드 포함)
07m_midterm_review.html         중간 요약정리 및 퀴즈
13f_final_review.html           기말 요약정리 및 퀴즈
KG_00_registry.json             시리즈 지식 그래프 등록부 (개념 ID · 한영 이름)
assets/og_series.jpg            시리즈 공유 미리보기(목차 표지 1200×630)
assets/og/cover_*.jpg           페이지별 공유 미리보기 16장
docs/IMG_PROMPTS_all.md         그림 지시문 전체 70장 (시리즈 대표 표지 · 개별 표지 16 · 칸 그림 39 · 대결 그림 13, Genspark용)
docs/COVER_PROMPTS_series.md    표지 16장만 따로 모은 지시문
docs/IMG_00_index.md            이미지 제작 명세서와 매니페스트
src/                            페이지 데이터(pages/*.py)와 빌드 도구(build/, 대시보드는 build/dash.js)
src/build/tower.py·tower.js·tower.css  3D 본사 타워 첫 화면(층·부서·방 데이터와 그리기)
src/build/add_tower.py          빌드된 회차 HTML에 타워 블록만 넣거나 갈아 끼우기
src/build/home.py               목차 첫 화면(베이지안 해설·목차 카드·건물 썸네일)과 tower.html
```

## Qayta qurish

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# fruitfly-lab-expressions 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 16쪽 생성
python3 src/build/add_tower.py        # (선택) 이미 빌드된 회차 HTML의 3D 타워 블록만 갈아 끼우기
python3 src/build/patch_home.py       # (선택) 이미 빌드된 index.html 첫 화면 고치기 + tower.html 만들기
python3 src/build/make_docs.py        # docs/ 생성 (src 기준 경로에 맞게 조정)
node src/build/check.js out/*.html    # 390·1280px 가로 넘침·콘솔 오류 점검 (Playwright)
```

## Manba

- Ahn Sangsun (2025). Maʼlumotlar olimi uchun Bayes statistikasi, 1–13 boʻlim ma’ruza matni v2.1. Har bir sahifaning asosiy manbasi.
- Background literature for each episode (Bayes 1763, Metropolis 1953, Page & Brin 1999, Blei 2003, Gal & Ghahramani 2016, etc.) is included in each page's bundle as CSL-JSON, BibTeX, and RIS. Bibliographic details are marked "needs checking."

---

Muallif · Ahn Sangsun ([www.ahnboat.xyz](https://www.ahnboat.xyz)) · M-Robo kompaniyasi rahbari

Qahramonlarning (Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot) ismlari, sozlamalari va rasmlarining mualliflik huquqi Ahn Sangsunga (shaxsan) tegishli va ruxsatsiz foydalanib boʻlmaydi. Rasmlar: qahramonlar toʻplami 1.3 (fruitfly-lab-expressions @ 5269662), stajyor Sia va Moa hamda tomoshabinlar X1–X3 (@ 86d04ac).

---

<a id="ru"></a>

# Байесовская статистика для специалистов по данным — лабораторный разбор

![Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот в светлой лаборатории указывают на карту понятий — обложка серии](assets/og_series.jpg)

> Можно ли научиться в числах тому, как, начав с исходного убеждения, менять его по мере поступления новых доказательств?

Серия — это «лабораторный разбор» конспектов «Байесовская статистика для специалистов по данным» (уроки 1–13), переработанный для читателей без технического бэкграунда. Ведут Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот; в поединках судьями выступают стажёры Сия и Моа, а девять сотрудников лаборатории, включая секретных X1, X2, X3 (откроются по кнопке 🔒), сидят в зрительном зале (все они представлены в разделе «Знакомство с сотрудниками» на каждой странице). Все эксперименты можно запустить в браузере.

- **Открыть сразу:** https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html

## Язык

Серия доступна на корейском (оригинал) и шести переводах.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на переводную версию. Если вы открыли переводной адрес напрямую, он откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу, например, `?lang=en`.
- Файлы переводов имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html) |
<!-- /i18n:langtable -->

## Осмотр здания — головной офис P&E Global (3D)

Первый экран страниц уроков — это вымышленный головной офис **P&E Global (Prior & Evidence Global)**, международной компании. Один урок — один отдел, один отдел — один этаж.

- **Оглавление (index):** первый экран — это обзор байесовской статистики (априорная вероятность × правдоподобие → апостериорная вероятность, интерактивный эксперимент с пересмотром убеждений, сравнение с частотным подходом, карточки уроков). Здание открывается через плитку «Здание» в мозаике вступления и через миниатюру «Осмотр здания».
- **Осмотр здания ([tower.html](tower.ru.html), холл):** показывает всё здание в 3D. Нажмите на этаж — откроется карточка отдела; справа **табличка этажей** (как в лифте) и время в мировых филиалах (Сеул, Лондон, Нью-Йорк, Сингапур) помогут быстро подняться.
- **Страница этажа:** после того как этаж здания засиял, его выносят наружу и он становится **планом этажа**. Каждая комната — это отдельная секция (стойка ресепшн = сводка в 3 строках, переговорные ①②③ = секции, пульт = дашборд, зал поединков, стол итогов, архив). Ходите по ним в том порядке, в каком их осматривает посетитель; нажмите на комнату — и вы спуститесь в эту секцию. Кнопки лифта внизу переносят на этаж выше и ниже (предыдущая и следующая глава) и в вестибюль (оглавление).

| этаж | Отдел (отделение-партнёр) | стр. |
|---|---|---|
| R | Смотровая площадка на крыше | Итоговое резюме и тест |
| 13F | Стратегический отдел · Совет директоров (головной офис, Сеул) | 13 Комплексный проект |
| 12F | Глобальный отдел управления магазинами (Дубай) | 12 Иерархический байесовский анализ |
| 11F | Лаборатория медиа и ИИ для зрения (Париж) | 11 Компьютерное зрение |
| 10F | Глобальный центр VOC (Токио) | 10 Обработка естественного языка |
| 9F | Лаборатория причинного анализа клиентского опыта (Торонто) | 09 Байесовские сети |
| 8F | Отдел цепочек поставок и стратегического планирования (Роттердам) | 08 Монте-Карло |
| 7M | Лаунж промежуточной проверки | Промежуточное резюме и квиз |
| 7F | Центр клиентского пути и CRM (Сидней) | 07 Марковские цепи |
| 6F | Управление кредитами и рисками (Лондон) | 06 Финансовый риск |
| 5F | Команда персонализированных рекомендаций (Сингапур) | 05 Рекомендательные системы |
| 4F | Блок growth-маркетинга (Сан-Франциско) | 04 A/B-тесты |
| 3F | Центр доверия и безопасности (Дублин) | 03 Байесовское мышление |
| 2F | Отдел инвестиционной стратегии (Нью-Йорк) | 02 Вероятность |
| 1F | Глобальный центр маркетинговых исследований (Сеул · Нью-Йорк) | 01 Статистика |
| L | Вестибюль · стойка ресепшн | Просмотр здания (tower.html) · оглавление |

3D рисуется с помощью three.js (CDN jsdelivr). Если его не удаётся загрузить, перемещаться можно и только по указателю справа. Настройки компании и отделений — вымышленные, для объяснения.

## Состав (15 страниц + оглавление)

| стр. | Название | Попробуйте сами | Поединок |
|---|---|---|---|
| [index](index.ru.html) | Оглавление · **Что такое байесовская статистика?** (априорное, правдоподобие, апостериорное; эксперимент с исправлением убеждений; сравнение с частотным подходом) · мозаика обложки (15 страниц + здание) · карточки оглавления по главам · **миниатюра обзора здания → [tower.html](tower.ru.html)** · сборник ключевых мыслей в одну строку (39) · сводный дашборд · схема понятий | — | — |
| [01](01_what_is_statistics.ru.html) | Что такое статистика? — истории из повседневных данных | Стандартное отклонение и коэффициент вариации средних бэттинга, 100 опросов, число застрахованных | 1 000 случайных людей против 20 000 добровольцев |
| [02](02_probability.ru.html) | Что такое вероятность? — от бросания монеты до инвестиций в акции | Условная вероятность по картам, корреляция и портфель, 1 000 бросков монеты | Ошибка игрока |
| [03](03_bayesian_thinking.ru.html) | Байесовский подход — мудрость обновления | Точечная сетка на 10 000 человек, наивный байес для спама, цепочка улик фейковых новостей | Базовая частота |
| [04](04_ab_test.ru.html) | Анализ клиентских данных — освоение A/B-тестов | Воронка покупок, байесовское среднее, бета-распределение P(B>A) | Решение в первый день против достаточной выборки |
| [05](05_recommender.ru.html) | Секрет рекомендательных систем — наука персонализации | Правила ассоциаций, клик против времени просмотра, коллаборативная фильтрация по косинусу | По популярности против коллаборативной фильтрации |
| [06](06_financial_risk.ru.html) | Анализ финансовых рисков — как работать с неопределённостью | Отношение правдоподобий для кредита, гипотетические новости, портфель | Диверсификация против концентрации (условная) |
| [07](07_markov_chain.ru.html) | Цепь Маркова — прогноз изменения состояний | Стационарное распределение, PageRank, пожизненная ценность клиента | Текущая выручка против удержания |
| [07m](07m_midterm_review.ru.html) | **Промежуточное резюме и тест** (главы 1–7) | 32 вопроса из учебного пособия, 7 рабочих расчётов, баллы по главам | — |
| [08](08_monte_carlo.ru.html) | Монте-Карло-симуляция — решение сложных задач | Ценность P10·P50·P90, цепочка поставок, π, MCMC | 100 раз против 10 000 раз |
| [09](09_bayesian_network.ru.html) | Байесовская сеть — поиск причинных связей | Воронка email-рассылки, диагностический PPV, сеть факторов удовлетворённости | Смешивающий фактор |
| [10](10_nlp_bayes.ru.html) | Обработка естественного языка — байесовский анализ текстовых данных | Тональность отзывов, доверительный интервал доли мнений, определение темы | Правило по одному слову против наивного байеса |
| [11](11_bayesian_vision.ru.html) | Изображения и медиа — байесовское компьютерное зрение | Апостериорная вероятность хэштега, 2×2 для рентгена, MC-dropout | Одно предсказание против просмотра разброса |
| [12](12_hierarchical_bayes.ru.html) | Анализ бизнес-данных — иерархическая байесовская модель | Пуассон, сжатие по магазинам и регионам, калибровка оценщиков | Отдельно против иерархии |
| [13](13_capstone.ru.html) | Итоговый проект — практическая наука о данных | Сегментация по Дирихле, A/B для приложения, сценарии | Сразу применить против пошагового (условная) |
| [13f](13f_final_review.ru.html) | **Итоговое резюме и тест** (главы 8–13) | 30 вопросов из учебного пособия, 6 рабочих расчётов, баллы по главам | — |

Итоги поединка: дрозофила победила 7 раз, АбаБот — 4, условных — 2, поэтому разделено так, чтобы не возникло ошибочного вывода, что «достаточно сомневаться, чтобы выиграть».

## Структура страницы каждой главы (для неспециалистов)

**3D-башня головного офиса (план этого этажа и порядок осмотра)** → обложка → вступление → **Тем, кто здесь впервые — эта страница в 3 строках** (путеводитель по чтению · раскрыть всё) → персонажи → почему эта тема → общая картина → секции ①②③ → **дашборд одним взглядом** → поединок → итоги → финал → индекс знаний → пакет онтологии и библиографии → подвал.

В каждой секции (обновление 2026-11-11 для начинающих): **одна вещь, которую стоит забрать из этой секции** (ключевая мысль в одну строку) · **зачем нужен этот метод** (проблема → ограничение предыдущего метода → решение → проще говоря) · **ассистент, которому трудно с формулами, спрашивает за вас** (тема школьной математики → таблица частей формулы → разбор на числах) · В быту | В статистике · диалог секции · панель экспериментов · разбор и ограничения секции · (только для секций с кодом) свёрнутый код Python · 2 вопроса для проверки.

**Динамические дашборды:** на каждой странице глав 1–13 есть дашборд с ключевыми моделями главы на одном экране (ползунки · ▶ воспроизведение · 4 числовые карточки · 2 графика · интерпретация). В сводном дашборде оглавления кнопками глав можно переключаться между 13 вариантами. Все экраны на белом фоне.

Каждая страница — один файл, открывается без внешних файлов (только шрифты Google Fonts). Можно скачать и открыть двойным щелчком.

## Данные и точность

- Данные всех экспериментов и поединков — **модели для объяснения с фиксированным seed**, а не реальные данные. На каждом графике стоит пометка «примерные значения», «модель для объяснения».
- Числа о компаниях и платформах из учебного пособия, источник которых не удалось проверить, не использованы или помечены «цитата из пособия».
- Финансовые главы (2·6·8) и итоговые страницы — **для обучения, не инвестиционная консультация.**
- Все числа пересчитаны заново; места, где текст отличается от исходника, записаны в подвале каждой страницы под заголовком **«Где я отошёл от исходника»** в виде «в исходнике A, на этой странице — B». Основные пункты:

| Урок | Исходник | В этой серии |
|---|---|---|
| 1·10 | Фразы о целях и содержании обучения из другого курса/главы | Заменено на содержание основного текста |
| 3 | Вероятность спама для двух слов 94,8% | 76,8% (расчёт наивного байеса) |
| 4 | P(B>A) 98.7% | 99,1% (пересчёт бета-распределением), «доверительный интервал» → «кредитный интервал» |
| 6 | Вероятность просрочки кредита 1,8%, одобрено | 2,5%, выше порога → дополнительная проверка |
| 6 | ρ = −0,5, риск двух активов «около 10%» | 7.5% |
| 7 | Нормальное распределение погоды 45·35·20% | По 1/3 (дважды стохастическая матрица) |
| 7 | CLV 183 000 вон | 141 900 вон (пересчитано с раскрытием таблицы переходов) |
| 8 | Средняя годовая выручка $1,6M | $1.83M |
| 9 | PPV (распространённость 10%) 68,7% | 67.9% |
| 11 | «95% доверительный интервал = вероятность 95%, что истинное значение внутри» | Различение частотного доверительного интервала и байесовского кредитного интервала |
| 5·6·7 | Решение задач совпадает с вопросами других глав | Новые вопросы на основе текста главы |

## Файлы

```
index.html                      목차
01_…html ~ 13_…html             회차 해설 (한 파일, 그림·데이터·코드 포함)
07m_midterm_review.html         중간 요약정리 및 퀴즈
13f_final_review.html           기말 요약정리 및 퀴즈
KG_00_registry.json             시리즈 지식 그래프 등록부 (개념 ID · 한영 이름)
assets/og_series.jpg            시리즈 공유 미리보기(목차 표지 1200×630)
assets/og/cover_*.jpg           페이지별 공유 미리보기 16장
docs/IMG_PROMPTS_all.md         그림 지시문 전체 70장 (시리즈 대표 표지 · 개별 표지 16 · 칸 그림 39 · 대결 그림 13, Genspark용)
docs/COVER_PROMPTS_series.md    표지 16장만 따로 모은 지시문
docs/IMG_00_index.md            이미지 제작 명세서와 매니페스트
src/                            페이지 데이터(pages/*.py)와 빌드 도구(build/, 대시보드는 build/dash.js)
src/build/tower.py·tower.js·tower.css  3D 본사 타워 첫 화면(층·부서·방 데이터와 그리기)
src/build/add_tower.py          빌드된 회차 HTML에 타워 블록만 넣거나 갈아 끼우기
src/build/home.py               목차 첫 화면(베이지안 해설·목차 카드·건물 썸네일)과 tower.html
```

## Пересобрать

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# fruitfly-lab-expressions 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 16쪽 생성
python3 src/build/add_tower.py        # (선택) 이미 빌드된 회차 HTML의 3D 타워 블록만 갈아 끼우기
python3 src/build/patch_home.py       # (선택) 이미 빌드된 index.html 첫 화면 고치기 + tower.html 만들기
python3 src/build/make_docs.py        # docs/ 생성 (src 기준 경로에 맞게 조정)
node src/build/check.js out/*.html    # 390·1280px 가로 넘침·콘솔 오류 점검 (Playwright)
```

## Источник

- Ан Сансун (2025). Курс лекций по байесовской статистике для специалистов по данным, главы 1–13, версия v2.1. Основной источник каждой страницы.
- Background literature for each episode (Bayes 1763, Metropolis 1953, Page & Brin 1999, Blei 2003, Gal & Ghahramani 2016, etc.) is included in each page's bundle as CSL-JSON, BibTeX, and RIS. Bibliographic details are marked "needs checking."

---

Автор · Ан Сансун ([www.ahnboat.xyz](https://www.ahnboat.xyz)) · генеральный директор M-Robo

Имена, настройки и изображения персонажей (Доктор · ассистент (Хару) · Исследователь-дрозофила · АбаБот) принадлежат Ан Сансуну (физическому лицу) и не могут использоваться без разрешения. Изображения: набор персонажей 1.3 (fruitfly-lab-expressions @ 5269662), стажёрки Сия и Моа и зрители X1–X3 (@ 86d04ac).

---

<a id="vi"></a>

# Thống kê Bayes cho nhà khoa học dữ liệu — giải thích phòng thí nghiệm

![Tiến sĩ, trợ lý (Haru), Nhà nghiên cứu Ruồi giấm và AbaBot đang chỉ bản đồ khái niệm trong phòng thí nghiệm sáng sủa — ảnh bìa chuỗi](assets/og_series.jpg)

> Có thể học bằng con số cách bắt đầu từ niềm tin ban đầu và sửa dần khi bằng chứng đến không?

Chuỗi này dựng lại bản thảo bài giảng "Thống kê Bayes cho nhà khoa học dữ liệu" Chương 1–13 thành **trang giải thích phòng nghiên cứu dành cho độc giả không chuyên**. Tiến sĩ · trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt; trong các đối đầu, thực tập sinh Sia·Moa làm trọng tài, còn các thành viên X1·X2·X3 chưa công bố ngồi ở khán đài (mục "Các thành viên phòng nghiên cứu" ở mọi trang giới thiệu đủ chín thành viên; X1~X3 chỉ hiện khi nhấn nút 🔒).   Mọi thí nghiệm đều có thể chạy trực tiếp trên trình duyệt.

- **Xem ngay:** https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html

## Ngôn ngữ

Chuỗi này có sẵn bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html) |
<!-- /i18n:langtable -->

## Xem tòa nhà — Trụ sở P&E Global (3D)

Trang đầu của mỗi chương là trụ sở P&E Global ở Seoul của tập đoàn đa quốc gia giả định **P&E Global (Prior & Evidence Global)**. Mỗi chương là một phòng ban, và mỗi phòng ban là một tầng.

- **Mục lục (index):** Trang đầu là phần giải thích thống kê Bayes (xác suất tiên nghiệm × khả năng → xác suất hậu nghiệm, thí nghiệm tự sửa niềm tin, so sánh với thống kê tần suất, thẻ mục lục theo chương). Tòa nhà được liên kết qua ô **Tòa nhà** trong ảnh thu nhỏ ở phần mở đầu và thẻ ảnh "Tham quan tòa nhà".
- **Xem tòa nhà ([tower.html](tower.vi.html), sảnh):** Hiển thị toàn bộ tòa nhà ở dạng 3D. Nhấn tầng sẽ mở thẻ giới thiệu phòng ban; bảng chỉ dẫn từng tầng bên phải (như bảng thang máy) và giờ các chi nhánh (Seoul·London·New York·Singapore) giúp bạn lên tầng ngay.
- **Trang theo tầng:** Sau khi tầng đó sáng lên trong tòa nhà, nó được lấy ra ngoài và trở thành **mặt bằng tầng**. Mỗi phòng chính là một ô của tầng đó (quầy lễ tân = tóm tắt 3 dòng, phòng họp ①②③ = ô, phòng điều hành = bảng điều khiển, sảnh đối đầu, quầy tổng kết, phòng tài liệu). Người đi bộ di chuyển theo thứ tự quan sát, và nhấn vào phòng để đi xuống ô đó. Các nút thang máy ở dưới giúp chuyển sang tầng trên/dưới (trang trước/sau) và sảnh (mục lục).

| tầng | Phòng ban (chi nhánh hợp tác) | trang |
|---|---|---|
| R | Đài quan sát trên mái | Tóm tắt cuối kỳ và câu đố |
| 13F | Phòng chiến lược kinh doanh · Hội đồng quản trị (trụ sở Seoul) | 13 Dự án tổng hợp |
| 12F | Bộ phận vận hành cửa hàng toàn cầu (Dubai) | 12 Bayes phân cấp |
| 11F | Phòng AI truyền thông·thị giác (Paris) | 11 Thị giác máy tính |
| 10F | Trung tâm VOC toàn cầu (Tokyo) | 10 Xử lý ngôn ngữ tự nhiên |
| 9F | Phòng phân tích nhân quả trải nghiệm khách hàng (Toronto) | 09 Mạng Bayes |
| 8F | Chuỗi cung ứng·Lập kế hoạch chiến lược (Rotterdam) | 08 Monte Carlo |
| 7M | Sảnh kiểm tra giữa kỳ | Tóm tắt giữa kỳ và câu đố |
| 7F | Trung tâm hành trình khách hàng·CRM (Sydney) | 07 Chuỗi Markov |
| 6F | Bộ phận tín dụng·quản trị rủi ro (London) | 06 Rủi ro tài chính |
| 5F | Nhóm gợi ý cá nhân hóa (Singapore) | 05 Hệ thống gợi ý |
| 4F | Bộ phận tăng trưởng marketing (San Francisco) | 04 Kiểm định A/B |
| 3F | Trung tâm tin cậy·bảo mật (Dublin) | 03 Tư duy Bayes |
| 2F | Phòng chiến lược đầu tư (New York) | 02 Xác suất |
| 1F | Trung tâm nghiên cứu thị trường toàn cầu (Seoul · New York) | 01 Thống kê |
| L | Sảnh · Quầy lễ tân | Xem tòa nhà (tower.html) · Mục lục |

Phần 3D được vẽ bằng three.js (CDN jsdelivr). Nếu không tải được, bạn vẫn có thể di chuyển bằng bảng chỉ dẫn bên phải. Cấu hình công ty và chi nhánh chỉ là thiết lập minh họa.

## Cấu trúc (15 trang + mục lục)

| trang | Tiêu đề | Tự tay thử | Đối đầu |
|---|---|---|---|
| [index](index.vi.html) | Mục lục · **Thống kê Bayes là gì?** (tiên nghiệm·khả năng·hậu nghiệm, thí nghiệm sửa niềm tin, so sánh với thống kê tần suất) · Khảm bìa (15 trang + tòa nhà) · Thẻ mục lục theo từng buổi · **Ảnh thu nhỏ xem tòa nhà → [tower.html](tower.vi.html)** · Tập hợp điểm chính một dòng (39) · Bảng điều khiển tổng hợp · Sơ đồ khái niệm | — | — |
| [01](01_what_is_statistics.vi.html) | Thống kê học là gì? — Câu chuyện dữ liệu hằng ngày | Độ lệch chuẩn và hệ số biến thiên của tỷ lệ đánh bóng, 100 lần thăm dò ý kiến, số người mua bảo hiểm | 1.000 người ngẫu nhiên so với 20.000 người tự nguyện |
| [02](02_probability.vi.html) | Xác suất là gì? — Từ tung đồng xu đến đầu tư chứng khoán | Xác suất có điều kiện với bộ bài, hệ số tương quan và danh mục đầu tư, tung đồng xu 1.000 lần | Ngụy biện của con bạc |
| [03](03_bayesian_thinking.vi.html) | Tư duy Bayes — Trí tuệ của sự cập nhật | Lưới điểm 10.000 người, Naive Bayes cho thư rác, chuỗi bằng chứng tin giả | Tỷ lệ cơ sở |
| [04](04_ab_test.vi.html) | Phân tích dữ liệu khách hàng — Làm chủ kiểm định A/B | Phễu mua hàng, trung bình Bayes, phân phối Beta P(B>A) | Quyết định ngày đầu vs mẫu đủ lớn |
| [05](05_recommender.vi.html) | Bí mật của hệ thống gợi ý — Khoa học cá nhân hóa | Luật kết hợp, lượt nhấp vs thời gian xem, lọc cộng tác bằng cosine | Theo độ phổ biến vs lọc cộng tác |
| [06](06_financial_risk.vi.html) | Phân tích rủi ro tài chính — cách xử lý bất định | Tỷ số khả năng khoản vay, tin tức giả định, danh mục | Phân tán vs tập trung (có điều kiện) |
| [07](07_markov_chain.vi.html) | Chuỗi Markov — dự đoán biến đổi trạng thái | Phân phối chuẩn dừng, PageRank, giá trị vòng đời khách hàng | Doanh thu hiện tại vs tỷ lệ giữ chân |
| [07m](07m_midterm_review.vi.html) | **Tóm tắt giữa kỳ và câu đố** (buổi 1–7) | 32 câu hỏi trong giáo trình, 7 bài tính nghiệp vụ, điểm theo từng buổi | — |
| [08](08_monte_carlo.vi.html) | Mô phỏng Monte Carlo — Lời giải cho bài toán phức tạp | Giá trị P10·P50·P90, chuỗi cung ứng, π, MCMC | 100 lần so với 10.000 lần |
| [09](09_bayesian_network.vi.html) | Mạng Bayes — tìm quan hệ nhân quả | Phễu email, PPV chẩn đoán, lưới yếu tố hài lòng | Yếu tố gây nhiễu |
| [10](10_nlp_bayes.vi.html) | Xử lý ngôn ngữ tự nhiên — Phân tích Bayes cho dữ liệu văn bản | Cảm xúc đánh giá, khoảng tín dụng tỷ lệ dư luận, phán định chủ đề | Quy tắc một từ vs Naive Bayes |
| [11](11_bayesian_vision.vi.html) | Hình ảnh & truyền thông — Thị giác máy tính Bayes | Hậu xác suất hashtag, ma trận 2×2 X-ray, MC dropout | Dự đoán một lần vs xem độ dao động |
| [12](12_hierarchical_bayes.vi.html) | Phân tích dữ liệu doanh nghiệp — Mô hình Bayes phân cấp | Poisson, co lại theo cửa hàng·khu vực, hiệu chỉnh người đánh giá | Riêng lẻ vs phân cấp |
| [13](13_capstone.vi.html) | Dự án tổng hợp — Khoa học dữ liệu thực chiến | Phân khúc Dirichlet, A/B ứng dụng, kịch bản | Áp dụng ngay vs theo từng bước (có điều kiện) |
| [13f](13f_final_review.vi.html) | **Tóm tắt cuối kỳ và câu đố** (buổi 8–13) | 30 câu hỏi trong giáo trình, 6 bài tính nghiệp vụ, điểm theo từng buổi | — |

Kết quả đối đầu là Ruồi giấm thắng 7 · AbaBot thắng 4 · có điều kiện 2, được phân chia để không gây hiểu lầm rằng "cứ nghi ngờ là thắng".

## Cấu trúc của trang mỗi buổi (cho người không chuyên)

**Tòa nhà trụ sở 3D (đường đi tham quan theo mặt bằng tầng này)** → Bìa → Phần mở đầu → **Gửi người mới — trang này trong 3 dòng** (hướng dẫn đọc · mở rộng toàn bộ nội dung gấp) → Nhân vật → Vì sao chủ đề này → Bức tranh lớn → Ô ①②③ → **Bảng điều khiển nhìn nhanh** → Đối đầu → Tổng kết → Kết → Chỉ mục tri thức → Gói bản thể học·thư mục → Chân trang.

Mỗi ô (bản cập nhật 2026-11-11 cho người mới đọc): **Một điều cần mang đi từ ô này** (điểm chính một dòng) · **Vì sao dùng phương pháp này** (tình huống → hạn chế của phương pháp trước → lời giải → nói dễ hiểu) · **Trợ lý Haru hỏi thay bạn về công thức toán** (đơn nguyên toán phổ thông → bảng các mảnh công thức → thử một lần bằng số) · Trong đời thường | Theo thống kê · hội thoại trong ô · bảng thí nghiệm · lời giải và giới hạn của ô · (chỉ ô có mã) mã Python gấp lại · 2 câu hỏi kiểm tra.

**Bảng điều khiển động:** Mỗi trang buổi 1–13 có một bảng điều khiển tập hợp mô hình cốt lõi của buổi đó trên một màn hình (thanh trượt · ▶ phát · 4 thẻ số · 2 hình vẽ · diễn giải). Trong bảng điều khiển tổng hợp ở mục lục, bạn có thể chuyển qua 13 buổi bằng các nút. Toàn bộ nền màn hình là màu trắng.

Mỗi trang là một tệp và mở được mà không cần tệp ngoài (chỉ phông chữ từ Google Fonts). Bạn cũng có thể tải về và nhấp đúp để mở.

## Dữ liệu và độ chính xác

- Dữ liệu của mọi thí nghiệm·đối đầu là **mô hình minh họa đã cố định hạt giống** và không phải dữ liệu thật. Mỗi hình có con dấu "Giá trị ví dụ" và "Mô hình minh họa".
- Trong các con số về doanh nghiệp·nền tảng mà giáo trình trích dẫn, những số không xác minh được nguồn thì không được dùng, hoặc được đánh dấu "trích từ giáo trình".
- Các buổi tài chính (2·6·8) và trang tóm tắt **chỉ mang tính giáo dục và không phải tư vấn đầu tư.**
- Mọi con số đều đã được tính lại, và những chỗ khác với dữ liệu gốc được ghi ở chân trang mỗi trang với nội dung **"Chỗ dùng khác dữ liệu gốc"**, dạng "A trong dữ liệu gốc được đổi thành B trên trang này". Các mục chính:

| Buổi | Dữ liệu gốc | Trong loạt này |
|---|---|---|
| 1·10 | Câu chữ mục tiêu·nội dung học thuộc khóa/buổi khác | Đổi theo nội dung bài |
| 3 | Xác suất thư rác hai từ 94.8% | 76.8% (tính theo Naive Bayes) |
| 4 | P(B>A) 98.7% | 99.1% (tính lại theo phân phối Beta), "khoảng tin cậy" → "khoảng tín dụng" |
| 6 | Xác suất vỡ nợ khoản vay 1.8%, duyệt | 2.5%, vượt chuẩn → thẩm định thêm |
| 6 | ρ = −0.5 rủi ro hai tài sản "khoảng 10%" | 7.5% |
| 7 | Phân phối chuẩn thời tiết 45·35·20% | Mỗi loại 1/3 (ma trận xác suất kép) |
| 7 | CLV 183.000 won | 141.900 won (tính lại làm rõ bảng chuyển trạng thái) |
| 8 | Doanh thu năm trung bình $1.6M | $1.83M |
| 9 | PPV (tỷ lệ mắc 10%) 68.7% | 67.9% |
| 11 | "Khoảng tin cậy 95% = xác suất 95% chứa giá trị thật" | Phân biệt khoảng tin cậy tần suất và khoảng tín dụng Bayes |
| 5·6·7 | Bài giải trùng với câu hỏi của buổi khác | Câu hỏi mới lấy từ nội dung buổi |

## Tệp

```
index.html                      목차
01_…html ~ 13_…html             회차 해설 (한 파일, 그림·데이터·코드 포함)
07m_midterm_review.html         중간 요약정리 및 퀴즈
13f_final_review.html           기말 요약정리 및 퀴즈
KG_00_registry.json             시리즈 지식 그래프 등록부 (개념 ID · 한영 이름)
assets/og_series.jpg            시리즈 공유 미리보기(목차 표지 1200×630)
assets/og/cover_*.jpg           페이지별 공유 미리보기 16장
docs/IMG_PROMPTS_all.md         그림 지시문 전체 70장 (시리즈 대표 표지 · 개별 표지 16 · 칸 그림 39 · 대결 그림 13, Genspark용)
docs/COVER_PROMPTS_series.md    표지 16장만 따로 모은 지시문
docs/IMG_00_index.md            이미지 제작 명세서와 매니페스트
src/                            페이지 데이터(pages/*.py)와 빌드 도구(build/, 대시보드는 build/dash.js)
src/build/tower.py·tower.js·tower.css  3D 본사 타워 첫 화면(층·부서·방 데이터와 그리기)
src/build/add_tower.py          빌드된 회차 HTML에 타워 블록만 넣거나 갈아 끼우기
src/build/home.py               목차 첫 화면(베이지안 해설·목차 카드·건물 썸네일)과 tower.html
```

## Dựng lại

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# fruitfly-lab-expressions 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 16쪽 생성
python3 src/build/add_tower.py        # (선택) 이미 빌드된 회차 HTML의 3D 타워 블록만 갈아 끼우기
python3 src/build/patch_home.py       # (선택) 이미 빌드된 index.html 첫 화면 고치기 + tower.html 만들기
python3 src/build/make_docs.py        # docs/ 생성 (src 기준 경로에 맞게 조정)
node src/build/check.js out/*.html    # 390·1280px 가로 넘침·콘솔 오류 점검 (Playwright)
```

## Nguồn

- Ahn Sangsun (2025). Bản thảo bài giảng Thống kê Bayes cho nhà khoa học dữ liệu, buổi 1–13 v2.1. Nguồn chính của mỗi trang.
- Background literature for each episode (Bayes 1763, Metropolis 1953, Page & Brin 1999, Blei 2003, Gal & Ghahramani 2016, etc.) is included in each page's bundle as CSL-JSON, BibTeX, and RIS. Bibliographic details are marked "needs checking."

---

Tác giả · Ahn Sangsun ([www.ahnboat.xyz](https://www.ahnboat.xyz)) · Giám đốc điều hành M-Robo

Tên, thiết lập và bản quyền hình vẽ của các nhân vật (Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot) thuộc về Ahn Sangsun (cá nhân) và không được dùng khi chưa có phép. Hình vẽ: Bộ nhân vật 1.3 (fruitfly-lab-expressions @ 5269662), thực tập sinh Sia·Moa và khán giả X1~X3 (@ 86d04ac).

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 数据科学家的贝叶斯统计学 — 研究室解说

![博士、助手（Haru）、果蝇研究员、算盘宝在明亮的实验室中指着概念图的系列封面](assets/og_series.jpg)

> 能否从初始信念出发，学会用数字来逐步修正——每当新证据到来？

这是将讲义原稿《面向数据科学家的贝叶斯统计学》第1~13讲重新制作成**面向非专业读者的实验室解说页面**的系列。由博士、助手（Haru）、果蝇研究员和算盘宝主持；在对决中，实习生西娅、茉雅担任裁判，尚未公开的成员 X1、X2、X3 坐在观众席（每页的“实验室成员”介绍中会出现这九位成员，X1~X3 需按 🔒 按钮才能看到）。所有实验都可以在浏览器中直接操作。

- **直接访问：** https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html

## 语言

本系列提供韩语原版和6种外语版本。

- 选择方法：在页面顶部菜单的🌐语言选择框，或右下角的🌐横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为支持的语言，则会切换到该语言版本。通过译文地址访问时则直接打开。
- 在地址末尾添加 `?lang=en` 等参数即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接访问 |
|---|---|---|
| 한국어 | `index.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.html) |
| English | `index.en.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html) |
| 中文 | `index.zh.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html) |
| 日本語 | `index.ja.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html) |
| Русский | `index.ru.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html) |
<!-- /i18n:langtable -->

## 大楼视图——P&E 全球总部大楼（3D）

每讲页面的首屏是虚构跨国企业 **P&E Global（Prior & Evidence Global）** 的首尔总部大楼。一讲对应一个部门，一个部门对应一层。

- **目录（index）：** 首屏为贝叶斯统计解说（先验概率 × 似然 → 后验概率、亲自体验修正信念的实验、与频率学派的比较、各讲目录卡片）。大楼视图可通过首页缩略图拼贴中的**大楼**栏目及“以大楼浏览”缩略图卡片进入。
- **大楼视图（[tower.html](tower.zh.html)，大堂）：** 以3D展示整栋大楼。点击楼层即可打开部门说明卡，右侧**楼层导览牌**（电梯指示牌）与全球分公司时间（首尔、伦敦、纽约、新加坡）可直接上楼。
- **回次页面：** 从楼里点亮该层后被取出，成为**层平面图**。每个房间就是该页的一个区块（咨询台=3行摘要，会议室①②③=区块，指挥室=仪表盘，对决厅，整理台，资料室）。沿着行走者观看的顺序移动，点击房间即可下到该区块。下方电梯按钮可切换到上下楼层（前后回次）和大堂（目录）。

| 层 | 部门（协作分公司） | 页 |
|---|---|---|
| R | 楼顶观景台 | 期末总结与测验 |
| 13F | 经营战略室 · 董事会（首尔总部） | 13 综合项目 |
| 12F | 全球门店运营本部（迪拜） | 12 分层贝叶斯 |
| 11F | 媒体·视觉AI实验室（巴黎） | 11 计算机视觉 |
| 10F | 全球VOC中心（东京） | 10 自然语言处理 |
| 9F | 客户体验因果分析室（多伦多） | 09 贝叶斯网络 |
| 8F | 供应链·战略规划室（鹿特丹） | 08 蒙特卡洛 |
| 7M | 中期检查休息室 | 中期总结与测验 |
| 7F | 客户旅程·CRM中心（悉尼） | 07 马尔可夫链 |
| 6F | 信贷·风险管理本部（伦敦） | 06 金融风险 |
| 5F | 个性化推荐组（新加坡） | 05 推荐系统 |
| 4F | 增长营销本部（旧金山） | 04 A/B测试 |
| 3F | 信任·安全中心（都柏林） | 03 贝叶斯思维 |
| 2F | 投资战略室（纽约） | 02 概率 |
| 1F | 全球市场调研中心（首尔 · 纽约） | 01 统计学 |
| L | 大堂 · 咨询台 | 楼宇视图（tower.html） · 目录 |

3D 由 three.js（jsdelivr CDN）绘制。若无法加载，仅凭右侧指示牌也能完整移动。公司与分公司设置为说明用虚构设定。

## 构成（15页 + 目录）

| 页 | 标题 | 亲自动手 | 对决 |
|---|---|---|---|
| [index](index.zh.html) | 目录 · **什么是贝叶斯统计？**（先验·似然·后验，改变信念实验，与频率学派对比） · 封面拼贴（15页 + 楼宇） · 各回次目录卡片 · **楼宇导览缩略图 → [tower.html](tower.zh.html)** · 一句话核心汇总（39） · 综合仪表盘 · 概念流程 | — | — |
| [01](01_what_is_statistics.zh.html) | 什么是统计学？——日常数据的故事 | 击球率的标准差与变异系数、民调100次、保险投保人数 | 随机1,000人 vs 自愿2万人 |
| [02](02_probability.zh.html) | 什么是概率？——从抛硬币到股票投资 | 抽牌条件概率、相关系数与投资组合、抛硬币1,000次 | 赌徒谬误 |
| [03](03_bayesian_thinking.zh.html) | 贝叶斯思维方式——更新的智慧 | 1万人点阵、垃圾邮件朴素贝叶斯、假新闻证据链 | 基础比率 |
| [04](04_ab_test.zh.html) | 客户数据分析 — 精通A/B测试 | 购买漏斗、贝叶斯平均、Beta分布 P(B>A) | 第一天决策 vs 充足样本 |
| [05](05_recommender.zh.html) | 推荐系统的秘密——个性化的科学 | 关联规则、点击 vs 观看时长、余弦协同过滤 | 热门排序 vs 协同过滤 |
| [06](06_financial_risk.zh.html) | 金融风险分析——应对不确定性 | 贷款似然比、假新闻、投资组合 | 分散 vs 集中（条件） |
| [07](07_markov_chain.zh.html) | 马尔可夫链 — 状态变化的预测 | 平稳分布、PageRank、客户生命周期价值 | 当前销售额 vs 留存率 |
| [07m](07m_midterm_review.zh.html) | **期中总结与测验**（第1~7回） | 讲义题目32道、业务计算7题、各回次得分 | — |
| [08](08_monte_carlo.zh.html) | 蒙特卡洛模拟——复杂问题的解法 | 价值 P10·P50·P90、供应链、π、MCMC | 100次 vs 1万次 |
| [09](09_bayesian_network.zh.html) | 贝叶斯网络 — 寻找因果关系 | 邮件漏斗、诊断阳性预测值、满意度因素网络 | 混杂因素 |
| [10](10_nlp_bayes.zh.html) | 自然语言处理 — 文本数据的贝叶斯分析 | 评论情感、舆论比例可信区间、主题判定 | 单词规则 vs 朴素贝叶斯 |
| [11](11_bayesian_vision.zh.html) | 图像与媒体——贝叶斯计算机视觉 | 话题标签后验概率、X光2×2、MC Dropout | 单次预测 vs 观察波动 |
| [12](12_hierarchical_bayes.zh.html) | 企业数据分析 — 层次贝叶斯模型 | 泊松、门店·地区收缩、评分者校正 | 分别估计 vs 分层 |
| [13](13_capstone.zh.html) | 综合项目 — 实战数据科学 | 狄利克雷细分、应用A/B、情景 | 立即应用 vs 分阶段（条件） |
| [13f](13f_final_review.zh.html) | **期末总结与测验**（第8~13回） | 讲义题目30道、业务计算6题、各回次得分 | — |

对决结果为果蝇胜 7 · 算盘宝胜 4 · 有条件 2，为避免"只要怀疑就能赢"的误解而分开列出。

## 各回次页面的结构（非专业版）

**3D总部大楼（本层平面及观看顺序）** → 封面 → 首屏 → **致初次访问者——本页3行说明**（阅读指引 · 展开全部折叠内容） → 登场人物 → 为何是这个主题 → 大图景 → 区块①②③ → **一览仪表盘** → 对决 → 总结 → 结语 → 知识索引 → 本体·文献包 → 页脚。

每个区块（2026-11-11 新手阅读修订）：**本区块要带走的一点**（一句话核心） · **为什么用这个方法**（问题情境 → 前一方法的局限 → 解法 → 简单说） · **数学公式让助手替您问**（学校数学单元 → 公式拆解表 → 用数字算一遍） · 用日常比喻 | 统计学角度 · 区块对话 · 实验面板 · 解答与本区块局限 · （仅有代码的区块）折叠的 Python 代码 · 确认测验2题。

**动态仪表盘：** 第1~13回每页都有将该回核心模型汇集于一屏的仪表盘（滑块 · ▶ 播放 · 4个数字卡片 · 2张图 · 解读）。在目录的综合仪表盘中，可通过回次按钮逐一切换这13个。页面均为白色背景。

每页都是单一文件，无需外部文件即可打开（仅字体来自 Google Fonts）。下载后双击即可使用。

## 数据与准确性

- 所有实验与对决的数据均为**固定种子的说明用模型**，并非真实数据。每张图都标有"示例值"与"说明用模型"标记。
- 讲义引用的企业·平台数据中，未能确认出处的未予采用，或标注为"讲义引用"。
- 金融相关回次（2·6·8）与总结页**仅供教育用途，不构成投资建议。**
- 所有数字均已重新计算；与原始资料不同之处，已在各页页脚的**"与原始资料不同之处"**中注明"原始资料的A在本页改为B"。主要项目：

| 回次 | 原始资料 | 本系列 |
|---|---|---|
| 1·10 | 学习目标·学习内容中与其他课程/回次不同的表述 | 改为正文内容 |
| 3 | 两词垃圾邮件概率 94.8% | 76.8%（朴素贝叶斯计算） |
| 4 | P(B>A) 98.7% | 99.1%（Beta分布重新计算），"置信区间" → "可信区间" |
| 6 | 贷款违约概率 1.8%，批准 | 2.5%，超过基准 → 追加审查 |
| 6 | ρ = −0.5 两资产风险"约10%" | 7.5% |
| 7 | 天气平稳分布 45·35·20% | 各1/3（双随机矩阵） |
| 7 | CLV 183,000韩元 | 141,900韩元（说明转移表后重新计算） |
| 8 | 年销售额平均 $1.6M | $1.83M |
| 9 | PPV（患病率10%）68.7% | 67.9% |
| 11 | "95%置信区间 = 真值落在其中的概率为95%" | 区分频率学派置信区间与贝叶斯可信区间 |
| 5·6·7 | 习题与其他回次题目相同 | 依据回次正文新出题 |

## 文件

```
index.html                      목차
01_…html ~ 13_…html             회차 해설 (한 파일, 그림·데이터·코드 포함)
07m_midterm_review.html         중간 요약정리 및 퀴즈
13f_final_review.html           기말 요약정리 및 퀴즈
KG_00_registry.json             시리즈 지식 그래프 등록부 (개념 ID · 한영 이름)
assets/og_series.jpg            시리즈 공유 미리보기(목차 표지 1200×630)
assets/og/cover_*.jpg           페이지별 공유 미리보기 16장
docs/IMG_PROMPTS_all.md         그림 지시문 전체 70장 (시리즈 대표 표지 · 개별 표지 16 · 칸 그림 39 · 대결 그림 13, Genspark용)
docs/COVER_PROMPTS_series.md    표지 16장만 따로 모은 지시문
docs/IMG_00_index.md            이미지 제작 명세서와 매니페스트
src/                            페이지 데이터(pages/*.py)와 빌드 도구(build/, 대시보드는 build/dash.js)
src/build/tower.py·tower.js·tower.css  3D 본사 타워 첫 화면(층·부서·방 데이터와 그리기)
src/build/add_tower.py          빌드된 회차 HTML에 타워 블록만 넣거나 갈아 끼우기
src/build/home.py               목차 첫 화면(베이지안 해설·목차 카드·건물 썸네일)과 tower.html
```

## 重新构建

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# fruitfly-lab-expressions 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 16쪽 생성
python3 src/build/add_tower.py        # (선택) 이미 빌드된 회차 HTML의 3D 타워 블록만 갈아 끼우기
python3 src/build/patch_home.py       # (선택) 이미 빌드된 index.html 첫 화면 고치기 + tower.html 만들기
python3 src/build/make_docs.py        # docs/ 생성 (src 기준 경로에 맞게 조정)
node src/build/check.js out/*.html    # 390·1280px 가로 넘침·콘솔 오류 점검 (Playwright)
```

## 出处

- 安尚宣（2025）。面向数据科学家的贝叶斯统计学第1~13回讲义稿 v2.1。各页的主要资料。
- 各集的背景文献(Bayes 1763、Metropolis 1953、Page·Brin 1999、Blei 2003、Gal·Ghahramani 2016等)以CSL-JSON、BibTeX、RIS形式收录于各页面的附件中,文献详情标注为“待核实”。

---

作者 · 安尚宣（[www.ahnboat.xyz](https://www.ahnboat.xyz)） · M-Robo 公司 CEO

角色（博士 · 助手（Haru） · 果蝇研究员 · 算盘宝）的名称、设定与绘图版权归安尚宣（个人）所有，未经许可不得使用。图像：角色包 1.3（fruitfly-lab-expressions @ 5269662），实习生西娅、茉雅及旁听者 X1~X3（@ 86d04ac）。

---

<a id="en"></a>

# Bayesian Statistics for Data Scientists — Lab Commentary

![Series cover: Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot in a bright lab pointing at a concept map](assets/og_series.jpg)

> Can we learn to start from a prior belief and revise it, using numbers, each time new evidence arrives?

This series remakes the lecture manuscripts "Bayesian Statistics for Data Scientists," Sessions 1–13, as **lab guide pages for non-specialist readers**. The Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot guide you; in the showdowns, interns Sia and Moa act as judges, and the not-yet-revealed members X1, X2, and X3 sit in the gallery (all pages' "lab members" introductions feature nine members, and X1–X3 appear only when you press the 🔒 button). Every experiment can be run directly in your browser.

- **Open now:** https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html

## Languages

This series is available in the Korean original and six foreign-language editions.

- How to choose: Pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Automatic switching: On your first visit to a Korean page, if your browser language is supported, you are moved to that language edition. If you enter through a translated address, it opens as is.
- Append `?lang=en` to the end of the address to open directly in that language.
- Language edition files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open now |
|---|---|---|
| 한국어 | `index.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.html) |
| English | `index.en.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html) |
| 中文 | `index.zh.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html) |
| 日本語 | `index.ja.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html) |
| Русский | `index.ru.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html) |
<!-- /i18n:langtable -->

## Building view — P&E Global headquarters tower (3D)

The first screen of each session page is the Seoul headquarters tower of the fictional multinational **P&E Global (Prior & Evidence Global)**. One session is one department, and one department is one floor.

- **Contents (index):** The first screen is the Bayesian statistics guide (prior × likelihood → posterior, a hands-on belief-revision experiment, comparison with frequentism, and session index cards). The building is linked from the **Building** tile in the header thumbnail mosaic and the "Tour the building" thumbnail card.
- **Building view ([tower.html](tower.en.html), lobby):** Shows the whole building in 3D. Tap a floor to open its department guide card, and use the **floor directory** on the right (like an elevator panel) and the overseas office times (Seoul, London, New York, Singapore) to go straight to any floor.
- **Round page:** Once that floor lights up in the building, it's pulled out as a **floor plan**. Each room is a section of that round (the info desk = 3-line summary, meeting rooms ①②③ = sections, the situation room = dashboard, the showdown hall, the wrap-up desk, the archive). You move in the order a visitor would look around, and tapping a room takes you down into that section. The elevator buttons at the bottom move you up or down a floor (the previous and next rounds) or back to the lobby (the table of contents).

| Floor | Department (partner branch) | Page |
|---|---|---|
| R | Rooftop observatory | Final review summary and quiz |
| 13F | Strategy office & Board (Seoul HQ) | 13 Capstone project |
| 12F | Global store operations (Dubai) | 12 Hierarchical Bayes |
| 11F | Media & vision AI lab (Paris) | 11 Computer vision |
| 10F | Global VOC center (Tokyo) | 10 Natural language processing |
| 9F | Customer experience causal analysis (Toronto) | 09 Bayesian networks |
| 8F | Supply chain & strategy planning (Rotterdam) | 08 Monte Carlo |
| 7M | Midterm check lounge | Midterm summary and quiz |
| 7F | Customer journey & CRM center (Sydney) | 07 Markov chains |
| 6F | Credit & risk management (London) | 06 Financial risk |
| 5F | Personalized recommendation team (Singapore) | 05 Recommender systems |
| 4F | Growth marketing (San Francisco) | 04 A/B testing |
| 3F | Trust & security center (Dublin) | 03 Bayesian thinking |
| 2F | Investment strategy office (New York) | 02 Probability |
| 1F | Global market research center (Seoul · New York) | 01 Statistics |
| L | Lobby · info desk | Building view (tower.html) · table of contents |

The 3D view is drawn with three.js (jsdelivr CDN). If it fails to load, you can still navigate using the sign on the right. The company and branch settings are fictional examples for explanation.

## Structure (15 pages + table of contents)

| Page | Title | Try it yourself | Showdown |
|---|---|---|---|
| [index](index.en.html) | Table of contents · **What is Bayesian statistics?** (prior, likelihood, posterior; belief-updating experiment; comparison with frequentism) · cover mosaic (15 pages + building) · per-round contents cards · **building walkthrough thumbnail → [tower.html](tower.en.html)** · one-line key takeaways (39) · overall dashboard · concept flow | — | — |
| [01](01_what_is_statistics.en.html) | What is statistics? A story about data in everyday life | Standard deviation and coefficient of variation of batting averages, 100 opinion polls, number of insurance customers | Random 1,000 people vs 20,000 volunteers |
| [02](02_probability.en.html) | What is probability? From coin tossing to stock investing | Conditional probability with cards, correlation and portfolios, 1,000 coin flips | Gambler's fallacy |
| [03](03_bayesian_thinking.en.html) | The Bayesian way of thinking — the wisdom of updating | A 10,000-point grid, Naive Bayes for spam, a chain of evidence for fake news | Base rate |
| [04](04_ab_test.en.html) | Customer data analysis — mastering A/B testing | Purchase funnel, Bayesian averages, Beta distribution P(B>A) | Deciding on day one vs enough sample |
| [05](05_recommender.en.html) | The secret of recommender systems — the science of personalization | Association rules, clicks vs watch time, cosine collaborative filtering | Popularity ranking vs collaborative filtering |
| [06](06_financial_risk.en.html) | Financial risk analysis — how to handle uncertainty | Likelihood ratio for loans, hypothetical news, portfolios | Diversification vs concentration (conditional) |
| [07](07_markov_chain.en.html) | Markov chains: predicting state changes | Stationary distribution, PageRank, customer lifetime value | Current sales vs retention rate |
| [07m](07m_midterm_review.en.html) | **Midterm summary and quiz** (rounds 1 to 7) | 32 textbook questions, 7 practical calculation problems, scores per round | — |
| [08](08_monte_carlo.en.html) | Monte Carlo simulation — a solution for complex problems | Value P10, P50, P90, supply chain, π, MCMC | 100 times vs 10,000 times |
| [09](09_bayesian_network.en.html) | Bayesian networks — finding causal relationships | Email funnel, diagnostic PPV, a web of satisfaction factors | Confounding factor |
| [10](10_nlp_bayes.en.html) | Natural language processing — Bayesian analysis of text data | Review sentiment, credible intervals for opinion shares, topic judgment | Single-word rules vs Naive Bayes |
| [11](11_bayesian_vision.en.html) | Images & media: Bayesian computer vision | Posterior probability of hashtags, X-ray 2×2, MC dropout | One prediction vs watching the fluctuation |
| [12](12_hierarchical_bayes.en.html) | Corporate data analysis — hierarchical Bayesian models | Poisson, shrinkage across stores and regions, rater calibration | Separately vs hierarchically |
| [13](13_capstone.en.html) | Capstone project — practical data science | Dirichlet segmentation, app A/B, scenarios | Apply right away vs step by step (conditional) |
| [13f](13f_final_review.en.html) | **Final summary and quiz** (rounds 8 to 13) | 30 textbook questions, 6 practical calculation problems, scores per round | — |

The showdown results are split into Fruit Fly wins 7 · AbaBot wins 4 · conditional 2, so no one walks away thinking "just doubting always wins."

## Structure of each round page (for non-specialists)

**3D headquarters tower (this floor plan and the walkthrough order)** → cover → hero → **For first-time visitors: this page in 3 lines** (reading guide · expand all folded content) → characters → why this topic → the big picture → sections ①②③ → **dashboard at a glance** → showdown → wrap-up → outro → knowledge index → ontology & bibliography package → footer.

For each section (beginner-reader revision of 2026-11-11): **one thing to take from this section** (one-line takeaway) · **why this method** (the problem → the limits of the previous method → the solution → in plain words) · **the Assistant asks on behalf of anyone who struggles with math formulas** (school math unit → table of formula pieces → try it once with numbers) · everyday analogy | in statistics · section dialogue · experiment panel · worked solution and this section's limits · (only for sections with code) folded Python code · two check questions.

**Dynamic dashboards:** each round page from 1 to 13 has a dashboard that gathers that round's core model on one screen (sliders · ▶ play · four number cards · two charts · interpretation). In the overall dashboard in the table of contents, you can switch among the 13 rounds with round buttons. All screens have a white background.

Each page is a single file that opens without any external files (only the fonts come from Google Fonts). You can also download it and double-click to open.

## Data and accuracy

- All experiment and showdown data are **explanatory models with fixed seeds** and are not real data. Every chart carries an "example values" or "explanatory model" stamp.
- For company and platform figures cited in the textbook whose sources I could not confirm, I either left them out or marked them "cited in textbook."
- The finance rounds (2, 6, 8) and the summary pages are **for education only and are not investment advice.**
- All figures were recalculated, and where they differ from the source, the footer of each page carries a **"where this differs from the source"** note stating "the source's A is changed to B on this page." Key items:

| Round | Source | This series |
|---|---|---|
| 1·10 | Learning objectives and content wording from other courses/rounds | Changed to match the body content |
| 3 | Two-word spam probability 94.8% | 76.8% (Naive Bayes calculation) |
| 4 | P(B>A) 98.7% | 99.1% (recalculated with Beta distribution), "confidence interval" → "credible interval" |
| 6 | Loan default probability 1.8%, approved | 2.5%, above threshold → additional review |
| 6 | ρ = −0.5, two-asset risk "about 10%" | 7.5% |
| 7 | Weather stationary distribution 45·35·20% | 1/3 each (doubly stochastic matrix) |
| 7 | CLV 183,000 won | 141,900 won (recalculated after revealing the transition table) |
| 8 | Average annual sales $1.6M | $1.83M |
| 9 | PPV (prevalence 10%) 68.7% | 67.9% |
| 11 | "95% confidence interval = 95% probability the true value is inside" | Distinguish frequentist confidence intervals from Bayesian credible intervals |
| 5·6·7 | Problem-solving matched questions from other rounds | New questions written from the round body |

## Files

```
index.html                      목차
01_…html ~ 13_…html             회차 해설 (한 파일, 그림·데이터·코드 포함)
07m_midterm_review.html         중간 요약정리 및 퀴즈
13f_final_review.html           기말 요약정리 및 퀴즈
KG_00_registry.json             시리즈 지식 그래프 등록부 (개념 ID · 한영 이름)
assets/og_series.jpg            시리즈 공유 미리보기(목차 표지 1200×630)
assets/og/cover_*.jpg           페이지별 공유 미리보기 16장
docs/IMG_PROMPTS_all.md         그림 지시문 전체 70장 (시리즈 대표 표지 · 개별 표지 16 · 칸 그림 39 · 대결 그림 13, Genspark용)
docs/COVER_PROMPTS_series.md    표지 16장만 따로 모은 지시문
docs/IMG_00_index.md            이미지 제작 명세서와 매니페스트
src/                            페이지 데이터(pages/*.py)와 빌드 도구(build/, 대시보드는 build/dash.js)
src/build/tower.py·tower.js·tower.css  3D 본사 타워 첫 화면(층·부서·방 데이터와 그리기)
src/build/add_tower.py          빌드된 회차 HTML에 타워 블록만 넣거나 갈아 끼우기
src/build/home.py               목차 첫 화면(베이지안 해설·목차 카드·건물 썸네일)과 tower.html
```

## Rebuild

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# fruitfly-lab-expressions 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 16쪽 생성
python3 src/build/add_tower.py        # (선택) 이미 빌드된 회차 HTML의 3D 타워 블록만 갈아 끼우기
python3 src/build/patch_home.py       # (선택) 이미 빌드된 index.html 첫 화면 고치기 + tower.html 만들기
python3 src/build/make_docs.py        # docs/ 생성 (src 기준 경로에 맞게 조정)
node src/build/check.js out/*.html    # 390·1280px 가로 넘침·콘솔 오류 점검 (Playwright)
```

## Sources

- Ahn Sangsun (2025). Lecture manuscript v2.1 for Bayesian Statistics for Data Scientists, Rounds 1 to 13. The main source for each page.
- 各集的背景文献(Bayes 1763、Metropolis 1953、Page·Brin 1999、Blei 2003、Gal·Ghahramani 2016等)以CSL-JSON、BibTeX、RIS形式收录于各页面的附件中,文献详情标注为“待核实”。

---

Written by Ahn Sangsun ([www.ahnboat.xyz](https://www.ahnboat.xyz)) · CEO, M-Robo Inc.

The names, settings, and artwork of the characters (the Doctor · the Assistant (Haru) · the Fruit Fly Researcher · AbaBot) are copyrighted by Ahn Sangsun (individual) and may not be used without permission. Artwork: Character Pack 1.3 (fruitfly-lab-expressions @ 5269662), Intern Sia and Moa and audience members X1 to X3 (@ 86d04ac).

---

<a id="zh"></a>

# 数据科学家的贝叶斯统计学 — 研究室解说

![博士、助手（Haru）、果蝇研究员、算盘宝在明亮的实验室中指着概念图的系列封面](assets/og_series.jpg)

> 能否从初始信念出发，学会用数字来逐步修正——每当新证据到来？

这是将讲义原稿《面向数据科学家的贝叶斯统计学》第1~13讲重新制作成**面向非专业读者的实验室解说页面**的系列。由博士、助手（Haru）、果蝇研究员和算盘宝主持；在对决中，实习生西娅、茉雅担任裁判，尚未公开的成员 X1、X2、X3 坐在观众席（每页的“实验室成员”介绍中会出现这九位成员，X1~X3 需按 🔒 按钮才能看到）。所有实验都可以在浏览器中直接操作。

- **直接访问：** https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html

## 语言

本系列提供韩语原版和6种外语版本。

- 选择方法：在页面顶部菜单的🌐语言选择框，或右下角的🌐横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为支持的语言，则会切换到该语言版本。通过译文地址访问时则直接打开。
- 在地址末尾添加 `?lang=en` 等参数即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接访问 |
|---|---|---|
| 한국어 | `index.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.html) |
| English | `index.en.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html) |
| 中文 | `index.zh.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html) |
| 日本語 | `index.ja.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html) |
| Русский | `index.ru.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html) |
<!-- /i18n:langtable -->

## 大楼视图——P&E 全球总部大楼（3D）

每讲页面的首屏是虚构跨国企业 **P&E Global（Prior & Evidence Global）** 的首尔总部大楼。一讲对应一个部门，一个部门对应一层。

- **目录（index）：** 首屏为贝叶斯统计解说（先验概率 × 似然 → 后验概率、亲自体验修正信念的实验、与频率学派的比较、各讲目录卡片）。大楼视图可通过首页缩略图拼贴中的**大楼**栏目及“以大楼浏览”缩略图卡片进入。
- **大楼视图（[tower.html](tower.zh.html)，大堂）：** 以3D展示整栋大楼。点击楼层即可打开部门说明卡，右侧**楼层导览牌**（电梯指示牌）与全球分公司时间（首尔、伦敦、纽约、新加坡）可直接上楼。
- **回次页面：** 从楼里点亮该层后被取出，成为**层平面图**。每个房间就是该页的一个区块（咨询台=3行摘要，会议室①②③=区块，指挥室=仪表盘，对决厅，整理台，资料室）。沿着行走者观看的顺序移动，点击房间即可下到该区块。下方电梯按钮可切换到上下楼层（前后回次）和大堂（目录）。

| 层 | 部门（协作分公司） | 页 |
|---|---|---|
| R | 楼顶观景台 | 期末总结与测验 |
| 13F | 经营战略室 · 董事会（首尔总部） | 13 综合项目 |
| 12F | 全球门店运营本部（迪拜） | 12 分层贝叶斯 |
| 11F | 媒体·视觉AI实验室（巴黎） | 11 计算机视觉 |
| 10F | 全球VOC中心（东京） | 10 自然语言处理 |
| 9F | 客户体验因果分析室（多伦多） | 09 贝叶斯网络 |
| 8F | 供应链·战略规划室（鹿特丹） | 08 蒙特卡洛 |
| 7M | 中期检查休息室 | 中期总结与测验 |
| 7F | 客户旅程·CRM中心（悉尼） | 07 马尔可夫链 |
| 6F | 信贷·风险管理本部（伦敦） | 06 金融风险 |
| 5F | 个性化推荐组（新加坡） | 05 推荐系统 |
| 4F | 增长营销本部（旧金山） | 04 A/B测试 |
| 3F | 信任·安全中心（都柏林） | 03 贝叶斯思维 |
| 2F | 投资战略室（纽约） | 02 概率 |
| 1F | 全球市场调研中心（首尔 · 纽约） | 01 统计学 |
| L | 大堂 · 咨询台 | 楼宇视图（tower.html） · 目录 |

3D 由 three.js（jsdelivr CDN）绘制。若无法加载，仅凭右侧指示牌也能完整移动。公司与分公司设置为说明用虚构设定。

## 构成（15页 + 目录）

| 页 | 标题 | 亲自动手 | 对决 |
|---|---|---|---|
| [index](index.zh.html) | 目录 · **什么是贝叶斯统计？**（先验·似然·后验，改变信念实验，与频率学派对比） · 封面拼贴（15页 + 楼宇） · 各回次目录卡片 · **楼宇导览缩略图 → [tower.html](tower.zh.html)** · 一句话核心汇总（39） · 综合仪表盘 · 概念流程 | — | — |
| [01](01_what_is_statistics.zh.html) | 什么是统计学？——日常数据的故事 | 击球率的标准差与变异系数、民调100次、保险投保人数 | 随机1,000人 vs 自愿2万人 |
| [02](02_probability.zh.html) | 什么是概率？——从抛硬币到股票投资 | 抽牌条件概率、相关系数与投资组合、抛硬币1,000次 | 赌徒谬误 |
| [03](03_bayesian_thinking.zh.html) | 贝叶斯思维方式——更新的智慧 | 1万人点阵、垃圾邮件朴素贝叶斯、假新闻证据链 | 基础比率 |
| [04](04_ab_test.zh.html) | 客户数据分析 — 精通A/B测试 | 购买漏斗、贝叶斯平均、Beta分布 P(B>A) | 第一天决策 vs 充足样本 |
| [05](05_recommender.zh.html) | 推荐系统的秘密——个性化的科学 | 关联规则、点击 vs 观看时长、余弦协同过滤 | 热门排序 vs 协同过滤 |
| [06](06_financial_risk.zh.html) | 金融风险分析——应对不确定性 | 贷款似然比、假新闻、投资组合 | 分散 vs 集中（条件） |
| [07](07_markov_chain.zh.html) | 马尔可夫链 — 状态变化的预测 | 平稳分布、PageRank、客户生命周期价值 | 当前销售额 vs 留存率 |
| [07m](07m_midterm_review.zh.html) | **期中总结与测验**（第1~7回） | 讲义题目32道、业务计算7题、各回次得分 | — |
| [08](08_monte_carlo.zh.html) | 蒙特卡洛模拟——复杂问题的解法 | 价值 P10·P50·P90、供应链、π、MCMC | 100次 vs 1万次 |
| [09](09_bayesian_network.zh.html) | 贝叶斯网络 — 寻找因果关系 | 邮件漏斗、诊断阳性预测值、满意度因素网络 | 混杂因素 |
| [10](10_nlp_bayes.zh.html) | 自然语言处理 — 文本数据的贝叶斯分析 | 评论情感、舆论比例可信区间、主题判定 | 单词规则 vs 朴素贝叶斯 |
| [11](11_bayesian_vision.zh.html) | 图像与媒体——贝叶斯计算机视觉 | 话题标签后验概率、X光2×2、MC Dropout | 单次预测 vs 观察波动 |
| [12](12_hierarchical_bayes.zh.html) | 企业数据分析 — 层次贝叶斯模型 | 泊松、门店·地区收缩、评分者校正 | 分别估计 vs 分层 |
| [13](13_capstone.zh.html) | 综合项目 — 实战数据科学 | 狄利克雷细分、应用A/B、情景 | 立即应用 vs 分阶段（条件） |
| [13f](13f_final_review.zh.html) | **期末总结与测验**（第8~13回） | 讲义题目30道、业务计算6题、各回次得分 | — |

对决结果为果蝇胜 7 · 算盘宝胜 4 · 有条件 2，为避免"只要怀疑就能赢"的误解而分开列出。

## 各回次页面的结构（非专业版）

**3D总部大楼（本层平面及观看顺序）** → 封面 → 首屏 → **致初次访问者——本页3行说明**（阅读指引 · 展开全部折叠内容） → 登场人物 → 为何是这个主题 → 大图景 → 区块①②③ → **一览仪表盘** → 对决 → 总结 → 结语 → 知识索引 → 本体·文献包 → 页脚。

每个区块（2026-11-11 新手阅读修订）：**本区块要带走的一点**（一句话核心） · **为什么用这个方法**（问题情境 → 前一方法的局限 → 解法 → 简单说） · **数学公式让助手替您问**（学校数学单元 → 公式拆解表 → 用数字算一遍） · 用日常比喻 | 统计学角度 · 区块对话 · 实验面板 · 解答与本区块局限 · （仅有代码的区块）折叠的 Python 代码 · 确认测验2题。

**动态仪表盘：** 第1~13回每页都有将该回核心模型汇集于一屏的仪表盘（滑块 · ▶ 播放 · 4个数字卡片 · 2张图 · 解读）。在目录的综合仪表盘中，可通过回次按钮逐一切换这13个。页面均为白色背景。

每页都是单一文件，无需外部文件即可打开（仅字体来自 Google Fonts）。下载后双击即可使用。

## 数据与准确性

- 所有实验与对决的数据均为**固定种子的说明用模型**，并非真实数据。每张图都标有"示例值"与"说明用模型"标记。
- 讲义引用的企业·平台数据中，未能确认出处的未予采用，或标注为"讲义引用"。
- 金融相关回次（2·6·8）与总结页**仅供教育用途，不构成投资建议。**
- 所有数字均已重新计算；与原始资料不同之处，已在各页页脚的**"与原始资料不同之处"**中注明"原始资料的A在本页改为B"。主要项目：

| 回次 | 原始资料 | 本系列 |
|---|---|---|
| 1·10 | 学习目标·学习内容中与其他课程/回次不同的表述 | 改为正文内容 |
| 3 | 两词垃圾邮件概率 94.8% | 76.8%（朴素贝叶斯计算） |
| 4 | P(B>A) 98.7% | 99.1%（Beta分布重新计算），"置信区间" → "可信区间" |
| 6 | 贷款违约概率 1.8%，批准 | 2.5%，超过基准 → 追加审查 |
| 6 | ρ = −0.5 两资产风险"约10%" | 7.5% |
| 7 | 天气平稳分布 45·35·20% | 各1/3（双随机矩阵） |
| 7 | CLV 183,000韩元 | 141,900韩元（说明转移表后重新计算） |
| 8 | 年销售额平均 $1.6M | $1.83M |
| 9 | PPV（患病率10%）68.7% | 67.9% |
| 11 | "95%置信区间 = 真值落在其中的概率为95%" | 区分频率学派置信区间与贝叶斯可信区间 |
| 5·6·7 | 习题与其他回次题目相同 | 依据回次正文新出题 |

## 文件

```
index.html                      목차
01_…html ~ 13_…html             회차 해설 (한 파일, 그림·데이터·코드 포함)
07m_midterm_review.html         중간 요약정리 및 퀴즈
13f_final_review.html           기말 요약정리 및 퀴즈
KG_00_registry.json             시리즈 지식 그래프 등록부 (개념 ID · 한영 이름)
assets/og_series.jpg            시리즈 공유 미리보기(목차 표지 1200×630)
assets/og/cover_*.jpg           페이지별 공유 미리보기 16장
docs/IMG_PROMPTS_all.md         그림 지시문 전체 70장 (시리즈 대표 표지 · 개별 표지 16 · 칸 그림 39 · 대결 그림 13, Genspark용)
docs/COVER_PROMPTS_series.md    표지 16장만 따로 모은 지시문
docs/IMG_00_index.md            이미지 제작 명세서와 매니페스트
src/                            페이지 데이터(pages/*.py)와 빌드 도구(build/, 대시보드는 build/dash.js)
src/build/tower.py·tower.js·tower.css  3D 본사 타워 첫 화면(층·부서·방 데이터와 그리기)
src/build/add_tower.py          빌드된 회차 HTML에 타워 블록만 넣거나 갈아 끼우기
src/build/home.py               목차 첫 화면(베이지안 해설·목차 카드·건물 썸네일)과 tower.html
```

## 重新构建

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# fruitfly-lab-expressions 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 16쪽 생성
python3 src/build/add_tower.py        # (선택) 이미 빌드된 회차 HTML의 3D 타워 블록만 갈아 끼우기
python3 src/build/patch_home.py       # (선택) 이미 빌드된 index.html 첫 화면 고치기 + tower.html 만들기
python3 src/build/make_docs.py        # docs/ 생성 (src 기준 경로에 맞게 조정)
node src/build/check.js out/*.html    # 390·1280px 가로 넘침·콘솔 오류 점검 (Playwright)
```

## 出处

- 安尚宣（2025）。面向数据科学家的贝叶斯统计学第1~13回讲义稿 v2.1。各页的主要资料。
- 各集的背景文献(Bayes 1763、Metropolis 1953、Page·Brin 1999、Blei 2003、Gal·Ghahramani 2016等)以CSL-JSON、BibTeX、RIS形式收录于各页面的附件中,文献详情标注为“待核实”。

---

作者 · 安尚宣（[www.ahnboat.xyz](https://www.ahnboat.xyz)） · M-Robo 公司 CEO

角色（博士 · 助手（Haru） · 果蝇研究员 · 算盘宝）的名称、设定与绘图版权归安尚宣（个人）所有，未经许可不得使用。图像：角色包 1.3（fruitfly-lab-expressions @ 5269662），实习生西娅、茉雅及旁听者 X1~X3（@ 86d04ac）。

---

<a id="ja"></a>

# データサイエンティストのためのベイズ統計学 — 研究室解説

![博士、助手（ハル）、ショウジョウバエ研究員、アバボットが明るい研究室で概念マップを指している、シリーズの表紙](assets/og_series.jpg)

> 事前の信念から始めて、証拠が来るたびに直していく方法を、数字で学べるだろうか？

講義原稿『データサイエンティストのためのベイズ統計学』第1〜13回を**専門知識のない読者向けの研究室解説ページ**として作り直したシリーズです。博士・助手（ハル）・ショウジョウバエ研究員・アバボットが進行し、対決ではインターンのシア・モアが審判を、まだ公開されていない仲間X1・X2・X3が傍聴席を務めます（すべてのページの「研究室の仲間」紹介には9人が出てきて、X1〜X3は🔒ボタンを押すと見えます）。すべての実験をブラウザで直接動かせます。

- **すぐ見る:** https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html

## 言語

このシリーズは韓国語の原本と外国語版6種で読めます。

- 選び方：画面上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて来たとき、ブラウザの言語が対応言語であればその言語版へ移ります。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html) |
<!-- /i18n:langtable -->

## 建物を見る — P&E グローバル本社タワー（3D）

各回ページの最初の画面は、架空の多国籍企業**P&E グローバル（Prior & Evidence Global）**のソウル本社タワーです。1回が1部署、1部署が1フロアです。

- **目次（index）：** 最初の画面はベイズ統計の解説です（事前確率 × 尤度 → 事後確率、自分で試す信念の更新実験、頻度主義との比較、回ごとの目次カード）。建物はトップのサムネイルモザイクの**建物**欄と「建物で見て回る」サムネイルカードからつながっています。
- **建物を見る（[tower.html](tower.ja.html)、ロビー）：** 建物全体を3Dで示します。フロアを押すと部署の案内カードが開き、右の**フロア案内板**（エレベーターの案内板）と世界の支社の時刻（ソウル・ロンドン・ニューヨーク・シンガポール）からそのまま上がれます。
- **回の階：** 建物でその階が光ったあと外に取り出されて**フロア平面**になります。部屋がそのまま区画です（案内デスク＝3行要約、会議室①②③＝区画、状況室＝ダッシュボード、対決ホール、整理デスク、資料室）。歩く人が見回す順番に動き、部屋を押すとその区画へ降りていきます。下のエレベーターボタンで上下の階（前後の回）とロビー（目次）へ移動できます。

| 階 | 部署（協業支社） | ページ |
|---|---|---|
| R | 屋上展望台 | 期末まとめと小テスト |
| 13F | 経営戦略室・取締役会（ソウル本社） | 13 総合プロジェクト |
| 12F | グローバル店舗運営本部（ドバイ） | 12 階層ベイズ |
| 11F | メディア・ビジョンAIラボ（パリ） | 11 コンピュータビジョン |
| 10F | グローバルVOCセンター（東京） | 10 自然言語処理 |
| 9F | 顧客体験因果分析室（トロント） | 09 ベイジアンネットワーク |
| 8F | サプライチェーン・戦略企画室（ロッテルダム） | 08 モンテカルロ |
| 7M | 中間点検ラウンジ | 中間まとめとクイズ |
| 7F | 顧客ジャーニー・CRMセンター（シドニー） | 07 マルコフ連鎖 |
| 6F | 与信・リスク管理本部（ロンドン） | 06 金融リスク |
| 5F | パーソナライズ推薦チーム（シンガポール） | 05 推薦システム |
| 4F | グロース・マーケティング本部（サンフランシスコ） | 04 A/Bテスト |
| 3F | 信頼・セキュリティセンター（ダブリン） | 03 ベイズ的思考 |
| 2F | 投資戦略室（ニューヨーク） | 02 確率 |
| 1F | グローバル市場調査センター（ソウル・ニューヨーク） | 01 統計学 |
| L | ロビー・案内デスク | 建物を見る（tower.html）・目次 |

3Dは three.js（jsdelivr CDN）で描画します。読み込めない場合も右の案内パネルだけで移動できます。会社・支社の設定は説明用の架空の設定です。

## 構成（15ページ＋目次）

| ページ | タイトル | 自分でやってみること | 対決 |
|---|---|---|---|
| [index](index.ja.html) | 目次・**ベイズ統計とは？**（事前・尤度・事後、信念を更新する実験、頻度論との比較）・表紙モザイク（15ページ＋建物）・回ごとの目次カード・**建物で見て回るサムネイル → [tower.html](tower.ja.html)**・一行要点集（39）・総合ダッシュボード・概念の流れ | — | — |
| [01](01_what_is_statistics.ja.html) | 統計学とは？ — 日常のデータの話 | 打率の標準偏差・変動係数、世論調査100回、保険加入者数 | 無作為1,000人 vs 自発的2万人 |
| [02](02_probability.ja.html) | 確率とは？ — コイン投げから株式投資まで | カードの条件付き確率、相関係数とポートフォリオ、コイン1,000回 | ギャンブラーの誤謬 |
| [03](03_bayesian_thinking.ja.html) | ベイズ的な考え方 — 更新する知恵 | 1万人の点格子、スパムのナイーブベイズ、フェイクニュースの証拠連鎖 | 基準率 |
| [04](04_ab_test.ja.html) | 顧客データ分析 — A/Bテストをマスターしよう | 購買ファネル、ベイズ平均、ベータ分布 P(B>A) | 初日の判断 vs 十分な標本 |
| [05](05_recommender.ja.html) | 推薦システムの秘密 — パーソナライズの科学 | アソシエーション規則、クリック vs 視聴時間、コサイン協調フィルタリング | 人気順 vs 協調フィルタリング |
| [06](06_financial_risk.ja.html) | 金融リスク分析 — 不確実性を扱う方法 | 融資の尤度比、仮想ニュース、ポートフォリオ | 分散 vs 集中（条件付き） |
| [07](07_markov_chain.ja.html) | マルコフ連鎖 — 状態変化の予測 | 定常分布、PageRank、顧客生涯価値 | 今の売上 vs 継続率 |
| [07m](07m_midterm_review.ja.html) | **中間まとめと小テスト**（1〜7回） | 講義問題32問、業務計算7問、回ごとのスコア | — |
| [08](08_monte_carlo.ja.html) | モンテカルロ・シミュレーション — 複雑な問題の解法 | 価値 P10・P50・P90、サプライチェーン、π、MCMC | 100回 vs 1万回 |
| [09](09_bayesian_network.ja.html) | ベイジアンネットワーク — 因果関係を探す | メールのファネル、診断のPPV、満足要因のネット | 交絡要因 |
| [10](10_nlp_bayes.ja.html) | 自然言語処理 — テキストデータのベイズ分析 | レビューの感情、世論比率の信用区間、トピック判定 | 単語一つの規則 vs ナイーブベイズ |
| [11](11_bayesian_vision.ja.html) | 画像とメディア — ベイジアンコンピュータビジョン | ハッシュタグの事後確率、X線の2×2、MCドロップアウト | 一度の予測 vs 揺らぎを見る |
| [12](12_hierarchical_bayes.ja.html) | 企業データ分析 — 階層ベイズモデル | ポアソン、店舗・地域の縮約、評価者の補正 | 別々 vs 階層 |
| [13](13_capstone.ja.html) | 総合プロジェクト — 実践データサイエンス | ディリクレ分割、アプリのA/B、シナリオ | すぐ適用 vs 段階的（条件付き） |
| [13f](13f_final_review.ja.html) | **期末まとめと小テスト**（8〜13回） | 講義問題30問、業務計算6問、回ごとのスコア | — |

対決の結果はショウジョウバエの勝ち7・アバボットの勝ち4・条件付き2で、「疑うだけで勝てる」という誤解が生じないように分けました。

## 各回ページの構成（非専攻者向け）

**3D本社タワー（この階の平面と見て回る順番）** → 表紙 → ヒーロー → **初めての方へ — このページを3行で**（読む道しるべ・折りたたみ内容をすべて開く）→ 登場人物 → なぜこのテーマか → 全体像 → 区画①②③ → **一目でわかるダッシュボード** → 対決 → 整理 → アウトロ → 知識索引 → オントロジー・書誌パッケージ → フッター。

区画ごとに（2026-11-11 初心者向け改訂）：**この区画で持ち帰る一つのこと**（一行の要点）・**なぜこの方法を使うのか**（問題状況 → 前の方法の限界 → 解決 → やさしく言えば）・**数式が苦手な助手が代わりに聞きます**（学校の数学の単元 → 式の部品表 → 数字で一度やってみる）・日常でいえば | 統計では・区画の会話・実験パネル・解き方とこの区画の限界・（コードのある区画だけ）折りたたんだPythonコード・確認クイズ2問。

**動的ダッシュボード：** 1〜13回の各ページには、その回の核心モデルを一画面にまとめたダッシュボードがあります（スライダー・▶再生・数値カード4つ・図2つ・解釈）。目次の総合ダッシュボードでは回のボタンで13個を切り替えられます。画面はすべて白背景です。

各ページは一つのファイルで、外部ファイルなしで開けます（フォントのみ Google Fonts）。ダウンロードしてダブルクリックするだけでも大丈夫です。

## データと正確性

- すべての実験・対決のデータは**シードを固定した説明用モデル**で、実データではありません。図には毎回「例示値」「説明用モデル」の印があります。
- 講義が引用した企業・プラットフォームの数値のうち、出典を確認できなかったものは使わないか「講義引用」と表示しました。
- 金融の回（2・6・8）と要約ページは**教育用であり、投資助言ではありません。**
- 数値はすべて計算し直し、原資料と異なる箇所は各ページのフッターの**「原資料と異なる書き方」**に「原資料のAをこのページではBに変えます」と記しました。主な項目：

| 回 | 原資料 | このシリーズ |
|---|---|---|
| 1·10 | 学習目標・学習内容と異なる課程・回の文言 | 本文の内容に合わせて変更 |
| 3 | 二語スパムの確率 94.8% | 76.8%（ナイーブベイズで計算） |
| 4 | P(B>A) 98.7% | 99.1%（ベータ分布で再計算）、「信頼区間」→「信用区間」 |
| 6 | 融資の延滞確率 1.8%、承認 | 2.5%、基準超過 → 追加審査 |
| 6 | ρ = −0.5 の二資産リスク「約10%」 | 7.5% |
| 7 | 天気の定常分布 45・35・20% | 各1/3（二重確率行列） |
| 7 | CLV 183,000ウォン | 141,900ウォン（遷移表を明示して再計算） |
| 8 | 年間売上の平均 $1.6M | $1.83M |
| 9 | PPV（有病率10%）68.7% | 67.9% |
| 11 | 「95%信頼区間 = 真の値がある確率95%」 | 頻度論の信頼区間とベイズの信用区間を区別 |
| 5·6·7 | 問題演習が他の回の問題と同じ | 回の本文から新しい問題を作成 |

## ファイル

```
index.html                      목차
01_…html ~ 13_…html             회차 해설 (한 파일, 그림·데이터·코드 포함)
07m_midterm_review.html         중간 요약정리 및 퀴즈
13f_final_review.html           기말 요약정리 및 퀴즈
KG_00_registry.json             시리즈 지식 그래프 등록부 (개념 ID · 한영 이름)
assets/og_series.jpg            시리즈 공유 미리보기(목차 표지 1200×630)
assets/og/cover_*.jpg           페이지별 공유 미리보기 16장
docs/IMG_PROMPTS_all.md         그림 지시문 전체 70장 (시리즈 대표 표지 · 개별 표지 16 · 칸 그림 39 · 대결 그림 13, Genspark용)
docs/COVER_PROMPTS_series.md    표지 16장만 따로 모은 지시문
docs/IMG_00_index.md            이미지 제작 명세서와 매니페스트
src/                            페이지 데이터(pages/*.py)와 빌드 도구(build/, 대시보드는 build/dash.js)
src/build/tower.py·tower.js·tower.css  3D 본사 타워 첫 화면(층·부서·방 데이터와 그리기)
src/build/add_tower.py          빌드된 회차 HTML에 타워 블록만 넣거나 갈아 끼우기
src/build/home.py               목차 첫 화면(베이지안 해설·목차 카드·건물 썸네일)과 tower.html
```

## 再ビルド

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# fruitfly-lab-expressions 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 16쪽 생성
python3 src/build/add_tower.py        # (선택) 이미 빌드된 회차 HTML의 3D 타워 블록만 갈아 끼우기
python3 src/build/patch_home.py       # (선택) 이미 빌드된 index.html 첫 화면 고치기 + tower.html 만들기
python3 src/build/make_docs.py        # docs/ 생성 (src 기준 경로에 맞게 조정)
node src/build/check.js out/*.html    # 390·1280px 가로 넘침·콘솔 오류 점검 (Playwright)
```

## 出典

- 安尚宣（2025）。データサイエンティストのためのベイズ統計学 第1〜13回 講義原稿 v2.1。各ページの主な資料。
- 各集的背景文献(Bayes 1763、Metropolis 1953、Page·Brin 1999、Blei 2003、Gal·Ghahramani 2016等)以CSL-JSON、BibTeX、RIS形式收录于各页面的附件中,文献详情标注为“待核实”。

---

文 · 安尚宣（[www.ahnboat.xyz](https://www.ahnboat.xyz)）· (株)M-Robo 代表

キャラクター（博士・助手（ハル）・ショウジョウバエ研究員・アバボット）の名前・設定・絵の著作権は安尚宣（個人）にあり、許可なく使用できません。絵：キャラクターパック 1.3（fruitfly-lab-expressions @ 5269662）、インターンのシア・モアと傍聴者X1〜X3（@ 86d04ac）。

---

<a id="uz"></a>

# Maʼlumot olimlari uchun Bayes statistikasi — tadqiqot sharhi

![Doktor, Yordamchi (Haru), Meva pashshasi tadqiqotchisi va AbaBot yorugʻ laboratoriyada tushuncha xaritasini koʻrsatmoqda — seriya muqovasi](assets/og_series.jpg)

> Oldindan ishonchdan boshlab, har bir yangi dalil kelganda uni qanday o'zgartirishni raqamlar bilan o'rganish mumkinmi?

«Maʼlumot fanchilari uchun Bayes statistikasi» ma'ruza matnining 1–13-darslarini **noxassislar uchun laboratoriya sharhi sahifalari** shaklida qayta yaratilgan seriya. Doktor, Yordamchi (Haru), Meva pashshasi tadqiqotchisi va AbaBot olib boradi; bellashuvlarda stajyor Sia va Moa hakam, hali oshkor etilmagan X1, X2, X3 esa tomoshabin boʻlib oʻtiradi (har bir sahifadagi «Laboratoriya aʼzolari» boʻlimida toʻqqiz aʼzo koʻrsatilgan, X1–X3 esa 🔒 tugmasini bosgandan keyin koʻrinadi). Barcha tajribalarni brauzerda oʻzingiz ishga tushirishingiz mumkin.

- **Bevosita koʻrish:** https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html

## Til

Bu seriyani koʻrib chiqish mumkin: asl koreys tilida va 6 ta chet tilida.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katakchasidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi kirganda, brauzer tili qoʻllab-quvvatlangan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tilli fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html) |
<!-- /i18n:langtable -->

## Binoni koʻrish — P&E global bosh ofis minorasi (3D)

Darslar sahifasining birinchi ekrani uydirma koʻp millatli kompaniya **P&E global (Prior & Evidence Global)** Seul bosh ofis minorasidir. Bir dars — bir boʻlim, bir boʻlim — bir qavat.

- **Mundarija (index):** birinchi ekran Bayes statistikasi sharhidir (apriori ehtimollik × oʻxshashlik → aposteriori ehtimollik, oʻzingiz sinab koʻradigan ishonchni yangilash tajribasi, chastotachilik bilan solishtirish, darslar boʻyicha kartalar). Bino bosh sahifadagi mozaikaning «Bino» katagi va «Bino boʻylab sayr» kartasi orqali ochiladi.
- **Binoni koʻrish ([tower.html](tower.uz.html), lobbi):** butun binoni 3D da koʻrsatadi. Qavatni bosganda boʻlim izoh kartasi ochiladi, oʻng tomondagi **qavat koʻrsatkichi** (lift taxtasi) va jahon filiallari vaqti (Seul, London, Nyu-York, Singapur) orqali bevosita yuqoriga chiqish mumkin.
- **Qavat sahifasi:** Binoda bu qavat yoritilgach, tashqariga olinib **qavat rejasi**ga aylanadi. Xona shu sahifaning boʻlimi boʻladi (axborot stoli=3 qatorli xulosa, yigʻilish xonalari ①②③=boʻlimlar, vaziyat xonasi=boshqaruv paneli, bellashuv zali, tartiblash stoli, arxiv). Yurgan odam koʻrib chiqqan tartibda harakat qiladi, xonani bossangiz oʻsha boʻlimga tushasiz. Pastdagi lift tugmalari bilan yuqori va pastki qavatlar (oldingi va keyingi boʻlimlar) hamda lobbiga (mundarijaga) oʻtasiz.

| qavat | boʻlim (hamkor filial) | sahifa |
|---|---|---|
| R | tomdagi kuzatuv maydoni | Yakuniy xulosa va test |
| 13F | Strategiya boshqarmasi · Direktorlar kengashi (Seul bosh ofisi) | 13 Yakuniy loyiha |
| 12F | Global doʻkon boshqaruvi boshqarmasi (Dubay) | 12 Ierarxik Bayes |
| 11F | Media va koʻrish AI laboratoriyasi (Parij) | 11 Kompyuter koʻrishi |
| 10F | Global VOC markazi (Tokio) | 10 Tabiiy tilni qayta ishlash |
| 9F | Mijoz tajribasi sabab-oqibat tahlili boʻlimi (Toronto) | 09 Bayes tarmogʻi |
| 8F | Taʼminot zanjiri va strategik rejalashtirish boʻlimi (Rotterdam) | 08 Monte-Karlo |
| 7M | Oraliq tekshiruv lounji | Oraliq xulosa va test |
| 7F | Mijoz safari va CRM markazi (Sidney) | 07 Markov zanjiri |
| 6F | Kredit va risk boshqaruvi boshqarmasi (London) | 06 Moliyaviy risk |
| 5F | Shaxsiylashtirilgan tavsiya jamoasi (Singapur) | 05 Tavsiya tizimlari |
| 4F | Oʻsish marketingi boshqarmasi (San-Fransisko) | 04 A/B test |
| 3F | Ishonch va xavfsizlik markazi (Dublin) | 03 Bayes tafakkuri |
| 2F | Investitsiya strategiyasi boʻlimi (Nyu-York) | 02 Ehtimollik |
| 1F | Global bozor tadqiqoti markazi (Seul · Nyu-York) | 01 Statistika |
| L | Lobbi · axborot stoli | Binoni koʻrish (tower.html) · mundarija |

3D three.js (jsdelivr CDN) bilan chiziladi. Yuklanmasa ham oʻng tomondagi yoʻriqnoma orqali oddiygina harakatlanishingiz mumkin. Kompaniya va filial sozlamalari tushuntirish uchun oʻylab topilgan.

## Tuzilishi (15 sahifa + mundarija)

| sahifa | Sarlavha | Oʻzingiz qiling | Bellashuv |
|---|---|---|---|
| [index](index.uz.html) | Mundarija · **Bayes statistikasi nima?** (oldingi, ehtimollik, keyingi; ishonchni oʻzgartirish tajribasi; chastotachilik bilan solishtirish) · muqova mozaikasi (15 sahifa + bino) · har bir qavatning mundarija kartochkasi · **binoni koʻrish miniatyurasi → [tower.html](tower.uz.html)** · bir qatorli asosiy fikrlar toʻplami (39) · umumiy boshqaruv paneli · tushunchalar oqimi | — | — |
| [01](01_what_is_statistics.uz.html) | Statistika nima? — kundalik hayotdagi ma’lumotlar haqida hikoya | Zarbalar oʻrtacha oʻzgaruvchanligi va variatsiya koeffitsienti, 100 marta saylov soʻrovi, sugʻurta mijozlari soni | Tasodifiy 1 000 kishi va ixtiyoriy 20 000 kishi |
| [02](02_probability.uz.html) | Ehtimollik nima? — tanga tashlashdan aktsiya investitsiyasigacha | Karta shartli ehtimoli, korrelyatsiya va portfel, tanga 1 000 marta | Qimorbozning xatosi |
| [03](03_bayesian_thinking.uz.html) | Bayes tafakkuri — yangilanuvchi donolik | 10 000 kishilik nuqta toʻri, spam naiv Bayes, soxta xabar dalil zanjiri | Asosiy stavka |
| [04](04_ab_test.uz.html) | Mijoz ma'lumotlarini tahlil qilish — A/B testni o'zlashtirish | Xarid voronkasi, Bayes oʻrtachasi, Beta taqsimoti P(B>A) | Birinchi kunlik qaror va yetarli namuna |
| [05](05_recommender.uz.html) | Tavsiya tizimining siri — shaxsiylashtirish fani | Assotsiatsiya qoidalari, bosish va koʻrish vaqti, kosinus hamkorlikdagi filtrlash | Mashhurlik boʻyicha va hamkorlikdagi filtrlash |
| [06](06_financial_risk.uz.html) | Moliyaviy xavf tahlili — noaniqlik bilan ishlash | Kredit olish nisbati, soxta yangiliklar, portfel | Diversifikatsiya va konsentratsiya (shartli) |
| [07](07_markov_chain.uz.html) | Markov zanjiri — holat oʻzgarishini bashorat qilish | Normal taqsimot, PageRank, mijozning umr boʻyi qiymati | Hozirgi savdo va saqlanish darajasi |
| [07m](07m_midterm_review.uz.html) | **Oraliq xulosa va test** (1–7 boʻlim) | Darslikda 32 ta savol, 7 ta amaliy hisob masalasi, boʻlimlar boʻyicha ball | — |
| [08](08_monte_carlo.uz.html) | Monte-Karlo simulyatsiyasi — murakkab muammolar yechimi | Qiymat P10·P50·P90, taʼminot zanjiri, π, MCMC | 100 marta va 10 000 marta |
| [09](09_bayesian_network.uz.html) | Bayes tarmogʻi — sabab-oqibatni topish | Elektron pochta voronkasi, tashxis PPV, qanoatlanish omillari toʻri | Chalgʻituvchi omillar |
| [10](10_nlp_bayes.uz.html) | Tabiiy tilni qayta ishlash — matn maʼlumotlarining Bayes tahlili | Sharhlar hissiyoti, fikr ulushi ishonch oraligʻi, mavzuni aniqlash | Bitta soʻz qoidasi va naiv Bayes |
| [11](11_bayesian_vision.uz.html) | Tasvir va media — Bayes kompyuter koʻrishi | Xeshteg keyingi ehtimoli, X-ray 2×2, MC dropout | Bir marta bashorat va tebranishni koʻrish |
| [12](12_hierarchical_bayes.uz.html) | Korporativ maʼlumotlar tahlili — ierarxik Bayes modeli | Puasson, doʻkon va hudud siljishi, baholovchini tuzatish | Alohida va ierarxik |
| [13](13_capstone.uz.html) | Yakuniy loyiha — amaliy data science | Dirixle segmentatsiyasi, ilova A/B, stsenariylar | Darhol qoʻllash va bosqichma-bosqich (shartli) |
| [13f](13f_final_review.uz.html) | **Yakuniy xulosa va test** (8–13 boʻlim) | Darslikda 30 ta savol, 6 ta amaliy hisob masalasi, boʻlimlar boʻyicha ball | — |

Bellashuv natijalari: Pashsha gʻolib 7 · AbaBot gʻolib 4 · shartli 2 — «faqat shubha qilsang yutasan» degan noto‘g‘ri tushuncha paydo boʻlmasligi uchun ajratilgan.

## Har bir boʻlim sahifasining tuzilishi (boshlovchilar uchun)

**3D bosh ofis binosi (bu qavat rejasi va koʻrish tartibi)** → muqova → kirish → **Birinchi marta kelganlarga — bu sahifa 3 qatorda**(oʻqish yoʻli · yashirin mazmunni ochish) → qahramonlar → nega bu mavzu → umumiy rasm → xonalar ①②③ → **bir qarashda boshqaruv paneli** → bellashuv → xulosa → xotima → bilimlar indeksi → ontologiya va bibliografiya toʻplami → pastki qism.

Har bir xonada (2026-11-11, boshlovchilar uchun qayta koʻrib chiqilgan): **bu xonadan olinadigan bitta narsa** (bir qatorli asosiy fikr) · **nega shu usul kerak** (muammo → oldingi usulning chegarasi → yechim → oddiy tilda) · **matematik formulalardan qoʻrqadigan yordamchi oʻrniga soʻraydi** (maktab matematikasi mavzusi → formula boʻlaklari jadvali → sonlarda bir marta hisoblash) · kundalik hayotda | statistikada · xona suhbati · tajriba paneli · yechim va bu xonaning chegaralari · (faqat kodli xonalarda) yigʻilgan Python kodi · tekshiruv testi, 2 savol.

**Dinamik boshqaruv paneli:** 1–13 boʻlim sahifalarining har birida oʻsha boʻlimning asosiy modeli bir ekranda jamlangan boshqaruv paneli bor (slayderlar · ▶ ijro · 4 ta raqamli karta · 2 ta rasm · izoh). Mundarijadagi umumiy boshqaruv panelida boʻlim tugmalari bilan 13 tasini almashtirib koʻrish mumkin. Ekranlar hammasi oq fonda.

Har bir sahifa bitta fayl boʻlib, tashqi fayllarsiz ochiladi (faqat shriftlar Google Fonts). Yuklab olib ikki marta bosish ham mumkin.

## Maʼlumotlar va aniqlik

- Barcha tajriba va bellashuvlarning maʼlumotlari **urugʻi qat’iy belgilangan tushuntirish modellari** boʻlib, haqiqiy maʼlumot emas. Har bir rasmda «Misol qiymatlar», «Tushuntirish modeli» belgisi bor.
- Darslikda keltirilgan kompaniya va platforma koʻrsatkichlaridan manbasi tekshirilmagani yozilmagan yoki «darslik keltirgan» deb belgilangan.
- Moliyaviy boʻlimlar (2·6·8) va xulosa sahifalari **faqat taʼlim maqsadida, investitsiya maslahati emas.**
- Barcha raqamlar qayta hisoblangan; asl maʼlumotdan farq qiladigan joylar har bir sahifa pastidagi **«Asl maʼlumotdan farqli joylar»**da «asl maʼlumotdagi A bu sahifada B bilan almashtiriladi» shaklida yozilgan. Asosiy bandlar:

| Boʻlim | Asl maʼlumot | Bu seriyada |
|---|---|---|
| 1·10 | Oʻquv maqsadi/mazmuni boshqa kurs/boʻlim matni boʻlgan joyda | Asosiy matn mazmuniga almashtirildi |
| 3 | Ikki soʻzli spam ehtimoli 94.8% | 76.8% (naiv Bayes hisobi) |
| 4 | P(B>A) 98.7% | 99.1% (Beta taqsimoti qayta hisoblandi), «ishonch oraligʻi» → «ishonch oraligʻi (kredit)» |
| 6 | Kredit qarzdorlik ehtimoli 1.8%, tasdiqlandi | 2.5%, chegaradan oshdi → qoʻshimcha tekshiruv |
| 6 | ρ = −0.5 ikki aktiv xavfi «taxminan 10%» | 7.5% |
| 7 | Ob-havo normal taqsimoti 45·35·20% | Har biri 1/3 (ikki tomonlama ehtimollik matritsasi) |
| 7 | CLV 183 000 won | 141 900 won (o‘tish jadvali ochilib qayta hisoblangan) |
| 8 | Yillik savdo oʻrtacha $1.6M | $1.83M |
| 9 | PPV (kasallik tarqalishi 10%) 68.7% | 67.9% |
| 11 | «95% ishonch oraligʻi = haqiqiy qiymat boʻlish ehtimoli 95%» | Chastotachilik ishonch oraligʻi va Bayes ishonch oraligʻi farqlandi |
| 5·6·7 | Masala yechimi boshqa boʻlim savollari bilan bir xil | Boʻlim matni asosida yangi savollar |

## Fayllar

```
index.html                      목차
01_…html ~ 13_…html             회차 해설 (한 파일, 그림·데이터·코드 포함)
07m_midterm_review.html         중간 요약정리 및 퀴즈
13f_final_review.html           기말 요약정리 및 퀴즈
KG_00_registry.json             시리즈 지식 그래프 등록부 (개념 ID · 한영 이름)
assets/og_series.jpg            시리즈 공유 미리보기(목차 표지 1200×630)
assets/og/cover_*.jpg           페이지별 공유 미리보기 16장
docs/IMG_PROMPTS_all.md         그림 지시문 전체 70장 (시리즈 대표 표지 · 개별 표지 16 · 칸 그림 39 · 대결 그림 13, Genspark용)
docs/COVER_PROMPTS_series.md    표지 16장만 따로 모은 지시문
docs/IMG_00_index.md            이미지 제작 명세서와 매니페스트
src/                            페이지 데이터(pages/*.py)와 빌드 도구(build/, 대시보드는 build/dash.js)
src/build/tower.py·tower.js·tower.css  3D 본사 타워 첫 화면(층·부서·방 데이터와 그리기)
src/build/add_tower.py          빌드된 회차 HTML에 타워 블록만 넣거나 갈아 끼우기
src/build/home.py               목차 첫 화면(베이지안 해설·목차 카드·건물 썸네일)과 tower.html
```

## Qayta qurish

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# fruitfly-lab-expressions 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 16쪽 생성
python3 src/build/add_tower.py        # (선택) 이미 빌드된 회차 HTML의 3D 타워 블록만 갈아 끼우기
python3 src/build/patch_home.py       # (선택) 이미 빌드된 index.html 첫 화면 고치기 + tower.html 만들기
python3 src/build/make_docs.py        # docs/ 생성 (src 기준 경로에 맞게 조정)
node src/build/check.js out/*.html    # 390·1280px 가로 넘침·콘솔 오류 점검 (Playwright)
```

## Manba

- Ahn Sangsun (2025). Maʼlumotlar olimi uchun Bayes statistikasi, 1–13 boʻlim ma’ruza matni v2.1. Har bir sahifaning asosiy manbasi.
- 各集的背景文献(Bayes 1763、Metropolis 1953、Page·Brin 1999、Blei 2003、Gal·Ghahramani 2016等)以CSL-JSON、BibTeX、RIS形式收录于各页面的附件中,文献详情标注为“待核实”。

---

Muallif · Ahn Sangsun ([www.ahnboat.xyz](https://www.ahnboat.xyz)) · M-Robo kompaniyasi rahbari

Qahramonlarning (Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot) ismlari, sozlamalari va rasmlarining mualliflik huquqi Ahn Sangsunga (shaxsan) tegishli va ruxsatsiz foydalanib boʻlmaydi. Rasmlar: qahramonlar toʻplami 1.3 (fruitfly-lab-expressions @ 5269662), stajyor Sia va Moa hamda tomoshabinlar X1–X3 (@ 86d04ac).

---

<a id="ru"></a>

# Байесовская статистика для специалистов по данным — лабораторный разбор

![Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот в светлой лаборатории указывают на карту понятий — обложка серии](assets/og_series.jpg)

> Можно ли научиться в числах тому, как, начав с исходного убеждения, менять его по мере поступления новых доказательств?

Серия — это «лабораторный разбор» конспектов «Байесовская статистика для специалистов по данным» (уроки 1–13), переработанный для читателей без технического бэкграунда. Ведут Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот; в поединках судьями выступают стажёры Сия и Моа, а девять сотрудников лаборатории, включая секретных X1, X2, X3 (откроются по кнопке 🔒), сидят в зрительном зале (все они представлены в разделе «Знакомство с сотрудниками» на каждой странице). Все эксперименты можно запустить в браузере.

- **Открыть сразу:** https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html

## Язык

Серия доступна на корейском (оригинал) и шести переводах.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на переводную версию. Если вы открыли переводной адрес напрямую, он откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу, например, `?lang=en`.
- Файлы переводов имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html) |
<!-- /i18n:langtable -->

## Осмотр здания — головной офис P&E Global (3D)

Первый экран страниц уроков — это вымышленный головной офис **P&E Global (Prior & Evidence Global)**, международной компании. Один урок — один отдел, один отдел — один этаж.

- **Оглавление (index):** первый экран — это обзор байесовской статистики (априорная вероятность × правдоподобие → апостериорная вероятность, интерактивный эксперимент с пересмотром убеждений, сравнение с частотным подходом, карточки уроков). Здание открывается через плитку «Здание» в мозаике вступления и через миниатюру «Осмотр здания».
- **Осмотр здания ([tower.html](tower.ru.html), холл):** показывает всё здание в 3D. Нажмите на этаж — откроется карточка отдела; справа **табличка этажей** (как в лифте) и время в мировых филиалах (Сеул, Лондон, Нью-Йорк, Сингапур) помогут быстро подняться.
- **Страница этажа:** после того как этаж здания засиял, его выносят наружу и он становится **планом этажа**. Каждая комната — это отдельная секция (стойка ресепшн = сводка в 3 строках, переговорные ①②③ = секции, пульт = дашборд, зал поединков, стол итогов, архив). Ходите по ним в том порядке, в каком их осматривает посетитель; нажмите на комнату — и вы спуститесь в эту секцию. Кнопки лифта внизу переносят на этаж выше и ниже (предыдущая и следующая глава) и в вестибюль (оглавление).

| этаж | Отдел (отделение-партнёр) | стр. |
|---|---|---|
| R | Смотровая площадка на крыше | Итоговое резюме и тест |
| 13F | Стратегический отдел · Совет директоров (головной офис, Сеул) | 13 Комплексный проект |
| 12F | Глобальный отдел управления магазинами (Дубай) | 12 Иерархический байесовский анализ |
| 11F | Лаборатория медиа и ИИ для зрения (Париж) | 11 Компьютерное зрение |
| 10F | Глобальный центр VOC (Токио) | 10 Обработка естественного языка |
| 9F | Лаборатория причинного анализа клиентского опыта (Торонто) | 09 Байесовские сети |
| 8F | Отдел цепочек поставок и стратегического планирования (Роттердам) | 08 Монте-Карло |
| 7M | Лаунж промежуточной проверки | Промежуточное резюме и квиз |
| 7F | Центр клиентского пути и CRM (Сидней) | 07 Марковские цепи |
| 6F | Управление кредитами и рисками (Лондон) | 06 Финансовый риск |
| 5F | Команда персонализированных рекомендаций (Сингапур) | 05 Рекомендательные системы |
| 4F | Блок growth-маркетинга (Сан-Франциско) | 04 A/B-тесты |
| 3F | Центр доверия и безопасности (Дублин) | 03 Байесовское мышление |
| 2F | Отдел инвестиционной стратегии (Нью-Йорк) | 02 Вероятность |
| 1F | Глобальный центр маркетинговых исследований (Сеул · Нью-Йорк) | 01 Статистика |
| L | Вестибюль · стойка ресепшн | Просмотр здания (tower.html) · оглавление |

3D рисуется с помощью three.js (CDN jsdelivr). Если его не удаётся загрузить, перемещаться можно и только по указателю справа. Настройки компании и отделений — вымышленные, для объяснения.

## Состав (15 страниц + оглавление)

| стр. | Название | Попробуйте сами | Поединок |
|---|---|---|---|
| [index](index.ru.html) | Оглавление · **Что такое байесовская статистика?** (априорное, правдоподобие, апостериорное; эксперимент с исправлением убеждений; сравнение с частотным подходом) · мозаика обложки (15 страниц + здание) · карточки оглавления по главам · **миниатюра обзора здания → [tower.html](tower.ru.html)** · сборник ключевых мыслей в одну строку (39) · сводный дашборд · схема понятий | — | — |
| [01](01_what_is_statistics.ru.html) | Что такое статистика? — истории из повседневных данных | Стандартное отклонение и коэффициент вариации средних бэттинга, 100 опросов, число застрахованных | 1 000 случайных людей против 20 000 добровольцев |
| [02](02_probability.ru.html) | Что такое вероятность? — от бросания монеты до инвестиций в акции | Условная вероятность по картам, корреляция и портфель, 1 000 бросков монеты | Ошибка игрока |
| [03](03_bayesian_thinking.ru.html) | Байесовский подход — мудрость обновления | Точечная сетка на 10 000 человек, наивный байес для спама, цепочка улик фейковых новостей | Базовая частота |
| [04](04_ab_test.ru.html) | Анализ клиентских данных — освоение A/B-тестов | Воронка покупок, байесовское среднее, бета-распределение P(B>A) | Решение в первый день против достаточной выборки |
| [05](05_recommender.ru.html) | Секрет рекомендательных систем — наука персонализации | Правила ассоциаций, клик против времени просмотра, коллаборативная фильтрация по косинусу | По популярности против коллаборативной фильтрации |
| [06](06_financial_risk.ru.html) | Анализ финансовых рисков — как работать с неопределённостью | Отношение правдоподобий для кредита, гипотетические новости, портфель | Диверсификация против концентрации (условная) |
| [07](07_markov_chain.ru.html) | Цепь Маркова — прогноз изменения состояний | Стационарное распределение, PageRank, пожизненная ценность клиента | Текущая выручка против удержания |
| [07m](07m_midterm_review.ru.html) | **Промежуточное резюме и тест** (главы 1–7) | 32 вопроса из учебного пособия, 7 рабочих расчётов, баллы по главам | — |
| [08](08_monte_carlo.ru.html) | Монте-Карло-симуляция — решение сложных задач | Ценность P10·P50·P90, цепочка поставок, π, MCMC | 100 раз против 10 000 раз |
| [09](09_bayesian_network.ru.html) | Байесовская сеть — поиск причинных связей | Воронка email-рассылки, диагностический PPV, сеть факторов удовлетворённости | Смешивающий фактор |
| [10](10_nlp_bayes.ru.html) | Обработка естественного языка — байесовский анализ текстовых данных | Тональность отзывов, доверительный интервал доли мнений, определение темы | Правило по одному слову против наивного байеса |
| [11](11_bayesian_vision.ru.html) | Изображения и медиа — байесовское компьютерное зрение | Апостериорная вероятность хэштега, 2×2 для рентгена, MC-dropout | Одно предсказание против просмотра разброса |
| [12](12_hierarchical_bayes.ru.html) | Анализ бизнес-данных — иерархическая байесовская модель | Пуассон, сжатие по магазинам и регионам, калибровка оценщиков | Отдельно против иерархии |
| [13](13_capstone.ru.html) | Итоговый проект — практическая наука о данных | Сегментация по Дирихле, A/B для приложения, сценарии | Сразу применить против пошагового (условная) |
| [13f](13f_final_review.ru.html) | **Итоговое резюме и тест** (главы 8–13) | 30 вопросов из учебного пособия, 6 рабочих расчётов, баллы по главам | — |

Итоги поединка: дрозофила победила 7 раз, АбаБот — 4, условных — 2, поэтому разделено так, чтобы не возникло ошибочного вывода, что «достаточно сомневаться, чтобы выиграть».

## Структура страницы каждой главы (для неспециалистов)

**3D-башня головного офиса (план этого этажа и порядок осмотра)** → обложка → вступление → **Тем, кто здесь впервые — эта страница в 3 строках** (путеводитель по чтению · раскрыть всё) → персонажи → почему эта тема → общая картина → секции ①②③ → **дашборд одним взглядом** → поединок → итоги → финал → индекс знаний → пакет онтологии и библиографии → подвал.

В каждой секции (обновление 2026-11-11 для начинающих): **одна вещь, которую стоит забрать из этой секции** (ключевая мысль в одну строку) · **зачем нужен этот метод** (проблема → ограничение предыдущего метода → решение → проще говоря) · **ассистент, которому трудно с формулами, спрашивает за вас** (тема школьной математики → таблица частей формулы → разбор на числах) · В быту | В статистике · диалог секции · панель экспериментов · разбор и ограничения секции · (только для секций с кодом) свёрнутый код Python · 2 вопроса для проверки.

**Динамические дашборды:** на каждой странице глав 1–13 есть дашборд с ключевыми моделями главы на одном экране (ползунки · ▶ воспроизведение · 4 числовые карточки · 2 графика · интерпретация). В сводном дашборде оглавления кнопками глав можно переключаться между 13 вариантами. Все экраны на белом фоне.

Каждая страница — один файл, открывается без внешних файлов (только шрифты Google Fonts). Можно скачать и открыть двойным щелчком.

## Данные и точность

- Данные всех экспериментов и поединков — **модели для объяснения с фиксированным seed**, а не реальные данные. На каждом графике стоит пометка «примерные значения», «модель для объяснения».
- Числа о компаниях и платформах из учебного пособия, источник которых не удалось проверить, не использованы или помечены «цитата из пособия».
- Финансовые главы (2·6·8) и итоговые страницы — **для обучения, не инвестиционная консультация.**
- Все числа пересчитаны заново; места, где текст отличается от исходника, записаны в подвале каждой страницы под заголовком **«Где я отошёл от исходника»** в виде «в исходнике A, на этой странице — B». Основные пункты:

| Урок | Исходник | В этой серии |
|---|---|---|
| 1·10 | Фразы о целях и содержании обучения из другого курса/главы | Заменено на содержание основного текста |
| 3 | Вероятность спама для двух слов 94,8% | 76,8% (расчёт наивного байеса) |
| 4 | P(B>A) 98.7% | 99,1% (пересчёт бета-распределением), «доверительный интервал» → «кредитный интервал» |
| 6 | Вероятность просрочки кредита 1,8%, одобрено | 2,5%, выше порога → дополнительная проверка |
| 6 | ρ = −0,5, риск двух активов «около 10%» | 7.5% |
| 7 | Нормальное распределение погоды 45·35·20% | По 1/3 (дважды стохастическая матрица) |
| 7 | CLV 183 000 вон | 141 900 вон (пересчитано с раскрытием таблицы переходов) |
| 8 | Средняя годовая выручка $1,6M | $1.83M |
| 9 | PPV (распространённость 10%) 68,7% | 67.9% |
| 11 | «95% доверительный интервал = вероятность 95%, что истинное значение внутри» | Различение частотного доверительного интервала и байесовского кредитного интервала |
| 5·6·7 | Решение задач совпадает с вопросами других глав | Новые вопросы на основе текста главы |

## Файлы

```
index.html                      목차
01_…html ~ 13_…html             회차 해설 (한 파일, 그림·데이터·코드 포함)
07m_midterm_review.html         중간 요약정리 및 퀴즈
13f_final_review.html           기말 요약정리 및 퀴즈
KG_00_registry.json             시리즈 지식 그래프 등록부 (개념 ID · 한영 이름)
assets/og_series.jpg            시리즈 공유 미리보기(목차 표지 1200×630)
assets/og/cover_*.jpg           페이지별 공유 미리보기 16장
docs/IMG_PROMPTS_all.md         그림 지시문 전체 70장 (시리즈 대표 표지 · 개별 표지 16 · 칸 그림 39 · 대결 그림 13, Genspark용)
docs/COVER_PROMPTS_series.md    표지 16장만 따로 모은 지시문
docs/IMG_00_index.md            이미지 제작 명세서와 매니페스트
src/                            페이지 데이터(pages/*.py)와 빌드 도구(build/, 대시보드는 build/dash.js)
src/build/tower.py·tower.js·tower.css  3D 본사 타워 첫 화면(층·부서·방 데이터와 그리기)
src/build/add_tower.py          빌드된 회차 HTML에 타워 블록만 넣거나 갈아 끼우기
src/build/home.py               목차 첫 화면(베이지안 해설·목차 카드·건물 썸네일)과 tower.html
```

## Пересобрать

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# fruitfly-lab-expressions 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 16쪽 생성
python3 src/build/add_tower.py        # (선택) 이미 빌드된 회차 HTML의 3D 타워 블록만 갈아 끼우기
python3 src/build/patch_home.py       # (선택) 이미 빌드된 index.html 첫 화면 고치기 + tower.html 만들기
python3 src/build/make_docs.py        # docs/ 생성 (src 기준 경로에 맞게 조정)
node src/build/check.js out/*.html    # 390·1280px 가로 넘침·콘솔 오류 점검 (Playwright)
```

## Источник

- Ан Сансун (2025). Курс лекций по байесовской статистике для специалистов по данным, главы 1–13, версия v2.1. Основной источник каждой страницы.
- 各集的背景文献(Bayes 1763、Metropolis 1953、Page·Brin 1999、Blei 2003、Gal·Ghahramani 2016等)以CSL-JSON、BibTeX、RIS形式收录于各页面的附件中,文献详情标注为“待核实”。

---

Автор · Ан Сансун ([www.ahnboat.xyz](https://www.ahnboat.xyz)) · генеральный директор M-Robo

Имена, настройки и изображения персонажей (Доктор · ассистент (Хару) · Исследователь-дрозофила · АбаБот) принадлежат Ан Сансуну (физическому лицу) и не могут использоваться без разрешения. Изображения: набор персонажей 1.3 (fruitfly-lab-expressions @ 5269662), стажёрки Сия и Моа и зрители X1–X3 (@ 86d04ac).

---

<a id="vi"></a>

# Thống kê Bayes cho nhà khoa học dữ liệu — giải thích phòng thí nghiệm

![Tiến sĩ, trợ lý (Haru), Nhà nghiên cứu Ruồi giấm và AbaBot đang chỉ bản đồ khái niệm trong phòng thí nghiệm sáng sủa — ảnh bìa chuỗi](assets/og_series.jpg)

> Có thể học bằng con số cách bắt đầu từ niềm tin ban đầu và sửa dần khi bằng chứng đến không?

Chuỗi này dựng lại bản thảo bài giảng "Thống kê Bayes cho nhà khoa học dữ liệu" Chương 1–13 thành **trang giải thích phòng nghiên cứu dành cho độc giả không chuyên**. Tiến sĩ · trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt; trong các đối đầu, thực tập sinh Sia·Moa làm trọng tài, còn các thành viên X1·X2·X3 chưa công bố ngồi ở khán đài (mục "Các thành viên phòng nghiên cứu" ở mọi trang giới thiệu đủ chín thành viên; X1~X3 chỉ hiện khi nhấn nút 🔒).   Mọi thí nghiệm đều có thể chạy trực tiếp trên trình duyệt.

- **Xem ngay:** https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html

## Ngôn ngữ

Chuỗi này có sẵn bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html) |
<!-- /i18n:langtable -->

## Xem tòa nhà — Trụ sở P&E Global (3D)

Trang đầu của mỗi chương là trụ sở P&E Global ở Seoul của tập đoàn đa quốc gia giả định **P&E Global (Prior & Evidence Global)**. Mỗi chương là một phòng ban, và mỗi phòng ban là một tầng.

- **Mục lục (index):** Trang đầu là phần giải thích thống kê Bayes (xác suất tiên nghiệm × khả năng → xác suất hậu nghiệm, thí nghiệm tự sửa niềm tin, so sánh với thống kê tần suất, thẻ mục lục theo chương). Tòa nhà được liên kết qua ô **Tòa nhà** trong ảnh thu nhỏ ở phần mở đầu và thẻ ảnh "Tham quan tòa nhà".
- **Xem tòa nhà ([tower.html](tower.vi.html), sảnh):** Hiển thị toàn bộ tòa nhà ở dạng 3D. Nhấn tầng sẽ mở thẻ giới thiệu phòng ban; bảng chỉ dẫn từng tầng bên phải (như bảng thang máy) và giờ các chi nhánh (Seoul·London·New York·Singapore) giúp bạn lên tầng ngay.
- **Trang theo tầng:** Sau khi tầng đó sáng lên trong tòa nhà, nó được lấy ra ngoài và trở thành **mặt bằng tầng**. Mỗi phòng chính là một ô của tầng đó (quầy lễ tân = tóm tắt 3 dòng, phòng họp ①②③ = ô, phòng điều hành = bảng điều khiển, sảnh đối đầu, quầy tổng kết, phòng tài liệu). Người đi bộ di chuyển theo thứ tự quan sát, và nhấn vào phòng để đi xuống ô đó. Các nút thang máy ở dưới giúp chuyển sang tầng trên/dưới (trang trước/sau) và sảnh (mục lục).

| tầng | Phòng ban (chi nhánh hợp tác) | trang |
|---|---|---|
| R | Đài quan sát trên mái | Tóm tắt cuối kỳ và câu đố |
| 13F | Phòng chiến lược kinh doanh · Hội đồng quản trị (trụ sở Seoul) | 13 Dự án tổng hợp |
| 12F | Bộ phận vận hành cửa hàng toàn cầu (Dubai) | 12 Bayes phân cấp |
| 11F | Phòng AI truyền thông·thị giác (Paris) | 11 Thị giác máy tính |
| 10F | Trung tâm VOC toàn cầu (Tokyo) | 10 Xử lý ngôn ngữ tự nhiên |
| 9F | Phòng phân tích nhân quả trải nghiệm khách hàng (Toronto) | 09 Mạng Bayes |
| 8F | Chuỗi cung ứng·Lập kế hoạch chiến lược (Rotterdam) | 08 Monte Carlo |
| 7M | Sảnh kiểm tra giữa kỳ | Tóm tắt giữa kỳ và câu đố |
| 7F | Trung tâm hành trình khách hàng·CRM (Sydney) | 07 Chuỗi Markov |
| 6F | Bộ phận tín dụng·quản trị rủi ro (London) | 06 Rủi ro tài chính |
| 5F | Nhóm gợi ý cá nhân hóa (Singapore) | 05 Hệ thống gợi ý |
| 4F | Bộ phận tăng trưởng marketing (San Francisco) | 04 Kiểm định A/B |
| 3F | Trung tâm tin cậy·bảo mật (Dublin) | 03 Tư duy Bayes |
| 2F | Phòng chiến lược đầu tư (New York) | 02 Xác suất |
| 1F | Trung tâm nghiên cứu thị trường toàn cầu (Seoul · New York) | 01 Thống kê |
| L | Sảnh · Quầy lễ tân | Xem tòa nhà (tower.html) · Mục lục |

Phần 3D được vẽ bằng three.js (CDN jsdelivr). Nếu không tải được, bạn vẫn có thể di chuyển bằng bảng chỉ dẫn bên phải. Cấu hình công ty và chi nhánh chỉ là thiết lập minh họa.

## Cấu trúc (15 trang + mục lục)

| trang | Tiêu đề | Tự tay thử | Đối đầu |
|---|---|---|---|
| [index](index.vi.html) | Mục lục · **Thống kê Bayes là gì?** (tiên nghiệm·khả năng·hậu nghiệm, thí nghiệm sửa niềm tin, so sánh với thống kê tần suất) · Khảm bìa (15 trang + tòa nhà) · Thẻ mục lục theo từng buổi · **Ảnh thu nhỏ xem tòa nhà → [tower.html](tower.vi.html)** · Tập hợp điểm chính một dòng (39) · Bảng điều khiển tổng hợp · Sơ đồ khái niệm | — | — |
| [01](01_what_is_statistics.vi.html) | Thống kê học là gì? — Câu chuyện dữ liệu hằng ngày | Độ lệch chuẩn và hệ số biến thiên của tỷ lệ đánh bóng, 100 lần thăm dò ý kiến, số người mua bảo hiểm | 1.000 người ngẫu nhiên so với 20.000 người tự nguyện |
| [02](02_probability.vi.html) | Xác suất là gì? — Từ tung đồng xu đến đầu tư chứng khoán | Xác suất có điều kiện với bộ bài, hệ số tương quan và danh mục đầu tư, tung đồng xu 1.000 lần | Ngụy biện của con bạc |
| [03](03_bayesian_thinking.vi.html) | Tư duy Bayes — Trí tuệ của sự cập nhật | Lưới điểm 10.000 người, Naive Bayes cho thư rác, chuỗi bằng chứng tin giả | Tỷ lệ cơ sở |
| [04](04_ab_test.vi.html) | Phân tích dữ liệu khách hàng — Làm chủ kiểm định A/B | Phễu mua hàng, trung bình Bayes, phân phối Beta P(B>A) | Quyết định ngày đầu vs mẫu đủ lớn |
| [05](05_recommender.vi.html) | Bí mật của hệ thống gợi ý — Khoa học cá nhân hóa | Luật kết hợp, lượt nhấp vs thời gian xem, lọc cộng tác bằng cosine | Theo độ phổ biến vs lọc cộng tác |
| [06](06_financial_risk.vi.html) | Phân tích rủi ro tài chính — cách xử lý bất định | Tỷ số khả năng khoản vay, tin tức giả định, danh mục | Phân tán vs tập trung (có điều kiện) |
| [07](07_markov_chain.vi.html) | Chuỗi Markov — dự đoán biến đổi trạng thái | Phân phối chuẩn dừng, PageRank, giá trị vòng đời khách hàng | Doanh thu hiện tại vs tỷ lệ giữ chân |
| [07m](07m_midterm_review.vi.html) | **Tóm tắt giữa kỳ và câu đố** (buổi 1–7) | 32 câu hỏi trong giáo trình, 7 bài tính nghiệp vụ, điểm theo từng buổi | — |
| [08](08_monte_carlo.vi.html) | Mô phỏng Monte Carlo — Lời giải cho bài toán phức tạp | Giá trị P10·P50·P90, chuỗi cung ứng, π, MCMC | 100 lần so với 10.000 lần |
| [09](09_bayesian_network.vi.html) | Mạng Bayes — tìm quan hệ nhân quả | Phễu email, PPV chẩn đoán, lưới yếu tố hài lòng | Yếu tố gây nhiễu |
| [10](10_nlp_bayes.vi.html) | Xử lý ngôn ngữ tự nhiên — Phân tích Bayes cho dữ liệu văn bản | Cảm xúc đánh giá, khoảng tín dụng tỷ lệ dư luận, phán định chủ đề | Quy tắc một từ vs Naive Bayes |
| [11](11_bayesian_vision.vi.html) | Hình ảnh & truyền thông — Thị giác máy tính Bayes | Hậu xác suất hashtag, ma trận 2×2 X-ray, MC dropout | Dự đoán một lần vs xem độ dao động |
| [12](12_hierarchical_bayes.vi.html) | Phân tích dữ liệu doanh nghiệp — Mô hình Bayes phân cấp | Poisson, co lại theo cửa hàng·khu vực, hiệu chỉnh người đánh giá | Riêng lẻ vs phân cấp |
| [13](13_capstone.vi.html) | Dự án tổng hợp — Khoa học dữ liệu thực chiến | Phân khúc Dirichlet, A/B ứng dụng, kịch bản | Áp dụng ngay vs theo từng bước (có điều kiện) |
| [13f](13f_final_review.vi.html) | **Tóm tắt cuối kỳ và câu đố** (buổi 8–13) | 30 câu hỏi trong giáo trình, 6 bài tính nghiệp vụ, điểm theo từng buổi | — |

Kết quả đối đầu là Ruồi giấm thắng 7 · AbaBot thắng 4 · có điều kiện 2, được phân chia để không gây hiểu lầm rằng "cứ nghi ngờ là thắng".

## Cấu trúc của trang mỗi buổi (cho người không chuyên)

**Tòa nhà trụ sở 3D (đường đi tham quan theo mặt bằng tầng này)** → Bìa → Phần mở đầu → **Gửi người mới — trang này trong 3 dòng** (hướng dẫn đọc · mở rộng toàn bộ nội dung gấp) → Nhân vật → Vì sao chủ đề này → Bức tranh lớn → Ô ①②③ → **Bảng điều khiển nhìn nhanh** → Đối đầu → Tổng kết → Kết → Chỉ mục tri thức → Gói bản thể học·thư mục → Chân trang.

Mỗi ô (bản cập nhật 2026-11-11 cho người mới đọc): **Một điều cần mang đi từ ô này** (điểm chính một dòng) · **Vì sao dùng phương pháp này** (tình huống → hạn chế của phương pháp trước → lời giải → nói dễ hiểu) · **Trợ lý Haru hỏi thay bạn về công thức toán** (đơn nguyên toán phổ thông → bảng các mảnh công thức → thử một lần bằng số) · Trong đời thường | Theo thống kê · hội thoại trong ô · bảng thí nghiệm · lời giải và giới hạn của ô · (chỉ ô có mã) mã Python gấp lại · 2 câu hỏi kiểm tra.

**Bảng điều khiển động:** Mỗi trang buổi 1–13 có một bảng điều khiển tập hợp mô hình cốt lõi của buổi đó trên một màn hình (thanh trượt · ▶ phát · 4 thẻ số · 2 hình vẽ · diễn giải). Trong bảng điều khiển tổng hợp ở mục lục, bạn có thể chuyển qua 13 buổi bằng các nút. Toàn bộ nền màn hình là màu trắng.

Mỗi trang là một tệp và mở được mà không cần tệp ngoài (chỉ phông chữ từ Google Fonts). Bạn cũng có thể tải về và nhấp đúp để mở.

## Dữ liệu và độ chính xác

- Dữ liệu của mọi thí nghiệm·đối đầu là **mô hình minh họa đã cố định hạt giống** và không phải dữ liệu thật. Mỗi hình có con dấu "Giá trị ví dụ" và "Mô hình minh họa".
- Trong các con số về doanh nghiệp·nền tảng mà giáo trình trích dẫn, những số không xác minh được nguồn thì không được dùng, hoặc được đánh dấu "trích từ giáo trình".
- Các buổi tài chính (2·6·8) và trang tóm tắt **chỉ mang tính giáo dục và không phải tư vấn đầu tư.**
- Mọi con số đều đã được tính lại, và những chỗ khác với dữ liệu gốc được ghi ở chân trang mỗi trang với nội dung **"Chỗ dùng khác dữ liệu gốc"**, dạng "A trong dữ liệu gốc được đổi thành B trên trang này". Các mục chính:

| Buổi | Dữ liệu gốc | Trong loạt này |
|---|---|---|
| 1·10 | Câu chữ mục tiêu·nội dung học thuộc khóa/buổi khác | Đổi theo nội dung bài |
| 3 | Xác suất thư rác hai từ 94.8% | 76.8% (tính theo Naive Bayes) |
| 4 | P(B>A) 98.7% | 99.1% (tính lại theo phân phối Beta), "khoảng tin cậy" → "khoảng tín dụng" |
| 6 | Xác suất vỡ nợ khoản vay 1.8%, duyệt | 2.5%, vượt chuẩn → thẩm định thêm |
| 6 | ρ = −0.5 rủi ro hai tài sản "khoảng 10%" | 7.5% |
| 7 | Phân phối chuẩn thời tiết 45·35·20% | Mỗi loại 1/3 (ma trận xác suất kép) |
| 7 | CLV 183.000 won | 141.900 won (tính lại làm rõ bảng chuyển trạng thái) |
| 8 | Doanh thu năm trung bình $1.6M | $1.83M |
| 9 | PPV (tỷ lệ mắc 10%) 68.7% | 67.9% |
| 11 | "Khoảng tin cậy 95% = xác suất 95% chứa giá trị thật" | Phân biệt khoảng tin cậy tần suất và khoảng tín dụng Bayes |
| 5·6·7 | Bài giải trùng với câu hỏi của buổi khác | Câu hỏi mới lấy từ nội dung buổi |

## Tệp

```
index.html                      목차
01_…html ~ 13_…html             회차 해설 (한 파일, 그림·데이터·코드 포함)
07m_midterm_review.html         중간 요약정리 및 퀴즈
13f_final_review.html           기말 요약정리 및 퀴즈
KG_00_registry.json             시리즈 지식 그래프 등록부 (개념 ID · 한영 이름)
assets/og_series.jpg            시리즈 공유 미리보기(목차 표지 1200×630)
assets/og/cover_*.jpg           페이지별 공유 미리보기 16장
docs/IMG_PROMPTS_all.md         그림 지시문 전체 70장 (시리즈 대표 표지 · 개별 표지 16 · 칸 그림 39 · 대결 그림 13, Genspark용)
docs/COVER_PROMPTS_series.md    표지 16장만 따로 모은 지시문
docs/IMG_00_index.md            이미지 제작 명세서와 매니페스트
src/                            페이지 데이터(pages/*.py)와 빌드 도구(build/, 대시보드는 build/dash.js)
src/build/tower.py·tower.js·tower.css  3D 본사 타워 첫 화면(층·부서·방 데이터와 그리기)
src/build/add_tower.py          빌드된 회차 HTML에 타워 블록만 넣거나 갈아 끼우기
src/build/home.py               목차 첫 화면(베이지안 해설·목차 카드·건물 썸네일)과 tower.html
```

## Dựng lại

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# fruitfly-lab-expressions 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 16쪽 생성
python3 src/build/add_tower.py        # (선택) 이미 빌드된 회차 HTML의 3D 타워 블록만 갈아 끼우기
python3 src/build/patch_home.py       # (선택) 이미 빌드된 index.html 첫 화면 고치기 + tower.html 만들기
python3 src/build/make_docs.py        # docs/ 생성 (src 기준 경로에 맞게 조정)
node src/build/check.js out/*.html    # 390·1280px 가로 넘침·콘솔 오류 점검 (Playwright)
```

## Nguồn

- Ahn Sangsun (2025). Bản thảo bài giảng Thống kê Bayes cho nhà khoa học dữ liệu, buổi 1–13 v2.1. Nguồn chính của mỗi trang.
- 各集的背景文献(Bayes 1763、Metropolis 1953、Page·Brin 1999、Blei 2003、Gal·Ghahramani 2016等)以CSL-JSON、BibTeX、RIS形式收录于各页面的附件中,文献详情标注为“待核实”。

---

Tác giả · Ahn Sangsun ([www.ahnboat.xyz](https://www.ahnboat.xyz)) · Giám đốc điều hành M-Robo

Tên, thiết lập và bản quyền hình vẽ của các nhân vật (Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot) thuộc về Ahn Sangsun (cá nhân) và không được dùng khi chưa có phép. Hình vẽ: Bộ nhân vật 1.3 (fruitfly-lab-expressions @ 5269662), thực tập sinh Sia·Moa và khán giả X1~X3 (@ 86d04ac).

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# データサイエンティストのためのベイズ統計学 — 研究室解説

![博士、助手（ハル）、ショウジョウバエ研究員、アバボットが明るい研究室で概念マップを指している、シリーズの表紙](assets/og_series.jpg)

> 事前の信念から始めて、証拠が来るたびに直していく方法を、数字で学べるだろうか？

講義原稿『データサイエンティストのためのベイズ統計学』第1〜13回を**専門知識のない読者向けの研究室解説ページ**として作り直したシリーズです。博士・助手（ハル）・ショウジョウバエ研究員・アバボットが進行し、対決ではインターンのシア・モアが審判を、まだ公開されていない仲間X1・X2・X3が傍聴席を務めます（すべてのページの「研究室の仲間」紹介には9人が出てきて、X1〜X3は🔒ボタンを押すと見えます）。すべての実験をブラウザで直接動かせます。

- **すぐ見る:** https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html

## 言語

このシリーズは韓国語の原本と外国語版6種で読めます。

- 選び方：画面上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて来たとき、ブラウザの言語が対応言語であればその言語版へ移ります。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html) |
<!-- /i18n:langtable -->

## 建物を見る — P&E グローバル本社タワー（3D）

各回ページの最初の画面は、架空の多国籍企業**P&E グローバル（Prior & Evidence Global）**のソウル本社タワーです。1回が1部署、1部署が1フロアです。

- **目次（index）：** 最初の画面はベイズ統計の解説です（事前確率 × 尤度 → 事後確率、自分で試す信念の更新実験、頻度主義との比較、回ごとの目次カード）。建物はトップのサムネイルモザイクの**建物**欄と「建物で見て回る」サムネイルカードからつながっています。
- **建物を見る（[tower.html](tower.ja.html)、ロビー）：** 建物全体を3Dで示します。フロアを押すと部署の案内カードが開き、右の**フロア案内板**（エレベーターの案内板）と世界の支社の時刻（ソウル・ロンドン・ニューヨーク・シンガポール）からそのまま上がれます。
- **回の階：** 建物でその階が光ったあと外に取り出されて**フロア平面**になります。部屋がそのまま区画です（案内デスク＝3行要約、会議室①②③＝区画、状況室＝ダッシュボード、対決ホール、整理デスク、資料室）。歩く人が見回す順番に動き、部屋を押すとその区画へ降りていきます。下のエレベーターボタンで上下の階（前後の回）とロビー（目次）へ移動できます。

| 階 | 部署（協業支社） | ページ |
|---|---|---|
| R | 屋上展望台 | 期末まとめと小テスト |
| 13F | 経営戦略室・取締役会（ソウル本社） | 13 総合プロジェクト |
| 12F | グローバル店舗運営本部（ドバイ） | 12 階層ベイズ |
| 11F | メディア・ビジョンAIラボ（パリ） | 11 コンピュータビジョン |
| 10F | グローバルVOCセンター（東京） | 10 自然言語処理 |
| 9F | 顧客体験因果分析室（トロント） | 09 ベイジアンネットワーク |
| 8F | サプライチェーン・戦略企画室（ロッテルダム） | 08 モンテカルロ |
| 7M | 中間点検ラウンジ | 中間まとめとクイズ |
| 7F | 顧客ジャーニー・CRMセンター（シドニー） | 07 マルコフ連鎖 |
| 6F | 与信・リスク管理本部（ロンドン） | 06 金融リスク |
| 5F | パーソナライズ推薦チーム（シンガポール） | 05 推薦システム |
| 4F | グロース・マーケティング本部（サンフランシスコ） | 04 A/Bテスト |
| 3F | 信頼・セキュリティセンター（ダブリン） | 03 ベイズ的思考 |
| 2F | 投資戦略室（ニューヨーク） | 02 確率 |
| 1F | グローバル市場調査センター（ソウル・ニューヨーク） | 01 統計学 |
| L | ロビー・案内デスク | 建物を見る（tower.html）・目次 |

3Dは three.js（jsdelivr CDN）で描画します。読み込めない場合も右の案内パネルだけで移動できます。会社・支社の設定は説明用の架空の設定です。

## 構成（15ページ＋目次）

| ページ | タイトル | 自分でやってみること | 対決 |
|---|---|---|---|
| [index](index.ja.html) | 目次・**ベイズ統計とは？**（事前・尤度・事後、信念を更新する実験、頻度論との比較）・表紙モザイク（15ページ＋建物）・回ごとの目次カード・**建物で見て回るサムネイル → [tower.html](tower.ja.html)**・一行要点集（39）・総合ダッシュボード・概念の流れ | — | — |
| [01](01_what_is_statistics.ja.html) | 統計学とは？ — 日常のデータの話 | 打率の標準偏差・変動係数、世論調査100回、保険加入者数 | 無作為1,000人 vs 自発的2万人 |
| [02](02_probability.ja.html) | 確率とは？ — コイン投げから株式投資まで | カードの条件付き確率、相関係数とポートフォリオ、コイン1,000回 | ギャンブラーの誤謬 |
| [03](03_bayesian_thinking.ja.html) | ベイズ的な考え方 — 更新する知恵 | 1万人の点格子、スパムのナイーブベイズ、フェイクニュースの証拠連鎖 | 基準率 |
| [04](04_ab_test.ja.html) | 顧客データ分析 — A/Bテストをマスターしよう | 購買ファネル、ベイズ平均、ベータ分布 P(B>A) | 初日の判断 vs 十分な標本 |
| [05](05_recommender.ja.html) | 推薦システムの秘密 — パーソナライズの科学 | アソシエーション規則、クリック vs 視聴時間、コサイン協調フィルタリング | 人気順 vs 協調フィルタリング |
| [06](06_financial_risk.ja.html) | 金融リスク分析 — 不確実性を扱う方法 | 融資の尤度比、仮想ニュース、ポートフォリオ | 分散 vs 集中（条件付き） |
| [07](07_markov_chain.ja.html) | マルコフ連鎖 — 状態変化の予測 | 定常分布、PageRank、顧客生涯価値 | 今の売上 vs 継続率 |
| [07m](07m_midterm_review.ja.html) | **中間まとめと小テスト**（1〜7回） | 講義問題32問、業務計算7問、回ごとのスコア | — |
| [08](08_monte_carlo.ja.html) | モンテカルロ・シミュレーション — 複雑な問題の解法 | 価値 P10・P50・P90、サプライチェーン、π、MCMC | 100回 vs 1万回 |
| [09](09_bayesian_network.ja.html) | ベイジアンネットワーク — 因果関係を探す | メールのファネル、診断のPPV、満足要因のネット | 交絡要因 |
| [10](10_nlp_bayes.ja.html) | 自然言語処理 — テキストデータのベイズ分析 | レビューの感情、世論比率の信用区間、トピック判定 | 単語一つの規則 vs ナイーブベイズ |
| [11](11_bayesian_vision.ja.html) | 画像とメディア — ベイジアンコンピュータビジョン | ハッシュタグの事後確率、X線の2×2、MCドロップアウト | 一度の予測 vs 揺らぎを見る |
| [12](12_hierarchical_bayes.ja.html) | 企業データ分析 — 階層ベイズモデル | ポアソン、店舗・地域の縮約、評価者の補正 | 別々 vs 階層 |
| [13](13_capstone.ja.html) | 総合プロジェクト — 実践データサイエンス | ディリクレ分割、アプリのA/B、シナリオ | すぐ適用 vs 段階的（条件付き） |
| [13f](13f_final_review.ja.html) | **期末まとめと小テスト**（8〜13回） | 講義問題30問、業務計算6問、回ごとのスコア | — |

対決の結果はショウジョウバエの勝ち7・アバボットの勝ち4・条件付き2で、「疑うだけで勝てる」という誤解が生じないように分けました。

## 各回ページの構成（非専攻者向け）

**3D本社タワー（この階の平面と見て回る順番）** → 表紙 → ヒーロー → **初めての方へ — このページを3行で**（読む道しるべ・折りたたみ内容をすべて開く）→ 登場人物 → なぜこのテーマか → 全体像 → 区画①②③ → **一目でわかるダッシュボード** → 対決 → 整理 → アウトロ → 知識索引 → オントロジー・書誌パッケージ → フッター。

区画ごとに（2026-11-11 初心者向け改訂）：**この区画で持ち帰る一つのこと**（一行の要点）・**なぜこの方法を使うのか**（問題状況 → 前の方法の限界 → 解決 → やさしく言えば）・**数式が苦手な助手が代わりに聞きます**（学校の数学の単元 → 式の部品表 → 数字で一度やってみる）・日常でいえば | 統計では・区画の会話・実験パネル・解き方とこの区画の限界・（コードのある区画だけ）折りたたんだPythonコード・確認クイズ2問。

**動的ダッシュボード：** 1〜13回の各ページには、その回の核心モデルを一画面にまとめたダッシュボードがあります（スライダー・▶再生・数値カード4つ・図2つ・解釈）。目次の総合ダッシュボードでは回のボタンで13個を切り替えられます。画面はすべて白背景です。

各ページは一つのファイルで、外部ファイルなしで開けます（フォントのみ Google Fonts）。ダウンロードしてダブルクリックするだけでも大丈夫です。

## データと正確性

- すべての実験・対決のデータは**シードを固定した説明用モデル**で、実データではありません。図には毎回「例示値」「説明用モデル」の印があります。
- 講義が引用した企業・プラットフォームの数値のうち、出典を確認できなかったものは使わないか「講義引用」と表示しました。
- 金融の回（2・6・8）と要約ページは**教育用であり、投資助言ではありません。**
- 数値はすべて計算し直し、原資料と異なる箇所は各ページのフッターの**「原資料と異なる書き方」**に「原資料のAをこのページではBに変えます」と記しました。主な項目：

| 回 | 原資料 | このシリーズ |
|---|---|---|
| 1·10 | 学習目標・学習内容と異なる課程・回の文言 | 本文の内容に合わせて変更 |
| 3 | 二語スパムの確率 94.8% | 76.8%（ナイーブベイズで計算） |
| 4 | P(B>A) 98.7% | 99.1%（ベータ分布で再計算）、「信頼区間」→「信用区間」 |
| 6 | 融資の延滞確率 1.8%、承認 | 2.5%、基準超過 → 追加審査 |
| 6 | ρ = −0.5 の二資産リスク「約10%」 | 7.5% |
| 7 | 天気の定常分布 45・35・20% | 各1/3（二重確率行列） |
| 7 | CLV 183,000ウォン | 141,900ウォン（遷移表を明示して再計算） |
| 8 | 年間売上の平均 $1.6M | $1.83M |
| 9 | PPV（有病率10%）68.7% | 67.9% |
| 11 | 「95%信頼区間 = 真の値がある確率95%」 | 頻度論の信頼区間とベイズの信用区間を区別 |
| 5·6·7 | 問題演習が他の回の問題と同じ | 回の本文から新しい問題を作成 |

## ファイル

```
index.html                      목차
01_…html ~ 13_…html             회차 해설 (한 파일, 그림·데이터·코드 포함)
07m_midterm_review.html         중간 요약정리 및 퀴즈
13f_final_review.html           기말 요약정리 및 퀴즈
KG_00_registry.json             시리즈 지식 그래프 등록부 (개념 ID · 한영 이름)
assets/og_series.jpg            시리즈 공유 미리보기(목차 표지 1200×630)
assets/og/cover_*.jpg           페이지별 공유 미리보기 16장
docs/IMG_PROMPTS_all.md         그림 지시문 전체 70장 (시리즈 대표 표지 · 개별 표지 16 · 칸 그림 39 · 대결 그림 13, Genspark용)
docs/COVER_PROMPTS_series.md    표지 16장만 따로 모은 지시문
docs/IMG_00_index.md            이미지 제작 명세서와 매니페스트
src/                            페이지 데이터(pages/*.py)와 빌드 도구(build/, 대시보드는 build/dash.js)
src/build/tower.py·tower.js·tower.css  3D 본사 타워 첫 화면(층·부서·방 데이터와 그리기)
src/build/add_tower.py          빌드된 회차 HTML에 타워 블록만 넣거나 갈아 끼우기
src/build/home.py               목차 첫 화면(베이지안 해설·목차 카드·건물 썸네일)과 tower.html
```

## 再ビルド

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# fruitfly-lab-expressions 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 16쪽 생성
python3 src/build/add_tower.py        # (선택) 이미 빌드된 회차 HTML의 3D 타워 블록만 갈아 끼우기
python3 src/build/patch_home.py       # (선택) 이미 빌드된 index.html 첫 화면 고치기 + tower.html 만들기
python3 src/build/make_docs.py        # docs/ 생성 (src 기준 경로에 맞게 조정)
node src/build/check.js out/*.html    # 390·1280px 가로 넘침·콘솔 오류 점검 (Playwright)
```

## 出典

- 安尚宣（2025）。データサイエンティストのためのベイズ統計学 第1〜13回 講義原稿 v2.1。各ページの主な資料。
- 各回の背景文献（Bayes 1763、Metropolis 1953、Page・Brin 1999、Blei 2003、Gal・Ghahramani 2016など）は、各ページの束にCSL-JSON・BibTeX・RISとして入っており、書誌の詳細は「要確認」と表示しています。

---

文 · 安尚宣（[www.ahnboat.xyz](https://www.ahnboat.xyz)）· (株)M-Robo 代表

キャラクター（博士・助手（ハル）・ショウジョウバエ研究員・アバボット）の名前・設定・絵の著作権は安尚宣（個人）にあり、許可なく使用できません。絵：キャラクターパック 1.3（fruitfly-lab-expressions @ 5269662）、インターンのシア・モアと傍聴者X1〜X3（@ 86d04ac）。

---

<a id="en"></a>

# Bayesian Statistics for Data Scientists — Lab Commentary

![Series cover: Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot in a bright lab pointing at a concept map](assets/og_series.jpg)

> Can we learn to start from a prior belief and revise it, using numbers, each time new evidence arrives?

This series remakes the lecture manuscripts "Bayesian Statistics for Data Scientists," Sessions 1–13, as **lab guide pages for non-specialist readers**. The Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot guide you; in the showdowns, interns Sia and Moa act as judges, and the not-yet-revealed members X1, X2, and X3 sit in the gallery (all pages' "lab members" introductions feature nine members, and X1–X3 appear only when you press the 🔒 button). Every experiment can be run directly in your browser.

- **Open now:** https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html

## Languages

This series is available in the Korean original and six foreign-language editions.

- How to choose: Pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Automatic switching: On your first visit to a Korean page, if your browser language is supported, you are moved to that language edition. If you enter through a translated address, it opens as is.
- Append `?lang=en` to the end of the address to open directly in that language.
- Language edition files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open now |
|---|---|---|
| 한국어 | `index.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.html) |
| English | `index.en.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html) |
| 中文 | `index.zh.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html) |
| 日本語 | `index.ja.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html) |
| Русский | `index.ru.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html) |
<!-- /i18n:langtable -->

## Building view — P&E Global headquarters tower (3D)

The first screen of each session page is the Seoul headquarters tower of the fictional multinational **P&E Global (Prior & Evidence Global)**. One session is one department, and one department is one floor.

- **Contents (index):** The first screen is the Bayesian statistics guide (prior × likelihood → posterior, a hands-on belief-revision experiment, comparison with frequentism, and session index cards). The building is linked from the **Building** tile in the header thumbnail mosaic and the "Tour the building" thumbnail card.
- **Building view ([tower.html](tower.en.html), lobby):** Shows the whole building in 3D. Tap a floor to open its department guide card, and use the **floor directory** on the right (like an elevator panel) and the overseas office times (Seoul, London, New York, Singapore) to go straight to any floor.
- **Round page:** Once that floor lights up in the building, it's pulled out as a **floor plan**. Each room is a section of that round (the info desk = 3-line summary, meeting rooms ①②③ = sections, the situation room = dashboard, the showdown hall, the wrap-up desk, the archive). You move in the order a visitor would look around, and tapping a room takes you down into that section. The elevator buttons at the bottom move you up or down a floor (the previous and next rounds) or back to the lobby (the table of contents).

| Floor | Department (partner branch) | Page |
|---|---|---|
| R | Rooftop observatory | Final review summary and quiz |
| 13F | Strategy office & Board (Seoul HQ) | 13 Capstone project |
| 12F | Global store operations (Dubai) | 12 Hierarchical Bayes |
| 11F | Media & vision AI lab (Paris) | 11 Computer vision |
| 10F | Global VOC center (Tokyo) | 10 Natural language processing |
| 9F | Customer experience causal analysis (Toronto) | 09 Bayesian networks |
| 8F | Supply chain & strategy planning (Rotterdam) | 08 Monte Carlo |
| 7M | Midterm check lounge | Midterm summary and quiz |
| 7F | Customer journey & CRM center (Sydney) | 07 Markov chains |
| 6F | Credit & risk management (London) | 06 Financial risk |
| 5F | Personalized recommendation team (Singapore) | 05 Recommender systems |
| 4F | Growth marketing (San Francisco) | 04 A/B testing |
| 3F | Trust & security center (Dublin) | 03 Bayesian thinking |
| 2F | Investment strategy office (New York) | 02 Probability |
| 1F | Global market research center (Seoul · New York) | 01 Statistics |
| L | Lobby · info desk | Building view (tower.html) · table of contents |

The 3D view is drawn with three.js (jsdelivr CDN). If it fails to load, you can still navigate using the sign on the right. The company and branch settings are fictional examples for explanation.

## Structure (15 pages + table of contents)

| Page | Title | Try it yourself | Showdown |
|---|---|---|---|
| [index](index.en.html) | Table of contents · **What is Bayesian statistics?** (prior, likelihood, posterior; belief-updating experiment; comparison with frequentism) · cover mosaic (15 pages + building) · per-round contents cards · **building walkthrough thumbnail → [tower.html](tower.en.html)** · one-line key takeaways (39) · overall dashboard · concept flow | — | — |
| [01](01_what_is_statistics.en.html) | What is statistics? A story about data in everyday life | Standard deviation and coefficient of variation of batting averages, 100 opinion polls, number of insurance customers | Random 1,000 people vs 20,000 volunteers |
| [02](02_probability.en.html) | What is probability? From coin tossing to stock investing | Conditional probability with cards, correlation and portfolios, 1,000 coin flips | Gambler's fallacy |
| [03](03_bayesian_thinking.en.html) | The Bayesian way of thinking — the wisdom of updating | A 10,000-point grid, Naive Bayes for spam, a chain of evidence for fake news | Base rate |
| [04](04_ab_test.en.html) | Customer data analysis — mastering A/B testing | Purchase funnel, Bayesian averages, Beta distribution P(B>A) | Deciding on day one vs enough sample |
| [05](05_recommender.en.html) | The secret of recommender systems — the science of personalization | Association rules, clicks vs watch time, cosine collaborative filtering | Popularity ranking vs collaborative filtering |
| [06](06_financial_risk.en.html) | Financial risk analysis — how to handle uncertainty | Likelihood ratio for loans, hypothetical news, portfolios | Diversification vs concentration (conditional) |
| [07](07_markov_chain.en.html) | Markov chains: predicting state changes | Stationary distribution, PageRank, customer lifetime value | Current sales vs retention rate |
| [07m](07m_midterm_review.en.html) | **Midterm summary and quiz** (rounds 1 to 7) | 32 textbook questions, 7 practical calculation problems, scores per round | — |
| [08](08_monte_carlo.en.html) | Monte Carlo simulation — a solution for complex problems | Value P10, P50, P90, supply chain, π, MCMC | 100 times vs 10,000 times |
| [09](09_bayesian_network.en.html) | Bayesian networks — finding causal relationships | Email funnel, diagnostic PPV, a web of satisfaction factors | Confounding factor |
| [10](10_nlp_bayes.en.html) | Natural language processing — Bayesian analysis of text data | Review sentiment, credible intervals for opinion shares, topic judgment | Single-word rules vs Naive Bayes |
| [11](11_bayesian_vision.en.html) | Images & media: Bayesian computer vision | Posterior probability of hashtags, X-ray 2×2, MC dropout | One prediction vs watching the fluctuation |
| [12](12_hierarchical_bayes.en.html) | Corporate data analysis — hierarchical Bayesian models | Poisson, shrinkage across stores and regions, rater calibration | Separately vs hierarchically |
| [13](13_capstone.en.html) | Capstone project — practical data science | Dirichlet segmentation, app A/B, scenarios | Apply right away vs step by step (conditional) |
| [13f](13f_final_review.en.html) | **Final summary and quiz** (rounds 8 to 13) | 30 textbook questions, 6 practical calculation problems, scores per round | — |

The showdown results are split into Fruit Fly wins 7 · AbaBot wins 4 · conditional 2, so no one walks away thinking "just doubting always wins."

## Structure of each round page (for non-specialists)

**3D headquarters tower (this floor plan and the walkthrough order)** → cover → hero → **For first-time visitors: this page in 3 lines** (reading guide · expand all folded content) → characters → why this topic → the big picture → sections ①②③ → **dashboard at a glance** → showdown → wrap-up → outro → knowledge index → ontology & bibliography package → footer.

For each section (beginner-reader revision of 2026-11-11): **one thing to take from this section** (one-line takeaway) · **why this method** (the problem → the limits of the previous method → the solution → in plain words) · **the Assistant asks on behalf of anyone who struggles with math formulas** (school math unit → table of formula pieces → try it once with numbers) · everyday analogy | in statistics · section dialogue · experiment panel · worked solution and this section's limits · (only for sections with code) folded Python code · two check questions.

**Dynamic dashboards:** each round page from 1 to 13 has a dashboard that gathers that round's core model on one screen (sliders · ▶ play · four number cards · two charts · interpretation). In the overall dashboard in the table of contents, you can switch among the 13 rounds with round buttons. All screens have a white background.

Each page is a single file that opens without any external files (only the fonts come from Google Fonts). You can also download it and double-click to open.

## Data and accuracy

- All experiment and showdown data are **explanatory models with fixed seeds** and are not real data. Every chart carries an "example values" or "explanatory model" stamp.
- For company and platform figures cited in the textbook whose sources I could not confirm, I either left them out or marked them "cited in textbook."
- The finance rounds (2, 6, 8) and the summary pages are **for education only and are not investment advice.**
- All figures were recalculated, and where they differ from the source, the footer of each page carries a **"where this differs from the source"** note stating "the source's A is changed to B on this page." Key items:

| Round | Source | This series |
|---|---|---|
| 1·10 | Learning objectives and content wording from other courses/rounds | Changed to match the body content |
| 3 | Two-word spam probability 94.8% | 76.8% (Naive Bayes calculation) |
| 4 | P(B>A) 98.7% | 99.1% (recalculated with Beta distribution), "confidence interval" → "credible interval" |
| 6 | Loan default probability 1.8%, approved | 2.5%, above threshold → additional review |
| 6 | ρ = −0.5, two-asset risk "about 10%" | 7.5% |
| 7 | Weather stationary distribution 45·35·20% | 1/3 each (doubly stochastic matrix) |
| 7 | CLV 183,000 won | 141,900 won (recalculated after revealing the transition table) |
| 8 | Average annual sales $1.6M | $1.83M |
| 9 | PPV (prevalence 10%) 68.7% | 67.9% |
| 11 | "95% confidence interval = 95% probability the true value is inside" | Distinguish frequentist confidence intervals from Bayesian credible intervals |
| 5·6·7 | Problem-solving matched questions from other rounds | New questions written from the round body |

## Files

```
index.html                      목차
01_…html ~ 13_…html             회차 해설 (한 파일, 그림·데이터·코드 포함)
07m_midterm_review.html         중간 요약정리 및 퀴즈
13f_final_review.html           기말 요약정리 및 퀴즈
KG_00_registry.json             시리즈 지식 그래프 등록부 (개념 ID · 한영 이름)
assets/og_series.jpg            시리즈 공유 미리보기(목차 표지 1200×630)
assets/og/cover_*.jpg           페이지별 공유 미리보기 16장
docs/IMG_PROMPTS_all.md         그림 지시문 전체 70장 (시리즈 대표 표지 · 개별 표지 16 · 칸 그림 39 · 대결 그림 13, Genspark용)
docs/COVER_PROMPTS_series.md    표지 16장만 따로 모은 지시문
docs/IMG_00_index.md            이미지 제작 명세서와 매니페스트
src/                            페이지 데이터(pages/*.py)와 빌드 도구(build/, 대시보드는 build/dash.js)
src/build/tower.py·tower.js·tower.css  3D 본사 타워 첫 화면(층·부서·방 데이터와 그리기)
src/build/add_tower.py          빌드된 회차 HTML에 타워 블록만 넣거나 갈아 끼우기
src/build/home.py               목차 첫 화면(베이지안 해설·목차 카드·건물 썸네일)과 tower.html
```

## Rebuild

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# fruitfly-lab-expressions 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 16쪽 생성
python3 src/build/add_tower.py        # (선택) 이미 빌드된 회차 HTML의 3D 타워 블록만 갈아 끼우기
python3 src/build/patch_home.py       # (선택) 이미 빌드된 index.html 첫 화면 고치기 + tower.html 만들기
python3 src/build/make_docs.py        # docs/ 생성 (src 기준 경로에 맞게 조정)
node src/build/check.js out/*.html    # 390·1280px 가로 넘침·콘솔 오류 점검 (Playwright)
```

## Sources

- Ahn Sangsun (2025). Lecture manuscript v2.1 for Bayesian Statistics for Data Scientists, Rounds 1 to 13. The main source for each page.
- 各回の背景文献（Bayes 1763、Metropolis 1953、Page・Brin 1999、Blei 2003、Gal・Ghahramani 2016など）は、各ページの束にCSL-JSON・BibTeX・RISとして入っており、書誌の詳細は「要確認」と表示しています。

---

Written by Ahn Sangsun ([www.ahnboat.xyz](https://www.ahnboat.xyz)) · CEO, M-Robo Inc.

The names, settings, and artwork of the characters (the Doctor · the Assistant (Haru) · the Fruit Fly Researcher · AbaBot) are copyrighted by Ahn Sangsun (individual) and may not be used without permission. Artwork: Character Pack 1.3 (fruitfly-lab-expressions @ 5269662), Intern Sia and Moa and audience members X1 to X3 (@ 86d04ac).

---

<a id="zh"></a>

# 数据科学家的贝叶斯统计学 — 研究室解说

![博士、助手（Haru）、果蝇研究员、算盘宝在明亮的实验室中指着概念图的系列封面](assets/og_series.jpg)

> 能否从初始信念出发，学会用数字来逐步修正——每当新证据到来？

这是将讲义原稿《面向数据科学家的贝叶斯统计学》第1~13讲重新制作成**面向非专业读者的实验室解说页面**的系列。由博士、助手（Haru）、果蝇研究员和算盘宝主持；在对决中，实习生西娅、茉雅担任裁判，尚未公开的成员 X1、X2、X3 坐在观众席（每页的“实验室成员”介绍中会出现这九位成员，X1~X3 需按 🔒 按钮才能看到）。所有实验都可以在浏览器中直接操作。

- **直接访问：** https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html

## 语言

本系列提供韩语原版和6种外语版本。

- 选择方法：在页面顶部菜单的🌐语言选择框，或右下角的🌐横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为支持的语言，则会切换到该语言版本。通过译文地址访问时则直接打开。
- 在地址末尾添加 `?lang=en` 等参数即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接访问 |
|---|---|---|
| 한국어 | `index.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.html) |
| English | `index.en.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html) |
| 中文 | `index.zh.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html) |
| 日本語 | `index.ja.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html) |
| Русский | `index.ru.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html) |
<!-- /i18n:langtable -->

## 大楼视图——P&E 全球总部大楼（3D）

每讲页面的首屏是虚构跨国企业 **P&E Global（Prior & Evidence Global）** 的首尔总部大楼。一讲对应一个部门，一个部门对应一层。

- **目录（index）：** 首屏为贝叶斯统计解说（先验概率 × 似然 → 后验概率、亲自体验修正信念的实验、与频率学派的比较、各讲目录卡片）。大楼视图可通过首页缩略图拼贴中的**大楼**栏目及“以大楼浏览”缩略图卡片进入。
- **大楼视图（[tower.html](tower.zh.html)，大堂）：** 以3D展示整栋大楼。点击楼层即可打开部门说明卡，右侧**楼层导览牌**（电梯指示牌）与全球分公司时间（首尔、伦敦、纽约、新加坡）可直接上楼。
- **回次页面：** 从楼里点亮该层后被取出，成为**层平面图**。每个房间就是该页的一个区块（咨询台=3行摘要，会议室①②③=区块，指挥室=仪表盘，对决厅，整理台，资料室）。沿着行走者观看的顺序移动，点击房间即可下到该区块。下方电梯按钮可切换到上下楼层（前后回次）和大堂（目录）。

| 层 | 部门（协作分公司） | 页 |
|---|---|---|
| R | 楼顶观景台 | 期末总结与测验 |
| 13F | 经营战略室 · 董事会（首尔总部） | 13 综合项目 |
| 12F | 全球门店运营本部（迪拜） | 12 分层贝叶斯 |
| 11F | 媒体·视觉AI实验室（巴黎） | 11 计算机视觉 |
| 10F | 全球VOC中心（东京） | 10 自然语言处理 |
| 9F | 客户体验因果分析室（多伦多） | 09 贝叶斯网络 |
| 8F | 供应链·战略规划室（鹿特丹） | 08 蒙特卡洛 |
| 7M | 中期检查休息室 | 中期总结与测验 |
| 7F | 客户旅程·CRM中心（悉尼） | 07 马尔可夫链 |
| 6F | 信贷·风险管理本部（伦敦） | 06 金融风险 |
| 5F | 个性化推荐组（新加坡） | 05 推荐系统 |
| 4F | 增长营销本部（旧金山） | 04 A/B测试 |
| 3F | 信任·安全中心（都柏林） | 03 贝叶斯思维 |
| 2F | 投资战略室（纽约） | 02 概率 |
| 1F | 全球市场调研中心（首尔 · 纽约） | 01 统计学 |
| L | 大堂 · 咨询台 | 楼宇视图（tower.html） · 目录 |

3D 由 three.js（jsdelivr CDN）绘制。若无法加载，仅凭右侧指示牌也能完整移动。公司与分公司设置为说明用虚构设定。

## 构成（15页 + 目录）

| 页 | 标题 | 亲自动手 | 对决 |
|---|---|---|---|
| [index](index.zh.html) | 目录 · **什么是贝叶斯统计？**（先验·似然·后验，改变信念实验，与频率学派对比） · 封面拼贴（15页 + 楼宇） · 各回次目录卡片 · **楼宇导览缩略图 → [tower.html](tower.zh.html)** · 一句话核心汇总（39） · 综合仪表盘 · 概念流程 | — | — |
| [01](01_what_is_statistics.zh.html) | 什么是统计学？——日常数据的故事 | 击球率的标准差与变异系数、民调100次、保险投保人数 | 随机1,000人 vs 自愿2万人 |
| [02](02_probability.zh.html) | 什么是概率？——从抛硬币到股票投资 | 抽牌条件概率、相关系数与投资组合、抛硬币1,000次 | 赌徒谬误 |
| [03](03_bayesian_thinking.zh.html) | 贝叶斯思维方式——更新的智慧 | 1万人点阵、垃圾邮件朴素贝叶斯、假新闻证据链 | 基础比率 |
| [04](04_ab_test.zh.html) | 客户数据分析 — 精通A/B测试 | 购买漏斗、贝叶斯平均、Beta分布 P(B>A) | 第一天决策 vs 充足样本 |
| [05](05_recommender.zh.html) | 推荐系统的秘密——个性化的科学 | 关联规则、点击 vs 观看时长、余弦协同过滤 | 热门排序 vs 协同过滤 |
| [06](06_financial_risk.zh.html) | 金融风险分析——应对不确定性 | 贷款似然比、假新闻、投资组合 | 分散 vs 集中（条件） |
| [07](07_markov_chain.zh.html) | 马尔可夫链 — 状态变化的预测 | 平稳分布、PageRank、客户生命周期价值 | 当前销售额 vs 留存率 |
| [07m](07m_midterm_review.zh.html) | **期中总结与测验**（第1~7回） | 讲义题目32道、业务计算7题、各回次得分 | — |
| [08](08_monte_carlo.zh.html) | 蒙特卡洛模拟——复杂问题的解法 | 价值 P10·P50·P90、供应链、π、MCMC | 100次 vs 1万次 |
| [09](09_bayesian_network.zh.html) | 贝叶斯网络 — 寻找因果关系 | 邮件漏斗、诊断阳性预测值、满意度因素网络 | 混杂因素 |
| [10](10_nlp_bayes.zh.html) | 自然语言处理 — 文本数据的贝叶斯分析 | 评论情感、舆论比例可信区间、主题判定 | 单词规则 vs 朴素贝叶斯 |
| [11](11_bayesian_vision.zh.html) | 图像与媒体——贝叶斯计算机视觉 | 话题标签后验概率、X光2×2、MC Dropout | 单次预测 vs 观察波动 |
| [12](12_hierarchical_bayes.zh.html) | 企业数据分析 — 层次贝叶斯模型 | 泊松、门店·地区收缩、评分者校正 | 分别估计 vs 分层 |
| [13](13_capstone.zh.html) | 综合项目 — 实战数据科学 | 狄利克雷细分、应用A/B、情景 | 立即应用 vs 分阶段（条件） |
| [13f](13f_final_review.zh.html) | **期末总结与测验**（第8~13回） | 讲义题目30道、业务计算6题、各回次得分 | — |

对决结果为果蝇胜 7 · 算盘宝胜 4 · 有条件 2，为避免"只要怀疑就能赢"的误解而分开列出。

## 各回次页面的结构（非专业版）

**3D总部大楼（本层平面及观看顺序）** → 封面 → 首屏 → **致初次访问者——本页3行说明**（阅读指引 · 展开全部折叠内容） → 登场人物 → 为何是这个主题 → 大图景 → 区块①②③ → **一览仪表盘** → 对决 → 总结 → 结语 → 知识索引 → 本体·文献包 → 页脚。

每个区块（2026-11-11 新手阅读修订）：**本区块要带走的一点**（一句话核心） · **为什么用这个方法**（问题情境 → 前一方法的局限 → 解法 → 简单说） · **数学公式让助手替您问**（学校数学单元 → 公式拆解表 → 用数字算一遍） · 用日常比喻 | 统计学角度 · 区块对话 · 实验面板 · 解答与本区块局限 · （仅有代码的区块）折叠的 Python 代码 · 确认测验2题。

**动态仪表盘：** 第1~13回每页都有将该回核心模型汇集于一屏的仪表盘（滑块 · ▶ 播放 · 4个数字卡片 · 2张图 · 解读）。在目录的综合仪表盘中，可通过回次按钮逐一切换这13个。页面均为白色背景。

每页都是单一文件，无需外部文件即可打开（仅字体来自 Google Fonts）。下载后双击即可使用。

## 数据与准确性

- 所有实验与对决的数据均为**固定种子的说明用模型**，并非真实数据。每张图都标有"示例值"与"说明用模型"标记。
- 讲义引用的企业·平台数据中，未能确认出处的未予采用，或标注为"讲义引用"。
- 金融相关回次（2·6·8）与总结页**仅供教育用途，不构成投资建议。**
- 所有数字均已重新计算；与原始资料不同之处，已在各页页脚的**"与原始资料不同之处"**中注明"原始资料的A在本页改为B"。主要项目：

| 回次 | 原始资料 | 本系列 |
|---|---|---|
| 1·10 | 学习目标·学习内容中与其他课程/回次不同的表述 | 改为正文内容 |
| 3 | 两词垃圾邮件概率 94.8% | 76.8%（朴素贝叶斯计算） |
| 4 | P(B>A) 98.7% | 99.1%（Beta分布重新计算），"置信区间" → "可信区间" |
| 6 | 贷款违约概率 1.8%，批准 | 2.5%，超过基准 → 追加审查 |
| 6 | ρ = −0.5 两资产风险"约10%" | 7.5% |
| 7 | 天气平稳分布 45·35·20% | 各1/3（双随机矩阵） |
| 7 | CLV 183,000韩元 | 141,900韩元（说明转移表后重新计算） |
| 8 | 年销售额平均 $1.6M | $1.83M |
| 9 | PPV（患病率10%）68.7% | 67.9% |
| 11 | "95%置信区间 = 真值落在其中的概率为95%" | 区分频率学派置信区间与贝叶斯可信区间 |
| 5·6·7 | 习题与其他回次题目相同 | 依据回次正文新出题 |

## 文件

```
index.html                      목차
01_…html ~ 13_…html             회차 해설 (한 파일, 그림·데이터·코드 포함)
07m_midterm_review.html         중간 요약정리 및 퀴즈
13f_final_review.html           기말 요약정리 및 퀴즈
KG_00_registry.json             시리즈 지식 그래프 등록부 (개념 ID · 한영 이름)
assets/og_series.jpg            시리즈 공유 미리보기(목차 표지 1200×630)
assets/og/cover_*.jpg           페이지별 공유 미리보기 16장
docs/IMG_PROMPTS_all.md         그림 지시문 전체 70장 (시리즈 대표 표지 · 개별 표지 16 · 칸 그림 39 · 대결 그림 13, Genspark용)
docs/COVER_PROMPTS_series.md    표지 16장만 따로 모은 지시문
docs/IMG_00_index.md            이미지 제작 명세서와 매니페스트
src/                            페이지 데이터(pages/*.py)와 빌드 도구(build/, 대시보드는 build/dash.js)
src/build/tower.py·tower.js·tower.css  3D 본사 타워 첫 화면(층·부서·방 데이터와 그리기)
src/build/add_tower.py          빌드된 회차 HTML에 타워 블록만 넣거나 갈아 끼우기
src/build/home.py               목차 첫 화면(베이지안 해설·목차 카드·건물 썸네일)과 tower.html
```

## 重新构建

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# fruitfly-lab-expressions 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 16쪽 생성
python3 src/build/add_tower.py        # (선택) 이미 빌드된 회차 HTML의 3D 타워 블록만 갈아 끼우기
python3 src/build/patch_home.py       # (선택) 이미 빌드된 index.html 첫 화면 고치기 + tower.html 만들기
python3 src/build/make_docs.py        # docs/ 생성 (src 기준 경로에 맞게 조정)
node src/build/check.js out/*.html    # 390·1280px 가로 넘침·콘솔 오류 점검 (Playwright)
```

## 出处

- 安尚宣（2025）。面向数据科学家的贝叶斯统计学第1~13回讲义稿 v2.1。各页的主要资料。
- 各回の背景文献（Bayes 1763、Metropolis 1953、Page・Brin 1999、Blei 2003、Gal・Ghahramani 2016など）は、各ページの束にCSL-JSON・BibTeX・RISとして入っており、書誌の詳細は「要確認」と表示しています。

---

作者 · 安尚宣（[www.ahnboat.xyz](https://www.ahnboat.xyz)） · M-Robo 公司 CEO

角色（博士 · 助手（Haru） · 果蝇研究员 · 算盘宝）的名称、设定与绘图版权归安尚宣（个人）所有，未经许可不得使用。图像：角色包 1.3（fruitfly-lab-expressions @ 5269662），实习生西娅、茉雅及旁听者 X1~X3（@ 86d04ac）。

---

<a id="ja"></a>

# データサイエンティストのためのベイズ統計学 — 研究室解説

![博士、助手（ハル）、ショウジョウバエ研究員、アバボットが明るい研究室で概念マップを指している、シリーズの表紙](assets/og_series.jpg)

> 事前の信念から始めて、証拠が来るたびに直していく方法を、数字で学べるだろうか？

講義原稿『データサイエンティストのためのベイズ統計学』第1〜13回を**専門知識のない読者向けの研究室解説ページ**として作り直したシリーズです。博士・助手（ハル）・ショウジョウバエ研究員・アバボットが進行し、対決ではインターンのシア・モアが審判を、まだ公開されていない仲間X1・X2・X3が傍聴席を務めます（すべてのページの「研究室の仲間」紹介には9人が出てきて、X1〜X3は🔒ボタンを押すと見えます）。すべての実験をブラウザで直接動かせます。

- **すぐ見る:** https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html

## 言語

このシリーズは韓国語の原本と外国語版6種で読めます。

- 選び方：画面上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて来たとき、ブラウザの言語が対応言語であればその言語版へ移ります。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html) |
<!-- /i18n:langtable -->

## 建物を見る — P&E グローバル本社タワー（3D）

各回ページの最初の画面は、架空の多国籍企業**P&E グローバル（Prior & Evidence Global）**のソウル本社タワーです。1回が1部署、1部署が1フロアです。

- **目次（index）：** 最初の画面はベイズ統計の解説です（事前確率 × 尤度 → 事後確率、自分で試す信念の更新実験、頻度主義との比較、回ごとの目次カード）。建物はトップのサムネイルモザイクの**建物**欄と「建物で見て回る」サムネイルカードからつながっています。
- **建物を見る（[tower.html](tower.ja.html)、ロビー）：** 建物全体を3Dで示します。フロアを押すと部署の案内カードが開き、右の**フロア案内板**（エレベーターの案内板）と世界の支社の時刻（ソウル・ロンドン・ニューヨーク・シンガポール）からそのまま上がれます。
- **回の階：** 建物でその階が光ったあと外に取り出されて**フロア平面**になります。部屋がそのまま区画です（案内デスク＝3行要約、会議室①②③＝区画、状況室＝ダッシュボード、対決ホール、整理デスク、資料室）。歩く人が見回す順番に動き、部屋を押すとその区画へ降りていきます。下のエレベーターボタンで上下の階（前後の回）とロビー（目次）へ移動できます。

| 階 | 部署（協業支社） | ページ |
|---|---|---|
| R | 屋上展望台 | 期末まとめと小テスト |
| 13F | 経営戦略室・取締役会（ソウル本社） | 13 総合プロジェクト |
| 12F | グローバル店舗運営本部（ドバイ） | 12 階層ベイズ |
| 11F | メディア・ビジョンAIラボ（パリ） | 11 コンピュータビジョン |
| 10F | グローバルVOCセンター（東京） | 10 自然言語処理 |
| 9F | 顧客体験因果分析室（トロント） | 09 ベイジアンネットワーク |
| 8F | サプライチェーン・戦略企画室（ロッテルダム） | 08 モンテカルロ |
| 7M | 中間点検ラウンジ | 中間まとめとクイズ |
| 7F | 顧客ジャーニー・CRMセンター（シドニー） | 07 マルコフ連鎖 |
| 6F | 与信・リスク管理本部（ロンドン） | 06 金融リスク |
| 5F | パーソナライズ推薦チーム（シンガポール） | 05 推薦システム |
| 4F | グロース・マーケティング本部（サンフランシスコ） | 04 A/Bテスト |
| 3F | 信頼・セキュリティセンター（ダブリン） | 03 ベイズ的思考 |
| 2F | 投資戦略室（ニューヨーク） | 02 確率 |
| 1F | グローバル市場調査センター（ソウル・ニューヨーク） | 01 統計学 |
| L | ロビー・案内デスク | 建物を見る（tower.html）・目次 |

3Dは three.js（jsdelivr CDN）で描画します。読み込めない場合も右の案内パネルだけで移動できます。会社・支社の設定は説明用の架空の設定です。

## 構成（15ページ＋目次）

| ページ | タイトル | 自分でやってみること | 対決 |
|---|---|---|---|
| [index](index.ja.html) | 目次・**ベイズ統計とは？**（事前・尤度・事後、信念を更新する実験、頻度論との比較）・表紙モザイク（15ページ＋建物）・回ごとの目次カード・**建物で見て回るサムネイル → [tower.html](tower.ja.html)**・一行要点集（39）・総合ダッシュボード・概念の流れ | — | — |
| [01](01_what_is_statistics.ja.html) | 統計学とは？ — 日常のデータの話 | 打率の標準偏差・変動係数、世論調査100回、保険加入者数 | 無作為1,000人 vs 自発的2万人 |
| [02](02_probability.ja.html) | 確率とは？ — コイン投げから株式投資まで | カードの条件付き確率、相関係数とポートフォリオ、コイン1,000回 | ギャンブラーの誤謬 |
| [03](03_bayesian_thinking.ja.html) | ベイズ的な考え方 — 更新する知恵 | 1万人の点格子、スパムのナイーブベイズ、フェイクニュースの証拠連鎖 | 基準率 |
| [04](04_ab_test.ja.html) | 顧客データ分析 — A/Bテストをマスターしよう | 購買ファネル、ベイズ平均、ベータ分布 P(B>A) | 初日の判断 vs 十分な標本 |
| [05](05_recommender.ja.html) | 推薦システムの秘密 — パーソナライズの科学 | アソシエーション規則、クリック vs 視聴時間、コサイン協調フィルタリング | 人気順 vs 協調フィルタリング |
| [06](06_financial_risk.ja.html) | 金融リスク分析 — 不確実性を扱う方法 | 融資の尤度比、仮想ニュース、ポートフォリオ | 分散 vs 集中（条件付き） |
| [07](07_markov_chain.ja.html) | マルコフ連鎖 — 状態変化の予測 | 定常分布、PageRank、顧客生涯価値 | 今の売上 vs 継続率 |
| [07m](07m_midterm_review.ja.html) | **中間まとめと小テスト**（1〜7回） | 講義問題32問、業務計算7問、回ごとのスコア | — |
| [08](08_monte_carlo.ja.html) | モンテカルロ・シミュレーション — 複雑な問題の解法 | 価値 P10・P50・P90、サプライチェーン、π、MCMC | 100回 vs 1万回 |
| [09](09_bayesian_network.ja.html) | ベイジアンネットワーク — 因果関係を探す | メールのファネル、診断のPPV、満足要因のネット | 交絡要因 |
| [10](10_nlp_bayes.ja.html) | 自然言語処理 — テキストデータのベイズ分析 | レビューの感情、世論比率の信用区間、トピック判定 | 単語一つの規則 vs ナイーブベイズ |
| [11](11_bayesian_vision.ja.html) | 画像とメディア — ベイジアンコンピュータビジョン | ハッシュタグの事後確率、X線の2×2、MCドロップアウト | 一度の予測 vs 揺らぎを見る |
| [12](12_hierarchical_bayes.ja.html) | 企業データ分析 — 階層ベイズモデル | ポアソン、店舗・地域の縮約、評価者の補正 | 別々 vs 階層 |
| [13](13_capstone.ja.html) | 総合プロジェクト — 実践データサイエンス | ディリクレ分割、アプリのA/B、シナリオ | すぐ適用 vs 段階的（条件付き） |
| [13f](13f_final_review.ja.html) | **期末まとめと小テスト**（8〜13回） | 講義問題30問、業務計算6問、回ごとのスコア | — |

対決の結果はショウジョウバエの勝ち7・アバボットの勝ち4・条件付き2で、「疑うだけで勝てる」という誤解が生じないように分けました。

## 各回ページの構成（非専攻者向け）

**3D本社タワー（この階の平面と見て回る順番）** → 表紙 → ヒーロー → **初めての方へ — このページを3行で**（読む道しるべ・折りたたみ内容をすべて開く）→ 登場人物 → なぜこのテーマか → 全体像 → 区画①②③ → **一目でわかるダッシュボード** → 対決 → 整理 → アウトロ → 知識索引 → オントロジー・書誌パッケージ → フッター。

区画ごとに（2026-11-11 初心者向け改訂）：**この区画で持ち帰る一つのこと**（一行の要点）・**なぜこの方法を使うのか**（問題状況 → 前の方法の限界 → 解決 → やさしく言えば）・**数式が苦手な助手が代わりに聞きます**（学校の数学の単元 → 式の部品表 → 数字で一度やってみる）・日常でいえば | 統計では・区画の会話・実験パネル・解き方とこの区画の限界・（コードのある区画だけ）折りたたんだPythonコード・確認クイズ2問。

**動的ダッシュボード：** 1〜13回の各ページには、その回の核心モデルを一画面にまとめたダッシュボードがあります（スライダー・▶再生・数値カード4つ・図2つ・解釈）。目次の総合ダッシュボードでは回のボタンで13個を切り替えられます。画面はすべて白背景です。

各ページは一つのファイルで、外部ファイルなしで開けます（フォントのみ Google Fonts）。ダウンロードしてダブルクリックするだけでも大丈夫です。

## データと正確性

- すべての実験・対決のデータは**シードを固定した説明用モデル**で、実データではありません。図には毎回「例示値」「説明用モデル」の印があります。
- 講義が引用した企業・プラットフォームの数値のうち、出典を確認できなかったものは使わないか「講義引用」と表示しました。
- 金融の回（2・6・8）と要約ページは**教育用であり、投資助言ではありません。**
- 数値はすべて計算し直し、原資料と異なる箇所は各ページのフッターの**「原資料と異なる書き方」**に「原資料のAをこのページではBに変えます」と記しました。主な項目：

| 回 | 原資料 | このシリーズ |
|---|---|---|
| 1·10 | 学習目標・学習内容と異なる課程・回の文言 | 本文の内容に合わせて変更 |
| 3 | 二語スパムの確率 94.8% | 76.8%（ナイーブベイズで計算） |
| 4 | P(B>A) 98.7% | 99.1%（ベータ分布で再計算）、「信頼区間」→「信用区間」 |
| 6 | 融資の延滞確率 1.8%、承認 | 2.5%、基準超過 → 追加審査 |
| 6 | ρ = −0.5 の二資産リスク「約10%」 | 7.5% |
| 7 | 天気の定常分布 45・35・20% | 各1/3（二重確率行列） |
| 7 | CLV 183,000ウォン | 141,900ウォン（遷移表を明示して再計算） |
| 8 | 年間売上の平均 $1.6M | $1.83M |
| 9 | PPV（有病率10%）68.7% | 67.9% |
| 11 | 「95%信頼区間 = 真の値がある確率95%」 | 頻度論の信頼区間とベイズの信用区間を区別 |
| 5·6·7 | 問題演習が他の回の問題と同じ | 回の本文から新しい問題を作成 |

## ファイル

```
index.html                      목차
01_…html ~ 13_…html             회차 해설 (한 파일, 그림·데이터·코드 포함)
07m_midterm_review.html         중간 요약정리 및 퀴즈
13f_final_review.html           기말 요약정리 및 퀴즈
KG_00_registry.json             시리즈 지식 그래프 등록부 (개념 ID · 한영 이름)
assets/og_series.jpg            시리즈 공유 미리보기(목차 표지 1200×630)
assets/og/cover_*.jpg           페이지별 공유 미리보기 16장
docs/IMG_PROMPTS_all.md         그림 지시문 전체 70장 (시리즈 대표 표지 · 개별 표지 16 · 칸 그림 39 · 대결 그림 13, Genspark용)
docs/COVER_PROMPTS_series.md    표지 16장만 따로 모은 지시문
docs/IMG_00_index.md            이미지 제작 명세서와 매니페스트
src/                            페이지 데이터(pages/*.py)와 빌드 도구(build/, 대시보드는 build/dash.js)
src/build/tower.py·tower.js·tower.css  3D 본사 타워 첫 화면(층·부서·방 데이터와 그리기)
src/build/add_tower.py          빌드된 회차 HTML에 타워 블록만 넣거나 갈아 끼우기
src/build/home.py               목차 첫 화면(베이지안 해설·목차 카드·건물 썸네일)과 tower.html
```

## 再ビルド

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# fruitfly-lab-expressions 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 16쪽 생성
python3 src/build/add_tower.py        # (선택) 이미 빌드된 회차 HTML의 3D 타워 블록만 갈아 끼우기
python3 src/build/patch_home.py       # (선택) 이미 빌드된 index.html 첫 화면 고치기 + tower.html 만들기
python3 src/build/make_docs.py        # docs/ 생성 (src 기준 경로에 맞게 조정)
node src/build/check.js out/*.html    # 390·1280px 가로 넘침·콘솔 오류 점검 (Playwright)
```

## 出典

- 安尚宣（2025）。データサイエンティストのためのベイズ統計学 第1〜13回 講義原稿 v2.1。各ページの主な資料。
- 各回の背景文献（Bayes 1763、Metropolis 1953、Page・Brin 1999、Blei 2003、Gal・Ghahramani 2016など）は、各ページの束にCSL-JSON・BibTeX・RISとして入っており、書誌の詳細は「要確認」と表示しています。

---

文 · 安尚宣（[www.ahnboat.xyz](https://www.ahnboat.xyz)）· (株)M-Robo 代表

キャラクター（博士・助手（ハル）・ショウジョウバエ研究員・アバボット）の名前・設定・絵の著作権は安尚宣（個人）にあり、許可なく使用できません。絵：キャラクターパック 1.3（fruitfly-lab-expressions @ 5269662）、インターンのシア・モアと傍聴者X1〜X3（@ 86d04ac）。

---

<a id="uz"></a>

# Maʼlumot olimlari uchun Bayes statistikasi — tadqiqot sharhi

![Doktor, Yordamchi (Haru), Meva pashshasi tadqiqotchisi va AbaBot yorugʻ laboratoriyada tushuncha xaritasini koʻrsatmoqda — seriya muqovasi](assets/og_series.jpg)

> Oldindan ishonchdan boshlab, har bir yangi dalil kelganda uni qanday o'zgartirishni raqamlar bilan o'rganish mumkinmi?

«Maʼlumot fanchilari uchun Bayes statistikasi» ma'ruza matnining 1–13-darslarini **noxassislar uchun laboratoriya sharhi sahifalari** shaklida qayta yaratilgan seriya. Doktor, Yordamchi (Haru), Meva pashshasi tadqiqotchisi va AbaBot olib boradi; bellashuvlarda stajyor Sia va Moa hakam, hali oshkor etilmagan X1, X2, X3 esa tomoshabin boʻlib oʻtiradi (har bir sahifadagi «Laboratoriya aʼzolari» boʻlimida toʻqqiz aʼzo koʻrsatilgan, X1–X3 esa 🔒 tugmasini bosgandan keyin koʻrinadi). Barcha tajribalarni brauzerda oʻzingiz ishga tushirishingiz mumkin.

- **Bevosita koʻrish:** https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html

## Til

Bu seriyani koʻrib chiqish mumkin: asl koreys tilida va 6 ta chet tilida.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katakchasidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi kirganda, brauzer tili qoʻllab-quvvatlangan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tilli fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html) |
<!-- /i18n:langtable -->

## Binoni koʻrish — P&E global bosh ofis minorasi (3D)

Darslar sahifasining birinchi ekrani uydirma koʻp millatli kompaniya **P&E global (Prior & Evidence Global)** Seul bosh ofis minorasidir. Bir dars — bir boʻlim, bir boʻlim — bir qavat.

- **Mundarija (index):** birinchi ekran Bayes statistikasi sharhidir (apriori ehtimollik × oʻxshashlik → aposteriori ehtimollik, oʻzingiz sinab koʻradigan ishonchni yangilash tajribasi, chastotachilik bilan solishtirish, darslar boʻyicha kartalar). Bino bosh sahifadagi mozaikaning «Bino» katagi va «Bino boʻylab sayr» kartasi orqali ochiladi.
- **Binoni koʻrish ([tower.html](tower.uz.html), lobbi):** butun binoni 3D da koʻrsatadi. Qavatni bosganda boʻlim izoh kartasi ochiladi, oʻng tomondagi **qavat koʻrsatkichi** (lift taxtasi) va jahon filiallari vaqti (Seul, London, Nyu-York, Singapur) orqali bevosita yuqoriga chiqish mumkin.
- **Qavat sahifasi:** Binoda bu qavat yoritilgach, tashqariga olinib **qavat rejasi**ga aylanadi. Xona shu sahifaning boʻlimi boʻladi (axborot stoli=3 qatorli xulosa, yigʻilish xonalari ①②③=boʻlimlar, vaziyat xonasi=boshqaruv paneli, bellashuv zali, tartiblash stoli, arxiv). Yurgan odam koʻrib chiqqan tartibda harakat qiladi, xonani bossangiz oʻsha boʻlimga tushasiz. Pastdagi lift tugmalari bilan yuqori va pastki qavatlar (oldingi va keyingi boʻlimlar) hamda lobbiga (mundarijaga) oʻtasiz.

| qavat | boʻlim (hamkor filial) | sahifa |
|---|---|---|
| R | tomdagi kuzatuv maydoni | Yakuniy xulosa va test |
| 13F | Strategiya boshqarmasi · Direktorlar kengashi (Seul bosh ofisi) | 13 Yakuniy loyiha |
| 12F | Global doʻkon boshqaruvi boshqarmasi (Dubay) | 12 Ierarxik Bayes |
| 11F | Media va koʻrish AI laboratoriyasi (Parij) | 11 Kompyuter koʻrishi |
| 10F | Global VOC markazi (Tokio) | 10 Tabiiy tilni qayta ishlash |
| 9F | Mijoz tajribasi sabab-oqibat tahlili boʻlimi (Toronto) | 09 Bayes tarmogʻi |
| 8F | Taʼminot zanjiri va strategik rejalashtirish boʻlimi (Rotterdam) | 08 Monte-Karlo |
| 7M | Oraliq tekshiruv lounji | Oraliq xulosa va test |
| 7F | Mijoz safari va CRM markazi (Sidney) | 07 Markov zanjiri |
| 6F | Kredit va risk boshqaruvi boshqarmasi (London) | 06 Moliyaviy risk |
| 5F | Shaxsiylashtirilgan tavsiya jamoasi (Singapur) | 05 Tavsiya tizimlari |
| 4F | Oʻsish marketingi boshqarmasi (San-Fransisko) | 04 A/B test |
| 3F | Ishonch va xavfsizlik markazi (Dublin) | 03 Bayes tafakkuri |
| 2F | Investitsiya strategiyasi boʻlimi (Nyu-York) | 02 Ehtimollik |
| 1F | Global bozor tadqiqoti markazi (Seul · Nyu-York) | 01 Statistika |
| L | Lobbi · axborot stoli | Binoni koʻrish (tower.html) · mundarija |

3D three.js (jsdelivr CDN) bilan chiziladi. Yuklanmasa ham oʻng tomondagi yoʻriqnoma orqali oddiygina harakatlanishingiz mumkin. Kompaniya va filial sozlamalari tushuntirish uchun oʻylab topilgan.

## Tuzilishi (15 sahifa + mundarija)

| sahifa | Sarlavha | Oʻzingiz qiling | Bellashuv |
|---|---|---|---|
| [index](index.uz.html) | Mundarija · **Bayes statistikasi nima?** (oldingi, ehtimollik, keyingi; ishonchni oʻzgartirish tajribasi; chastotachilik bilan solishtirish) · muqova mozaikasi (15 sahifa + bino) · har bir qavatning mundarija kartochkasi · **binoni koʻrish miniatyurasi → [tower.html](tower.uz.html)** · bir qatorli asosiy fikrlar toʻplami (39) · umumiy boshqaruv paneli · tushunchalar oqimi | — | — |
| [01](01_what_is_statistics.uz.html) | Statistika nima? — kundalik hayotdagi ma’lumotlar haqida hikoya | Zarbalar oʻrtacha oʻzgaruvchanligi va variatsiya koeffitsienti, 100 marta saylov soʻrovi, sugʻurta mijozlari soni | Tasodifiy 1 000 kishi va ixtiyoriy 20 000 kishi |
| [02](02_probability.uz.html) | Ehtimollik nima? — tanga tashlashdan aktsiya investitsiyasigacha | Karta shartli ehtimoli, korrelyatsiya va portfel, tanga 1 000 marta | Qimorbozning xatosi |
| [03](03_bayesian_thinking.uz.html) | Bayes tafakkuri — yangilanuvchi donolik | 10 000 kishilik nuqta toʻri, spam naiv Bayes, soxta xabar dalil zanjiri | Asosiy stavka |
| [04](04_ab_test.uz.html) | Mijoz ma'lumotlarini tahlil qilish — A/B testni o'zlashtirish | Xarid voronkasi, Bayes oʻrtachasi, Beta taqsimoti P(B>A) | Birinchi kunlik qaror va yetarli namuna |
| [05](05_recommender.uz.html) | Tavsiya tizimining siri — shaxsiylashtirish fani | Assotsiatsiya qoidalari, bosish va koʻrish vaqti, kosinus hamkorlikdagi filtrlash | Mashhurlik boʻyicha va hamkorlikdagi filtrlash |
| [06](06_financial_risk.uz.html) | Moliyaviy xavf tahlili — noaniqlik bilan ishlash | Kredit olish nisbati, soxta yangiliklar, portfel | Diversifikatsiya va konsentratsiya (shartli) |
| [07](07_markov_chain.uz.html) | Markov zanjiri — holat oʻzgarishini bashorat qilish | Normal taqsimot, PageRank, mijozning umr boʻyi qiymati | Hozirgi savdo va saqlanish darajasi |
| [07m](07m_midterm_review.uz.html) | **Oraliq xulosa va test** (1–7 boʻlim) | Darslikda 32 ta savol, 7 ta amaliy hisob masalasi, boʻlimlar boʻyicha ball | — |
| [08](08_monte_carlo.uz.html) | Monte-Karlo simulyatsiyasi — murakkab muammolar yechimi | Qiymat P10·P50·P90, taʼminot zanjiri, π, MCMC | 100 marta va 10 000 marta |
| [09](09_bayesian_network.uz.html) | Bayes tarmogʻi — sabab-oqibatni topish | Elektron pochta voronkasi, tashxis PPV, qanoatlanish omillari toʻri | Chalgʻituvchi omillar |
| [10](10_nlp_bayes.uz.html) | Tabiiy tilni qayta ishlash — matn maʼlumotlarining Bayes tahlili | Sharhlar hissiyoti, fikr ulushi ishonch oraligʻi, mavzuni aniqlash | Bitta soʻz qoidasi va naiv Bayes |
| [11](11_bayesian_vision.uz.html) | Tasvir va media — Bayes kompyuter koʻrishi | Xeshteg keyingi ehtimoli, X-ray 2×2, MC dropout | Bir marta bashorat va tebranishni koʻrish |
| [12](12_hierarchical_bayes.uz.html) | Korporativ maʼlumotlar tahlili — ierarxik Bayes modeli | Puasson, doʻkon va hudud siljishi, baholovchini tuzatish | Alohida va ierarxik |
| [13](13_capstone.uz.html) | Yakuniy loyiha — amaliy data science | Dirixle segmentatsiyasi, ilova A/B, stsenariylar | Darhol qoʻllash va bosqichma-bosqich (shartli) |
| [13f](13f_final_review.uz.html) | **Yakuniy xulosa va test** (8–13 boʻlim) | Darslikda 30 ta savol, 6 ta amaliy hisob masalasi, boʻlimlar boʻyicha ball | — |

Bellashuv natijalari: Pashsha gʻolib 7 · AbaBot gʻolib 4 · shartli 2 — «faqat shubha qilsang yutasan» degan noto‘g‘ri tushuncha paydo boʻlmasligi uchun ajratilgan.

## Har bir boʻlim sahifasining tuzilishi (boshlovchilar uchun)

**3D bosh ofis binosi (bu qavat rejasi va koʻrish tartibi)** → muqova → kirish → **Birinchi marta kelganlarga — bu sahifa 3 qatorda**(oʻqish yoʻli · yashirin mazmunni ochish) → qahramonlar → nega bu mavzu → umumiy rasm → xonalar ①②③ → **bir qarashda boshqaruv paneli** → bellashuv → xulosa → xotima → bilimlar indeksi → ontologiya va bibliografiya toʻplami → pastki qism.

Har bir xonada (2026-11-11, boshlovchilar uchun qayta koʻrib chiqilgan): **bu xonadan olinadigan bitta narsa** (bir qatorli asosiy fikr) · **nega shu usul kerak** (muammo → oldingi usulning chegarasi → yechim → oddiy tilda) · **matematik formulalardan qoʻrqadigan yordamchi oʻrniga soʻraydi** (maktab matematikasi mavzusi → formula boʻlaklari jadvali → sonlarda bir marta hisoblash) · kundalik hayotda | statistikada · xona suhbati · tajriba paneli · yechim va bu xonaning chegaralari · (faqat kodli xonalarda) yigʻilgan Python kodi · tekshiruv testi, 2 savol.

**Dinamik boshqaruv paneli:** 1–13 boʻlim sahifalarining har birida oʻsha boʻlimning asosiy modeli bir ekranda jamlangan boshqaruv paneli bor (slayderlar · ▶ ijro · 4 ta raqamli karta · 2 ta rasm · izoh). Mundarijadagi umumiy boshqaruv panelida boʻlim tugmalari bilan 13 tasini almashtirib koʻrish mumkin. Ekranlar hammasi oq fonda.

Har bir sahifa bitta fayl boʻlib, tashqi fayllarsiz ochiladi (faqat shriftlar Google Fonts). Yuklab olib ikki marta bosish ham mumkin.

## Maʼlumotlar va aniqlik

- Barcha tajriba va bellashuvlarning maʼlumotlari **urugʻi qat’iy belgilangan tushuntirish modellari** boʻlib, haqiqiy maʼlumot emas. Har bir rasmda «Misol qiymatlar», «Tushuntirish modeli» belgisi bor.
- Darslikda keltirilgan kompaniya va platforma koʻrsatkichlaridan manbasi tekshirilmagani yozilmagan yoki «darslik keltirgan» deb belgilangan.
- Moliyaviy boʻlimlar (2·6·8) va xulosa sahifalari **faqat taʼlim maqsadida, investitsiya maslahati emas.**
- Barcha raqamlar qayta hisoblangan; asl maʼlumotdan farq qiladigan joylar har bir sahifa pastidagi **«Asl maʼlumotdan farqli joylar»**da «asl maʼlumotdagi A bu sahifada B bilan almashtiriladi» shaklida yozilgan. Asosiy bandlar:

| Boʻlim | Asl maʼlumot | Bu seriyada |
|---|---|---|
| 1·10 | Oʻquv maqsadi/mazmuni boshqa kurs/boʻlim matni boʻlgan joyda | Asosiy matn mazmuniga almashtirildi |
| 3 | Ikki soʻzli spam ehtimoli 94.8% | 76.8% (naiv Bayes hisobi) |
| 4 | P(B>A) 98.7% | 99.1% (Beta taqsimoti qayta hisoblandi), «ishonch oraligʻi» → «ishonch oraligʻi (kredit)» |
| 6 | Kredit qarzdorlik ehtimoli 1.8%, tasdiqlandi | 2.5%, chegaradan oshdi → qoʻshimcha tekshiruv |
| 6 | ρ = −0.5 ikki aktiv xavfi «taxminan 10%» | 7.5% |
| 7 | Ob-havo normal taqsimoti 45·35·20% | Har biri 1/3 (ikki tomonlama ehtimollik matritsasi) |
| 7 | CLV 183 000 won | 141 900 won (o‘tish jadvali ochilib qayta hisoblangan) |
| 8 | Yillik savdo oʻrtacha $1.6M | $1.83M |
| 9 | PPV (kasallik tarqalishi 10%) 68.7% | 67.9% |
| 11 | «95% ishonch oraligʻi = haqiqiy qiymat boʻlish ehtimoli 95%» | Chastotachilik ishonch oraligʻi va Bayes ishonch oraligʻi farqlandi |
| 5·6·7 | Masala yechimi boshqa boʻlim savollari bilan bir xil | Boʻlim matni asosida yangi savollar |

## Fayllar

```
index.html                      목차
01_…html ~ 13_…html             회차 해설 (한 파일, 그림·데이터·코드 포함)
07m_midterm_review.html         중간 요약정리 및 퀴즈
13f_final_review.html           기말 요약정리 및 퀴즈
KG_00_registry.json             시리즈 지식 그래프 등록부 (개념 ID · 한영 이름)
assets/og_series.jpg            시리즈 공유 미리보기(목차 표지 1200×630)
assets/og/cover_*.jpg           페이지별 공유 미리보기 16장
docs/IMG_PROMPTS_all.md         그림 지시문 전체 70장 (시리즈 대표 표지 · 개별 표지 16 · 칸 그림 39 · 대결 그림 13, Genspark용)
docs/COVER_PROMPTS_series.md    표지 16장만 따로 모은 지시문
docs/IMG_00_index.md            이미지 제작 명세서와 매니페스트
src/                            페이지 데이터(pages/*.py)와 빌드 도구(build/, 대시보드는 build/dash.js)
src/build/tower.py·tower.js·tower.css  3D 본사 타워 첫 화면(층·부서·방 데이터와 그리기)
src/build/add_tower.py          빌드된 회차 HTML에 타워 블록만 넣거나 갈아 끼우기
src/build/home.py               목차 첫 화면(베이지안 해설·목차 카드·건물 썸네일)과 tower.html
```

## Qayta qurish

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# fruitfly-lab-expressions 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 16쪽 생성
python3 src/build/add_tower.py        # (선택) 이미 빌드된 회차 HTML의 3D 타워 블록만 갈아 끼우기
python3 src/build/patch_home.py       # (선택) 이미 빌드된 index.html 첫 화면 고치기 + tower.html 만들기
python3 src/build/make_docs.py        # docs/ 생성 (src 기준 경로에 맞게 조정)
node src/build/check.js out/*.html    # 390·1280px 가로 넘침·콘솔 오류 점검 (Playwright)
```

## Manba

- Ahn Sangsun (2025). Maʼlumotlar olimi uchun Bayes statistikasi, 1–13 boʻlim ma’ruza matni v2.1. Har bir sahifaning asosiy manbasi.
- 各回の背景文献（Bayes 1763、Metropolis 1953、Page・Brin 1999、Blei 2003、Gal・Ghahramani 2016など）は、各ページの束にCSL-JSON・BibTeX・RISとして入っており、書誌の詳細は「要確認」と表示しています。

---

Muallif · Ahn Sangsun ([www.ahnboat.xyz](https://www.ahnboat.xyz)) · M-Robo kompaniyasi rahbari

Qahramonlarning (Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot) ismlari, sozlamalari va rasmlarining mualliflik huquqi Ahn Sangsunga (shaxsan) tegishli va ruxsatsiz foydalanib boʻlmaydi. Rasmlar: qahramonlar toʻplami 1.3 (fruitfly-lab-expressions @ 5269662), stajyor Sia va Moa hamda tomoshabinlar X1–X3 (@ 86d04ac).

---

<a id="ru"></a>

# Байесовская статистика для специалистов по данным — лабораторный разбор

![Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот в светлой лаборатории указывают на карту понятий — обложка серии](assets/og_series.jpg)

> Можно ли научиться в числах тому, как, начав с исходного убеждения, менять его по мере поступления новых доказательств?

Серия — это «лабораторный разбор» конспектов «Байесовская статистика для специалистов по данным» (уроки 1–13), переработанный для читателей без технического бэкграунда. Ведут Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот; в поединках судьями выступают стажёры Сия и Моа, а девять сотрудников лаборатории, включая секретных X1, X2, X3 (откроются по кнопке 🔒), сидят в зрительном зале (все они представлены в разделе «Знакомство с сотрудниками» на каждой странице). Все эксперименты можно запустить в браузере.

- **Открыть сразу:** https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html

## Язык

Серия доступна на корейском (оригинал) и шести переводах.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на переводную версию. Если вы открыли переводной адрес напрямую, он откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу, например, `?lang=en`.
- Файлы переводов имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html) |
<!-- /i18n:langtable -->

## Осмотр здания — головной офис P&E Global (3D)

Первый экран страниц уроков — это вымышленный головной офис **P&E Global (Prior & Evidence Global)**, международной компании. Один урок — один отдел, один отдел — один этаж.

- **Оглавление (index):** первый экран — это обзор байесовской статистики (априорная вероятность × правдоподобие → апостериорная вероятность, интерактивный эксперимент с пересмотром убеждений, сравнение с частотным подходом, карточки уроков). Здание открывается через плитку «Здание» в мозаике вступления и через миниатюру «Осмотр здания».
- **Осмотр здания ([tower.html](tower.ru.html), холл):** показывает всё здание в 3D. Нажмите на этаж — откроется карточка отдела; справа **табличка этажей** (как в лифте) и время в мировых филиалах (Сеул, Лондон, Нью-Йорк, Сингапур) помогут быстро подняться.
- **Страница этажа:** после того как этаж здания засиял, его выносят наружу и он становится **планом этажа**. Каждая комната — это отдельная секция (стойка ресепшн = сводка в 3 строках, переговорные ①②③ = секции, пульт = дашборд, зал поединков, стол итогов, архив). Ходите по ним в том порядке, в каком их осматривает посетитель; нажмите на комнату — и вы спуститесь в эту секцию. Кнопки лифта внизу переносят на этаж выше и ниже (предыдущая и следующая глава) и в вестибюль (оглавление).

| этаж | Отдел (отделение-партнёр) | стр. |
|---|---|---|
| R | Смотровая площадка на крыше | Итоговое резюме и тест |
| 13F | Стратегический отдел · Совет директоров (головной офис, Сеул) | 13 Комплексный проект |
| 12F | Глобальный отдел управления магазинами (Дубай) | 12 Иерархический байесовский анализ |
| 11F | Лаборатория медиа и ИИ для зрения (Париж) | 11 Компьютерное зрение |
| 10F | Глобальный центр VOC (Токио) | 10 Обработка естественного языка |
| 9F | Лаборатория причинного анализа клиентского опыта (Торонто) | 09 Байесовские сети |
| 8F | Отдел цепочек поставок и стратегического планирования (Роттердам) | 08 Монте-Карло |
| 7M | Лаунж промежуточной проверки | Промежуточное резюме и квиз |
| 7F | Центр клиентского пути и CRM (Сидней) | 07 Марковские цепи |
| 6F | Управление кредитами и рисками (Лондон) | 06 Финансовый риск |
| 5F | Команда персонализированных рекомендаций (Сингапур) | 05 Рекомендательные системы |
| 4F | Блок growth-маркетинга (Сан-Франциско) | 04 A/B-тесты |
| 3F | Центр доверия и безопасности (Дублин) | 03 Байесовское мышление |
| 2F | Отдел инвестиционной стратегии (Нью-Йорк) | 02 Вероятность |
| 1F | Глобальный центр маркетинговых исследований (Сеул · Нью-Йорк) | 01 Статистика |
| L | Вестибюль · стойка ресепшн | Просмотр здания (tower.html) · оглавление |

3D рисуется с помощью three.js (CDN jsdelivr). Если его не удаётся загрузить, перемещаться можно и только по указателю справа. Настройки компании и отделений — вымышленные, для объяснения.

## Состав (15 страниц + оглавление)

| стр. | Название | Попробуйте сами | Поединок |
|---|---|---|---|
| [index](index.ru.html) | Оглавление · **Что такое байесовская статистика?** (априорное, правдоподобие, апостериорное; эксперимент с исправлением убеждений; сравнение с частотным подходом) · мозаика обложки (15 страниц + здание) · карточки оглавления по главам · **миниатюра обзора здания → [tower.html](tower.ru.html)** · сборник ключевых мыслей в одну строку (39) · сводный дашборд · схема понятий | — | — |
| [01](01_what_is_statistics.ru.html) | Что такое статистика? — истории из повседневных данных | Стандартное отклонение и коэффициент вариации средних бэттинга, 100 опросов, число застрахованных | 1 000 случайных людей против 20 000 добровольцев |
| [02](02_probability.ru.html) | Что такое вероятность? — от бросания монеты до инвестиций в акции | Условная вероятность по картам, корреляция и портфель, 1 000 бросков монеты | Ошибка игрока |
| [03](03_bayesian_thinking.ru.html) | Байесовский подход — мудрость обновления | Точечная сетка на 10 000 человек, наивный байес для спама, цепочка улик фейковых новостей | Базовая частота |
| [04](04_ab_test.ru.html) | Анализ клиентских данных — освоение A/B-тестов | Воронка покупок, байесовское среднее, бета-распределение P(B>A) | Решение в первый день против достаточной выборки |
| [05](05_recommender.ru.html) | Секрет рекомендательных систем — наука персонализации | Правила ассоциаций, клик против времени просмотра, коллаборативная фильтрация по косинусу | По популярности против коллаборативной фильтрации |
| [06](06_financial_risk.ru.html) | Анализ финансовых рисков — как работать с неопределённостью | Отношение правдоподобий для кредита, гипотетические новости, портфель | Диверсификация против концентрации (условная) |
| [07](07_markov_chain.ru.html) | Цепь Маркова — прогноз изменения состояний | Стационарное распределение, PageRank, пожизненная ценность клиента | Текущая выручка против удержания |
| [07m](07m_midterm_review.ru.html) | **Промежуточное резюме и тест** (главы 1–7) | 32 вопроса из учебного пособия, 7 рабочих расчётов, баллы по главам | — |
| [08](08_monte_carlo.ru.html) | Монте-Карло-симуляция — решение сложных задач | Ценность P10·P50·P90, цепочка поставок, π, MCMC | 100 раз против 10 000 раз |
| [09](09_bayesian_network.ru.html) | Байесовская сеть — поиск причинных связей | Воронка email-рассылки, диагностический PPV, сеть факторов удовлетворённости | Смешивающий фактор |
| [10](10_nlp_bayes.ru.html) | Обработка естественного языка — байесовский анализ текстовых данных | Тональность отзывов, доверительный интервал доли мнений, определение темы | Правило по одному слову против наивного байеса |
| [11](11_bayesian_vision.ru.html) | Изображения и медиа — байесовское компьютерное зрение | Апостериорная вероятность хэштега, 2×2 для рентгена, MC-dropout | Одно предсказание против просмотра разброса |
| [12](12_hierarchical_bayes.ru.html) | Анализ бизнес-данных — иерархическая байесовская модель | Пуассон, сжатие по магазинам и регионам, калибровка оценщиков | Отдельно против иерархии |
| [13](13_capstone.ru.html) | Итоговый проект — практическая наука о данных | Сегментация по Дирихле, A/B для приложения, сценарии | Сразу применить против пошагового (условная) |
| [13f](13f_final_review.ru.html) | **Итоговое резюме и тест** (главы 8–13) | 30 вопросов из учебного пособия, 6 рабочих расчётов, баллы по главам | — |

Итоги поединка: дрозофила победила 7 раз, АбаБот — 4, условных — 2, поэтому разделено так, чтобы не возникло ошибочного вывода, что «достаточно сомневаться, чтобы выиграть».

## Структура страницы каждой главы (для неспециалистов)

**3D-башня головного офиса (план этого этажа и порядок осмотра)** → обложка → вступление → **Тем, кто здесь впервые — эта страница в 3 строках** (путеводитель по чтению · раскрыть всё) → персонажи → почему эта тема → общая картина → секции ①②③ → **дашборд одним взглядом** → поединок → итоги → финал → индекс знаний → пакет онтологии и библиографии → подвал.

В каждой секции (обновление 2026-11-11 для начинающих): **одна вещь, которую стоит забрать из этой секции** (ключевая мысль в одну строку) · **зачем нужен этот метод** (проблема → ограничение предыдущего метода → решение → проще говоря) · **ассистент, которому трудно с формулами, спрашивает за вас** (тема школьной математики → таблица частей формулы → разбор на числах) · В быту | В статистике · диалог секции · панель экспериментов · разбор и ограничения секции · (только для секций с кодом) свёрнутый код Python · 2 вопроса для проверки.

**Динамические дашборды:** на каждой странице глав 1–13 есть дашборд с ключевыми моделями главы на одном экране (ползунки · ▶ воспроизведение · 4 числовые карточки · 2 графика · интерпретация). В сводном дашборде оглавления кнопками глав можно переключаться между 13 вариантами. Все экраны на белом фоне.

Каждая страница — один файл, открывается без внешних файлов (только шрифты Google Fonts). Можно скачать и открыть двойным щелчком.

## Данные и точность

- Данные всех экспериментов и поединков — **модели для объяснения с фиксированным seed**, а не реальные данные. На каждом графике стоит пометка «примерные значения», «модель для объяснения».
- Числа о компаниях и платформах из учебного пособия, источник которых не удалось проверить, не использованы или помечены «цитата из пособия».
- Финансовые главы (2·6·8) и итоговые страницы — **для обучения, не инвестиционная консультация.**
- Все числа пересчитаны заново; места, где текст отличается от исходника, записаны в подвале каждой страницы под заголовком **«Где я отошёл от исходника»** в виде «в исходнике A, на этой странице — B». Основные пункты:

| Урок | Исходник | В этой серии |
|---|---|---|
| 1·10 | Фразы о целях и содержании обучения из другого курса/главы | Заменено на содержание основного текста |
| 3 | Вероятность спама для двух слов 94,8% | 76,8% (расчёт наивного байеса) |
| 4 | P(B>A) 98.7% | 99,1% (пересчёт бета-распределением), «доверительный интервал» → «кредитный интервал» |
| 6 | Вероятность просрочки кредита 1,8%, одобрено | 2,5%, выше порога → дополнительная проверка |
| 6 | ρ = −0,5, риск двух активов «около 10%» | 7.5% |
| 7 | Нормальное распределение погоды 45·35·20% | По 1/3 (дважды стохастическая матрица) |
| 7 | CLV 183 000 вон | 141 900 вон (пересчитано с раскрытием таблицы переходов) |
| 8 | Средняя годовая выручка $1,6M | $1.83M |
| 9 | PPV (распространённость 10%) 68,7% | 67.9% |
| 11 | «95% доверительный интервал = вероятность 95%, что истинное значение внутри» | Различение частотного доверительного интервала и байесовского кредитного интервала |
| 5·6·7 | Решение задач совпадает с вопросами других глав | Новые вопросы на основе текста главы |

## Файлы

```
index.html                      목차
01_…html ~ 13_…html             회차 해설 (한 파일, 그림·데이터·코드 포함)
07m_midterm_review.html         중간 요약정리 및 퀴즈
13f_final_review.html           기말 요약정리 및 퀴즈
KG_00_registry.json             시리즈 지식 그래프 등록부 (개념 ID · 한영 이름)
assets/og_series.jpg            시리즈 공유 미리보기(목차 표지 1200×630)
assets/og/cover_*.jpg           페이지별 공유 미리보기 16장
docs/IMG_PROMPTS_all.md         그림 지시문 전체 70장 (시리즈 대표 표지 · 개별 표지 16 · 칸 그림 39 · 대결 그림 13, Genspark용)
docs/COVER_PROMPTS_series.md    표지 16장만 따로 모은 지시문
docs/IMG_00_index.md            이미지 제작 명세서와 매니페스트
src/                            페이지 데이터(pages/*.py)와 빌드 도구(build/, 대시보드는 build/dash.js)
src/build/tower.py·tower.js·tower.css  3D 본사 타워 첫 화면(층·부서·방 데이터와 그리기)
src/build/add_tower.py          빌드된 회차 HTML에 타워 블록만 넣거나 갈아 끼우기
src/build/home.py               목차 첫 화면(베이지안 해설·목차 카드·건물 썸네일)과 tower.html
```

## Пересобрать

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# fruitfly-lab-expressions 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 16쪽 생성
python3 src/build/add_tower.py        # (선택) 이미 빌드된 회차 HTML의 3D 타워 블록만 갈아 끼우기
python3 src/build/patch_home.py       # (선택) 이미 빌드된 index.html 첫 화면 고치기 + tower.html 만들기
python3 src/build/make_docs.py        # docs/ 생성 (src 기준 경로에 맞게 조정)
node src/build/check.js out/*.html    # 390·1280px 가로 넘침·콘솔 오류 점검 (Playwright)
```

## Источник

- Ан Сансун (2025). Курс лекций по байесовской статистике для специалистов по данным, главы 1–13, версия v2.1. Основной источник каждой страницы.
- 各回の背景文献（Bayes 1763、Metropolis 1953、Page・Brin 1999、Blei 2003、Gal・Ghahramani 2016など）は、各ページの束にCSL-JSON・BibTeX・RISとして入っており、書誌の詳細は「要確認」と表示しています。

---

Автор · Ан Сансун ([www.ahnboat.xyz](https://www.ahnboat.xyz)) · генеральный директор M-Robo

Имена, настройки и изображения персонажей (Доктор · ассистент (Хару) · Исследователь-дрозофила · АбаБот) принадлежат Ан Сансуну (физическому лицу) и не могут использоваться без разрешения. Изображения: набор персонажей 1.3 (fruitfly-lab-expressions @ 5269662), стажёрки Сия и Моа и зрители X1–X3 (@ 86d04ac).

---

<a id="vi"></a>

# Thống kê Bayes cho nhà khoa học dữ liệu — giải thích phòng thí nghiệm

![Tiến sĩ, trợ lý (Haru), Nhà nghiên cứu Ruồi giấm và AbaBot đang chỉ bản đồ khái niệm trong phòng thí nghiệm sáng sủa — ảnh bìa chuỗi](assets/og_series.jpg)

> Có thể học bằng con số cách bắt đầu từ niềm tin ban đầu và sửa dần khi bằng chứng đến không?

Chuỗi này dựng lại bản thảo bài giảng "Thống kê Bayes cho nhà khoa học dữ liệu" Chương 1–13 thành **trang giải thích phòng nghiên cứu dành cho độc giả không chuyên**. Tiến sĩ · trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt; trong các đối đầu, thực tập sinh Sia·Moa làm trọng tài, còn các thành viên X1·X2·X3 chưa công bố ngồi ở khán đài (mục "Các thành viên phòng nghiên cứu" ở mọi trang giới thiệu đủ chín thành viên; X1~X3 chỉ hiện khi nhấn nút 🔒).   Mọi thí nghiệm đều có thể chạy trực tiếp trên trình duyệt.

- **Xem ngay:** https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html

## Ngôn ngữ

Chuỗi này có sẵn bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html) |
<!-- /i18n:langtable -->

## Xem tòa nhà — Trụ sở P&E Global (3D)

Trang đầu của mỗi chương là trụ sở P&E Global ở Seoul của tập đoàn đa quốc gia giả định **P&E Global (Prior & Evidence Global)**. Mỗi chương là một phòng ban, và mỗi phòng ban là một tầng.

- **Mục lục (index):** Trang đầu là phần giải thích thống kê Bayes (xác suất tiên nghiệm × khả năng → xác suất hậu nghiệm, thí nghiệm tự sửa niềm tin, so sánh với thống kê tần suất, thẻ mục lục theo chương). Tòa nhà được liên kết qua ô **Tòa nhà** trong ảnh thu nhỏ ở phần mở đầu và thẻ ảnh "Tham quan tòa nhà".
- **Xem tòa nhà ([tower.html](tower.vi.html), sảnh):** Hiển thị toàn bộ tòa nhà ở dạng 3D. Nhấn tầng sẽ mở thẻ giới thiệu phòng ban; bảng chỉ dẫn từng tầng bên phải (như bảng thang máy) và giờ các chi nhánh (Seoul·London·New York·Singapore) giúp bạn lên tầng ngay.
- **Trang theo tầng:** Sau khi tầng đó sáng lên trong tòa nhà, nó được lấy ra ngoài và trở thành **mặt bằng tầng**. Mỗi phòng chính là một ô của tầng đó (quầy lễ tân = tóm tắt 3 dòng, phòng họp ①②③ = ô, phòng điều hành = bảng điều khiển, sảnh đối đầu, quầy tổng kết, phòng tài liệu). Người đi bộ di chuyển theo thứ tự quan sát, và nhấn vào phòng để đi xuống ô đó. Các nút thang máy ở dưới giúp chuyển sang tầng trên/dưới (trang trước/sau) và sảnh (mục lục).

| tầng | Phòng ban (chi nhánh hợp tác) | trang |
|---|---|---|
| R | Đài quan sát trên mái | Tóm tắt cuối kỳ và câu đố |
| 13F | Phòng chiến lược kinh doanh · Hội đồng quản trị (trụ sở Seoul) | 13 Dự án tổng hợp |
| 12F | Bộ phận vận hành cửa hàng toàn cầu (Dubai) | 12 Bayes phân cấp |
| 11F | Phòng AI truyền thông·thị giác (Paris) | 11 Thị giác máy tính |
| 10F | Trung tâm VOC toàn cầu (Tokyo) | 10 Xử lý ngôn ngữ tự nhiên |
| 9F | Phòng phân tích nhân quả trải nghiệm khách hàng (Toronto) | 09 Mạng Bayes |
| 8F | Chuỗi cung ứng·Lập kế hoạch chiến lược (Rotterdam) | 08 Monte Carlo |
| 7M | Sảnh kiểm tra giữa kỳ | Tóm tắt giữa kỳ và câu đố |
| 7F | Trung tâm hành trình khách hàng·CRM (Sydney) | 07 Chuỗi Markov |
| 6F | Bộ phận tín dụng·quản trị rủi ro (London) | 06 Rủi ro tài chính |
| 5F | Nhóm gợi ý cá nhân hóa (Singapore) | 05 Hệ thống gợi ý |
| 4F | Bộ phận tăng trưởng marketing (San Francisco) | 04 Kiểm định A/B |
| 3F | Trung tâm tin cậy·bảo mật (Dublin) | 03 Tư duy Bayes |
| 2F | Phòng chiến lược đầu tư (New York) | 02 Xác suất |
| 1F | Trung tâm nghiên cứu thị trường toàn cầu (Seoul · New York) | 01 Thống kê |
| L | Sảnh · Quầy lễ tân | Xem tòa nhà (tower.html) · Mục lục |

Phần 3D được vẽ bằng three.js (CDN jsdelivr). Nếu không tải được, bạn vẫn có thể di chuyển bằng bảng chỉ dẫn bên phải. Cấu hình công ty và chi nhánh chỉ là thiết lập minh họa.

## Cấu trúc (15 trang + mục lục)

| trang | Tiêu đề | Tự tay thử | Đối đầu |
|---|---|---|---|
| [index](index.vi.html) | Mục lục · **Thống kê Bayes là gì?** (tiên nghiệm·khả năng·hậu nghiệm, thí nghiệm sửa niềm tin, so sánh với thống kê tần suất) · Khảm bìa (15 trang + tòa nhà) · Thẻ mục lục theo từng buổi · **Ảnh thu nhỏ xem tòa nhà → [tower.html](tower.vi.html)** · Tập hợp điểm chính một dòng (39) · Bảng điều khiển tổng hợp · Sơ đồ khái niệm | — | — |
| [01](01_what_is_statistics.vi.html) | Thống kê học là gì? — Câu chuyện dữ liệu hằng ngày | Độ lệch chuẩn và hệ số biến thiên của tỷ lệ đánh bóng, 100 lần thăm dò ý kiến, số người mua bảo hiểm | 1.000 người ngẫu nhiên so với 20.000 người tự nguyện |
| [02](02_probability.vi.html) | Xác suất là gì? — Từ tung đồng xu đến đầu tư chứng khoán | Xác suất có điều kiện với bộ bài, hệ số tương quan và danh mục đầu tư, tung đồng xu 1.000 lần | Ngụy biện của con bạc |
| [03](03_bayesian_thinking.vi.html) | Tư duy Bayes — Trí tuệ của sự cập nhật | Lưới điểm 10.000 người, Naive Bayes cho thư rác, chuỗi bằng chứng tin giả | Tỷ lệ cơ sở |
| [04](04_ab_test.vi.html) | Phân tích dữ liệu khách hàng — Làm chủ kiểm định A/B | Phễu mua hàng, trung bình Bayes, phân phối Beta P(B>A) | Quyết định ngày đầu vs mẫu đủ lớn |
| [05](05_recommender.vi.html) | Bí mật của hệ thống gợi ý — Khoa học cá nhân hóa | Luật kết hợp, lượt nhấp vs thời gian xem, lọc cộng tác bằng cosine | Theo độ phổ biến vs lọc cộng tác |
| [06](06_financial_risk.vi.html) | Phân tích rủi ro tài chính — cách xử lý bất định | Tỷ số khả năng khoản vay, tin tức giả định, danh mục | Phân tán vs tập trung (có điều kiện) |
| [07](07_markov_chain.vi.html) | Chuỗi Markov — dự đoán biến đổi trạng thái | Phân phối chuẩn dừng, PageRank, giá trị vòng đời khách hàng | Doanh thu hiện tại vs tỷ lệ giữ chân |
| [07m](07m_midterm_review.vi.html) | **Tóm tắt giữa kỳ và câu đố** (buổi 1–7) | 32 câu hỏi trong giáo trình, 7 bài tính nghiệp vụ, điểm theo từng buổi | — |
| [08](08_monte_carlo.vi.html) | Mô phỏng Monte Carlo — Lời giải cho bài toán phức tạp | Giá trị P10·P50·P90, chuỗi cung ứng, π, MCMC | 100 lần so với 10.000 lần |
| [09](09_bayesian_network.vi.html) | Mạng Bayes — tìm quan hệ nhân quả | Phễu email, PPV chẩn đoán, lưới yếu tố hài lòng | Yếu tố gây nhiễu |
| [10](10_nlp_bayes.vi.html) | Xử lý ngôn ngữ tự nhiên — Phân tích Bayes cho dữ liệu văn bản | Cảm xúc đánh giá, khoảng tín dụng tỷ lệ dư luận, phán định chủ đề | Quy tắc một từ vs Naive Bayes |
| [11](11_bayesian_vision.vi.html) | Hình ảnh & truyền thông — Thị giác máy tính Bayes | Hậu xác suất hashtag, ma trận 2×2 X-ray, MC dropout | Dự đoán một lần vs xem độ dao động |
| [12](12_hierarchical_bayes.vi.html) | Phân tích dữ liệu doanh nghiệp — Mô hình Bayes phân cấp | Poisson, co lại theo cửa hàng·khu vực, hiệu chỉnh người đánh giá | Riêng lẻ vs phân cấp |
| [13](13_capstone.vi.html) | Dự án tổng hợp — Khoa học dữ liệu thực chiến | Phân khúc Dirichlet, A/B ứng dụng, kịch bản | Áp dụng ngay vs theo từng bước (có điều kiện) |
| [13f](13f_final_review.vi.html) | **Tóm tắt cuối kỳ và câu đố** (buổi 8–13) | 30 câu hỏi trong giáo trình, 6 bài tính nghiệp vụ, điểm theo từng buổi | — |

Kết quả đối đầu là Ruồi giấm thắng 7 · AbaBot thắng 4 · có điều kiện 2, được phân chia để không gây hiểu lầm rằng "cứ nghi ngờ là thắng".

## Cấu trúc của trang mỗi buổi (cho người không chuyên)

**Tòa nhà trụ sở 3D (đường đi tham quan theo mặt bằng tầng này)** → Bìa → Phần mở đầu → **Gửi người mới — trang này trong 3 dòng** (hướng dẫn đọc · mở rộng toàn bộ nội dung gấp) → Nhân vật → Vì sao chủ đề này → Bức tranh lớn → Ô ①②③ → **Bảng điều khiển nhìn nhanh** → Đối đầu → Tổng kết → Kết → Chỉ mục tri thức → Gói bản thể học·thư mục → Chân trang.

Mỗi ô (bản cập nhật 2026-11-11 cho người mới đọc): **Một điều cần mang đi từ ô này** (điểm chính một dòng) · **Vì sao dùng phương pháp này** (tình huống → hạn chế của phương pháp trước → lời giải → nói dễ hiểu) · **Trợ lý Haru hỏi thay bạn về công thức toán** (đơn nguyên toán phổ thông → bảng các mảnh công thức → thử một lần bằng số) · Trong đời thường | Theo thống kê · hội thoại trong ô · bảng thí nghiệm · lời giải và giới hạn của ô · (chỉ ô có mã) mã Python gấp lại · 2 câu hỏi kiểm tra.

**Bảng điều khiển động:** Mỗi trang buổi 1–13 có một bảng điều khiển tập hợp mô hình cốt lõi của buổi đó trên một màn hình (thanh trượt · ▶ phát · 4 thẻ số · 2 hình vẽ · diễn giải). Trong bảng điều khiển tổng hợp ở mục lục, bạn có thể chuyển qua 13 buổi bằng các nút. Toàn bộ nền màn hình là màu trắng.

Mỗi trang là một tệp và mở được mà không cần tệp ngoài (chỉ phông chữ từ Google Fonts). Bạn cũng có thể tải về và nhấp đúp để mở.

## Dữ liệu và độ chính xác

- Dữ liệu của mọi thí nghiệm·đối đầu là **mô hình minh họa đã cố định hạt giống** và không phải dữ liệu thật. Mỗi hình có con dấu "Giá trị ví dụ" và "Mô hình minh họa".
- Trong các con số về doanh nghiệp·nền tảng mà giáo trình trích dẫn, những số không xác minh được nguồn thì không được dùng, hoặc được đánh dấu "trích từ giáo trình".
- Các buổi tài chính (2·6·8) và trang tóm tắt **chỉ mang tính giáo dục và không phải tư vấn đầu tư.**
- Mọi con số đều đã được tính lại, và những chỗ khác với dữ liệu gốc được ghi ở chân trang mỗi trang với nội dung **"Chỗ dùng khác dữ liệu gốc"**, dạng "A trong dữ liệu gốc được đổi thành B trên trang này". Các mục chính:

| Buổi | Dữ liệu gốc | Trong loạt này |
|---|---|---|
| 1·10 | Câu chữ mục tiêu·nội dung học thuộc khóa/buổi khác | Đổi theo nội dung bài |
| 3 | Xác suất thư rác hai từ 94.8% | 76.8% (tính theo Naive Bayes) |
| 4 | P(B>A) 98.7% | 99.1% (tính lại theo phân phối Beta), "khoảng tin cậy" → "khoảng tín dụng" |
| 6 | Xác suất vỡ nợ khoản vay 1.8%, duyệt | 2.5%, vượt chuẩn → thẩm định thêm |
| 6 | ρ = −0.5 rủi ro hai tài sản "khoảng 10%" | 7.5% |
| 7 | Phân phối chuẩn thời tiết 45·35·20% | Mỗi loại 1/3 (ma trận xác suất kép) |
| 7 | CLV 183.000 won | 141.900 won (tính lại làm rõ bảng chuyển trạng thái) |
| 8 | Doanh thu năm trung bình $1.6M | $1.83M |
| 9 | PPV (tỷ lệ mắc 10%) 68.7% | 67.9% |
| 11 | "Khoảng tin cậy 95% = xác suất 95% chứa giá trị thật" | Phân biệt khoảng tin cậy tần suất và khoảng tín dụng Bayes |
| 5·6·7 | Bài giải trùng với câu hỏi của buổi khác | Câu hỏi mới lấy từ nội dung buổi |

## Tệp

```
index.html                      목차
01_…html ~ 13_…html             회차 해설 (한 파일, 그림·데이터·코드 포함)
07m_midterm_review.html         중간 요약정리 및 퀴즈
13f_final_review.html           기말 요약정리 및 퀴즈
KG_00_registry.json             시리즈 지식 그래프 등록부 (개념 ID · 한영 이름)
assets/og_series.jpg            시리즈 공유 미리보기(목차 표지 1200×630)
assets/og/cover_*.jpg           페이지별 공유 미리보기 16장
docs/IMG_PROMPTS_all.md         그림 지시문 전체 70장 (시리즈 대표 표지 · 개별 표지 16 · 칸 그림 39 · 대결 그림 13, Genspark용)
docs/COVER_PROMPTS_series.md    표지 16장만 따로 모은 지시문
docs/IMG_00_index.md            이미지 제작 명세서와 매니페스트
src/                            페이지 데이터(pages/*.py)와 빌드 도구(build/, 대시보드는 build/dash.js)
src/build/tower.py·tower.js·tower.css  3D 본사 타워 첫 화면(층·부서·방 데이터와 그리기)
src/build/add_tower.py          빌드된 회차 HTML에 타워 블록만 넣거나 갈아 끼우기
src/build/home.py               목차 첫 화면(베이지안 해설·목차 카드·건물 썸네일)과 tower.html
```

## Dựng lại

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# fruitfly-lab-expressions 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 16쪽 생성
python3 src/build/add_tower.py        # (선택) 이미 빌드된 회차 HTML의 3D 타워 블록만 갈아 끼우기
python3 src/build/patch_home.py       # (선택) 이미 빌드된 index.html 첫 화면 고치기 + tower.html 만들기
python3 src/build/make_docs.py        # docs/ 생성 (src 기준 경로에 맞게 조정)
node src/build/check.js out/*.html    # 390·1280px 가로 넘침·콘솔 오류 점검 (Playwright)
```

## Nguồn

- Ahn Sangsun (2025). Bản thảo bài giảng Thống kê Bayes cho nhà khoa học dữ liệu, buổi 1–13 v2.1. Nguồn chính của mỗi trang.
- 各回の背景文献（Bayes 1763、Metropolis 1953、Page・Brin 1999、Blei 2003、Gal・Ghahramani 2016など）は、各ページの束にCSL-JSON・BibTeX・RISとして入っており、書誌の詳細は「要確認」と表示しています。

---

Tác giả · Ahn Sangsun ([www.ahnboat.xyz](https://www.ahnboat.xyz)) · Giám đốc điều hành M-Robo

Tên, thiết lập và bản quyền hình vẽ của các nhân vật (Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot) thuộc về Ahn Sangsun (cá nhân) và không được dùng khi chưa có phép. Hình vẽ: Bộ nhân vật 1.3 (fruitfly-lab-expressions @ 5269662), thực tập sinh Sia·Moa và khán giả X1~X3 (@ 86d04ac).

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Maʼlumot olimlari uchun Bayes statistikasi — tadqiqot sharhi

![Doktor, Yordamchi (Haru), Meva pashshasi tadqiqotchisi va AbaBot yorugʻ laboratoriyada tushuncha xaritasini koʻrsatmoqda — seriya muqovasi](assets/og_series.jpg)

> Oldindan ishonchdan boshlab, har bir yangi dalil kelganda uni qanday o'zgartirishni raqamlar bilan o'rganish mumkinmi?

«Maʼlumot fanchilari uchun Bayes statistikasi» ma'ruza matnining 1–13-darslarini **noxassislar uchun laboratoriya sharhi sahifalari** shaklida qayta yaratilgan seriya. Doktor, Yordamchi (Haru), Meva pashshasi tadqiqotchisi va AbaBot olib boradi; bellashuvlarda stajyor Sia va Moa hakam, hali oshkor etilmagan X1, X2, X3 esa tomoshabin boʻlib oʻtiradi (har bir sahifadagi «Laboratoriya aʼzolari» boʻlimida toʻqqiz aʼzo koʻrsatilgan, X1–X3 esa 🔒 tugmasini bosgandan keyin koʻrinadi). Barcha tajribalarni brauzerda oʻzingiz ishga tushirishingiz mumkin.

- **Bevosita koʻrish:** https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html

## Til

Bu seriyani koʻrib chiqish mumkin: asl koreys tilida va 6 ta chet tilida.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katakchasidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi kirganda, brauzer tili qoʻllab-quvvatlangan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tilli fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html) |
<!-- /i18n:langtable -->

## Binoni koʻrish — P&E global bosh ofis minorasi (3D)

Darslar sahifasining birinchi ekrani uydirma koʻp millatli kompaniya **P&E global (Prior & Evidence Global)** Seul bosh ofis minorasidir. Bir dars — bir boʻlim, bir boʻlim — bir qavat.

- **Mundarija (index):** birinchi ekran Bayes statistikasi sharhidir (apriori ehtimollik × oʻxshashlik → aposteriori ehtimollik, oʻzingiz sinab koʻradigan ishonchni yangilash tajribasi, chastotachilik bilan solishtirish, darslar boʻyicha kartalar). Bino bosh sahifadagi mozaikaning «Bino» katagi va «Bino boʻylab sayr» kartasi orqali ochiladi.
- **Binoni koʻrish ([tower.html](tower.uz.html), lobbi):** butun binoni 3D da koʻrsatadi. Qavatni bosganda boʻlim izoh kartasi ochiladi, oʻng tomondagi **qavat koʻrsatkichi** (lift taxtasi) va jahon filiallari vaqti (Seul, London, Nyu-York, Singapur) orqali bevosita yuqoriga chiqish mumkin.
- **Qavat sahifasi:** Binoda bu qavat yoritilgach, tashqariga olinib **qavat rejasi**ga aylanadi. Xona shu sahifaning boʻlimi boʻladi (axborot stoli=3 qatorli xulosa, yigʻilish xonalari ①②③=boʻlimlar, vaziyat xonasi=boshqaruv paneli, bellashuv zali, tartiblash stoli, arxiv). Yurgan odam koʻrib chiqqan tartibda harakat qiladi, xonani bossangiz oʻsha boʻlimga tushasiz. Pastdagi lift tugmalari bilan yuqori va pastki qavatlar (oldingi va keyingi boʻlimlar) hamda lobbiga (mundarijaga) oʻtasiz.

| qavat | boʻlim (hamkor filial) | sahifa |
|---|---|---|
| R | tomdagi kuzatuv maydoni | Yakuniy xulosa va test |
| 13F | Strategiya boshqarmasi · Direktorlar kengashi (Seul bosh ofisi) | 13 Yakuniy loyiha |
| 12F | Global doʻkon boshqaruvi boshqarmasi (Dubay) | 12 Ierarxik Bayes |
| 11F | Media va koʻrish AI laboratoriyasi (Parij) | 11 Kompyuter koʻrishi |
| 10F | Global VOC markazi (Tokio) | 10 Tabiiy tilni qayta ishlash |
| 9F | Mijoz tajribasi sabab-oqibat tahlili boʻlimi (Toronto) | 09 Bayes tarmogʻi |
| 8F | Taʼminot zanjiri va strategik rejalashtirish boʻlimi (Rotterdam) | 08 Monte-Karlo |
| 7M | Oraliq tekshiruv lounji | Oraliq xulosa va test |
| 7F | Mijoz safari va CRM markazi (Sidney) | 07 Markov zanjiri |
| 6F | Kredit va risk boshqaruvi boshqarmasi (London) | 06 Moliyaviy risk |
| 5F | Shaxsiylashtirilgan tavsiya jamoasi (Singapur) | 05 Tavsiya tizimlari |
| 4F | Oʻsish marketingi boshqarmasi (San-Fransisko) | 04 A/B test |
| 3F | Ishonch va xavfsizlik markazi (Dublin) | 03 Bayes tafakkuri |
| 2F | Investitsiya strategiyasi boʻlimi (Nyu-York) | 02 Ehtimollik |
| 1F | Global bozor tadqiqoti markazi (Seul · Nyu-York) | 01 Statistika |
| L | Lobbi · axborot stoli | Binoni koʻrish (tower.html) · mundarija |

3D three.js (jsdelivr CDN) bilan chiziladi. Yuklanmasa ham oʻng tomondagi yoʻriqnoma orqali oddiygina harakatlanishingiz mumkin. Kompaniya va filial sozlamalari tushuntirish uchun oʻylab topilgan.

## Tuzilishi (15 sahifa + mundarija)

| sahifa | Sarlavha | Oʻzingiz qiling | Bellashuv |
|---|---|---|---|
| [index](index.uz.html) | Mundarija · **Bayes statistikasi nima?** (oldingi, ehtimollik, keyingi; ishonchni oʻzgartirish tajribasi; chastotachilik bilan solishtirish) · muqova mozaikasi (15 sahifa + bino) · har bir qavatning mundarija kartochkasi · **binoni koʻrish miniatyurasi → [tower.html](tower.uz.html)** · bir qatorli asosiy fikrlar toʻplami (39) · umumiy boshqaruv paneli · tushunchalar oqimi | — | — |
| [01](01_what_is_statistics.uz.html) | Statistika nima? — kundalik hayotdagi ma’lumotlar haqida hikoya | Zarbalar oʻrtacha oʻzgaruvchanligi va variatsiya koeffitsienti, 100 marta saylov soʻrovi, sugʻurta mijozlari soni | Tasodifiy 1 000 kishi va ixtiyoriy 20 000 kishi |
| [02](02_probability.uz.html) | Ehtimollik nima? — tanga tashlashdan aktsiya investitsiyasigacha | Karta shartli ehtimoli, korrelyatsiya va portfel, tanga 1 000 marta | Qimorbozning xatosi |
| [03](03_bayesian_thinking.uz.html) | Bayes tafakkuri — yangilanuvchi donolik | 10 000 kishilik nuqta toʻri, spam naiv Bayes, soxta xabar dalil zanjiri | Asosiy stavka |
| [04](04_ab_test.uz.html) | Mijoz ma'lumotlarini tahlil qilish — A/B testni o'zlashtirish | Xarid voronkasi, Bayes oʻrtachasi, Beta taqsimoti P(B>A) | Birinchi kunlik qaror va yetarli namuna |
| [05](05_recommender.uz.html) | Tavsiya tizimining siri — shaxsiylashtirish fani | Assotsiatsiya qoidalari, bosish va koʻrish vaqti, kosinus hamkorlikdagi filtrlash | Mashhurlik boʻyicha va hamkorlikdagi filtrlash |
| [06](06_financial_risk.uz.html) | Moliyaviy xavf tahlili — noaniqlik bilan ishlash | Kredit olish nisbati, soxta yangiliklar, portfel | Diversifikatsiya va konsentratsiya (shartli) |
| [07](07_markov_chain.uz.html) | Markov zanjiri — holat oʻzgarishini bashorat qilish | Normal taqsimot, PageRank, mijozning umr boʻyi qiymati | Hozirgi savdo va saqlanish darajasi |
| [07m](07m_midterm_review.uz.html) | **Oraliq xulosa va test** (1–7 boʻlim) | Darslikda 32 ta savol, 7 ta amaliy hisob masalasi, boʻlimlar boʻyicha ball | — |
| [08](08_monte_carlo.uz.html) | Monte-Karlo simulyatsiyasi — murakkab muammolar yechimi | Qiymat P10·P50·P90, taʼminot zanjiri, π, MCMC | 100 marta va 10 000 marta |
| [09](09_bayesian_network.uz.html) | Bayes tarmogʻi — sabab-oqibatni topish | Elektron pochta voronkasi, tashxis PPV, qanoatlanish omillari toʻri | Chalgʻituvchi omillar |
| [10](10_nlp_bayes.uz.html) | Tabiiy tilni qayta ishlash — matn maʼlumotlarining Bayes tahlili | Sharhlar hissiyoti, fikr ulushi ishonch oraligʻi, mavzuni aniqlash | Bitta soʻz qoidasi va naiv Bayes |
| [11](11_bayesian_vision.uz.html) | Tasvir va media — Bayes kompyuter koʻrishi | Xeshteg keyingi ehtimoli, X-ray 2×2, MC dropout | Bir marta bashorat va tebranishni koʻrish |
| [12](12_hierarchical_bayes.uz.html) | Korporativ maʼlumotlar tahlili — ierarxik Bayes modeli | Puasson, doʻkon va hudud siljishi, baholovchini tuzatish | Alohida va ierarxik |
| [13](13_capstone.uz.html) | Yakuniy loyiha — amaliy data science | Dirixle segmentatsiyasi, ilova A/B, stsenariylar | Darhol qoʻllash va bosqichma-bosqich (shartli) |
| [13f](13f_final_review.uz.html) | **Yakuniy xulosa va test** (8–13 boʻlim) | Darslikda 30 ta savol, 6 ta amaliy hisob masalasi, boʻlimlar boʻyicha ball | — |

Bellashuv natijalari: Pashsha gʻolib 7 · AbaBot gʻolib 4 · shartli 2 — «faqat shubha qilsang yutasan» degan noto‘g‘ri tushuncha paydo boʻlmasligi uchun ajratilgan.

## Har bir boʻlim sahifasining tuzilishi (boshlovchilar uchun)

**3D bosh ofis binosi (bu qavat rejasi va koʻrish tartibi)** → muqova → kirish → **Birinchi marta kelganlarga — bu sahifa 3 qatorda**(oʻqish yoʻli · yashirin mazmunni ochish) → qahramonlar → nega bu mavzu → umumiy rasm → xonalar ①②③ → **bir qarashda boshqaruv paneli** → bellashuv → xulosa → xotima → bilimlar indeksi → ontologiya va bibliografiya toʻplami → pastki qism.

Har bir xonada (2026-11-11, boshlovchilar uchun qayta koʻrib chiqilgan): **bu xonadan olinadigan bitta narsa** (bir qatorli asosiy fikr) · **nega shu usul kerak** (muammo → oldingi usulning chegarasi → yechim → oddiy tilda) · **matematik formulalardan qoʻrqadigan yordamchi oʻrniga soʻraydi** (maktab matematikasi mavzusi → formula boʻlaklari jadvali → sonlarda bir marta hisoblash) · kundalik hayotda | statistikada · xona suhbati · tajriba paneli · yechim va bu xonaning chegaralari · (faqat kodli xonalarda) yigʻilgan Python kodi · tekshiruv testi, 2 savol.

**Dinamik boshqaruv paneli:** 1–13 boʻlim sahifalarining har birida oʻsha boʻlimning asosiy modeli bir ekranda jamlangan boshqaruv paneli bor (slayderlar · ▶ ijro · 4 ta raqamli karta · 2 ta rasm · izoh). Mundarijadagi umumiy boshqaruv panelida boʻlim tugmalari bilan 13 tasini almashtirib koʻrish mumkin. Ekranlar hammasi oq fonda.

Har bir sahifa bitta fayl boʻlib, tashqi fayllarsiz ochiladi (faqat shriftlar Google Fonts). Yuklab olib ikki marta bosish ham mumkin.

## Maʼlumotlar va aniqlik

- Barcha tajriba va bellashuvlarning maʼlumotlari **urugʻi qat’iy belgilangan tushuntirish modellari** boʻlib, haqiqiy maʼlumot emas. Har bir rasmda «Misol qiymatlar», «Tushuntirish modeli» belgisi bor.
- Darslikda keltirilgan kompaniya va platforma koʻrsatkichlaridan manbasi tekshirilmagani yozilmagan yoki «darslik keltirgan» deb belgilangan.
- Moliyaviy boʻlimlar (2·6·8) va xulosa sahifalari **faqat taʼlim maqsadida, investitsiya maslahati emas.**
- Barcha raqamlar qayta hisoblangan; asl maʼlumotdan farq qiladigan joylar har bir sahifa pastidagi **«Asl maʼlumotdan farqli joylar»**da «asl maʼlumotdagi A bu sahifada B bilan almashtiriladi» shaklida yozilgan. Asosiy bandlar:

| Boʻlim | Asl maʼlumot | Bu seriyada |
|---|---|---|
| 1·10 | Oʻquv maqsadi/mazmuni boshqa kurs/boʻlim matni boʻlgan joyda | Asosiy matn mazmuniga almashtirildi |
| 3 | Ikki soʻzli spam ehtimoli 94.8% | 76.8% (naiv Bayes hisobi) |
| 4 | P(B>A) 98.7% | 99.1% (Beta taqsimoti qayta hisoblandi), «ishonch oraligʻi» → «ishonch oraligʻi (kredit)» |
| 6 | Kredit qarzdorlik ehtimoli 1.8%, tasdiqlandi | 2.5%, chegaradan oshdi → qoʻshimcha tekshiruv |
| 6 | ρ = −0.5 ikki aktiv xavfi «taxminan 10%» | 7.5% |
| 7 | Ob-havo normal taqsimoti 45·35·20% | Har biri 1/3 (ikki tomonlama ehtimollik matritsasi) |
| 7 | CLV 183 000 won | 141 900 won (o‘tish jadvali ochilib qayta hisoblangan) |
| 8 | Yillik savdo oʻrtacha $1.6M | $1.83M |
| 9 | PPV (kasallik tarqalishi 10%) 68.7% | 67.9% |
| 11 | «95% ishonch oraligʻi = haqiqiy qiymat boʻlish ehtimoli 95%» | Chastotachilik ishonch oraligʻi va Bayes ishonch oraligʻi farqlandi |
| 5·6·7 | Masala yechimi boshqa boʻlim savollari bilan bir xil | Boʻlim matni asosida yangi savollar |

## Fayllar

```
index.html                      목차
01_…html ~ 13_…html             회차 해설 (한 파일, 그림·데이터·코드 포함)
07m_midterm_review.html         중간 요약정리 및 퀴즈
13f_final_review.html           기말 요약정리 및 퀴즈
KG_00_registry.json             시리즈 지식 그래프 등록부 (개념 ID · 한영 이름)
assets/og_series.jpg            시리즈 공유 미리보기(목차 표지 1200×630)
assets/og/cover_*.jpg           페이지별 공유 미리보기 16장
docs/IMG_PROMPTS_all.md         그림 지시문 전체 70장 (시리즈 대표 표지 · 개별 표지 16 · 칸 그림 39 · 대결 그림 13, Genspark용)
docs/COVER_PROMPTS_series.md    표지 16장만 따로 모은 지시문
docs/IMG_00_index.md            이미지 제작 명세서와 매니페스트
src/                            페이지 데이터(pages/*.py)와 빌드 도구(build/, 대시보드는 build/dash.js)
src/build/tower.py·tower.js·tower.css  3D 본사 타워 첫 화면(층·부서·방 데이터와 그리기)
src/build/add_tower.py          빌드된 회차 HTML에 타워 블록만 넣거나 갈아 끼우기
src/build/home.py               목차 첫 화면(베이지안 해설·목차 카드·건물 썸네일)과 tower.html
```

## Qayta qurish

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# fruitfly-lab-expressions 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 16쪽 생성
python3 src/build/add_tower.py        # (선택) 이미 빌드된 회차 HTML의 3D 타워 블록만 갈아 끼우기
python3 src/build/patch_home.py       # (선택) 이미 빌드된 index.html 첫 화면 고치기 + tower.html 만들기
python3 src/build/make_docs.py        # docs/ 생성 (src 기준 경로에 맞게 조정)
node src/build/check.js out/*.html    # 390·1280px 가로 넘침·콘솔 오류 점검 (Playwright)
```

## Manba

- Ahn Sangsun (2025). Maʼlumotlar olimi uchun Bayes statistikasi, 1–13 boʻlim ma’ruza matni v2.1. Har bir sahifaning asosiy manbasi.
- Har bir mashg'ulotning fon adabiyoti (Bayes 1763, Metropolis 1953, Page·Brin 1999, Blei 2003, Gal·Ghahramani 2016 va boshqalar) har bir sahifa to'plamida CSL-JSON, BibTeX va RIS formatida berilgan; bibliografik tafsilotlar "tekshirish kerak" deb belgilangan.

---

Muallif · Ahn Sangsun ([www.ahnboat.xyz](https://www.ahnboat.xyz)) · M-Robo kompaniyasi rahbari

Qahramonlarning (Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot) ismlari, sozlamalari va rasmlarining mualliflik huquqi Ahn Sangsunga (shaxsan) tegishli va ruxsatsiz foydalanib boʻlmaydi. Rasmlar: qahramonlar toʻplami 1.3 (fruitfly-lab-expressions @ 5269662), stajyor Sia va Moa hamda tomoshabinlar X1–X3 (@ 86d04ac).

---

<a id="en"></a>

# Bayesian Statistics for Data Scientists — Lab Commentary

![Series cover: Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot in a bright lab pointing at a concept map](assets/og_series.jpg)

> Can we learn to start from a prior belief and revise it, using numbers, each time new evidence arrives?

This series remakes the lecture manuscripts "Bayesian Statistics for Data Scientists," Sessions 1–13, as **lab guide pages for non-specialist readers**. The Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot guide you; in the showdowns, interns Sia and Moa act as judges, and the not-yet-revealed members X1, X2, and X3 sit in the gallery (all pages' "lab members" introductions feature nine members, and X1–X3 appear only when you press the 🔒 button). Every experiment can be run directly in your browser.

- **Open now:** https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html

## Languages

This series is available in the Korean original and six foreign-language editions.

- How to choose: Pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Automatic switching: On your first visit to a Korean page, if your browser language is supported, you are moved to that language edition. If you enter through a translated address, it opens as is.
- Append `?lang=en` to the end of the address to open directly in that language.
- Language edition files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open now |
|---|---|---|
| 한국어 | `index.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.html) |
| English | `index.en.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html) |
| 中文 | `index.zh.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html) |
| 日本語 | `index.ja.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html) |
| Русский | `index.ru.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html) |
<!-- /i18n:langtable -->

## Building view — P&E Global headquarters tower (3D)

The first screen of each session page is the Seoul headquarters tower of the fictional multinational **P&E Global (Prior & Evidence Global)**. One session is one department, and one department is one floor.

- **Contents (index):** The first screen is the Bayesian statistics guide (prior × likelihood → posterior, a hands-on belief-revision experiment, comparison with frequentism, and session index cards). The building is linked from the **Building** tile in the header thumbnail mosaic and the "Tour the building" thumbnail card.
- **Building view ([tower.html](tower.en.html), lobby):** Shows the whole building in 3D. Tap a floor to open its department guide card, and use the **floor directory** on the right (like an elevator panel) and the overseas office times (Seoul, London, New York, Singapore) to go straight to any floor.
- **Round page:** Once that floor lights up in the building, it's pulled out as a **floor plan**. Each room is a section of that round (the info desk = 3-line summary, meeting rooms ①②③ = sections, the situation room = dashboard, the showdown hall, the wrap-up desk, the archive). You move in the order a visitor would look around, and tapping a room takes you down into that section. The elevator buttons at the bottom move you up or down a floor (the previous and next rounds) or back to the lobby (the table of contents).

| Floor | Department (partner branch) | Page |
|---|---|---|
| R | Rooftop observatory | Final review summary and quiz |
| 13F | Strategy office & Board (Seoul HQ) | 13 Capstone project |
| 12F | Global store operations (Dubai) | 12 Hierarchical Bayes |
| 11F | Media & vision AI lab (Paris) | 11 Computer vision |
| 10F | Global VOC center (Tokyo) | 10 Natural language processing |
| 9F | Customer experience causal analysis (Toronto) | 09 Bayesian networks |
| 8F | Supply chain & strategy planning (Rotterdam) | 08 Monte Carlo |
| 7M | Midterm check lounge | Midterm summary and quiz |
| 7F | Customer journey & CRM center (Sydney) | 07 Markov chains |
| 6F | Credit & risk management (London) | 06 Financial risk |
| 5F | Personalized recommendation team (Singapore) | 05 Recommender systems |
| 4F | Growth marketing (San Francisco) | 04 A/B testing |
| 3F | Trust & security center (Dublin) | 03 Bayesian thinking |
| 2F | Investment strategy office (New York) | 02 Probability |
| 1F | Global market research center (Seoul · New York) | 01 Statistics |
| L | Lobby · info desk | Building view (tower.html) · table of contents |

The 3D view is drawn with three.js (jsdelivr CDN). If it fails to load, you can still navigate using the sign on the right. The company and branch settings are fictional examples for explanation.

## Structure (15 pages + table of contents)

| Page | Title | Try it yourself | Showdown |
|---|---|---|---|
| [index](index.en.html) | Table of contents · **What is Bayesian statistics?** (prior, likelihood, posterior; belief-updating experiment; comparison with frequentism) · cover mosaic (15 pages + building) · per-round contents cards · **building walkthrough thumbnail → [tower.html](tower.en.html)** · one-line key takeaways (39) · overall dashboard · concept flow | — | — |
| [01](01_what_is_statistics.en.html) | What is statistics? A story about data in everyday life | Standard deviation and coefficient of variation of batting averages, 100 opinion polls, number of insurance customers | Random 1,000 people vs 20,000 volunteers |
| [02](02_probability.en.html) | What is probability? From coin tossing to stock investing | Conditional probability with cards, correlation and portfolios, 1,000 coin flips | Gambler's fallacy |
| [03](03_bayesian_thinking.en.html) | The Bayesian way of thinking — the wisdom of updating | A 10,000-point grid, Naive Bayes for spam, a chain of evidence for fake news | Base rate |
| [04](04_ab_test.en.html) | Customer data analysis — mastering A/B testing | Purchase funnel, Bayesian averages, Beta distribution P(B>A) | Deciding on day one vs enough sample |
| [05](05_recommender.en.html) | The secret of recommender systems — the science of personalization | Association rules, clicks vs watch time, cosine collaborative filtering | Popularity ranking vs collaborative filtering |
| [06](06_financial_risk.en.html) | Financial risk analysis — how to handle uncertainty | Likelihood ratio for loans, hypothetical news, portfolios | Diversification vs concentration (conditional) |
| [07](07_markov_chain.en.html) | Markov chains: predicting state changes | Stationary distribution, PageRank, customer lifetime value | Current sales vs retention rate |
| [07m](07m_midterm_review.en.html) | **Midterm summary and quiz** (rounds 1 to 7) | 32 textbook questions, 7 practical calculation problems, scores per round | — |
| [08](08_monte_carlo.en.html) | Monte Carlo simulation — a solution for complex problems | Value P10, P50, P90, supply chain, π, MCMC | 100 times vs 10,000 times |
| [09](09_bayesian_network.en.html) | Bayesian networks — finding causal relationships | Email funnel, diagnostic PPV, a web of satisfaction factors | Confounding factor |
| [10](10_nlp_bayes.en.html) | Natural language processing — Bayesian analysis of text data | Review sentiment, credible intervals for opinion shares, topic judgment | Single-word rules vs Naive Bayes |
| [11](11_bayesian_vision.en.html) | Images & media: Bayesian computer vision | Posterior probability of hashtags, X-ray 2×2, MC dropout | One prediction vs watching the fluctuation |
| [12](12_hierarchical_bayes.en.html) | Corporate data analysis — hierarchical Bayesian models | Poisson, shrinkage across stores and regions, rater calibration | Separately vs hierarchically |
| [13](13_capstone.en.html) | Capstone project — practical data science | Dirichlet segmentation, app A/B, scenarios | Apply right away vs step by step (conditional) |
| [13f](13f_final_review.en.html) | **Final summary and quiz** (rounds 8 to 13) | 30 textbook questions, 6 practical calculation problems, scores per round | — |

The showdown results are split into Fruit Fly wins 7 · AbaBot wins 4 · conditional 2, so no one walks away thinking "just doubting always wins."

## Structure of each round page (for non-specialists)

**3D headquarters tower (this floor plan and the walkthrough order)** → cover → hero → **For first-time visitors: this page in 3 lines** (reading guide · expand all folded content) → characters → why this topic → the big picture → sections ①②③ → **dashboard at a glance** → showdown → wrap-up → outro → knowledge index → ontology & bibliography package → footer.

For each section (beginner-reader revision of 2026-11-11): **one thing to take from this section** (one-line takeaway) · **why this method** (the problem → the limits of the previous method → the solution → in plain words) · **the Assistant asks on behalf of anyone who struggles with math formulas** (school math unit → table of formula pieces → try it once with numbers) · everyday analogy | in statistics · section dialogue · experiment panel · worked solution and this section's limits · (only for sections with code) folded Python code · two check questions.

**Dynamic dashboards:** each round page from 1 to 13 has a dashboard that gathers that round's core model on one screen (sliders · ▶ play · four number cards · two charts · interpretation). In the overall dashboard in the table of contents, you can switch among the 13 rounds with round buttons. All screens have a white background.

Each page is a single file that opens without any external files (only the fonts come from Google Fonts). You can also download it and double-click to open.

## Data and accuracy

- All experiment and showdown data are **explanatory models with fixed seeds** and are not real data. Every chart carries an "example values" or "explanatory model" stamp.
- For company and platform figures cited in the textbook whose sources I could not confirm, I either left them out or marked them "cited in textbook."
- The finance rounds (2, 6, 8) and the summary pages are **for education only and are not investment advice.**
- All figures were recalculated, and where they differ from the source, the footer of each page carries a **"where this differs from the source"** note stating "the source's A is changed to B on this page." Key items:

| Round | Source | This series |
|---|---|---|
| 1·10 | Learning objectives and content wording from other courses/rounds | Changed to match the body content |
| 3 | Two-word spam probability 94.8% | 76.8% (Naive Bayes calculation) |
| 4 | P(B>A) 98.7% | 99.1% (recalculated with Beta distribution), "confidence interval" → "credible interval" |
| 6 | Loan default probability 1.8%, approved | 2.5%, above threshold → additional review |
| 6 | ρ = −0.5, two-asset risk "about 10%" | 7.5% |
| 7 | Weather stationary distribution 45·35·20% | 1/3 each (doubly stochastic matrix) |
| 7 | CLV 183,000 won | 141,900 won (recalculated after revealing the transition table) |
| 8 | Average annual sales $1.6M | $1.83M |
| 9 | PPV (prevalence 10%) 68.7% | 67.9% |
| 11 | "95% confidence interval = 95% probability the true value is inside" | Distinguish frequentist confidence intervals from Bayesian credible intervals |
| 5·6·7 | Problem-solving matched questions from other rounds | New questions written from the round body |

## Files

```
index.html                      목차
01_…html ~ 13_…html             회차 해설 (한 파일, 그림·데이터·코드 포함)
07m_midterm_review.html         중간 요약정리 및 퀴즈
13f_final_review.html           기말 요약정리 및 퀴즈
KG_00_registry.json             시리즈 지식 그래프 등록부 (개념 ID · 한영 이름)
assets/og_series.jpg            시리즈 공유 미리보기(목차 표지 1200×630)
assets/og/cover_*.jpg           페이지별 공유 미리보기 16장
docs/IMG_PROMPTS_all.md         그림 지시문 전체 70장 (시리즈 대표 표지 · 개별 표지 16 · 칸 그림 39 · 대결 그림 13, Genspark용)
docs/COVER_PROMPTS_series.md    표지 16장만 따로 모은 지시문
docs/IMG_00_index.md            이미지 제작 명세서와 매니페스트
src/                            페이지 데이터(pages/*.py)와 빌드 도구(build/, 대시보드는 build/dash.js)
src/build/tower.py·tower.js·tower.css  3D 본사 타워 첫 화면(층·부서·방 데이터와 그리기)
src/build/add_tower.py          빌드된 회차 HTML에 타워 블록만 넣거나 갈아 끼우기
src/build/home.py               목차 첫 화면(베이지안 해설·목차 카드·건물 썸네일)과 tower.html
```

## Rebuild

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# fruitfly-lab-expressions 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 16쪽 생성
python3 src/build/add_tower.py        # (선택) 이미 빌드된 회차 HTML의 3D 타워 블록만 갈아 끼우기
python3 src/build/patch_home.py       # (선택) 이미 빌드된 index.html 첫 화면 고치기 + tower.html 만들기
python3 src/build/make_docs.py        # docs/ 생성 (src 기준 경로에 맞게 조정)
node src/build/check.js out/*.html    # 390·1280px 가로 넘침·콘솔 오류 점검 (Playwright)
```

## Sources

- Ahn Sangsun (2025). Lecture manuscript v2.1 for Bayesian Statistics for Data Scientists, Rounds 1 to 13. The main source for each page.
- Har bir mashg'ulotning fon adabiyoti (Bayes 1763, Metropolis 1953, Page·Brin 1999, Blei 2003, Gal·Ghahramani 2016 va boshqalar) har bir sahifa to'plamida CSL-JSON, BibTeX va RIS formatida berilgan; bibliografik tafsilotlar "tekshirish kerak" deb belgilangan.

---

Written by Ahn Sangsun ([www.ahnboat.xyz](https://www.ahnboat.xyz)) · CEO, M-Robo Inc.

The names, settings, and artwork of the characters (the Doctor · the Assistant (Haru) · the Fruit Fly Researcher · AbaBot) are copyrighted by Ahn Sangsun (individual) and may not be used without permission. Artwork: Character Pack 1.3 (fruitfly-lab-expressions @ 5269662), Intern Sia and Moa and audience members X1 to X3 (@ 86d04ac).

---

<a id="zh"></a>

# 数据科学家的贝叶斯统计学 — 研究室解说

![博士、助手（Haru）、果蝇研究员、算盘宝在明亮的实验室中指着概念图的系列封面](assets/og_series.jpg)

> 能否从初始信念出发，学会用数字来逐步修正——每当新证据到来？

这是将讲义原稿《面向数据科学家的贝叶斯统计学》第1~13讲重新制作成**面向非专业读者的实验室解说页面**的系列。由博士、助手（Haru）、果蝇研究员和算盘宝主持；在对决中，实习生西娅、茉雅担任裁判，尚未公开的成员 X1、X2、X3 坐在观众席（每页的“实验室成员”介绍中会出现这九位成员，X1~X3 需按 🔒 按钮才能看到）。所有实验都可以在浏览器中直接操作。

- **直接访问：** https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html

## 语言

本系列提供韩语原版和6种外语版本。

- 选择方法：在页面顶部菜单的🌐语言选择框，或右下角的🌐横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为支持的语言，则会切换到该语言版本。通过译文地址访问时则直接打开。
- 在地址末尾添加 `?lang=en` 等参数即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接访问 |
|---|---|---|
| 한국어 | `index.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.html) |
| English | `index.en.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html) |
| 中文 | `index.zh.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html) |
| 日本語 | `index.ja.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html) |
| Русский | `index.ru.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html) |
<!-- /i18n:langtable -->

## 大楼视图——P&E 全球总部大楼（3D）

每讲页面的首屏是虚构跨国企业 **P&E Global（Prior & Evidence Global）** 的首尔总部大楼。一讲对应一个部门，一个部门对应一层。

- **目录（index）：** 首屏为贝叶斯统计解说（先验概率 × 似然 → 后验概率、亲自体验修正信念的实验、与频率学派的比较、各讲目录卡片）。大楼视图可通过首页缩略图拼贴中的**大楼**栏目及“以大楼浏览”缩略图卡片进入。
- **大楼视图（[tower.html](tower.zh.html)，大堂）：** 以3D展示整栋大楼。点击楼层即可打开部门说明卡，右侧**楼层导览牌**（电梯指示牌）与全球分公司时间（首尔、伦敦、纽约、新加坡）可直接上楼。
- **回次页面：** 从楼里点亮该层后被取出，成为**层平面图**。每个房间就是该页的一个区块（咨询台=3行摘要，会议室①②③=区块，指挥室=仪表盘，对决厅，整理台，资料室）。沿着行走者观看的顺序移动，点击房间即可下到该区块。下方电梯按钮可切换到上下楼层（前后回次）和大堂（目录）。

| 层 | 部门（协作分公司） | 页 |
|---|---|---|
| R | 楼顶观景台 | 期末总结与测验 |
| 13F | 经营战略室 · 董事会（首尔总部） | 13 综合项目 |
| 12F | 全球门店运营本部（迪拜） | 12 分层贝叶斯 |
| 11F | 媒体·视觉AI实验室（巴黎） | 11 计算机视觉 |
| 10F | 全球VOC中心（东京） | 10 自然语言处理 |
| 9F | 客户体验因果分析室（多伦多） | 09 贝叶斯网络 |
| 8F | 供应链·战略规划室（鹿特丹） | 08 蒙特卡洛 |
| 7M | 中期检查休息室 | 中期总结与测验 |
| 7F | 客户旅程·CRM中心（悉尼） | 07 马尔可夫链 |
| 6F | 信贷·风险管理本部（伦敦） | 06 金融风险 |
| 5F | 个性化推荐组（新加坡） | 05 推荐系统 |
| 4F | 增长营销本部（旧金山） | 04 A/B测试 |
| 3F | 信任·安全中心（都柏林） | 03 贝叶斯思维 |
| 2F | 投资战略室（纽约） | 02 概率 |
| 1F | 全球市场调研中心（首尔 · 纽约） | 01 统计学 |
| L | 大堂 · 咨询台 | 楼宇视图（tower.html） · 目录 |

3D 由 three.js（jsdelivr CDN）绘制。若无法加载，仅凭右侧指示牌也能完整移动。公司与分公司设置为说明用虚构设定。

## 构成（15页 + 目录）

| 页 | 标题 | 亲自动手 | 对决 |
|---|---|---|---|
| [index](index.zh.html) | 目录 · **什么是贝叶斯统计？**（先验·似然·后验，改变信念实验，与频率学派对比） · 封面拼贴（15页 + 楼宇） · 各回次目录卡片 · **楼宇导览缩略图 → [tower.html](tower.zh.html)** · 一句话核心汇总（39） · 综合仪表盘 · 概念流程 | — | — |
| [01](01_what_is_statistics.zh.html) | 什么是统计学？——日常数据的故事 | 击球率的标准差与变异系数、民调100次、保险投保人数 | 随机1,000人 vs 自愿2万人 |
| [02](02_probability.zh.html) | 什么是概率？——从抛硬币到股票投资 | 抽牌条件概率、相关系数与投资组合、抛硬币1,000次 | 赌徒谬误 |
| [03](03_bayesian_thinking.zh.html) | 贝叶斯思维方式——更新的智慧 | 1万人点阵、垃圾邮件朴素贝叶斯、假新闻证据链 | 基础比率 |
| [04](04_ab_test.zh.html) | 客户数据分析 — 精通A/B测试 | 购买漏斗、贝叶斯平均、Beta分布 P(B>A) | 第一天决策 vs 充足样本 |
| [05](05_recommender.zh.html) | 推荐系统的秘密——个性化的科学 | 关联规则、点击 vs 观看时长、余弦协同过滤 | 热门排序 vs 协同过滤 |
| [06](06_financial_risk.zh.html) | 金融风险分析——应对不确定性 | 贷款似然比、假新闻、投资组合 | 分散 vs 集中（条件） |
| [07](07_markov_chain.zh.html) | 马尔可夫链 — 状态变化的预测 | 平稳分布、PageRank、客户生命周期价值 | 当前销售额 vs 留存率 |
| [07m](07m_midterm_review.zh.html) | **期中总结与测验**（第1~7回） | 讲义题目32道、业务计算7题、各回次得分 | — |
| [08](08_monte_carlo.zh.html) | 蒙特卡洛模拟——复杂问题的解法 | 价值 P10·P50·P90、供应链、π、MCMC | 100次 vs 1万次 |
| [09](09_bayesian_network.zh.html) | 贝叶斯网络 — 寻找因果关系 | 邮件漏斗、诊断阳性预测值、满意度因素网络 | 混杂因素 |
| [10](10_nlp_bayes.zh.html) | 自然语言处理 — 文本数据的贝叶斯分析 | 评论情感、舆论比例可信区间、主题判定 | 单词规则 vs 朴素贝叶斯 |
| [11](11_bayesian_vision.zh.html) | 图像与媒体——贝叶斯计算机视觉 | 话题标签后验概率、X光2×2、MC Dropout | 单次预测 vs 观察波动 |
| [12](12_hierarchical_bayes.zh.html) | 企业数据分析 — 层次贝叶斯模型 | 泊松、门店·地区收缩、评分者校正 | 分别估计 vs 分层 |
| [13](13_capstone.zh.html) | 综合项目 — 实战数据科学 | 狄利克雷细分、应用A/B、情景 | 立即应用 vs 分阶段（条件） |
| [13f](13f_final_review.zh.html) | **期末总结与测验**（第8~13回） | 讲义题目30道、业务计算6题、各回次得分 | — |

对决结果为果蝇胜 7 · 算盘宝胜 4 · 有条件 2，为避免"只要怀疑就能赢"的误解而分开列出。

## 各回次页面的结构（非专业版）

**3D总部大楼（本层平面及观看顺序）** → 封面 → 首屏 → **致初次访问者——本页3行说明**（阅读指引 · 展开全部折叠内容） → 登场人物 → 为何是这个主题 → 大图景 → 区块①②③ → **一览仪表盘** → 对决 → 总结 → 结语 → 知识索引 → 本体·文献包 → 页脚。

每个区块（2026-11-11 新手阅读修订）：**本区块要带走的一点**（一句话核心） · **为什么用这个方法**（问题情境 → 前一方法的局限 → 解法 → 简单说） · **数学公式让助手替您问**（学校数学单元 → 公式拆解表 → 用数字算一遍） · 用日常比喻 | 统计学角度 · 区块对话 · 实验面板 · 解答与本区块局限 · （仅有代码的区块）折叠的 Python 代码 · 确认测验2题。

**动态仪表盘：** 第1~13回每页都有将该回核心模型汇集于一屏的仪表盘（滑块 · ▶ 播放 · 4个数字卡片 · 2张图 · 解读）。在目录的综合仪表盘中，可通过回次按钮逐一切换这13个。页面均为白色背景。

每页都是单一文件，无需外部文件即可打开（仅字体来自 Google Fonts）。下载后双击即可使用。

## 数据与准确性

- 所有实验与对决的数据均为**固定种子的说明用模型**，并非真实数据。每张图都标有"示例值"与"说明用模型"标记。
- 讲义引用的企业·平台数据中，未能确认出处的未予采用，或标注为"讲义引用"。
- 金融相关回次（2·6·8）与总结页**仅供教育用途，不构成投资建议。**
- 所有数字均已重新计算；与原始资料不同之处，已在各页页脚的**"与原始资料不同之处"**中注明"原始资料的A在本页改为B"。主要项目：

| 回次 | 原始资料 | 本系列 |
|---|---|---|
| 1·10 | 学习目标·学习内容中与其他课程/回次不同的表述 | 改为正文内容 |
| 3 | 两词垃圾邮件概率 94.8% | 76.8%（朴素贝叶斯计算） |
| 4 | P(B>A) 98.7% | 99.1%（Beta分布重新计算），"置信区间" → "可信区间" |
| 6 | 贷款违约概率 1.8%，批准 | 2.5%，超过基准 → 追加审查 |
| 6 | ρ = −0.5 两资产风险"约10%" | 7.5% |
| 7 | 天气平稳分布 45·35·20% | 各1/3（双随机矩阵） |
| 7 | CLV 183,000韩元 | 141,900韩元（说明转移表后重新计算） |
| 8 | 年销售额平均 $1.6M | $1.83M |
| 9 | PPV（患病率10%）68.7% | 67.9% |
| 11 | "95%置信区间 = 真值落在其中的概率为95%" | 区分频率学派置信区间与贝叶斯可信区间 |
| 5·6·7 | 习题与其他回次题目相同 | 依据回次正文新出题 |

## 文件

```
index.html                      목차
01_…html ~ 13_…html             회차 해설 (한 파일, 그림·데이터·코드 포함)
07m_midterm_review.html         중간 요약정리 및 퀴즈
13f_final_review.html           기말 요약정리 및 퀴즈
KG_00_registry.json             시리즈 지식 그래프 등록부 (개념 ID · 한영 이름)
assets/og_series.jpg            시리즈 공유 미리보기(목차 표지 1200×630)
assets/og/cover_*.jpg           페이지별 공유 미리보기 16장
docs/IMG_PROMPTS_all.md         그림 지시문 전체 70장 (시리즈 대표 표지 · 개별 표지 16 · 칸 그림 39 · 대결 그림 13, Genspark용)
docs/COVER_PROMPTS_series.md    표지 16장만 따로 모은 지시문
docs/IMG_00_index.md            이미지 제작 명세서와 매니페스트
src/                            페이지 데이터(pages/*.py)와 빌드 도구(build/, 대시보드는 build/dash.js)
src/build/tower.py·tower.js·tower.css  3D 본사 타워 첫 화면(층·부서·방 데이터와 그리기)
src/build/add_tower.py          빌드된 회차 HTML에 타워 블록만 넣거나 갈아 끼우기
src/build/home.py               목차 첫 화면(베이지안 해설·목차 카드·건물 썸네일)과 tower.html
```

## 重新构建

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# fruitfly-lab-expressions 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 16쪽 생성
python3 src/build/add_tower.py        # (선택) 이미 빌드된 회차 HTML의 3D 타워 블록만 갈아 끼우기
python3 src/build/patch_home.py       # (선택) 이미 빌드된 index.html 첫 화면 고치기 + tower.html 만들기
python3 src/build/make_docs.py        # docs/ 생성 (src 기준 경로에 맞게 조정)
node src/build/check.js out/*.html    # 390·1280px 가로 넘침·콘솔 오류 점검 (Playwright)
```

## 出处

- 安尚宣（2025）。面向数据科学家的贝叶斯统计学第1~13回讲义稿 v2.1。各页的主要资料。
- Har bir mashg'ulotning fon adabiyoti (Bayes 1763, Metropolis 1953, Page·Brin 1999, Blei 2003, Gal·Ghahramani 2016 va boshqalar) har bir sahifa to'plamida CSL-JSON, BibTeX va RIS formatida berilgan; bibliografik tafsilotlar "tekshirish kerak" deb belgilangan.

---

作者 · 安尚宣（[www.ahnboat.xyz](https://www.ahnboat.xyz)） · M-Robo 公司 CEO

角色（博士 · 助手（Haru） · 果蝇研究员 · 算盘宝）的名称、设定与绘图版权归安尚宣（个人）所有，未经许可不得使用。图像：角色包 1.3（fruitfly-lab-expressions @ 5269662），实习生西娅、茉雅及旁听者 X1~X3（@ 86d04ac）。

---

<a id="ja"></a>

# データサイエンティストのためのベイズ統計学 — 研究室解説

![博士、助手（ハル）、ショウジョウバエ研究員、アバボットが明るい研究室で概念マップを指している、シリーズの表紙](assets/og_series.jpg)

> 事前の信念から始めて、証拠が来るたびに直していく方法を、数字で学べるだろうか？

講義原稿『データサイエンティストのためのベイズ統計学』第1〜13回を**専門知識のない読者向けの研究室解説ページ**として作り直したシリーズです。博士・助手（ハル）・ショウジョウバエ研究員・アバボットが進行し、対決ではインターンのシア・モアが審判を、まだ公開されていない仲間X1・X2・X3が傍聴席を務めます（すべてのページの「研究室の仲間」紹介には9人が出てきて、X1〜X3は🔒ボタンを押すと見えます）。すべての実験をブラウザで直接動かせます。

- **すぐ見る:** https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html

## 言語

このシリーズは韓国語の原本と外国語版6種で読めます。

- 選び方：画面上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて来たとき、ブラウザの言語が対応言語であればその言語版へ移ります。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html) |
<!-- /i18n:langtable -->

## 建物を見る — P&E グローバル本社タワー（3D）

各回ページの最初の画面は、架空の多国籍企業**P&E グローバル（Prior & Evidence Global）**のソウル本社タワーです。1回が1部署、1部署が1フロアです。

- **目次（index）：** 最初の画面はベイズ統計の解説です（事前確率 × 尤度 → 事後確率、自分で試す信念の更新実験、頻度主義との比較、回ごとの目次カード）。建物はトップのサムネイルモザイクの**建物**欄と「建物で見て回る」サムネイルカードからつながっています。
- **建物を見る（[tower.html](tower.ja.html)、ロビー）：** 建物全体を3Dで示します。フロアを押すと部署の案内カードが開き、右の**フロア案内板**（エレベーターの案内板）と世界の支社の時刻（ソウル・ロンドン・ニューヨーク・シンガポール）からそのまま上がれます。
- **回の階：** 建物でその階が光ったあと外に取り出されて**フロア平面**になります。部屋がそのまま区画です（案内デスク＝3行要約、会議室①②③＝区画、状況室＝ダッシュボード、対決ホール、整理デスク、資料室）。歩く人が見回す順番に動き、部屋を押すとその区画へ降りていきます。下のエレベーターボタンで上下の階（前後の回）とロビー（目次）へ移動できます。

| 階 | 部署（協業支社） | ページ |
|---|---|---|
| R | 屋上展望台 | 期末まとめと小テスト |
| 13F | 経営戦略室・取締役会（ソウル本社） | 13 総合プロジェクト |
| 12F | グローバル店舗運営本部（ドバイ） | 12 階層ベイズ |
| 11F | メディア・ビジョンAIラボ（パリ） | 11 コンピュータビジョン |
| 10F | グローバルVOCセンター（東京） | 10 自然言語処理 |
| 9F | 顧客体験因果分析室（トロント） | 09 ベイジアンネットワーク |
| 8F | サプライチェーン・戦略企画室（ロッテルダム） | 08 モンテカルロ |
| 7M | 中間点検ラウンジ | 中間まとめとクイズ |
| 7F | 顧客ジャーニー・CRMセンター（シドニー） | 07 マルコフ連鎖 |
| 6F | 与信・リスク管理本部（ロンドン） | 06 金融リスク |
| 5F | パーソナライズ推薦チーム（シンガポール） | 05 推薦システム |
| 4F | グロース・マーケティング本部（サンフランシスコ） | 04 A/Bテスト |
| 3F | 信頼・セキュリティセンター（ダブリン） | 03 ベイズ的思考 |
| 2F | 投資戦略室（ニューヨーク） | 02 確率 |
| 1F | グローバル市場調査センター（ソウル・ニューヨーク） | 01 統計学 |
| L | ロビー・案内デスク | 建物を見る（tower.html）・目次 |

3Dは three.js（jsdelivr CDN）で描画します。読み込めない場合も右の案内パネルだけで移動できます。会社・支社の設定は説明用の架空の設定です。

## 構成（15ページ＋目次）

| ページ | タイトル | 自分でやってみること | 対決 |
|---|---|---|---|
| [index](index.ja.html) | 目次・**ベイズ統計とは？**（事前・尤度・事後、信念を更新する実験、頻度論との比較）・表紙モザイク（15ページ＋建物）・回ごとの目次カード・**建物で見て回るサムネイル → [tower.html](tower.ja.html)**・一行要点集（39）・総合ダッシュボード・概念の流れ | — | — |
| [01](01_what_is_statistics.ja.html) | 統計学とは？ — 日常のデータの話 | 打率の標準偏差・変動係数、世論調査100回、保険加入者数 | 無作為1,000人 vs 自発的2万人 |
| [02](02_probability.ja.html) | 確率とは？ — コイン投げから株式投資まで | カードの条件付き確率、相関係数とポートフォリオ、コイン1,000回 | ギャンブラーの誤謬 |
| [03](03_bayesian_thinking.ja.html) | ベイズ的な考え方 — 更新する知恵 | 1万人の点格子、スパムのナイーブベイズ、フェイクニュースの証拠連鎖 | 基準率 |
| [04](04_ab_test.ja.html) | 顧客データ分析 — A/Bテストをマスターしよう | 購買ファネル、ベイズ平均、ベータ分布 P(B>A) | 初日の判断 vs 十分な標本 |
| [05](05_recommender.ja.html) | 推薦システムの秘密 — パーソナライズの科学 | アソシエーション規則、クリック vs 視聴時間、コサイン協調フィルタリング | 人気順 vs 協調フィルタリング |
| [06](06_financial_risk.ja.html) | 金融リスク分析 — 不確実性を扱う方法 | 融資の尤度比、仮想ニュース、ポートフォリオ | 分散 vs 集中（条件付き） |
| [07](07_markov_chain.ja.html) | マルコフ連鎖 — 状態変化の予測 | 定常分布、PageRank、顧客生涯価値 | 今の売上 vs 継続率 |
| [07m](07m_midterm_review.ja.html) | **中間まとめと小テスト**（1〜7回） | 講義問題32問、業務計算7問、回ごとのスコア | — |
| [08](08_monte_carlo.ja.html) | モンテカルロ・シミュレーション — 複雑な問題の解法 | 価値 P10・P50・P90、サプライチェーン、π、MCMC | 100回 vs 1万回 |
| [09](09_bayesian_network.ja.html) | ベイジアンネットワーク — 因果関係を探す | メールのファネル、診断のPPV、満足要因のネット | 交絡要因 |
| [10](10_nlp_bayes.ja.html) | 自然言語処理 — テキストデータのベイズ分析 | レビューの感情、世論比率の信用区間、トピック判定 | 単語一つの規則 vs ナイーブベイズ |
| [11](11_bayesian_vision.ja.html) | 画像とメディア — ベイジアンコンピュータビジョン | ハッシュタグの事後確率、X線の2×2、MCドロップアウト | 一度の予測 vs 揺らぎを見る |
| [12](12_hierarchical_bayes.ja.html) | 企業データ分析 — 階層ベイズモデル | ポアソン、店舗・地域の縮約、評価者の補正 | 別々 vs 階層 |
| [13](13_capstone.ja.html) | 総合プロジェクト — 実践データサイエンス | ディリクレ分割、アプリのA/B、シナリオ | すぐ適用 vs 段階的（条件付き） |
| [13f](13f_final_review.ja.html) | **期末まとめと小テスト**（8〜13回） | 講義問題30問、業務計算6問、回ごとのスコア | — |

対決の結果はショウジョウバエの勝ち7・アバボットの勝ち4・条件付き2で、「疑うだけで勝てる」という誤解が生じないように分けました。

## 各回ページの構成（非専攻者向け）

**3D本社タワー（この階の平面と見て回る順番）** → 表紙 → ヒーロー → **初めての方へ — このページを3行で**（読む道しるべ・折りたたみ内容をすべて開く）→ 登場人物 → なぜこのテーマか → 全体像 → 区画①②③ → **一目でわかるダッシュボード** → 対決 → 整理 → アウトロ → 知識索引 → オントロジー・書誌パッケージ → フッター。

区画ごとに（2026-11-11 初心者向け改訂）：**この区画で持ち帰る一つのこと**（一行の要点）・**なぜこの方法を使うのか**（問題状況 → 前の方法の限界 → 解決 → やさしく言えば）・**数式が苦手な助手が代わりに聞きます**（学校の数学の単元 → 式の部品表 → 数字で一度やってみる）・日常でいえば | 統計では・区画の会話・実験パネル・解き方とこの区画の限界・（コードのある区画だけ）折りたたんだPythonコード・確認クイズ2問。

**動的ダッシュボード：** 1〜13回の各ページには、その回の核心モデルを一画面にまとめたダッシュボードがあります（スライダー・▶再生・数値カード4つ・図2つ・解釈）。目次の総合ダッシュボードでは回のボタンで13個を切り替えられます。画面はすべて白背景です。

各ページは一つのファイルで、外部ファイルなしで開けます（フォントのみ Google Fonts）。ダウンロードしてダブルクリックするだけでも大丈夫です。

## データと正確性

- すべての実験・対決のデータは**シードを固定した説明用モデル**で、実データではありません。図には毎回「例示値」「説明用モデル」の印があります。
- 講義が引用した企業・プラットフォームの数値のうち、出典を確認できなかったものは使わないか「講義引用」と表示しました。
- 金融の回（2・6・8）と要約ページは**教育用であり、投資助言ではありません。**
- 数値はすべて計算し直し、原資料と異なる箇所は各ページのフッターの**「原資料と異なる書き方」**に「原資料のAをこのページではBに変えます」と記しました。主な項目：

| 回 | 原資料 | このシリーズ |
|---|---|---|
| 1·10 | 学習目標・学習内容と異なる課程・回の文言 | 本文の内容に合わせて変更 |
| 3 | 二語スパムの確率 94.8% | 76.8%（ナイーブベイズで計算） |
| 4 | P(B>A) 98.7% | 99.1%（ベータ分布で再計算）、「信頼区間」→「信用区間」 |
| 6 | 融資の延滞確率 1.8%、承認 | 2.5%、基準超過 → 追加審査 |
| 6 | ρ = −0.5 の二資産リスク「約10%」 | 7.5% |
| 7 | 天気の定常分布 45・35・20% | 各1/3（二重確率行列） |
| 7 | CLV 183,000ウォン | 141,900ウォン（遷移表を明示して再計算） |
| 8 | 年間売上の平均 $1.6M | $1.83M |
| 9 | PPV（有病率10%）68.7% | 67.9% |
| 11 | 「95%信頼区間 = 真の値がある確率95%」 | 頻度論の信頼区間とベイズの信用区間を区別 |
| 5·6·7 | 問題演習が他の回の問題と同じ | 回の本文から新しい問題を作成 |

## ファイル

```
index.html                      목차
01_…html ~ 13_…html             회차 해설 (한 파일, 그림·데이터·코드 포함)
07m_midterm_review.html         중간 요약정리 및 퀴즈
13f_final_review.html           기말 요약정리 및 퀴즈
KG_00_registry.json             시리즈 지식 그래프 등록부 (개념 ID · 한영 이름)
assets/og_series.jpg            시리즈 공유 미리보기(목차 표지 1200×630)
assets/og/cover_*.jpg           페이지별 공유 미리보기 16장
docs/IMG_PROMPTS_all.md         그림 지시문 전체 70장 (시리즈 대표 표지 · 개별 표지 16 · 칸 그림 39 · 대결 그림 13, Genspark용)
docs/COVER_PROMPTS_series.md    표지 16장만 따로 모은 지시문
docs/IMG_00_index.md            이미지 제작 명세서와 매니페스트
src/                            페이지 데이터(pages/*.py)와 빌드 도구(build/, 대시보드는 build/dash.js)
src/build/tower.py·tower.js·tower.css  3D 본사 타워 첫 화면(층·부서·방 데이터와 그리기)
src/build/add_tower.py          빌드된 회차 HTML에 타워 블록만 넣거나 갈아 끼우기
src/build/home.py               목차 첫 화면(베이지안 해설·목차 카드·건물 썸네일)과 tower.html
```

## 再ビルド

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# fruitfly-lab-expressions 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 16쪽 생성
python3 src/build/add_tower.py        # (선택) 이미 빌드된 회차 HTML의 3D 타워 블록만 갈아 끼우기
python3 src/build/patch_home.py       # (선택) 이미 빌드된 index.html 첫 화면 고치기 + tower.html 만들기
python3 src/build/make_docs.py        # docs/ 생성 (src 기준 경로에 맞게 조정)
node src/build/check.js out/*.html    # 390·1280px 가로 넘침·콘솔 오류 점검 (Playwright)
```

## 出典

- 安尚宣（2025）。データサイエンティストのためのベイズ統計学 第1〜13回 講義原稿 v2.1。各ページの主な資料。
- Har bir mashg'ulotning fon adabiyoti (Bayes 1763, Metropolis 1953, Page·Brin 1999, Blei 2003, Gal·Ghahramani 2016 va boshqalar) har bir sahifa to'plamida CSL-JSON, BibTeX va RIS formatida berilgan; bibliografik tafsilotlar "tekshirish kerak" deb belgilangan.

---

文 · 安尚宣（[www.ahnboat.xyz](https://www.ahnboat.xyz)）· (株)M-Robo 代表

キャラクター（博士・助手（ハル）・ショウジョウバエ研究員・アバボット）の名前・設定・絵の著作権は安尚宣（個人）にあり、許可なく使用できません。絵：キャラクターパック 1.3（fruitfly-lab-expressions @ 5269662）、インターンのシア・モアと傍聴者X1〜X3（@ 86d04ac）。

---

<a id="uz"></a>

# Maʼlumot olimlari uchun Bayes statistikasi — tadqiqot sharhi

![Doktor, Yordamchi (Haru), Meva pashshasi tadqiqotchisi va AbaBot yorugʻ laboratoriyada tushuncha xaritasini koʻrsatmoqda — seriya muqovasi](assets/og_series.jpg)

> Oldindan ishonchdan boshlab, har bir yangi dalil kelganda uni qanday o'zgartirishni raqamlar bilan o'rganish mumkinmi?

«Maʼlumot fanchilari uchun Bayes statistikasi» ma'ruza matnining 1–13-darslarini **noxassislar uchun laboratoriya sharhi sahifalari** shaklida qayta yaratilgan seriya. Doktor, Yordamchi (Haru), Meva pashshasi tadqiqotchisi va AbaBot olib boradi; bellashuvlarda stajyor Sia va Moa hakam, hali oshkor etilmagan X1, X2, X3 esa tomoshabin boʻlib oʻtiradi (har bir sahifadagi «Laboratoriya aʼzolari» boʻlimida toʻqqiz aʼzo koʻrsatilgan, X1–X3 esa 🔒 tugmasini bosgandan keyin koʻrinadi). Barcha tajribalarni brauzerda oʻzingiz ishga tushirishingiz mumkin.

- **Bevosita koʻrish:** https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html

## Til

Bu seriyani koʻrib chiqish mumkin: asl koreys tilida va 6 ta chet tilida.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katakchasidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi kirganda, brauzer tili qoʻllab-quvvatlangan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tilli fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html) |
<!-- /i18n:langtable -->

## Binoni koʻrish — P&E global bosh ofis minorasi (3D)

Darslar sahifasining birinchi ekrani uydirma koʻp millatli kompaniya **P&E global (Prior & Evidence Global)** Seul bosh ofis minorasidir. Bir dars — bir boʻlim, bir boʻlim — bir qavat.

- **Mundarija (index):** birinchi ekran Bayes statistikasi sharhidir (apriori ehtimollik × oʻxshashlik → aposteriori ehtimollik, oʻzingiz sinab koʻradigan ishonchni yangilash tajribasi, chastotachilik bilan solishtirish, darslar boʻyicha kartalar). Bino bosh sahifadagi mozaikaning «Bino» katagi va «Bino boʻylab sayr» kartasi orqali ochiladi.
- **Binoni koʻrish ([tower.html](tower.uz.html), lobbi):** butun binoni 3D da koʻrsatadi. Qavatni bosganda boʻlim izoh kartasi ochiladi, oʻng tomondagi **qavat koʻrsatkichi** (lift taxtasi) va jahon filiallari vaqti (Seul, London, Nyu-York, Singapur) orqali bevosita yuqoriga chiqish mumkin.
- **Qavat sahifasi:** Binoda bu qavat yoritilgach, tashqariga olinib **qavat rejasi**ga aylanadi. Xona shu sahifaning boʻlimi boʻladi (axborot stoli=3 qatorli xulosa, yigʻilish xonalari ①②③=boʻlimlar, vaziyat xonasi=boshqaruv paneli, bellashuv zali, tartiblash stoli, arxiv). Yurgan odam koʻrib chiqqan tartibda harakat qiladi, xonani bossangiz oʻsha boʻlimga tushasiz. Pastdagi lift tugmalari bilan yuqori va pastki qavatlar (oldingi va keyingi boʻlimlar) hamda lobbiga (mundarijaga) oʻtasiz.

| qavat | boʻlim (hamkor filial) | sahifa |
|---|---|---|
| R | tomdagi kuzatuv maydoni | Yakuniy xulosa va test |
| 13F | Strategiya boshqarmasi · Direktorlar kengashi (Seul bosh ofisi) | 13 Yakuniy loyiha |
| 12F | Global doʻkon boshqaruvi boshqarmasi (Dubay) | 12 Ierarxik Bayes |
| 11F | Media va koʻrish AI laboratoriyasi (Parij) | 11 Kompyuter koʻrishi |
| 10F | Global VOC markazi (Tokio) | 10 Tabiiy tilni qayta ishlash |
| 9F | Mijoz tajribasi sabab-oqibat tahlili boʻlimi (Toronto) | 09 Bayes tarmogʻi |
| 8F | Taʼminot zanjiri va strategik rejalashtirish boʻlimi (Rotterdam) | 08 Monte-Karlo |
| 7M | Oraliq tekshiruv lounji | Oraliq xulosa va test |
| 7F | Mijoz safari va CRM markazi (Sidney) | 07 Markov zanjiri |
| 6F | Kredit va risk boshqaruvi boshqarmasi (London) | 06 Moliyaviy risk |
| 5F | Shaxsiylashtirilgan tavsiya jamoasi (Singapur) | 05 Tavsiya tizimlari |
| 4F | Oʻsish marketingi boshqarmasi (San-Fransisko) | 04 A/B test |
| 3F | Ishonch va xavfsizlik markazi (Dublin) | 03 Bayes tafakkuri |
| 2F | Investitsiya strategiyasi boʻlimi (Nyu-York) | 02 Ehtimollik |
| 1F | Global bozor tadqiqoti markazi (Seul · Nyu-York) | 01 Statistika |
| L | Lobbi · axborot stoli | Binoni koʻrish (tower.html) · mundarija |

3D three.js (jsdelivr CDN) bilan chiziladi. Yuklanmasa ham oʻng tomondagi yoʻriqnoma orqali oddiygina harakatlanishingiz mumkin. Kompaniya va filial sozlamalari tushuntirish uchun oʻylab topilgan.

## Tuzilishi (15 sahifa + mundarija)

| sahifa | Sarlavha | Oʻzingiz qiling | Bellashuv |
|---|---|---|---|
| [index](index.uz.html) | Mundarija · **Bayes statistikasi nima?** (oldingi, ehtimollik, keyingi; ishonchni oʻzgartirish tajribasi; chastotachilik bilan solishtirish) · muqova mozaikasi (15 sahifa + bino) · har bir qavatning mundarija kartochkasi · **binoni koʻrish miniatyurasi → [tower.html](tower.uz.html)** · bir qatorli asosiy fikrlar toʻplami (39) · umumiy boshqaruv paneli · tushunchalar oqimi | — | — |
| [01](01_what_is_statistics.uz.html) | Statistika nima? — kundalik hayotdagi ma’lumotlar haqida hikoya | Zarbalar oʻrtacha oʻzgaruvchanligi va variatsiya koeffitsienti, 100 marta saylov soʻrovi, sugʻurta mijozlari soni | Tasodifiy 1 000 kishi va ixtiyoriy 20 000 kishi |
| [02](02_probability.uz.html) | Ehtimollik nima? — tanga tashlashdan aktsiya investitsiyasigacha | Karta shartli ehtimoli, korrelyatsiya va portfel, tanga 1 000 marta | Qimorbozning xatosi |
| [03](03_bayesian_thinking.uz.html) | Bayes tafakkuri — yangilanuvchi donolik | 10 000 kishilik nuqta toʻri, spam naiv Bayes, soxta xabar dalil zanjiri | Asosiy stavka |
| [04](04_ab_test.uz.html) | Mijoz ma'lumotlarini tahlil qilish — A/B testni o'zlashtirish | Xarid voronkasi, Bayes oʻrtachasi, Beta taqsimoti P(B>A) | Birinchi kunlik qaror va yetarli namuna |
| [05](05_recommender.uz.html) | Tavsiya tizimining siri — shaxsiylashtirish fani | Assotsiatsiya qoidalari, bosish va koʻrish vaqti, kosinus hamkorlikdagi filtrlash | Mashhurlik boʻyicha va hamkorlikdagi filtrlash |
| [06](06_financial_risk.uz.html) | Moliyaviy xavf tahlili — noaniqlik bilan ishlash | Kredit olish nisbati, soxta yangiliklar, portfel | Diversifikatsiya va konsentratsiya (shartli) |
| [07](07_markov_chain.uz.html) | Markov zanjiri — holat oʻzgarishini bashorat qilish | Normal taqsimot, PageRank, mijozning umr boʻyi qiymati | Hozirgi savdo va saqlanish darajasi |
| [07m](07m_midterm_review.uz.html) | **Oraliq xulosa va test** (1–7 boʻlim) | Darslikda 32 ta savol, 7 ta amaliy hisob masalasi, boʻlimlar boʻyicha ball | — |
| [08](08_monte_carlo.uz.html) | Monte-Karlo simulyatsiyasi — murakkab muammolar yechimi | Qiymat P10·P50·P90, taʼminot zanjiri, π, MCMC | 100 marta va 10 000 marta |
| [09](09_bayesian_network.uz.html) | Bayes tarmogʻi — sabab-oqibatni topish | Elektron pochta voronkasi, tashxis PPV, qanoatlanish omillari toʻri | Chalgʻituvchi omillar |
| [10](10_nlp_bayes.uz.html) | Tabiiy tilni qayta ishlash — matn maʼlumotlarining Bayes tahlili | Sharhlar hissiyoti, fikr ulushi ishonch oraligʻi, mavzuni aniqlash | Bitta soʻz qoidasi va naiv Bayes |
| [11](11_bayesian_vision.uz.html) | Tasvir va media — Bayes kompyuter koʻrishi | Xeshteg keyingi ehtimoli, X-ray 2×2, MC dropout | Bir marta bashorat va tebranishni koʻrish |
| [12](12_hierarchical_bayes.uz.html) | Korporativ maʼlumotlar tahlili — ierarxik Bayes modeli | Puasson, doʻkon va hudud siljishi, baholovchini tuzatish | Alohida va ierarxik |
| [13](13_capstone.uz.html) | Yakuniy loyiha — amaliy data science | Dirixle segmentatsiyasi, ilova A/B, stsenariylar | Darhol qoʻllash va bosqichma-bosqich (shartli) |
| [13f](13f_final_review.uz.html) | **Yakuniy xulosa va test** (8–13 boʻlim) | Darslikda 30 ta savol, 6 ta amaliy hisob masalasi, boʻlimlar boʻyicha ball | — |

Bellashuv natijalari: Pashsha gʻolib 7 · AbaBot gʻolib 4 · shartli 2 — «faqat shubha qilsang yutasan» degan noto‘g‘ri tushuncha paydo boʻlmasligi uchun ajratilgan.

## Har bir boʻlim sahifasining tuzilishi (boshlovchilar uchun)

**3D bosh ofis binosi (bu qavat rejasi va koʻrish tartibi)** → muqova → kirish → **Birinchi marta kelganlarga — bu sahifa 3 qatorda**(oʻqish yoʻli · yashirin mazmunni ochish) → qahramonlar → nega bu mavzu → umumiy rasm → xonalar ①②③ → **bir qarashda boshqaruv paneli** → bellashuv → xulosa → xotima → bilimlar indeksi → ontologiya va bibliografiya toʻplami → pastki qism.

Har bir xonada (2026-11-11, boshlovchilar uchun qayta koʻrib chiqilgan): **bu xonadan olinadigan bitta narsa** (bir qatorli asosiy fikr) · **nega shu usul kerak** (muammo → oldingi usulning chegarasi → yechim → oddiy tilda) · **matematik formulalardan qoʻrqadigan yordamchi oʻrniga soʻraydi** (maktab matematikasi mavzusi → formula boʻlaklari jadvali → sonlarda bir marta hisoblash) · kundalik hayotda | statistikada · xona suhbati · tajriba paneli · yechim va bu xonaning chegaralari · (faqat kodli xonalarda) yigʻilgan Python kodi · tekshiruv testi, 2 savol.

**Dinamik boshqaruv paneli:** 1–13 boʻlim sahifalarining har birida oʻsha boʻlimning asosiy modeli bir ekranda jamlangan boshqaruv paneli bor (slayderlar · ▶ ijro · 4 ta raqamli karta · 2 ta rasm · izoh). Mundarijadagi umumiy boshqaruv panelida boʻlim tugmalari bilan 13 tasini almashtirib koʻrish mumkin. Ekranlar hammasi oq fonda.

Har bir sahifa bitta fayl boʻlib, tashqi fayllarsiz ochiladi (faqat shriftlar Google Fonts). Yuklab olib ikki marta bosish ham mumkin.

## Maʼlumotlar va aniqlik

- Barcha tajriba va bellashuvlarning maʼlumotlari **urugʻi qat’iy belgilangan tushuntirish modellari** boʻlib, haqiqiy maʼlumot emas. Har bir rasmda «Misol qiymatlar», «Tushuntirish modeli» belgisi bor.
- Darslikda keltirilgan kompaniya va platforma koʻrsatkichlaridan manbasi tekshirilmagani yozilmagan yoki «darslik keltirgan» deb belgilangan.
- Moliyaviy boʻlimlar (2·6·8) va xulosa sahifalari **faqat taʼlim maqsadida, investitsiya maslahati emas.**
- Barcha raqamlar qayta hisoblangan; asl maʼlumotdan farq qiladigan joylar har bir sahifa pastidagi **«Asl maʼlumotdan farqli joylar»**da «asl maʼlumotdagi A bu sahifada B bilan almashtiriladi» shaklida yozilgan. Asosiy bandlar:

| Boʻlim | Asl maʼlumot | Bu seriyada |
|---|---|---|
| 1·10 | Oʻquv maqsadi/mazmuni boshqa kurs/boʻlim matni boʻlgan joyda | Asosiy matn mazmuniga almashtirildi |
| 3 | Ikki soʻzli spam ehtimoli 94.8% | 76.8% (naiv Bayes hisobi) |
| 4 | P(B>A) 98.7% | 99.1% (Beta taqsimoti qayta hisoblandi), «ishonch oraligʻi» → «ishonch oraligʻi (kredit)» |
| 6 | Kredit qarzdorlik ehtimoli 1.8%, tasdiqlandi | 2.5%, chegaradan oshdi → qoʻshimcha tekshiruv |
| 6 | ρ = −0.5 ikki aktiv xavfi «taxminan 10%» | 7.5% |
| 7 | Ob-havo normal taqsimoti 45·35·20% | Har biri 1/3 (ikki tomonlama ehtimollik matritsasi) |
| 7 | CLV 183 000 won | 141 900 won (o‘tish jadvali ochilib qayta hisoblangan) |
| 8 | Yillik savdo oʻrtacha $1.6M | $1.83M |
| 9 | PPV (kasallik tarqalishi 10%) 68.7% | 67.9% |
| 11 | «95% ishonch oraligʻi = haqiqiy qiymat boʻlish ehtimoli 95%» | Chastotachilik ishonch oraligʻi va Bayes ishonch oraligʻi farqlandi |
| 5·6·7 | Masala yechimi boshqa boʻlim savollari bilan bir xil | Boʻlim matni asosida yangi savollar |

## Fayllar

```
index.html                      목차
01_…html ~ 13_…html             회차 해설 (한 파일, 그림·데이터·코드 포함)
07m_midterm_review.html         중간 요약정리 및 퀴즈
13f_final_review.html           기말 요약정리 및 퀴즈
KG_00_registry.json             시리즈 지식 그래프 등록부 (개념 ID · 한영 이름)
assets/og_series.jpg            시리즈 공유 미리보기(목차 표지 1200×630)
assets/og/cover_*.jpg           페이지별 공유 미리보기 16장
docs/IMG_PROMPTS_all.md         그림 지시문 전체 70장 (시리즈 대표 표지 · 개별 표지 16 · 칸 그림 39 · 대결 그림 13, Genspark용)
docs/COVER_PROMPTS_series.md    표지 16장만 따로 모은 지시문
docs/IMG_00_index.md            이미지 제작 명세서와 매니페스트
src/                            페이지 데이터(pages/*.py)와 빌드 도구(build/, 대시보드는 build/dash.js)
src/build/tower.py·tower.js·tower.css  3D 본사 타워 첫 화면(층·부서·방 데이터와 그리기)
src/build/add_tower.py          빌드된 회차 HTML에 타워 블록만 넣거나 갈아 끼우기
src/build/home.py               목차 첫 화면(베이지안 해설·목차 카드·건물 썸네일)과 tower.html
```

## Qayta qurish

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# fruitfly-lab-expressions 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 16쪽 생성
python3 src/build/add_tower.py        # (선택) 이미 빌드된 회차 HTML의 3D 타워 블록만 갈아 끼우기
python3 src/build/patch_home.py       # (선택) 이미 빌드된 index.html 첫 화면 고치기 + tower.html 만들기
python3 src/build/make_docs.py        # docs/ 생성 (src 기준 경로에 맞게 조정)
node src/build/check.js out/*.html    # 390·1280px 가로 넘침·콘솔 오류 점검 (Playwright)
```

## Manba

- Ahn Sangsun (2025). Maʼlumotlar olimi uchun Bayes statistikasi, 1–13 boʻlim ma’ruza matni v2.1. Har bir sahifaning asosiy manbasi.
- Har bir mashg'ulotning fon adabiyoti (Bayes 1763, Metropolis 1953, Page·Brin 1999, Blei 2003, Gal·Ghahramani 2016 va boshqalar) har bir sahifa to'plamida CSL-JSON, BibTeX va RIS formatida berilgan; bibliografik tafsilotlar "tekshirish kerak" deb belgilangan.

---

Muallif · Ahn Sangsun ([www.ahnboat.xyz](https://www.ahnboat.xyz)) · M-Robo kompaniyasi rahbari

Qahramonlarning (Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot) ismlari, sozlamalari va rasmlarining mualliflik huquqi Ahn Sangsunga (shaxsan) tegishli va ruxsatsiz foydalanib boʻlmaydi. Rasmlar: qahramonlar toʻplami 1.3 (fruitfly-lab-expressions @ 5269662), stajyor Sia va Moa hamda tomoshabinlar X1–X3 (@ 86d04ac).

---

<a id="ru"></a>

# Байесовская статистика для специалистов по данным — лабораторный разбор

![Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот в светлой лаборатории указывают на карту понятий — обложка серии](assets/og_series.jpg)

> Можно ли научиться в числах тому, как, начав с исходного убеждения, менять его по мере поступления новых доказательств?

Серия — это «лабораторный разбор» конспектов «Байесовская статистика для специалистов по данным» (уроки 1–13), переработанный для читателей без технического бэкграунда. Ведут Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот; в поединках судьями выступают стажёры Сия и Моа, а девять сотрудников лаборатории, включая секретных X1, X2, X3 (откроются по кнопке 🔒), сидят в зрительном зале (все они представлены в разделе «Знакомство с сотрудниками» на каждой странице). Все эксперименты можно запустить в браузере.

- **Открыть сразу:** https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html

## Язык

Серия доступна на корейском (оригинал) и шести переводах.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на переводную версию. Если вы открыли переводной адрес напрямую, он откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу, например, `?lang=en`.
- Файлы переводов имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html) |
<!-- /i18n:langtable -->

## Осмотр здания — головной офис P&E Global (3D)

Первый экран страниц уроков — это вымышленный головной офис **P&E Global (Prior & Evidence Global)**, международной компании. Один урок — один отдел, один отдел — один этаж.

- **Оглавление (index):** первый экран — это обзор байесовской статистики (априорная вероятность × правдоподобие → апостериорная вероятность, интерактивный эксперимент с пересмотром убеждений, сравнение с частотным подходом, карточки уроков). Здание открывается через плитку «Здание» в мозаике вступления и через миниатюру «Осмотр здания».
- **Осмотр здания ([tower.html](tower.ru.html), холл):** показывает всё здание в 3D. Нажмите на этаж — откроется карточка отдела; справа **табличка этажей** (как в лифте) и время в мировых филиалах (Сеул, Лондон, Нью-Йорк, Сингапур) помогут быстро подняться.
- **Страница этажа:** после того как этаж здания засиял, его выносят наружу и он становится **планом этажа**. Каждая комната — это отдельная секция (стойка ресепшн = сводка в 3 строках, переговорные ①②③ = секции, пульт = дашборд, зал поединков, стол итогов, архив). Ходите по ним в том порядке, в каком их осматривает посетитель; нажмите на комнату — и вы спуститесь в эту секцию. Кнопки лифта внизу переносят на этаж выше и ниже (предыдущая и следующая глава) и в вестибюль (оглавление).

| этаж | Отдел (отделение-партнёр) | стр. |
|---|---|---|
| R | Смотровая площадка на крыше | Итоговое резюме и тест |
| 13F | Стратегический отдел · Совет директоров (головной офис, Сеул) | 13 Комплексный проект |
| 12F | Глобальный отдел управления магазинами (Дубай) | 12 Иерархический байесовский анализ |
| 11F | Лаборатория медиа и ИИ для зрения (Париж) | 11 Компьютерное зрение |
| 10F | Глобальный центр VOC (Токио) | 10 Обработка естественного языка |
| 9F | Лаборатория причинного анализа клиентского опыта (Торонто) | 09 Байесовские сети |
| 8F | Отдел цепочек поставок и стратегического планирования (Роттердам) | 08 Монте-Карло |
| 7M | Лаунж промежуточной проверки | Промежуточное резюме и квиз |
| 7F | Центр клиентского пути и CRM (Сидней) | 07 Марковские цепи |
| 6F | Управление кредитами и рисками (Лондон) | 06 Финансовый риск |
| 5F | Команда персонализированных рекомендаций (Сингапур) | 05 Рекомендательные системы |
| 4F | Блок growth-маркетинга (Сан-Франциско) | 04 A/B-тесты |
| 3F | Центр доверия и безопасности (Дублин) | 03 Байесовское мышление |
| 2F | Отдел инвестиционной стратегии (Нью-Йорк) | 02 Вероятность |
| 1F | Глобальный центр маркетинговых исследований (Сеул · Нью-Йорк) | 01 Статистика |
| L | Вестибюль · стойка ресепшн | Просмотр здания (tower.html) · оглавление |

3D рисуется с помощью three.js (CDN jsdelivr). Если его не удаётся загрузить, перемещаться можно и только по указателю справа. Настройки компании и отделений — вымышленные, для объяснения.

## Состав (15 страниц + оглавление)

| стр. | Название | Попробуйте сами | Поединок |
|---|---|---|---|
| [index](index.ru.html) | Оглавление · **Что такое байесовская статистика?** (априорное, правдоподобие, апостериорное; эксперимент с исправлением убеждений; сравнение с частотным подходом) · мозаика обложки (15 страниц + здание) · карточки оглавления по главам · **миниатюра обзора здания → [tower.html](tower.ru.html)** · сборник ключевых мыслей в одну строку (39) · сводный дашборд · схема понятий | — | — |
| [01](01_what_is_statistics.ru.html) | Что такое статистика? — истории из повседневных данных | Стандартное отклонение и коэффициент вариации средних бэттинга, 100 опросов, число застрахованных | 1 000 случайных людей против 20 000 добровольцев |
| [02](02_probability.ru.html) | Что такое вероятность? — от бросания монеты до инвестиций в акции | Условная вероятность по картам, корреляция и портфель, 1 000 бросков монеты | Ошибка игрока |
| [03](03_bayesian_thinking.ru.html) | Байесовский подход — мудрость обновления | Точечная сетка на 10 000 человек, наивный байес для спама, цепочка улик фейковых новостей | Базовая частота |
| [04](04_ab_test.ru.html) | Анализ клиентских данных — освоение A/B-тестов | Воронка покупок, байесовское среднее, бета-распределение P(B>A) | Решение в первый день против достаточной выборки |
| [05](05_recommender.ru.html) | Секрет рекомендательных систем — наука персонализации | Правила ассоциаций, клик против времени просмотра, коллаборативная фильтрация по косинусу | По популярности против коллаборативной фильтрации |
| [06](06_financial_risk.ru.html) | Анализ финансовых рисков — как работать с неопределённостью | Отношение правдоподобий для кредита, гипотетические новости, портфель | Диверсификация против концентрации (условная) |
| [07](07_markov_chain.ru.html) | Цепь Маркова — прогноз изменения состояний | Стационарное распределение, PageRank, пожизненная ценность клиента | Текущая выручка против удержания |
| [07m](07m_midterm_review.ru.html) | **Промежуточное резюме и тест** (главы 1–7) | 32 вопроса из учебного пособия, 7 рабочих расчётов, баллы по главам | — |
| [08](08_monte_carlo.ru.html) | Монте-Карло-симуляция — решение сложных задач | Ценность P10·P50·P90, цепочка поставок, π, MCMC | 100 раз против 10 000 раз |
| [09](09_bayesian_network.ru.html) | Байесовская сеть — поиск причинных связей | Воронка email-рассылки, диагностический PPV, сеть факторов удовлетворённости | Смешивающий фактор |
| [10](10_nlp_bayes.ru.html) | Обработка естественного языка — байесовский анализ текстовых данных | Тональность отзывов, доверительный интервал доли мнений, определение темы | Правило по одному слову против наивного байеса |
| [11](11_bayesian_vision.ru.html) | Изображения и медиа — байесовское компьютерное зрение | Апостериорная вероятность хэштега, 2×2 для рентгена, MC-dropout | Одно предсказание против просмотра разброса |
| [12](12_hierarchical_bayes.ru.html) | Анализ бизнес-данных — иерархическая байесовская модель | Пуассон, сжатие по магазинам и регионам, калибровка оценщиков | Отдельно против иерархии |
| [13](13_capstone.ru.html) | Итоговый проект — практическая наука о данных | Сегментация по Дирихле, A/B для приложения, сценарии | Сразу применить против пошагового (условная) |
| [13f](13f_final_review.ru.html) | **Итоговое резюме и тест** (главы 8–13) | 30 вопросов из учебного пособия, 6 рабочих расчётов, баллы по главам | — |

Итоги поединка: дрозофила победила 7 раз, АбаБот — 4, условных — 2, поэтому разделено так, чтобы не возникло ошибочного вывода, что «достаточно сомневаться, чтобы выиграть».

## Структура страницы каждой главы (для неспециалистов)

**3D-башня головного офиса (план этого этажа и порядок осмотра)** → обложка → вступление → **Тем, кто здесь впервые — эта страница в 3 строках** (путеводитель по чтению · раскрыть всё) → персонажи → почему эта тема → общая картина → секции ①②③ → **дашборд одним взглядом** → поединок → итоги → финал → индекс знаний → пакет онтологии и библиографии → подвал.

В каждой секции (обновление 2026-11-11 для начинающих): **одна вещь, которую стоит забрать из этой секции** (ключевая мысль в одну строку) · **зачем нужен этот метод** (проблема → ограничение предыдущего метода → решение → проще говоря) · **ассистент, которому трудно с формулами, спрашивает за вас** (тема школьной математики → таблица частей формулы → разбор на числах) · В быту | В статистике · диалог секции · панель экспериментов · разбор и ограничения секции · (только для секций с кодом) свёрнутый код Python · 2 вопроса для проверки.

**Динамические дашборды:** на каждой странице глав 1–13 есть дашборд с ключевыми моделями главы на одном экране (ползунки · ▶ воспроизведение · 4 числовые карточки · 2 графика · интерпретация). В сводном дашборде оглавления кнопками глав можно переключаться между 13 вариантами. Все экраны на белом фоне.

Каждая страница — один файл, открывается без внешних файлов (только шрифты Google Fonts). Можно скачать и открыть двойным щелчком.

## Данные и точность

- Данные всех экспериментов и поединков — **модели для объяснения с фиксированным seed**, а не реальные данные. На каждом графике стоит пометка «примерные значения», «модель для объяснения».
- Числа о компаниях и платформах из учебного пособия, источник которых не удалось проверить, не использованы или помечены «цитата из пособия».
- Финансовые главы (2·6·8) и итоговые страницы — **для обучения, не инвестиционная консультация.**
- Все числа пересчитаны заново; места, где текст отличается от исходника, записаны в подвале каждой страницы под заголовком **«Где я отошёл от исходника»** в виде «в исходнике A, на этой странице — B». Основные пункты:

| Урок | Исходник | В этой серии |
|---|---|---|
| 1·10 | Фразы о целях и содержании обучения из другого курса/главы | Заменено на содержание основного текста |
| 3 | Вероятность спама для двух слов 94,8% | 76,8% (расчёт наивного байеса) |
| 4 | P(B>A) 98.7% | 99,1% (пересчёт бета-распределением), «доверительный интервал» → «кредитный интервал» |
| 6 | Вероятность просрочки кредита 1,8%, одобрено | 2,5%, выше порога → дополнительная проверка |
| 6 | ρ = −0,5, риск двух активов «около 10%» | 7.5% |
| 7 | Нормальное распределение погоды 45·35·20% | По 1/3 (дважды стохастическая матрица) |
| 7 | CLV 183 000 вон | 141 900 вон (пересчитано с раскрытием таблицы переходов) |
| 8 | Средняя годовая выручка $1,6M | $1.83M |
| 9 | PPV (распространённость 10%) 68,7% | 67.9% |
| 11 | «95% доверительный интервал = вероятность 95%, что истинное значение внутри» | Различение частотного доверительного интервала и байесовского кредитного интервала |
| 5·6·7 | Решение задач совпадает с вопросами других глав | Новые вопросы на основе текста главы |

## Файлы

```
index.html                      목차
01_…html ~ 13_…html             회차 해설 (한 파일, 그림·데이터·코드 포함)
07m_midterm_review.html         중간 요약정리 및 퀴즈
13f_final_review.html           기말 요약정리 및 퀴즈
KG_00_registry.json             시리즈 지식 그래프 등록부 (개념 ID · 한영 이름)
assets/og_series.jpg            시리즈 공유 미리보기(목차 표지 1200×630)
assets/og/cover_*.jpg           페이지별 공유 미리보기 16장
docs/IMG_PROMPTS_all.md         그림 지시문 전체 70장 (시리즈 대표 표지 · 개별 표지 16 · 칸 그림 39 · 대결 그림 13, Genspark용)
docs/COVER_PROMPTS_series.md    표지 16장만 따로 모은 지시문
docs/IMG_00_index.md            이미지 제작 명세서와 매니페스트
src/                            페이지 데이터(pages/*.py)와 빌드 도구(build/, 대시보드는 build/dash.js)
src/build/tower.py·tower.js·tower.css  3D 본사 타워 첫 화면(층·부서·방 데이터와 그리기)
src/build/add_tower.py          빌드된 회차 HTML에 타워 블록만 넣거나 갈아 끼우기
src/build/home.py               목차 첫 화면(베이지안 해설·목차 카드·건물 썸네일)과 tower.html
```

## Пересобрать

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# fruitfly-lab-expressions 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 16쪽 생성
python3 src/build/add_tower.py        # (선택) 이미 빌드된 회차 HTML의 3D 타워 블록만 갈아 끼우기
python3 src/build/patch_home.py       # (선택) 이미 빌드된 index.html 첫 화면 고치기 + tower.html 만들기
python3 src/build/make_docs.py        # docs/ 생성 (src 기준 경로에 맞게 조정)
node src/build/check.js out/*.html    # 390·1280px 가로 넘침·콘솔 오류 점검 (Playwright)
```

## Источник

- Ан Сансун (2025). Курс лекций по байесовской статистике для специалистов по данным, главы 1–13, версия v2.1. Основной источник каждой страницы.
- Har bir mashg'ulotning fon adabiyoti (Bayes 1763, Metropolis 1953, Page·Brin 1999, Blei 2003, Gal·Ghahramani 2016 va boshqalar) har bir sahifa to'plamida CSL-JSON, BibTeX va RIS formatida berilgan; bibliografik tafsilotlar "tekshirish kerak" deb belgilangan.

---

Автор · Ан Сансун ([www.ahnboat.xyz](https://www.ahnboat.xyz)) · генеральный директор M-Robo

Имена, настройки и изображения персонажей (Доктор · ассистент (Хару) · Исследователь-дрозофила · АбаБот) принадлежат Ан Сансуну (физическому лицу) и не могут использоваться без разрешения. Изображения: набор персонажей 1.3 (fruitfly-lab-expressions @ 5269662), стажёрки Сия и Моа и зрители X1–X3 (@ 86d04ac).

---

<a id="vi"></a>

# Thống kê Bayes cho nhà khoa học dữ liệu — giải thích phòng thí nghiệm

![Tiến sĩ, trợ lý (Haru), Nhà nghiên cứu Ruồi giấm và AbaBot đang chỉ bản đồ khái niệm trong phòng thí nghiệm sáng sủa — ảnh bìa chuỗi](assets/og_series.jpg)

> Có thể học bằng con số cách bắt đầu từ niềm tin ban đầu và sửa dần khi bằng chứng đến không?

Chuỗi này dựng lại bản thảo bài giảng "Thống kê Bayes cho nhà khoa học dữ liệu" Chương 1–13 thành **trang giải thích phòng nghiên cứu dành cho độc giả không chuyên**. Tiến sĩ · trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt; trong các đối đầu, thực tập sinh Sia·Moa làm trọng tài, còn các thành viên X1·X2·X3 chưa công bố ngồi ở khán đài (mục "Các thành viên phòng nghiên cứu" ở mọi trang giới thiệu đủ chín thành viên; X1~X3 chỉ hiện khi nhấn nút 🔒).   Mọi thí nghiệm đều có thể chạy trực tiếp trên trình duyệt.

- **Xem ngay:** https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html

## Ngôn ngữ

Chuỗi này có sẵn bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html) |
<!-- /i18n:langtable -->

## Xem tòa nhà — Trụ sở P&E Global (3D)

Trang đầu của mỗi chương là trụ sở P&E Global ở Seoul của tập đoàn đa quốc gia giả định **P&E Global (Prior & Evidence Global)**. Mỗi chương là một phòng ban, và mỗi phòng ban là một tầng.

- **Mục lục (index):** Trang đầu là phần giải thích thống kê Bayes (xác suất tiên nghiệm × khả năng → xác suất hậu nghiệm, thí nghiệm tự sửa niềm tin, so sánh với thống kê tần suất, thẻ mục lục theo chương). Tòa nhà được liên kết qua ô **Tòa nhà** trong ảnh thu nhỏ ở phần mở đầu và thẻ ảnh "Tham quan tòa nhà".
- **Xem tòa nhà ([tower.html](tower.vi.html), sảnh):** Hiển thị toàn bộ tòa nhà ở dạng 3D. Nhấn tầng sẽ mở thẻ giới thiệu phòng ban; bảng chỉ dẫn từng tầng bên phải (như bảng thang máy) và giờ các chi nhánh (Seoul·London·New York·Singapore) giúp bạn lên tầng ngay.
- **Trang theo tầng:** Sau khi tầng đó sáng lên trong tòa nhà, nó được lấy ra ngoài và trở thành **mặt bằng tầng**. Mỗi phòng chính là một ô của tầng đó (quầy lễ tân = tóm tắt 3 dòng, phòng họp ①②③ = ô, phòng điều hành = bảng điều khiển, sảnh đối đầu, quầy tổng kết, phòng tài liệu). Người đi bộ di chuyển theo thứ tự quan sát, và nhấn vào phòng để đi xuống ô đó. Các nút thang máy ở dưới giúp chuyển sang tầng trên/dưới (trang trước/sau) và sảnh (mục lục).

| tầng | Phòng ban (chi nhánh hợp tác) | trang |
|---|---|---|
| R | Đài quan sát trên mái | Tóm tắt cuối kỳ và câu đố |
| 13F | Phòng chiến lược kinh doanh · Hội đồng quản trị (trụ sở Seoul) | 13 Dự án tổng hợp |
| 12F | Bộ phận vận hành cửa hàng toàn cầu (Dubai) | 12 Bayes phân cấp |
| 11F | Phòng AI truyền thông·thị giác (Paris) | 11 Thị giác máy tính |
| 10F | Trung tâm VOC toàn cầu (Tokyo) | 10 Xử lý ngôn ngữ tự nhiên |
| 9F | Phòng phân tích nhân quả trải nghiệm khách hàng (Toronto) | 09 Mạng Bayes |
| 8F | Chuỗi cung ứng·Lập kế hoạch chiến lược (Rotterdam) | 08 Monte Carlo |
| 7M | Sảnh kiểm tra giữa kỳ | Tóm tắt giữa kỳ và câu đố |
| 7F | Trung tâm hành trình khách hàng·CRM (Sydney) | 07 Chuỗi Markov |
| 6F | Bộ phận tín dụng·quản trị rủi ro (London) | 06 Rủi ro tài chính |
| 5F | Nhóm gợi ý cá nhân hóa (Singapore) | 05 Hệ thống gợi ý |
| 4F | Bộ phận tăng trưởng marketing (San Francisco) | 04 Kiểm định A/B |
| 3F | Trung tâm tin cậy·bảo mật (Dublin) | 03 Tư duy Bayes |
| 2F | Phòng chiến lược đầu tư (New York) | 02 Xác suất |
| 1F | Trung tâm nghiên cứu thị trường toàn cầu (Seoul · New York) | 01 Thống kê |
| L | Sảnh · Quầy lễ tân | Xem tòa nhà (tower.html) · Mục lục |

Phần 3D được vẽ bằng three.js (CDN jsdelivr). Nếu không tải được, bạn vẫn có thể di chuyển bằng bảng chỉ dẫn bên phải. Cấu hình công ty và chi nhánh chỉ là thiết lập minh họa.

## Cấu trúc (15 trang + mục lục)

| trang | Tiêu đề | Tự tay thử | Đối đầu |
|---|---|---|---|
| [index](index.vi.html) | Mục lục · **Thống kê Bayes là gì?** (tiên nghiệm·khả năng·hậu nghiệm, thí nghiệm sửa niềm tin, so sánh với thống kê tần suất) · Khảm bìa (15 trang + tòa nhà) · Thẻ mục lục theo từng buổi · **Ảnh thu nhỏ xem tòa nhà → [tower.html](tower.vi.html)** · Tập hợp điểm chính một dòng (39) · Bảng điều khiển tổng hợp · Sơ đồ khái niệm | — | — |
| [01](01_what_is_statistics.vi.html) | Thống kê học là gì? — Câu chuyện dữ liệu hằng ngày | Độ lệch chuẩn và hệ số biến thiên của tỷ lệ đánh bóng, 100 lần thăm dò ý kiến, số người mua bảo hiểm | 1.000 người ngẫu nhiên so với 20.000 người tự nguyện |
| [02](02_probability.vi.html) | Xác suất là gì? — Từ tung đồng xu đến đầu tư chứng khoán | Xác suất có điều kiện với bộ bài, hệ số tương quan và danh mục đầu tư, tung đồng xu 1.000 lần | Ngụy biện của con bạc |
| [03](03_bayesian_thinking.vi.html) | Tư duy Bayes — Trí tuệ của sự cập nhật | Lưới điểm 10.000 người, Naive Bayes cho thư rác, chuỗi bằng chứng tin giả | Tỷ lệ cơ sở |
| [04](04_ab_test.vi.html) | Phân tích dữ liệu khách hàng — Làm chủ kiểm định A/B | Phễu mua hàng, trung bình Bayes, phân phối Beta P(B>A) | Quyết định ngày đầu vs mẫu đủ lớn |
| [05](05_recommender.vi.html) | Bí mật của hệ thống gợi ý — Khoa học cá nhân hóa | Luật kết hợp, lượt nhấp vs thời gian xem, lọc cộng tác bằng cosine | Theo độ phổ biến vs lọc cộng tác |
| [06](06_financial_risk.vi.html) | Phân tích rủi ro tài chính — cách xử lý bất định | Tỷ số khả năng khoản vay, tin tức giả định, danh mục | Phân tán vs tập trung (có điều kiện) |
| [07](07_markov_chain.vi.html) | Chuỗi Markov — dự đoán biến đổi trạng thái | Phân phối chuẩn dừng, PageRank, giá trị vòng đời khách hàng | Doanh thu hiện tại vs tỷ lệ giữ chân |
| [07m](07m_midterm_review.vi.html) | **Tóm tắt giữa kỳ và câu đố** (buổi 1–7) | 32 câu hỏi trong giáo trình, 7 bài tính nghiệp vụ, điểm theo từng buổi | — |
| [08](08_monte_carlo.vi.html) | Mô phỏng Monte Carlo — Lời giải cho bài toán phức tạp | Giá trị P10·P50·P90, chuỗi cung ứng, π, MCMC | 100 lần so với 10.000 lần |
| [09](09_bayesian_network.vi.html) | Mạng Bayes — tìm quan hệ nhân quả | Phễu email, PPV chẩn đoán, lưới yếu tố hài lòng | Yếu tố gây nhiễu |
| [10](10_nlp_bayes.vi.html) | Xử lý ngôn ngữ tự nhiên — Phân tích Bayes cho dữ liệu văn bản | Cảm xúc đánh giá, khoảng tín dụng tỷ lệ dư luận, phán định chủ đề | Quy tắc một từ vs Naive Bayes |
| [11](11_bayesian_vision.vi.html) | Hình ảnh & truyền thông — Thị giác máy tính Bayes | Hậu xác suất hashtag, ma trận 2×2 X-ray, MC dropout | Dự đoán một lần vs xem độ dao động |
| [12](12_hierarchical_bayes.vi.html) | Phân tích dữ liệu doanh nghiệp — Mô hình Bayes phân cấp | Poisson, co lại theo cửa hàng·khu vực, hiệu chỉnh người đánh giá | Riêng lẻ vs phân cấp |
| [13](13_capstone.vi.html) | Dự án tổng hợp — Khoa học dữ liệu thực chiến | Phân khúc Dirichlet, A/B ứng dụng, kịch bản | Áp dụng ngay vs theo từng bước (có điều kiện) |
| [13f](13f_final_review.vi.html) | **Tóm tắt cuối kỳ và câu đố** (buổi 8–13) | 30 câu hỏi trong giáo trình, 6 bài tính nghiệp vụ, điểm theo từng buổi | — |

Kết quả đối đầu là Ruồi giấm thắng 7 · AbaBot thắng 4 · có điều kiện 2, được phân chia để không gây hiểu lầm rằng "cứ nghi ngờ là thắng".

## Cấu trúc của trang mỗi buổi (cho người không chuyên)

**Tòa nhà trụ sở 3D (đường đi tham quan theo mặt bằng tầng này)** → Bìa → Phần mở đầu → **Gửi người mới — trang này trong 3 dòng** (hướng dẫn đọc · mở rộng toàn bộ nội dung gấp) → Nhân vật → Vì sao chủ đề này → Bức tranh lớn → Ô ①②③ → **Bảng điều khiển nhìn nhanh** → Đối đầu → Tổng kết → Kết → Chỉ mục tri thức → Gói bản thể học·thư mục → Chân trang.

Mỗi ô (bản cập nhật 2026-11-11 cho người mới đọc): **Một điều cần mang đi từ ô này** (điểm chính một dòng) · **Vì sao dùng phương pháp này** (tình huống → hạn chế của phương pháp trước → lời giải → nói dễ hiểu) · **Trợ lý Haru hỏi thay bạn về công thức toán** (đơn nguyên toán phổ thông → bảng các mảnh công thức → thử một lần bằng số) · Trong đời thường | Theo thống kê · hội thoại trong ô · bảng thí nghiệm · lời giải và giới hạn của ô · (chỉ ô có mã) mã Python gấp lại · 2 câu hỏi kiểm tra.

**Bảng điều khiển động:** Mỗi trang buổi 1–13 có một bảng điều khiển tập hợp mô hình cốt lõi của buổi đó trên một màn hình (thanh trượt · ▶ phát · 4 thẻ số · 2 hình vẽ · diễn giải). Trong bảng điều khiển tổng hợp ở mục lục, bạn có thể chuyển qua 13 buổi bằng các nút. Toàn bộ nền màn hình là màu trắng.

Mỗi trang là một tệp và mở được mà không cần tệp ngoài (chỉ phông chữ từ Google Fonts). Bạn cũng có thể tải về và nhấp đúp để mở.

## Dữ liệu và độ chính xác

- Dữ liệu của mọi thí nghiệm·đối đầu là **mô hình minh họa đã cố định hạt giống** và không phải dữ liệu thật. Mỗi hình có con dấu "Giá trị ví dụ" và "Mô hình minh họa".
- Trong các con số về doanh nghiệp·nền tảng mà giáo trình trích dẫn, những số không xác minh được nguồn thì không được dùng, hoặc được đánh dấu "trích từ giáo trình".
- Các buổi tài chính (2·6·8) và trang tóm tắt **chỉ mang tính giáo dục và không phải tư vấn đầu tư.**
- Mọi con số đều đã được tính lại, và những chỗ khác với dữ liệu gốc được ghi ở chân trang mỗi trang với nội dung **"Chỗ dùng khác dữ liệu gốc"**, dạng "A trong dữ liệu gốc được đổi thành B trên trang này". Các mục chính:

| Buổi | Dữ liệu gốc | Trong loạt này |
|---|---|---|
| 1·10 | Câu chữ mục tiêu·nội dung học thuộc khóa/buổi khác | Đổi theo nội dung bài |
| 3 | Xác suất thư rác hai từ 94.8% | 76.8% (tính theo Naive Bayes) |
| 4 | P(B>A) 98.7% | 99.1% (tính lại theo phân phối Beta), "khoảng tin cậy" → "khoảng tín dụng" |
| 6 | Xác suất vỡ nợ khoản vay 1.8%, duyệt | 2.5%, vượt chuẩn → thẩm định thêm |
| 6 | ρ = −0.5 rủi ro hai tài sản "khoảng 10%" | 7.5% |
| 7 | Phân phối chuẩn thời tiết 45·35·20% | Mỗi loại 1/3 (ma trận xác suất kép) |
| 7 | CLV 183.000 won | 141.900 won (tính lại làm rõ bảng chuyển trạng thái) |
| 8 | Doanh thu năm trung bình $1.6M | $1.83M |
| 9 | PPV (tỷ lệ mắc 10%) 68.7% | 67.9% |
| 11 | "Khoảng tin cậy 95% = xác suất 95% chứa giá trị thật" | Phân biệt khoảng tin cậy tần suất và khoảng tín dụng Bayes |
| 5·6·7 | Bài giải trùng với câu hỏi của buổi khác | Câu hỏi mới lấy từ nội dung buổi |

## Tệp

```
index.html                      목차
01_…html ~ 13_…html             회차 해설 (한 파일, 그림·데이터·코드 포함)
07m_midterm_review.html         중간 요약정리 및 퀴즈
13f_final_review.html           기말 요약정리 및 퀴즈
KG_00_registry.json             시리즈 지식 그래프 등록부 (개념 ID · 한영 이름)
assets/og_series.jpg            시리즈 공유 미리보기(목차 표지 1200×630)
assets/og/cover_*.jpg           페이지별 공유 미리보기 16장
docs/IMG_PROMPTS_all.md         그림 지시문 전체 70장 (시리즈 대표 표지 · 개별 표지 16 · 칸 그림 39 · 대결 그림 13, Genspark용)
docs/COVER_PROMPTS_series.md    표지 16장만 따로 모은 지시문
docs/IMG_00_index.md            이미지 제작 명세서와 매니페스트
src/                            페이지 데이터(pages/*.py)와 빌드 도구(build/, 대시보드는 build/dash.js)
src/build/tower.py·tower.js·tower.css  3D 본사 타워 첫 화면(층·부서·방 데이터와 그리기)
src/build/add_tower.py          빌드된 회차 HTML에 타워 블록만 넣거나 갈아 끼우기
src/build/home.py               목차 첫 화면(베이지안 해설·목차 카드·건물 썸네일)과 tower.html
```

## Dựng lại

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# fruitfly-lab-expressions 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 16쪽 생성
python3 src/build/add_tower.py        # (선택) 이미 빌드된 회차 HTML의 3D 타워 블록만 갈아 끼우기
python3 src/build/patch_home.py       # (선택) 이미 빌드된 index.html 첫 화면 고치기 + tower.html 만들기
python3 src/build/make_docs.py        # docs/ 생성 (src 기준 경로에 맞게 조정)
node src/build/check.js out/*.html    # 390·1280px 가로 넘침·콘솔 오류 점검 (Playwright)
```

## Nguồn

- Ahn Sangsun (2025). Bản thảo bài giảng Thống kê Bayes cho nhà khoa học dữ liệu, buổi 1–13 v2.1. Nguồn chính của mỗi trang.
- Har bir mashg'ulotning fon adabiyoti (Bayes 1763, Metropolis 1953, Page·Brin 1999, Blei 2003, Gal·Ghahramani 2016 va boshqalar) har bir sahifa to'plamida CSL-JSON, BibTeX va RIS formatida berilgan; bibliografik tafsilotlar "tekshirish kerak" deb belgilangan.

---

Tác giả · Ahn Sangsun ([www.ahnboat.xyz](https://www.ahnboat.xyz)) · Giám đốc điều hành M-Robo

Tên, thiết lập và bản quyền hình vẽ của các nhân vật (Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot) thuộc về Ahn Sangsun (cá nhân) và không được dùng khi chưa có phép. Hình vẽ: Bộ nhân vật 1.3 (fruitfly-lab-expressions @ 5269662), thực tập sinh Sia·Moa và khán giả X1~X3 (@ 86d04ac).

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Байесовская статистика для специалистов по данным — лабораторный разбор

![Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот в светлой лаборатории указывают на карту понятий — обложка серии](assets/og_series.jpg)

> Можно ли научиться в числах тому, как, начав с исходного убеждения, менять его по мере поступления новых доказательств?

Серия — это «лабораторный разбор» конспектов «Байесовская статистика для специалистов по данным» (уроки 1–13), переработанный для читателей без технического бэкграунда. Ведут Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот; в поединках судьями выступают стажёры Сия и Моа, а девять сотрудников лаборатории, включая секретных X1, X2, X3 (откроются по кнопке 🔒), сидят в зрительном зале (все они представлены в разделе «Знакомство с сотрудниками» на каждой странице). Все эксперименты можно запустить в браузере.

- **Открыть сразу:** https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html

## Язык

Серия доступна на корейском (оригинал) и шести переводах.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на переводную версию. Если вы открыли переводной адрес напрямую, он откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу, например, `?lang=en`.
- Файлы переводов имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html) |
<!-- /i18n:langtable -->

## Осмотр здания — головной офис P&E Global (3D)

Первый экран страниц уроков — это вымышленный головной офис **P&E Global (Prior & Evidence Global)**, международной компании. Один урок — один отдел, один отдел — один этаж.

- **Оглавление (index):** первый экран — это обзор байесовской статистики (априорная вероятность × правдоподобие → апостериорная вероятность, интерактивный эксперимент с пересмотром убеждений, сравнение с частотным подходом, карточки уроков). Здание открывается через плитку «Здание» в мозаике вступления и через миниатюру «Осмотр здания».
- **Осмотр здания ([tower.html](tower.ru.html), холл):** показывает всё здание в 3D. Нажмите на этаж — откроется карточка отдела; справа **табличка этажей** (как в лифте) и время в мировых филиалах (Сеул, Лондон, Нью-Йорк, Сингапур) помогут быстро подняться.
- **Страница этажа:** после того как этаж здания засиял, его выносят наружу и он становится **планом этажа**. Каждая комната — это отдельная секция (стойка ресепшн = сводка в 3 строках, переговорные ①②③ = секции, пульт = дашборд, зал поединков, стол итогов, архив). Ходите по ним в том порядке, в каком их осматривает посетитель; нажмите на комнату — и вы спуститесь в эту секцию. Кнопки лифта внизу переносят на этаж выше и ниже (предыдущая и следующая глава) и в вестибюль (оглавление).

| этаж | Отдел (отделение-партнёр) | стр. |
|---|---|---|
| R | Смотровая площадка на крыше | Итоговое резюме и тест |
| 13F | Стратегический отдел · Совет директоров (головной офис, Сеул) | 13 Комплексный проект |
| 12F | Глобальный отдел управления магазинами (Дубай) | 12 Иерархический байесовский анализ |
| 11F | Лаборатория медиа и ИИ для зрения (Париж) | 11 Компьютерное зрение |
| 10F | Глобальный центр VOC (Токио) | 10 Обработка естественного языка |
| 9F | Лаборатория причинного анализа клиентского опыта (Торонто) | 09 Байесовские сети |
| 8F | Отдел цепочек поставок и стратегического планирования (Роттердам) | 08 Монте-Карло |
| 7M | Лаунж промежуточной проверки | Промежуточное резюме и квиз |
| 7F | Центр клиентского пути и CRM (Сидней) | 07 Марковские цепи |
| 6F | Управление кредитами и рисками (Лондон) | 06 Финансовый риск |
| 5F | Команда персонализированных рекомендаций (Сингапур) | 05 Рекомендательные системы |
| 4F | Блок growth-маркетинга (Сан-Франциско) | 04 A/B-тесты |
| 3F | Центр доверия и безопасности (Дублин) | 03 Байесовское мышление |
| 2F | Отдел инвестиционной стратегии (Нью-Йорк) | 02 Вероятность |
| 1F | Глобальный центр маркетинговых исследований (Сеул · Нью-Йорк) | 01 Статистика |
| L | Вестибюль · стойка ресепшн | Просмотр здания (tower.html) · оглавление |

3D рисуется с помощью three.js (CDN jsdelivr). Если его не удаётся загрузить, перемещаться можно и только по указателю справа. Настройки компании и отделений — вымышленные, для объяснения.

## Состав (15 страниц + оглавление)

| стр. | Название | Попробуйте сами | Поединок |
|---|---|---|---|
| [index](index.ru.html) | Оглавление · **Что такое байесовская статистика?** (априорное, правдоподобие, апостериорное; эксперимент с исправлением убеждений; сравнение с частотным подходом) · мозаика обложки (15 страниц + здание) · карточки оглавления по главам · **миниатюра обзора здания → [tower.html](tower.ru.html)** · сборник ключевых мыслей в одну строку (39) · сводный дашборд · схема понятий | — | — |
| [01](01_what_is_statistics.ru.html) | Что такое статистика? — истории из повседневных данных | Стандартное отклонение и коэффициент вариации средних бэттинга, 100 опросов, число застрахованных | 1 000 случайных людей против 20 000 добровольцев |
| [02](02_probability.ru.html) | Что такое вероятность? — от бросания монеты до инвестиций в акции | Условная вероятность по картам, корреляция и портфель, 1 000 бросков монеты | Ошибка игрока |
| [03](03_bayesian_thinking.ru.html) | Байесовский подход — мудрость обновления | Точечная сетка на 10 000 человек, наивный байес для спама, цепочка улик фейковых новостей | Базовая частота |
| [04](04_ab_test.ru.html) | Анализ клиентских данных — освоение A/B-тестов | Воронка покупок, байесовское среднее, бета-распределение P(B>A) | Решение в первый день против достаточной выборки |
| [05](05_recommender.ru.html) | Секрет рекомендательных систем — наука персонализации | Правила ассоциаций, клик против времени просмотра, коллаборативная фильтрация по косинусу | По популярности против коллаборативной фильтрации |
| [06](06_financial_risk.ru.html) | Анализ финансовых рисков — как работать с неопределённостью | Отношение правдоподобий для кредита, гипотетические новости, портфель | Диверсификация против концентрации (условная) |
| [07](07_markov_chain.ru.html) | Цепь Маркова — прогноз изменения состояний | Стационарное распределение, PageRank, пожизненная ценность клиента | Текущая выручка против удержания |
| [07m](07m_midterm_review.ru.html) | **Промежуточное резюме и тест** (главы 1–7) | 32 вопроса из учебного пособия, 7 рабочих расчётов, баллы по главам | — |
| [08](08_monte_carlo.ru.html) | Монте-Карло-симуляция — решение сложных задач | Ценность P10·P50·P90, цепочка поставок, π, MCMC | 100 раз против 10 000 раз |
| [09](09_bayesian_network.ru.html) | Байесовская сеть — поиск причинных связей | Воронка email-рассылки, диагностический PPV, сеть факторов удовлетворённости | Смешивающий фактор |
| [10](10_nlp_bayes.ru.html) | Обработка естественного языка — байесовский анализ текстовых данных | Тональность отзывов, доверительный интервал доли мнений, определение темы | Правило по одному слову против наивного байеса |
| [11](11_bayesian_vision.ru.html) | Изображения и медиа — байесовское компьютерное зрение | Апостериорная вероятность хэштега, 2×2 для рентгена, MC-dropout | Одно предсказание против просмотра разброса |
| [12](12_hierarchical_bayes.ru.html) | Анализ бизнес-данных — иерархическая байесовская модель | Пуассон, сжатие по магазинам и регионам, калибровка оценщиков | Отдельно против иерархии |
| [13](13_capstone.ru.html) | Итоговый проект — практическая наука о данных | Сегментация по Дирихле, A/B для приложения, сценарии | Сразу применить против пошагового (условная) |
| [13f](13f_final_review.ru.html) | **Итоговое резюме и тест** (главы 8–13) | 30 вопросов из учебного пособия, 6 рабочих расчётов, баллы по главам | — |

Итоги поединка: дрозофила победила 7 раз, АбаБот — 4, условных — 2, поэтому разделено так, чтобы не возникло ошибочного вывода, что «достаточно сомневаться, чтобы выиграть».

## Структура страницы каждой главы (для неспециалистов)

**3D-башня головного офиса (план этого этажа и порядок осмотра)** → обложка → вступление → **Тем, кто здесь впервые — эта страница в 3 строках** (путеводитель по чтению · раскрыть всё) → персонажи → почему эта тема → общая картина → секции ①②③ → **дашборд одним взглядом** → поединок → итоги → финал → индекс знаний → пакет онтологии и библиографии → подвал.

В каждой секции (обновление 2026-11-11 для начинающих): **одна вещь, которую стоит забрать из этой секции** (ключевая мысль в одну строку) · **зачем нужен этот метод** (проблема → ограничение предыдущего метода → решение → проще говоря) · **ассистент, которому трудно с формулами, спрашивает за вас** (тема школьной математики → таблица частей формулы → разбор на числах) · В быту | В статистике · диалог секции · панель экспериментов · разбор и ограничения секции · (только для секций с кодом) свёрнутый код Python · 2 вопроса для проверки.

**Динамические дашборды:** на каждой странице глав 1–13 есть дашборд с ключевыми моделями главы на одном экране (ползунки · ▶ воспроизведение · 4 числовые карточки · 2 графика · интерпретация). В сводном дашборде оглавления кнопками глав можно переключаться между 13 вариантами. Все экраны на белом фоне.

Каждая страница — один файл, открывается без внешних файлов (только шрифты Google Fonts). Можно скачать и открыть двойным щелчком.

## Данные и точность

- Данные всех экспериментов и поединков — **модели для объяснения с фиксированным seed**, а не реальные данные. На каждом графике стоит пометка «примерные значения», «модель для объяснения».
- Числа о компаниях и платформах из учебного пособия, источник которых не удалось проверить, не использованы или помечены «цитата из пособия».
- Финансовые главы (2·6·8) и итоговые страницы — **для обучения, не инвестиционная консультация.**
- Все числа пересчитаны заново; места, где текст отличается от исходника, записаны в подвале каждой страницы под заголовком **«Где я отошёл от исходника»** в виде «в исходнике A, на этой странице — B». Основные пункты:

| Урок | Исходник | В этой серии |
|---|---|---|
| 1·10 | Фразы о целях и содержании обучения из другого курса/главы | Заменено на содержание основного текста |
| 3 | Вероятность спама для двух слов 94,8% | 76,8% (расчёт наивного байеса) |
| 4 | P(B>A) 98.7% | 99,1% (пересчёт бета-распределением), «доверительный интервал» → «кредитный интервал» |
| 6 | Вероятность просрочки кредита 1,8%, одобрено | 2,5%, выше порога → дополнительная проверка |
| 6 | ρ = −0,5, риск двух активов «около 10%» | 7.5% |
| 7 | Нормальное распределение погоды 45·35·20% | По 1/3 (дважды стохастическая матрица) |
| 7 | CLV 183 000 вон | 141 900 вон (пересчитано с раскрытием таблицы переходов) |
| 8 | Средняя годовая выручка $1,6M | $1.83M |
| 9 | PPV (распространённость 10%) 68,7% | 67.9% |
| 11 | «95% доверительный интервал = вероятность 95%, что истинное значение внутри» | Различение частотного доверительного интервала и байесовского кредитного интервала |
| 5·6·7 | Решение задач совпадает с вопросами других глав | Новые вопросы на основе текста главы |

## Файлы

```
index.html                      목차
01_…html ~ 13_…html             회차 해설 (한 파일, 그림·데이터·코드 포함)
07m_midterm_review.html         중간 요약정리 및 퀴즈
13f_final_review.html           기말 요약정리 및 퀴즈
KG_00_registry.json             시리즈 지식 그래프 등록부 (개념 ID · 한영 이름)
assets/og_series.jpg            시리즈 공유 미리보기(목차 표지 1200×630)
assets/og/cover_*.jpg           페이지별 공유 미리보기 16장
docs/IMG_PROMPTS_all.md         그림 지시문 전체 70장 (시리즈 대표 표지 · 개별 표지 16 · 칸 그림 39 · 대결 그림 13, Genspark용)
docs/COVER_PROMPTS_series.md    표지 16장만 따로 모은 지시문
docs/IMG_00_index.md            이미지 제작 명세서와 매니페스트
src/                            페이지 데이터(pages/*.py)와 빌드 도구(build/, 대시보드는 build/dash.js)
src/build/tower.py·tower.js·tower.css  3D 본사 타워 첫 화면(층·부서·방 데이터와 그리기)
src/build/add_tower.py          빌드된 회차 HTML에 타워 블록만 넣거나 갈아 끼우기
src/build/home.py               목차 첫 화면(베이지안 해설·목차 카드·건물 썸네일)과 tower.html
```

## Пересобрать

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# fruitfly-lab-expressions 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 16쪽 생성
python3 src/build/add_tower.py        # (선택) 이미 빌드된 회차 HTML의 3D 타워 블록만 갈아 끼우기
python3 src/build/patch_home.py       # (선택) 이미 빌드된 index.html 첫 화면 고치기 + tower.html 만들기
python3 src/build/make_docs.py        # docs/ 생성 (src 기준 경로에 맞게 조정)
node src/build/check.js out/*.html    # 390·1280px 가로 넘침·콘솔 오류 점검 (Playwright)
```

## Источник

- Ан Сансун (2025). Курс лекций по байесовской статистике для специалистов по данным, главы 1–13, версия v2.1. Основной источник каждой страницы.
- Фоновые источники по сериям (Bayes 1763, Metropolis 1953, Page·Brin 1999, Blei 2003, Gal·Ghahramani 2016 и др.) включены в файлы CSL-JSON, BibTeX и RIS на каждой странице; сведения о библиографии помечены как «требует проверки».

---

Автор · Ан Сансун ([www.ahnboat.xyz](https://www.ahnboat.xyz)) · генеральный директор M-Robo

Имена, настройки и изображения персонажей (Доктор · ассистент (Хару) · Исследователь-дрозофила · АбаБот) принадлежат Ан Сансуну (физическому лицу) и не могут использоваться без разрешения. Изображения: набор персонажей 1.3 (fruitfly-lab-expressions @ 5269662), стажёрки Сия и Моа и зрители X1–X3 (@ 86d04ac).

---

<a id="en"></a>

# Bayesian Statistics for Data Scientists — Lab Commentary

![Series cover: Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot in a bright lab pointing at a concept map](assets/og_series.jpg)

> Can we learn to start from a prior belief and revise it, using numbers, each time new evidence arrives?

This series remakes the lecture manuscripts "Bayesian Statistics for Data Scientists," Sessions 1–13, as **lab guide pages for non-specialist readers**. The Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot guide you; in the showdowns, interns Sia and Moa act as judges, and the not-yet-revealed members X1, X2, and X3 sit in the gallery (all pages' "lab members" introductions feature nine members, and X1–X3 appear only when you press the 🔒 button). Every experiment can be run directly in your browser.

- **Open now:** https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html

## Languages

This series is available in the Korean original and six foreign-language editions.

- How to choose: Pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Automatic switching: On your first visit to a Korean page, if your browser language is supported, you are moved to that language edition. If you enter through a translated address, it opens as is.
- Append `?lang=en` to the end of the address to open directly in that language.
- Language edition files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open now |
|---|---|---|
| 한국어 | `index.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.html) |
| English | `index.en.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html) |
| 中文 | `index.zh.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html) |
| 日本語 | `index.ja.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html) |
| Русский | `index.ru.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html) |
<!-- /i18n:langtable -->

## Building view — P&E Global headquarters tower (3D)

The first screen of each session page is the Seoul headquarters tower of the fictional multinational **P&E Global (Prior & Evidence Global)**. One session is one department, and one department is one floor.

- **Contents (index):** The first screen is the Bayesian statistics guide (prior × likelihood → posterior, a hands-on belief-revision experiment, comparison with frequentism, and session index cards). The building is linked from the **Building** tile in the header thumbnail mosaic and the "Tour the building" thumbnail card.
- **Building view ([tower.html](tower.en.html), lobby):** Shows the whole building in 3D. Tap a floor to open its department guide card, and use the **floor directory** on the right (like an elevator panel) and the overseas office times (Seoul, London, New York, Singapore) to go straight to any floor.
- **Round page:** Once that floor lights up in the building, it's pulled out as a **floor plan**. Each room is a section of that round (the info desk = 3-line summary, meeting rooms ①②③ = sections, the situation room = dashboard, the showdown hall, the wrap-up desk, the archive). You move in the order a visitor would look around, and tapping a room takes you down into that section. The elevator buttons at the bottom move you up or down a floor (the previous and next rounds) or back to the lobby (the table of contents).

| Floor | Department (partner branch) | Page |
|---|---|---|
| R | Rooftop observatory | Final review summary and quiz |
| 13F | Strategy office & Board (Seoul HQ) | 13 Capstone project |
| 12F | Global store operations (Dubai) | 12 Hierarchical Bayes |
| 11F | Media & vision AI lab (Paris) | 11 Computer vision |
| 10F | Global VOC center (Tokyo) | 10 Natural language processing |
| 9F | Customer experience causal analysis (Toronto) | 09 Bayesian networks |
| 8F | Supply chain & strategy planning (Rotterdam) | 08 Monte Carlo |
| 7M | Midterm check lounge | Midterm summary and quiz |
| 7F | Customer journey & CRM center (Sydney) | 07 Markov chains |
| 6F | Credit & risk management (London) | 06 Financial risk |
| 5F | Personalized recommendation team (Singapore) | 05 Recommender systems |
| 4F | Growth marketing (San Francisco) | 04 A/B testing |
| 3F | Trust & security center (Dublin) | 03 Bayesian thinking |
| 2F | Investment strategy office (New York) | 02 Probability |
| 1F | Global market research center (Seoul · New York) | 01 Statistics |
| L | Lobby · info desk | Building view (tower.html) · table of contents |

The 3D view is drawn with three.js (jsdelivr CDN). If it fails to load, you can still navigate using the sign on the right. The company and branch settings are fictional examples for explanation.

## Structure (15 pages + table of contents)

| Page | Title | Try it yourself | Showdown |
|---|---|---|---|
| [index](index.en.html) | Table of contents · **What is Bayesian statistics?** (prior, likelihood, posterior; belief-updating experiment; comparison with frequentism) · cover mosaic (15 pages + building) · per-round contents cards · **building walkthrough thumbnail → [tower.html](tower.en.html)** · one-line key takeaways (39) · overall dashboard · concept flow | — | — |
| [01](01_what_is_statistics.en.html) | What is statistics? A story about data in everyday life | Standard deviation and coefficient of variation of batting averages, 100 opinion polls, number of insurance customers | Random 1,000 people vs 20,000 volunteers |
| [02](02_probability.en.html) | What is probability? From coin tossing to stock investing | Conditional probability with cards, correlation and portfolios, 1,000 coin flips | Gambler's fallacy |
| [03](03_bayesian_thinking.en.html) | The Bayesian way of thinking — the wisdom of updating | A 10,000-point grid, Naive Bayes for spam, a chain of evidence for fake news | Base rate |
| [04](04_ab_test.en.html) | Customer data analysis — mastering A/B testing | Purchase funnel, Bayesian averages, Beta distribution P(B>A) | Deciding on day one vs enough sample |
| [05](05_recommender.en.html) | The secret of recommender systems — the science of personalization | Association rules, clicks vs watch time, cosine collaborative filtering | Popularity ranking vs collaborative filtering |
| [06](06_financial_risk.en.html) | Financial risk analysis — how to handle uncertainty | Likelihood ratio for loans, hypothetical news, portfolios | Diversification vs concentration (conditional) |
| [07](07_markov_chain.en.html) | Markov chains: predicting state changes | Stationary distribution, PageRank, customer lifetime value | Current sales vs retention rate |
| [07m](07m_midterm_review.en.html) | **Midterm summary and quiz** (rounds 1 to 7) | 32 textbook questions, 7 practical calculation problems, scores per round | — |
| [08](08_monte_carlo.en.html) | Monte Carlo simulation — a solution for complex problems | Value P10, P50, P90, supply chain, π, MCMC | 100 times vs 10,000 times |
| [09](09_bayesian_network.en.html) | Bayesian networks — finding causal relationships | Email funnel, diagnostic PPV, a web of satisfaction factors | Confounding factor |
| [10](10_nlp_bayes.en.html) | Natural language processing — Bayesian analysis of text data | Review sentiment, credible intervals for opinion shares, topic judgment | Single-word rules vs Naive Bayes |
| [11](11_bayesian_vision.en.html) | Images & media: Bayesian computer vision | Posterior probability of hashtags, X-ray 2×2, MC dropout | One prediction vs watching the fluctuation |
| [12](12_hierarchical_bayes.en.html) | Corporate data analysis — hierarchical Bayesian models | Poisson, shrinkage across stores and regions, rater calibration | Separately vs hierarchically |
| [13](13_capstone.en.html) | Capstone project — practical data science | Dirichlet segmentation, app A/B, scenarios | Apply right away vs step by step (conditional) |
| [13f](13f_final_review.en.html) | **Final summary and quiz** (rounds 8 to 13) | 30 textbook questions, 6 practical calculation problems, scores per round | — |

The showdown results are split into Fruit Fly wins 7 · AbaBot wins 4 · conditional 2, so no one walks away thinking "just doubting always wins."

## Structure of each round page (for non-specialists)

**3D headquarters tower (this floor plan and the walkthrough order)** → cover → hero → **For first-time visitors: this page in 3 lines** (reading guide · expand all folded content) → characters → why this topic → the big picture → sections ①②③ → **dashboard at a glance** → showdown → wrap-up → outro → knowledge index → ontology & bibliography package → footer.

For each section (beginner-reader revision of 2026-11-11): **one thing to take from this section** (one-line takeaway) · **why this method** (the problem → the limits of the previous method → the solution → in plain words) · **the Assistant asks on behalf of anyone who struggles with math formulas** (school math unit → table of formula pieces → try it once with numbers) · everyday analogy | in statistics · section dialogue · experiment panel · worked solution and this section's limits · (only for sections with code) folded Python code · two check questions.

**Dynamic dashboards:** each round page from 1 to 13 has a dashboard that gathers that round's core model on one screen (sliders · ▶ play · four number cards · two charts · interpretation). In the overall dashboard in the table of contents, you can switch among the 13 rounds with round buttons. All screens have a white background.

Each page is a single file that opens without any external files (only the fonts come from Google Fonts). You can also download it and double-click to open.

## Data and accuracy

- All experiment and showdown data are **explanatory models with fixed seeds** and are not real data. Every chart carries an "example values" or "explanatory model" stamp.
- For company and platform figures cited in the textbook whose sources I could not confirm, I either left them out or marked them "cited in textbook."
- The finance rounds (2, 6, 8) and the summary pages are **for education only and are not investment advice.**
- All figures were recalculated, and where they differ from the source, the footer of each page carries a **"where this differs from the source"** note stating "the source's A is changed to B on this page." Key items:

| Round | Source | This series |
|---|---|---|
| 1·10 | Learning objectives and content wording from other courses/rounds | Changed to match the body content |
| 3 | Two-word spam probability 94.8% | 76.8% (Naive Bayes calculation) |
| 4 | P(B>A) 98.7% | 99.1% (recalculated with Beta distribution), "confidence interval" → "credible interval" |
| 6 | Loan default probability 1.8%, approved | 2.5%, above threshold → additional review |
| 6 | ρ = −0.5, two-asset risk "about 10%" | 7.5% |
| 7 | Weather stationary distribution 45·35·20% | 1/3 each (doubly stochastic matrix) |
| 7 | CLV 183,000 won | 141,900 won (recalculated after revealing the transition table) |
| 8 | Average annual sales $1.6M | $1.83M |
| 9 | PPV (prevalence 10%) 68.7% | 67.9% |
| 11 | "95% confidence interval = 95% probability the true value is inside" | Distinguish frequentist confidence intervals from Bayesian credible intervals |
| 5·6·7 | Problem-solving matched questions from other rounds | New questions written from the round body |

## Files

```
index.html                      목차
01_…html ~ 13_…html             회차 해설 (한 파일, 그림·데이터·코드 포함)
07m_midterm_review.html         중간 요약정리 및 퀴즈
13f_final_review.html           기말 요약정리 및 퀴즈
KG_00_registry.json             시리즈 지식 그래프 등록부 (개념 ID · 한영 이름)
assets/og_series.jpg            시리즈 공유 미리보기(목차 표지 1200×630)
assets/og/cover_*.jpg           페이지별 공유 미리보기 16장
docs/IMG_PROMPTS_all.md         그림 지시문 전체 70장 (시리즈 대표 표지 · 개별 표지 16 · 칸 그림 39 · 대결 그림 13, Genspark용)
docs/COVER_PROMPTS_series.md    표지 16장만 따로 모은 지시문
docs/IMG_00_index.md            이미지 제작 명세서와 매니페스트
src/                            페이지 데이터(pages/*.py)와 빌드 도구(build/, 대시보드는 build/dash.js)
src/build/tower.py·tower.js·tower.css  3D 본사 타워 첫 화면(층·부서·방 데이터와 그리기)
src/build/add_tower.py          빌드된 회차 HTML에 타워 블록만 넣거나 갈아 끼우기
src/build/home.py               목차 첫 화면(베이지안 해설·목차 카드·건물 썸네일)과 tower.html
```

## Rebuild

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# fruitfly-lab-expressions 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 16쪽 생성
python3 src/build/add_tower.py        # (선택) 이미 빌드된 회차 HTML의 3D 타워 블록만 갈아 끼우기
python3 src/build/patch_home.py       # (선택) 이미 빌드된 index.html 첫 화면 고치기 + tower.html 만들기
python3 src/build/make_docs.py        # docs/ 생성 (src 기준 경로에 맞게 조정)
node src/build/check.js out/*.html    # 390·1280px 가로 넘침·콘솔 오류 점검 (Playwright)
```

## Sources

- Ahn Sangsun (2025). Lecture manuscript v2.1 for Bayesian Statistics for Data Scientists, Rounds 1 to 13. The main source for each page.
- Фоновые источники по сериям (Bayes 1763, Metropolis 1953, Page·Brin 1999, Blei 2003, Gal·Ghahramani 2016 и др.) включены в файлы CSL-JSON, BibTeX и RIS на каждой странице; сведения о библиографии помечены как «требует проверки».

---

Written by Ahn Sangsun ([www.ahnboat.xyz](https://www.ahnboat.xyz)) · CEO, M-Robo Inc.

The names, settings, and artwork of the characters (the Doctor · the Assistant (Haru) · the Fruit Fly Researcher · AbaBot) are copyrighted by Ahn Sangsun (individual) and may not be used without permission. Artwork: Character Pack 1.3 (fruitfly-lab-expressions @ 5269662), Intern Sia and Moa and audience members X1 to X3 (@ 86d04ac).

---

<a id="zh"></a>

# 数据科学家的贝叶斯统计学 — 研究室解说

![博士、助手（Haru）、果蝇研究员、算盘宝在明亮的实验室中指着概念图的系列封面](assets/og_series.jpg)

> 能否从初始信念出发，学会用数字来逐步修正——每当新证据到来？

这是将讲义原稿《面向数据科学家的贝叶斯统计学》第1~13讲重新制作成**面向非专业读者的实验室解说页面**的系列。由博士、助手（Haru）、果蝇研究员和算盘宝主持；在对决中，实习生西娅、茉雅担任裁判，尚未公开的成员 X1、X2、X3 坐在观众席（每页的“实验室成员”介绍中会出现这九位成员，X1~X3 需按 🔒 按钮才能看到）。所有实验都可以在浏览器中直接操作。

- **直接访问：** https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html

## 语言

本系列提供韩语原版和6种外语版本。

- 选择方法：在页面顶部菜单的🌐语言选择框，或右下角的🌐横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为支持的语言，则会切换到该语言版本。通过译文地址访问时则直接打开。
- 在地址末尾添加 `?lang=en` 等参数即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接访问 |
|---|---|---|
| 한국어 | `index.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.html) |
| English | `index.en.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html) |
| 中文 | `index.zh.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html) |
| 日本語 | `index.ja.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html) |
| Русский | `index.ru.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html) |
<!-- /i18n:langtable -->

## 大楼视图——P&E 全球总部大楼（3D）

每讲页面的首屏是虚构跨国企业 **P&E Global（Prior & Evidence Global）** 的首尔总部大楼。一讲对应一个部门，一个部门对应一层。

- **目录（index）：** 首屏为贝叶斯统计解说（先验概率 × 似然 → 后验概率、亲自体验修正信念的实验、与频率学派的比较、各讲目录卡片）。大楼视图可通过首页缩略图拼贴中的**大楼**栏目及“以大楼浏览”缩略图卡片进入。
- **大楼视图（[tower.html](tower.zh.html)，大堂）：** 以3D展示整栋大楼。点击楼层即可打开部门说明卡，右侧**楼层导览牌**（电梯指示牌）与全球分公司时间（首尔、伦敦、纽约、新加坡）可直接上楼。
- **回次页面：** 从楼里点亮该层后被取出，成为**层平面图**。每个房间就是该页的一个区块（咨询台=3行摘要，会议室①②③=区块，指挥室=仪表盘，对决厅，整理台，资料室）。沿着行走者观看的顺序移动，点击房间即可下到该区块。下方电梯按钮可切换到上下楼层（前后回次）和大堂（目录）。

| 层 | 部门（协作分公司） | 页 |
|---|---|---|
| R | 楼顶观景台 | 期末总结与测验 |
| 13F | 经营战略室 · 董事会（首尔总部） | 13 综合项目 |
| 12F | 全球门店运营本部（迪拜） | 12 分层贝叶斯 |
| 11F | 媒体·视觉AI实验室（巴黎） | 11 计算机视觉 |
| 10F | 全球VOC中心（东京） | 10 自然语言处理 |
| 9F | 客户体验因果分析室（多伦多） | 09 贝叶斯网络 |
| 8F | 供应链·战略规划室（鹿特丹） | 08 蒙特卡洛 |
| 7M | 中期检查休息室 | 中期总结与测验 |
| 7F | 客户旅程·CRM中心（悉尼） | 07 马尔可夫链 |
| 6F | 信贷·风险管理本部（伦敦） | 06 金融风险 |
| 5F | 个性化推荐组（新加坡） | 05 推荐系统 |
| 4F | 增长营销本部（旧金山） | 04 A/B测试 |
| 3F | 信任·安全中心（都柏林） | 03 贝叶斯思维 |
| 2F | 投资战略室（纽约） | 02 概率 |
| 1F | 全球市场调研中心（首尔 · 纽约） | 01 统计学 |
| L | 大堂 · 咨询台 | 楼宇视图（tower.html） · 目录 |

3D 由 three.js（jsdelivr CDN）绘制。若无法加载，仅凭右侧指示牌也能完整移动。公司与分公司设置为说明用虚构设定。

## 构成（15页 + 目录）

| 页 | 标题 | 亲自动手 | 对决 |
|---|---|---|---|
| [index](index.zh.html) | 目录 · **什么是贝叶斯统计？**（先验·似然·后验，改变信念实验，与频率学派对比） · 封面拼贴（15页 + 楼宇） · 各回次目录卡片 · **楼宇导览缩略图 → [tower.html](tower.zh.html)** · 一句话核心汇总（39） · 综合仪表盘 · 概念流程 | — | — |
| [01](01_what_is_statistics.zh.html) | 什么是统计学？——日常数据的故事 | 击球率的标准差与变异系数、民调100次、保险投保人数 | 随机1,000人 vs 自愿2万人 |
| [02](02_probability.zh.html) | 什么是概率？——从抛硬币到股票投资 | 抽牌条件概率、相关系数与投资组合、抛硬币1,000次 | 赌徒谬误 |
| [03](03_bayesian_thinking.zh.html) | 贝叶斯思维方式——更新的智慧 | 1万人点阵、垃圾邮件朴素贝叶斯、假新闻证据链 | 基础比率 |
| [04](04_ab_test.zh.html) | 客户数据分析 — 精通A/B测试 | 购买漏斗、贝叶斯平均、Beta分布 P(B>A) | 第一天决策 vs 充足样本 |
| [05](05_recommender.zh.html) | 推荐系统的秘密——个性化的科学 | 关联规则、点击 vs 观看时长、余弦协同过滤 | 热门排序 vs 协同过滤 |
| [06](06_financial_risk.zh.html) | 金融风险分析——应对不确定性 | 贷款似然比、假新闻、投资组合 | 分散 vs 集中（条件） |
| [07](07_markov_chain.zh.html) | 马尔可夫链 — 状态变化的预测 | 平稳分布、PageRank、客户生命周期价值 | 当前销售额 vs 留存率 |
| [07m](07m_midterm_review.zh.html) | **期中总结与测验**（第1~7回） | 讲义题目32道、业务计算7题、各回次得分 | — |
| [08](08_monte_carlo.zh.html) | 蒙特卡洛模拟——复杂问题的解法 | 价值 P10·P50·P90、供应链、π、MCMC | 100次 vs 1万次 |
| [09](09_bayesian_network.zh.html) | 贝叶斯网络 — 寻找因果关系 | 邮件漏斗、诊断阳性预测值、满意度因素网络 | 混杂因素 |
| [10](10_nlp_bayes.zh.html) | 自然语言处理 — 文本数据的贝叶斯分析 | 评论情感、舆论比例可信区间、主题判定 | 单词规则 vs 朴素贝叶斯 |
| [11](11_bayesian_vision.zh.html) | 图像与媒体——贝叶斯计算机视觉 | 话题标签后验概率、X光2×2、MC Dropout | 单次预测 vs 观察波动 |
| [12](12_hierarchical_bayes.zh.html) | 企业数据分析 — 层次贝叶斯模型 | 泊松、门店·地区收缩、评分者校正 | 分别估计 vs 分层 |
| [13](13_capstone.zh.html) | 综合项目 — 实战数据科学 | 狄利克雷细分、应用A/B、情景 | 立即应用 vs 分阶段（条件） |
| [13f](13f_final_review.zh.html) | **期末总结与测验**（第8~13回） | 讲义题目30道、业务计算6题、各回次得分 | — |

对决结果为果蝇胜 7 · 算盘宝胜 4 · 有条件 2，为避免"只要怀疑就能赢"的误解而分开列出。

## 各回次页面的结构（非专业版）

**3D总部大楼（本层平面及观看顺序）** → 封面 → 首屏 → **致初次访问者——本页3行说明**（阅读指引 · 展开全部折叠内容） → 登场人物 → 为何是这个主题 → 大图景 → 区块①②③ → **一览仪表盘** → 对决 → 总结 → 结语 → 知识索引 → 本体·文献包 → 页脚。

每个区块（2026-11-11 新手阅读修订）：**本区块要带走的一点**（一句话核心） · **为什么用这个方法**（问题情境 → 前一方法的局限 → 解法 → 简单说） · **数学公式让助手替您问**（学校数学单元 → 公式拆解表 → 用数字算一遍） · 用日常比喻 | 统计学角度 · 区块对话 · 实验面板 · 解答与本区块局限 · （仅有代码的区块）折叠的 Python 代码 · 确认测验2题。

**动态仪表盘：** 第1~13回每页都有将该回核心模型汇集于一屏的仪表盘（滑块 · ▶ 播放 · 4个数字卡片 · 2张图 · 解读）。在目录的综合仪表盘中，可通过回次按钮逐一切换这13个。页面均为白色背景。

每页都是单一文件，无需外部文件即可打开（仅字体来自 Google Fonts）。下载后双击即可使用。

## 数据与准确性

- 所有实验与对决的数据均为**固定种子的说明用模型**，并非真实数据。每张图都标有"示例值"与"说明用模型"标记。
- 讲义引用的企业·平台数据中，未能确认出处的未予采用，或标注为"讲义引用"。
- 金融相关回次（2·6·8）与总结页**仅供教育用途，不构成投资建议。**
- 所有数字均已重新计算；与原始资料不同之处，已在各页页脚的**"与原始资料不同之处"**中注明"原始资料的A在本页改为B"。主要项目：

| 回次 | 原始资料 | 本系列 |
|---|---|---|
| 1·10 | 学习目标·学习内容中与其他课程/回次不同的表述 | 改为正文内容 |
| 3 | 两词垃圾邮件概率 94.8% | 76.8%（朴素贝叶斯计算） |
| 4 | P(B>A) 98.7% | 99.1%（Beta分布重新计算），"置信区间" → "可信区间" |
| 6 | 贷款违约概率 1.8%，批准 | 2.5%，超过基准 → 追加审查 |
| 6 | ρ = −0.5 两资产风险"约10%" | 7.5% |
| 7 | 天气平稳分布 45·35·20% | 各1/3（双随机矩阵） |
| 7 | CLV 183,000韩元 | 141,900韩元（说明转移表后重新计算） |
| 8 | 年销售额平均 $1.6M | $1.83M |
| 9 | PPV（患病率10%）68.7% | 67.9% |
| 11 | "95%置信区间 = 真值落在其中的概率为95%" | 区分频率学派置信区间与贝叶斯可信区间 |
| 5·6·7 | 习题与其他回次题目相同 | 依据回次正文新出题 |

## 文件

```
index.html                      목차
01_…html ~ 13_…html             회차 해설 (한 파일, 그림·데이터·코드 포함)
07m_midterm_review.html         중간 요약정리 및 퀴즈
13f_final_review.html           기말 요약정리 및 퀴즈
KG_00_registry.json             시리즈 지식 그래프 등록부 (개념 ID · 한영 이름)
assets/og_series.jpg            시리즈 공유 미리보기(목차 표지 1200×630)
assets/og/cover_*.jpg           페이지별 공유 미리보기 16장
docs/IMG_PROMPTS_all.md         그림 지시문 전체 70장 (시리즈 대표 표지 · 개별 표지 16 · 칸 그림 39 · 대결 그림 13, Genspark용)
docs/COVER_PROMPTS_series.md    표지 16장만 따로 모은 지시문
docs/IMG_00_index.md            이미지 제작 명세서와 매니페스트
src/                            페이지 데이터(pages/*.py)와 빌드 도구(build/, 대시보드는 build/dash.js)
src/build/tower.py·tower.js·tower.css  3D 본사 타워 첫 화면(층·부서·방 데이터와 그리기)
src/build/add_tower.py          빌드된 회차 HTML에 타워 블록만 넣거나 갈아 끼우기
src/build/home.py               목차 첫 화면(베이지안 해설·목차 카드·건물 썸네일)과 tower.html
```

## 重新构建

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# fruitfly-lab-expressions 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 16쪽 생성
python3 src/build/add_tower.py        # (선택) 이미 빌드된 회차 HTML의 3D 타워 블록만 갈아 끼우기
python3 src/build/patch_home.py       # (선택) 이미 빌드된 index.html 첫 화면 고치기 + tower.html 만들기
python3 src/build/make_docs.py        # docs/ 생성 (src 기준 경로에 맞게 조정)
node src/build/check.js out/*.html    # 390·1280px 가로 넘침·콘솔 오류 점검 (Playwright)
```

## 出处

- 安尚宣（2025）。面向数据科学家的贝叶斯统计学第1~13回讲义稿 v2.1。各页的主要资料。
- Фоновые источники по сериям (Bayes 1763, Metropolis 1953, Page·Brin 1999, Blei 2003, Gal·Ghahramani 2016 и др.) включены в файлы CSL-JSON, BibTeX и RIS на каждой странице; сведения о библиографии помечены как «требует проверки».

---

作者 · 安尚宣（[www.ahnboat.xyz](https://www.ahnboat.xyz)） · M-Robo 公司 CEO

角色（博士 · 助手（Haru） · 果蝇研究员 · 算盘宝）的名称、设定与绘图版权归安尚宣（个人）所有，未经许可不得使用。图像：角色包 1.3（fruitfly-lab-expressions @ 5269662），实习生西娅、茉雅及旁听者 X1~X3（@ 86d04ac）。

---

<a id="ja"></a>

# データサイエンティストのためのベイズ統計学 — 研究室解説

![博士、助手（ハル）、ショウジョウバエ研究員、アバボットが明るい研究室で概念マップを指している、シリーズの表紙](assets/og_series.jpg)

> 事前の信念から始めて、証拠が来るたびに直していく方法を、数字で学べるだろうか？

講義原稿『データサイエンティストのためのベイズ統計学』第1〜13回を**専門知識のない読者向けの研究室解説ページ**として作り直したシリーズです。博士・助手（ハル）・ショウジョウバエ研究員・アバボットが進行し、対決ではインターンのシア・モアが審判を、まだ公開されていない仲間X1・X2・X3が傍聴席を務めます（すべてのページの「研究室の仲間」紹介には9人が出てきて、X1〜X3は🔒ボタンを押すと見えます）。すべての実験をブラウザで直接動かせます。

- **すぐ見る:** https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html

## 言語

このシリーズは韓国語の原本と外国語版6種で読めます。

- 選び方：画面上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて来たとき、ブラウザの言語が対応言語であればその言語版へ移ります。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html) |
<!-- /i18n:langtable -->

## 建物を見る — P&E グローバル本社タワー（3D）

各回ページの最初の画面は、架空の多国籍企業**P&E グローバル（Prior & Evidence Global）**のソウル本社タワーです。1回が1部署、1部署が1フロアです。

- **目次（index）：** 最初の画面はベイズ統計の解説です（事前確率 × 尤度 → 事後確率、自分で試す信念の更新実験、頻度主義との比較、回ごとの目次カード）。建物はトップのサムネイルモザイクの**建物**欄と「建物で見て回る」サムネイルカードからつながっています。
- **建物を見る（[tower.html](tower.ja.html)、ロビー）：** 建物全体を3Dで示します。フロアを押すと部署の案内カードが開き、右の**フロア案内板**（エレベーターの案内板）と世界の支社の時刻（ソウル・ロンドン・ニューヨーク・シンガポール）からそのまま上がれます。
- **回の階：** 建物でその階が光ったあと外に取り出されて**フロア平面**になります。部屋がそのまま区画です（案内デスク＝3行要約、会議室①②③＝区画、状況室＝ダッシュボード、対決ホール、整理デスク、資料室）。歩く人が見回す順番に動き、部屋を押すとその区画へ降りていきます。下のエレベーターボタンで上下の階（前後の回）とロビー（目次）へ移動できます。

| 階 | 部署（協業支社） | ページ |
|---|---|---|
| R | 屋上展望台 | 期末まとめと小テスト |
| 13F | 経営戦略室・取締役会（ソウル本社） | 13 総合プロジェクト |
| 12F | グローバル店舗運営本部（ドバイ） | 12 階層ベイズ |
| 11F | メディア・ビジョンAIラボ（パリ） | 11 コンピュータビジョン |
| 10F | グローバルVOCセンター（東京） | 10 自然言語処理 |
| 9F | 顧客体験因果分析室（トロント） | 09 ベイジアンネットワーク |
| 8F | サプライチェーン・戦略企画室（ロッテルダム） | 08 モンテカルロ |
| 7M | 中間点検ラウンジ | 中間まとめとクイズ |
| 7F | 顧客ジャーニー・CRMセンター（シドニー） | 07 マルコフ連鎖 |
| 6F | 与信・リスク管理本部（ロンドン） | 06 金融リスク |
| 5F | パーソナライズ推薦チーム（シンガポール） | 05 推薦システム |
| 4F | グロース・マーケティング本部（サンフランシスコ） | 04 A/Bテスト |
| 3F | 信頼・セキュリティセンター（ダブリン） | 03 ベイズ的思考 |
| 2F | 投資戦略室（ニューヨーク） | 02 確率 |
| 1F | グローバル市場調査センター（ソウル・ニューヨーク） | 01 統計学 |
| L | ロビー・案内デスク | 建物を見る（tower.html）・目次 |

3Dは three.js（jsdelivr CDN）で描画します。読み込めない場合も右の案内パネルだけで移動できます。会社・支社の設定は説明用の架空の設定です。

## 構成（15ページ＋目次）

| ページ | タイトル | 自分でやってみること | 対決 |
|---|---|---|---|
| [index](index.ja.html) | 目次・**ベイズ統計とは？**（事前・尤度・事後、信念を更新する実験、頻度論との比較）・表紙モザイク（15ページ＋建物）・回ごとの目次カード・**建物で見て回るサムネイル → [tower.html](tower.ja.html)**・一行要点集（39）・総合ダッシュボード・概念の流れ | — | — |
| [01](01_what_is_statistics.ja.html) | 統計学とは？ — 日常のデータの話 | 打率の標準偏差・変動係数、世論調査100回、保険加入者数 | 無作為1,000人 vs 自発的2万人 |
| [02](02_probability.ja.html) | 確率とは？ — コイン投げから株式投資まで | カードの条件付き確率、相関係数とポートフォリオ、コイン1,000回 | ギャンブラーの誤謬 |
| [03](03_bayesian_thinking.ja.html) | ベイズ的な考え方 — 更新する知恵 | 1万人の点格子、スパムのナイーブベイズ、フェイクニュースの証拠連鎖 | 基準率 |
| [04](04_ab_test.ja.html) | 顧客データ分析 — A/Bテストをマスターしよう | 購買ファネル、ベイズ平均、ベータ分布 P(B>A) | 初日の判断 vs 十分な標本 |
| [05](05_recommender.ja.html) | 推薦システムの秘密 — パーソナライズの科学 | アソシエーション規則、クリック vs 視聴時間、コサイン協調フィルタリング | 人気順 vs 協調フィルタリング |
| [06](06_financial_risk.ja.html) | 金融リスク分析 — 不確実性を扱う方法 | 融資の尤度比、仮想ニュース、ポートフォリオ | 分散 vs 集中（条件付き） |
| [07](07_markov_chain.ja.html) | マルコフ連鎖 — 状態変化の予測 | 定常分布、PageRank、顧客生涯価値 | 今の売上 vs 継続率 |
| [07m](07m_midterm_review.ja.html) | **中間まとめと小テスト**（1〜7回） | 講義問題32問、業務計算7問、回ごとのスコア | — |
| [08](08_monte_carlo.ja.html) | モンテカルロ・シミュレーション — 複雑な問題の解法 | 価値 P10・P50・P90、サプライチェーン、π、MCMC | 100回 vs 1万回 |
| [09](09_bayesian_network.ja.html) | ベイジアンネットワーク — 因果関係を探す | メールのファネル、診断のPPV、満足要因のネット | 交絡要因 |
| [10](10_nlp_bayes.ja.html) | 自然言語処理 — テキストデータのベイズ分析 | レビューの感情、世論比率の信用区間、トピック判定 | 単語一つの規則 vs ナイーブベイズ |
| [11](11_bayesian_vision.ja.html) | 画像とメディア — ベイジアンコンピュータビジョン | ハッシュタグの事後確率、X線の2×2、MCドロップアウト | 一度の予測 vs 揺らぎを見る |
| [12](12_hierarchical_bayes.ja.html) | 企業データ分析 — 階層ベイズモデル | ポアソン、店舗・地域の縮約、評価者の補正 | 別々 vs 階層 |
| [13](13_capstone.ja.html) | 総合プロジェクト — 実践データサイエンス | ディリクレ分割、アプリのA/B、シナリオ | すぐ適用 vs 段階的（条件付き） |
| [13f](13f_final_review.ja.html) | **期末まとめと小テスト**（8〜13回） | 講義問題30問、業務計算6問、回ごとのスコア | — |

対決の結果はショウジョウバエの勝ち7・アバボットの勝ち4・条件付き2で、「疑うだけで勝てる」という誤解が生じないように分けました。

## 各回ページの構成（非専攻者向け）

**3D本社タワー（この階の平面と見て回る順番）** → 表紙 → ヒーロー → **初めての方へ — このページを3行で**（読む道しるべ・折りたたみ内容をすべて開く）→ 登場人物 → なぜこのテーマか → 全体像 → 区画①②③ → **一目でわかるダッシュボード** → 対決 → 整理 → アウトロ → 知識索引 → オントロジー・書誌パッケージ → フッター。

区画ごとに（2026-11-11 初心者向け改訂）：**この区画で持ち帰る一つのこと**（一行の要点）・**なぜこの方法を使うのか**（問題状況 → 前の方法の限界 → 解決 → やさしく言えば）・**数式が苦手な助手が代わりに聞きます**（学校の数学の単元 → 式の部品表 → 数字で一度やってみる）・日常でいえば | 統計では・区画の会話・実験パネル・解き方とこの区画の限界・（コードのある区画だけ）折りたたんだPythonコード・確認クイズ2問。

**動的ダッシュボード：** 1〜13回の各ページには、その回の核心モデルを一画面にまとめたダッシュボードがあります（スライダー・▶再生・数値カード4つ・図2つ・解釈）。目次の総合ダッシュボードでは回のボタンで13個を切り替えられます。画面はすべて白背景です。

各ページは一つのファイルで、外部ファイルなしで開けます（フォントのみ Google Fonts）。ダウンロードしてダブルクリックするだけでも大丈夫です。

## データと正確性

- すべての実験・対決のデータは**シードを固定した説明用モデル**で、実データではありません。図には毎回「例示値」「説明用モデル」の印があります。
- 講義が引用した企業・プラットフォームの数値のうち、出典を確認できなかったものは使わないか「講義引用」と表示しました。
- 金融の回（2・6・8）と要約ページは**教育用であり、投資助言ではありません。**
- 数値はすべて計算し直し、原資料と異なる箇所は各ページのフッターの**「原資料と異なる書き方」**に「原資料のAをこのページではBに変えます」と記しました。主な項目：

| 回 | 原資料 | このシリーズ |
|---|---|---|
| 1·10 | 学習目標・学習内容と異なる課程・回の文言 | 本文の内容に合わせて変更 |
| 3 | 二語スパムの確率 94.8% | 76.8%（ナイーブベイズで計算） |
| 4 | P(B>A) 98.7% | 99.1%（ベータ分布で再計算）、「信頼区間」→「信用区間」 |
| 6 | 融資の延滞確率 1.8%、承認 | 2.5%、基準超過 → 追加審査 |
| 6 | ρ = −0.5 の二資産リスク「約10%」 | 7.5% |
| 7 | 天気の定常分布 45・35・20% | 各1/3（二重確率行列） |
| 7 | CLV 183,000ウォン | 141,900ウォン（遷移表を明示して再計算） |
| 8 | 年間売上の平均 $1.6M | $1.83M |
| 9 | PPV（有病率10%）68.7% | 67.9% |
| 11 | 「95%信頼区間 = 真の値がある確率95%」 | 頻度論の信頼区間とベイズの信用区間を区別 |
| 5·6·7 | 問題演習が他の回の問題と同じ | 回の本文から新しい問題を作成 |

## ファイル

```
index.html                      목차
01_…html ~ 13_…html             회차 해설 (한 파일, 그림·데이터·코드 포함)
07m_midterm_review.html         중간 요약정리 및 퀴즈
13f_final_review.html           기말 요약정리 및 퀴즈
KG_00_registry.json             시리즈 지식 그래프 등록부 (개념 ID · 한영 이름)
assets/og_series.jpg            시리즈 공유 미리보기(목차 표지 1200×630)
assets/og/cover_*.jpg           페이지별 공유 미리보기 16장
docs/IMG_PROMPTS_all.md         그림 지시문 전체 70장 (시리즈 대표 표지 · 개별 표지 16 · 칸 그림 39 · 대결 그림 13, Genspark용)
docs/COVER_PROMPTS_series.md    표지 16장만 따로 모은 지시문
docs/IMG_00_index.md            이미지 제작 명세서와 매니페스트
src/                            페이지 데이터(pages/*.py)와 빌드 도구(build/, 대시보드는 build/dash.js)
src/build/tower.py·tower.js·tower.css  3D 본사 타워 첫 화면(층·부서·방 데이터와 그리기)
src/build/add_tower.py          빌드된 회차 HTML에 타워 블록만 넣거나 갈아 끼우기
src/build/home.py               목차 첫 화면(베이지안 해설·목차 카드·건물 썸네일)과 tower.html
```

## 再ビルド

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# fruitfly-lab-expressions 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 16쪽 생성
python3 src/build/add_tower.py        # (선택) 이미 빌드된 회차 HTML의 3D 타워 블록만 갈아 끼우기
python3 src/build/patch_home.py       # (선택) 이미 빌드된 index.html 첫 화면 고치기 + tower.html 만들기
python3 src/build/make_docs.py        # docs/ 생성 (src 기준 경로에 맞게 조정)
node src/build/check.js out/*.html    # 390·1280px 가로 넘침·콘솔 오류 점검 (Playwright)
```

## 出典

- 安尚宣（2025）。データサイエンティストのためのベイズ統計学 第1〜13回 講義原稿 v2.1。各ページの主な資料。
- Фоновые источники по сериям (Bayes 1763, Metropolis 1953, Page·Brin 1999, Blei 2003, Gal·Ghahramani 2016 и др.) включены в файлы CSL-JSON, BibTeX и RIS на каждой странице; сведения о библиографии помечены как «требует проверки».

---

文 · 安尚宣（[www.ahnboat.xyz](https://www.ahnboat.xyz)）· (株)M-Robo 代表

キャラクター（博士・助手（ハル）・ショウジョウバエ研究員・アバボット）の名前・設定・絵の著作権は安尚宣（個人）にあり、許可なく使用できません。絵：キャラクターパック 1.3（fruitfly-lab-expressions @ 5269662）、インターンのシア・モアと傍聴者X1〜X3（@ 86d04ac）。

---

<a id="uz"></a>

# Maʼlumot olimlari uchun Bayes statistikasi — tadqiqot sharhi

![Doktor, Yordamchi (Haru), Meva pashshasi tadqiqotchisi va AbaBot yorugʻ laboratoriyada tushuncha xaritasini koʻrsatmoqda — seriya muqovasi](assets/og_series.jpg)

> Oldindan ishonchdan boshlab, har bir yangi dalil kelganda uni qanday o'zgartirishni raqamlar bilan o'rganish mumkinmi?

«Maʼlumot fanchilari uchun Bayes statistikasi» ma'ruza matnining 1–13-darslarini **noxassislar uchun laboratoriya sharhi sahifalari** shaklida qayta yaratilgan seriya. Doktor, Yordamchi (Haru), Meva pashshasi tadqiqotchisi va AbaBot olib boradi; bellashuvlarda stajyor Sia va Moa hakam, hali oshkor etilmagan X1, X2, X3 esa tomoshabin boʻlib oʻtiradi (har bir sahifadagi «Laboratoriya aʼzolari» boʻlimida toʻqqiz aʼzo koʻrsatilgan, X1–X3 esa 🔒 tugmasini bosgandan keyin koʻrinadi). Barcha tajribalarni brauzerda oʻzingiz ishga tushirishingiz mumkin.

- **Bevosita koʻrish:** https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html

## Til

Bu seriyani koʻrib chiqish mumkin: asl koreys tilida va 6 ta chet tilida.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katakchasidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi kirganda, brauzer tili qoʻllab-quvvatlangan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tilli fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html) |
<!-- /i18n:langtable -->

## Binoni koʻrish — P&E global bosh ofis minorasi (3D)

Darslar sahifasining birinchi ekrani uydirma koʻp millatli kompaniya **P&E global (Prior & Evidence Global)** Seul bosh ofis minorasidir. Bir dars — bir boʻlim, bir boʻlim — bir qavat.

- **Mundarija (index):** birinchi ekran Bayes statistikasi sharhidir (apriori ehtimollik × oʻxshashlik → aposteriori ehtimollik, oʻzingiz sinab koʻradigan ishonchni yangilash tajribasi, chastotachilik bilan solishtirish, darslar boʻyicha kartalar). Bino bosh sahifadagi mozaikaning «Bino» katagi va «Bino boʻylab sayr» kartasi orqali ochiladi.
- **Binoni koʻrish ([tower.html](tower.uz.html), lobbi):** butun binoni 3D da koʻrsatadi. Qavatni bosganda boʻlim izoh kartasi ochiladi, oʻng tomondagi **qavat koʻrsatkichi** (lift taxtasi) va jahon filiallari vaqti (Seul, London, Nyu-York, Singapur) orqali bevosita yuqoriga chiqish mumkin.
- **Qavat sahifasi:** Binoda bu qavat yoritilgach, tashqariga olinib **qavat rejasi**ga aylanadi. Xona shu sahifaning boʻlimi boʻladi (axborot stoli=3 qatorli xulosa, yigʻilish xonalari ①②③=boʻlimlar, vaziyat xonasi=boshqaruv paneli, bellashuv zali, tartiblash stoli, arxiv). Yurgan odam koʻrib chiqqan tartibda harakat qiladi, xonani bossangiz oʻsha boʻlimga tushasiz. Pastdagi lift tugmalari bilan yuqori va pastki qavatlar (oldingi va keyingi boʻlimlar) hamda lobbiga (mundarijaga) oʻtasiz.

| qavat | boʻlim (hamkor filial) | sahifa |
|---|---|---|
| R | tomdagi kuzatuv maydoni | Yakuniy xulosa va test |
| 13F | Strategiya boshqarmasi · Direktorlar kengashi (Seul bosh ofisi) | 13 Yakuniy loyiha |
| 12F | Global doʻkon boshqaruvi boshqarmasi (Dubay) | 12 Ierarxik Bayes |
| 11F | Media va koʻrish AI laboratoriyasi (Parij) | 11 Kompyuter koʻrishi |
| 10F | Global VOC markazi (Tokio) | 10 Tabiiy tilni qayta ishlash |
| 9F | Mijoz tajribasi sabab-oqibat tahlili boʻlimi (Toronto) | 09 Bayes tarmogʻi |
| 8F | Taʼminot zanjiri va strategik rejalashtirish boʻlimi (Rotterdam) | 08 Monte-Karlo |
| 7M | Oraliq tekshiruv lounji | Oraliq xulosa va test |
| 7F | Mijoz safari va CRM markazi (Sidney) | 07 Markov zanjiri |
| 6F | Kredit va risk boshqaruvi boshqarmasi (London) | 06 Moliyaviy risk |
| 5F | Shaxsiylashtirilgan tavsiya jamoasi (Singapur) | 05 Tavsiya tizimlari |
| 4F | Oʻsish marketingi boshqarmasi (San-Fransisko) | 04 A/B test |
| 3F | Ishonch va xavfsizlik markazi (Dublin) | 03 Bayes tafakkuri |
| 2F | Investitsiya strategiyasi boʻlimi (Nyu-York) | 02 Ehtimollik |
| 1F | Global bozor tadqiqoti markazi (Seul · Nyu-York) | 01 Statistika |
| L | Lobbi · axborot stoli | Binoni koʻrish (tower.html) · mundarija |

3D three.js (jsdelivr CDN) bilan chiziladi. Yuklanmasa ham oʻng tomondagi yoʻriqnoma orqali oddiygina harakatlanishingiz mumkin. Kompaniya va filial sozlamalari tushuntirish uchun oʻylab topilgan.

## Tuzilishi (15 sahifa + mundarija)

| sahifa | Sarlavha | Oʻzingiz qiling | Bellashuv |
|---|---|---|---|
| [index](index.uz.html) | Mundarija · **Bayes statistikasi nima?** (oldingi, ehtimollik, keyingi; ishonchni oʻzgartirish tajribasi; chastotachilik bilan solishtirish) · muqova mozaikasi (15 sahifa + bino) · har bir qavatning mundarija kartochkasi · **binoni koʻrish miniatyurasi → [tower.html](tower.uz.html)** · bir qatorli asosiy fikrlar toʻplami (39) · umumiy boshqaruv paneli · tushunchalar oqimi | — | — |
| [01](01_what_is_statistics.uz.html) | Statistika nima? — kundalik hayotdagi ma’lumotlar haqida hikoya | Zarbalar oʻrtacha oʻzgaruvchanligi va variatsiya koeffitsienti, 100 marta saylov soʻrovi, sugʻurta mijozlari soni | Tasodifiy 1 000 kishi va ixtiyoriy 20 000 kishi |
| [02](02_probability.uz.html) | Ehtimollik nima? — tanga tashlashdan aktsiya investitsiyasigacha | Karta shartli ehtimoli, korrelyatsiya va portfel, tanga 1 000 marta | Qimorbozning xatosi |
| [03](03_bayesian_thinking.uz.html) | Bayes tafakkuri — yangilanuvchi donolik | 10 000 kishilik nuqta toʻri, spam naiv Bayes, soxta xabar dalil zanjiri | Asosiy stavka |
| [04](04_ab_test.uz.html) | Mijoz ma'lumotlarini tahlil qilish — A/B testni o'zlashtirish | Xarid voronkasi, Bayes oʻrtachasi, Beta taqsimoti P(B>A) | Birinchi kunlik qaror va yetarli namuna |
| [05](05_recommender.uz.html) | Tavsiya tizimining siri — shaxsiylashtirish fani | Assotsiatsiya qoidalari, bosish va koʻrish vaqti, kosinus hamkorlikdagi filtrlash | Mashhurlik boʻyicha va hamkorlikdagi filtrlash |
| [06](06_financial_risk.uz.html) | Moliyaviy xavf tahlili — noaniqlik bilan ishlash | Kredit olish nisbati, soxta yangiliklar, portfel | Diversifikatsiya va konsentratsiya (shartli) |
| [07](07_markov_chain.uz.html) | Markov zanjiri — holat oʻzgarishini bashorat qilish | Normal taqsimot, PageRank, mijozning umr boʻyi qiymati | Hozirgi savdo va saqlanish darajasi |
| [07m](07m_midterm_review.uz.html) | **Oraliq xulosa va test** (1–7 boʻlim) | Darslikda 32 ta savol, 7 ta amaliy hisob masalasi, boʻlimlar boʻyicha ball | — |
| [08](08_monte_carlo.uz.html) | Monte-Karlo simulyatsiyasi — murakkab muammolar yechimi | Qiymat P10·P50·P90, taʼminot zanjiri, π, MCMC | 100 marta va 10 000 marta |
| [09](09_bayesian_network.uz.html) | Bayes tarmogʻi — sabab-oqibatni topish | Elektron pochta voronkasi, tashxis PPV, qanoatlanish omillari toʻri | Chalgʻituvchi omillar |
| [10](10_nlp_bayes.uz.html) | Tabiiy tilni qayta ishlash — matn maʼlumotlarining Bayes tahlili | Sharhlar hissiyoti, fikr ulushi ishonch oraligʻi, mavzuni aniqlash | Bitta soʻz qoidasi va naiv Bayes |
| [11](11_bayesian_vision.uz.html) | Tasvir va media — Bayes kompyuter koʻrishi | Xeshteg keyingi ehtimoli, X-ray 2×2, MC dropout | Bir marta bashorat va tebranishni koʻrish |
| [12](12_hierarchical_bayes.uz.html) | Korporativ maʼlumotlar tahlili — ierarxik Bayes modeli | Puasson, doʻkon va hudud siljishi, baholovchini tuzatish | Alohida va ierarxik |
| [13](13_capstone.uz.html) | Yakuniy loyiha — amaliy data science | Dirixle segmentatsiyasi, ilova A/B, stsenariylar | Darhol qoʻllash va bosqichma-bosqich (shartli) |
| [13f](13f_final_review.uz.html) | **Yakuniy xulosa va test** (8–13 boʻlim) | Darslikda 30 ta savol, 6 ta amaliy hisob masalasi, boʻlimlar boʻyicha ball | — |

Bellashuv natijalari: Pashsha gʻolib 7 · AbaBot gʻolib 4 · shartli 2 — «faqat shubha qilsang yutasan» degan noto‘g‘ri tushuncha paydo boʻlmasligi uchun ajratilgan.

## Har bir boʻlim sahifasining tuzilishi (boshlovchilar uchun)

**3D bosh ofis binosi (bu qavat rejasi va koʻrish tartibi)** → muqova → kirish → **Birinchi marta kelganlarga — bu sahifa 3 qatorda**(oʻqish yoʻli · yashirin mazmunni ochish) → qahramonlar → nega bu mavzu → umumiy rasm → xonalar ①②③ → **bir qarashda boshqaruv paneli** → bellashuv → xulosa → xotima → bilimlar indeksi → ontologiya va bibliografiya toʻplami → pastki qism.

Har bir xonada (2026-11-11, boshlovchilar uchun qayta koʻrib chiqilgan): **bu xonadan olinadigan bitta narsa** (bir qatorli asosiy fikr) · **nega shu usul kerak** (muammo → oldingi usulning chegarasi → yechim → oddiy tilda) · **matematik formulalardan qoʻrqadigan yordamchi oʻrniga soʻraydi** (maktab matematikasi mavzusi → formula boʻlaklari jadvali → sonlarda bir marta hisoblash) · kundalik hayotda | statistikada · xona suhbati · tajriba paneli · yechim va bu xonaning chegaralari · (faqat kodli xonalarda) yigʻilgan Python kodi · tekshiruv testi, 2 savol.

**Dinamik boshqaruv paneli:** 1–13 boʻlim sahifalarining har birida oʻsha boʻlimning asosiy modeli bir ekranda jamlangan boshqaruv paneli bor (slayderlar · ▶ ijro · 4 ta raqamli karta · 2 ta rasm · izoh). Mundarijadagi umumiy boshqaruv panelida boʻlim tugmalari bilan 13 tasini almashtirib koʻrish mumkin. Ekranlar hammasi oq fonda.

Har bir sahifa bitta fayl boʻlib, tashqi fayllarsiz ochiladi (faqat shriftlar Google Fonts). Yuklab olib ikki marta bosish ham mumkin.

## Maʼlumotlar va aniqlik

- Barcha tajriba va bellashuvlarning maʼlumotlari **urugʻi qat’iy belgilangan tushuntirish modellari** boʻlib, haqiqiy maʼlumot emas. Har bir rasmda «Misol qiymatlar», «Tushuntirish modeli» belgisi bor.
- Darslikda keltirilgan kompaniya va platforma koʻrsatkichlaridan manbasi tekshirilmagani yozilmagan yoki «darslik keltirgan» deb belgilangan.
- Moliyaviy boʻlimlar (2·6·8) va xulosa sahifalari **faqat taʼlim maqsadida, investitsiya maslahati emas.**
- Barcha raqamlar qayta hisoblangan; asl maʼlumotdan farq qiladigan joylar har bir sahifa pastidagi **«Asl maʼlumotdan farqli joylar»**da «asl maʼlumotdagi A bu sahifada B bilan almashtiriladi» shaklida yozilgan. Asosiy bandlar:

| Boʻlim | Asl maʼlumot | Bu seriyada |
|---|---|---|
| 1·10 | Oʻquv maqsadi/mazmuni boshqa kurs/boʻlim matni boʻlgan joyda | Asosiy matn mazmuniga almashtirildi |
| 3 | Ikki soʻzli spam ehtimoli 94.8% | 76.8% (naiv Bayes hisobi) |
| 4 | P(B>A) 98.7% | 99.1% (Beta taqsimoti qayta hisoblandi), «ishonch oraligʻi» → «ishonch oraligʻi (kredit)» |
| 6 | Kredit qarzdorlik ehtimoli 1.8%, tasdiqlandi | 2.5%, chegaradan oshdi → qoʻshimcha tekshiruv |
| 6 | ρ = −0.5 ikki aktiv xavfi «taxminan 10%» | 7.5% |
| 7 | Ob-havo normal taqsimoti 45·35·20% | Har biri 1/3 (ikki tomonlama ehtimollik matritsasi) |
| 7 | CLV 183 000 won | 141 900 won (o‘tish jadvali ochilib qayta hisoblangan) |
| 8 | Yillik savdo oʻrtacha $1.6M | $1.83M |
| 9 | PPV (kasallik tarqalishi 10%) 68.7% | 67.9% |
| 11 | «95% ishonch oraligʻi = haqiqiy qiymat boʻlish ehtimoli 95%» | Chastotachilik ishonch oraligʻi va Bayes ishonch oraligʻi farqlandi |
| 5·6·7 | Masala yechimi boshqa boʻlim savollari bilan bir xil | Boʻlim matni asosida yangi savollar |

## Fayllar

```
index.html                      목차
01_…html ~ 13_…html             회차 해설 (한 파일, 그림·데이터·코드 포함)
07m_midterm_review.html         중간 요약정리 및 퀴즈
13f_final_review.html           기말 요약정리 및 퀴즈
KG_00_registry.json             시리즈 지식 그래프 등록부 (개념 ID · 한영 이름)
assets/og_series.jpg            시리즈 공유 미리보기(목차 표지 1200×630)
assets/og/cover_*.jpg           페이지별 공유 미리보기 16장
docs/IMG_PROMPTS_all.md         그림 지시문 전체 70장 (시리즈 대표 표지 · 개별 표지 16 · 칸 그림 39 · 대결 그림 13, Genspark용)
docs/COVER_PROMPTS_series.md    표지 16장만 따로 모은 지시문
docs/IMG_00_index.md            이미지 제작 명세서와 매니페스트
src/                            페이지 데이터(pages/*.py)와 빌드 도구(build/, 대시보드는 build/dash.js)
src/build/tower.py·tower.js·tower.css  3D 본사 타워 첫 화면(층·부서·방 데이터와 그리기)
src/build/add_tower.py          빌드된 회차 HTML에 타워 블록만 넣거나 갈아 끼우기
src/build/home.py               목차 첫 화면(베이지안 해설·목차 카드·건물 썸네일)과 tower.html
```

## Qayta qurish

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# fruitfly-lab-expressions 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 16쪽 생성
python3 src/build/add_tower.py        # (선택) 이미 빌드된 회차 HTML의 3D 타워 블록만 갈아 끼우기
python3 src/build/patch_home.py       # (선택) 이미 빌드된 index.html 첫 화면 고치기 + tower.html 만들기
python3 src/build/make_docs.py        # docs/ 생성 (src 기준 경로에 맞게 조정)
node src/build/check.js out/*.html    # 390·1280px 가로 넘침·콘솔 오류 점검 (Playwright)
```

## Manba

- Ahn Sangsun (2025). Maʼlumotlar olimi uchun Bayes statistikasi, 1–13 boʻlim ma’ruza matni v2.1. Har bir sahifaning asosiy manbasi.
- Фоновые источники по сериям (Bayes 1763, Metropolis 1953, Page·Brin 1999, Blei 2003, Gal·Ghahramani 2016 и др.) включены в файлы CSL-JSON, BibTeX и RIS на каждой странице; сведения о библиографии помечены как «требует проверки».

---

Muallif · Ahn Sangsun ([www.ahnboat.xyz](https://www.ahnboat.xyz)) · M-Robo kompaniyasi rahbari

Qahramonlarning (Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot) ismlari, sozlamalari va rasmlarining mualliflik huquqi Ahn Sangsunga (shaxsan) tegishli va ruxsatsiz foydalanib boʻlmaydi. Rasmlar: qahramonlar toʻplami 1.3 (fruitfly-lab-expressions @ 5269662), stajyor Sia va Moa hamda tomoshabinlar X1–X3 (@ 86d04ac).

---

<a id="ru"></a>

# Байесовская статистика для специалистов по данным — лабораторный разбор

![Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот в светлой лаборатории указывают на карту понятий — обложка серии](assets/og_series.jpg)

> Можно ли научиться в числах тому, как, начав с исходного убеждения, менять его по мере поступления новых доказательств?

Серия — это «лабораторный разбор» конспектов «Байесовская статистика для специалистов по данным» (уроки 1–13), переработанный для читателей без технического бэкграунда. Ведут Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот; в поединках судьями выступают стажёры Сия и Моа, а девять сотрудников лаборатории, включая секретных X1, X2, X3 (откроются по кнопке 🔒), сидят в зрительном зале (все они представлены в разделе «Знакомство с сотрудниками» на каждой странице). Все эксперименты можно запустить в браузере.

- **Открыть сразу:** https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html

## Язык

Серия доступна на корейском (оригинал) и шести переводах.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на переводную версию. Если вы открыли переводной адрес напрямую, он откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу, например, `?lang=en`.
- Файлы переводов имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html) |
<!-- /i18n:langtable -->

## Осмотр здания — головной офис P&E Global (3D)

Первый экран страниц уроков — это вымышленный головной офис **P&E Global (Prior & Evidence Global)**, международной компании. Один урок — один отдел, один отдел — один этаж.

- **Оглавление (index):** первый экран — это обзор байесовской статистики (априорная вероятность × правдоподобие → апостериорная вероятность, интерактивный эксперимент с пересмотром убеждений, сравнение с частотным подходом, карточки уроков). Здание открывается через плитку «Здание» в мозаике вступления и через миниатюру «Осмотр здания».
- **Осмотр здания ([tower.html](tower.ru.html), холл):** показывает всё здание в 3D. Нажмите на этаж — откроется карточка отдела; справа **табличка этажей** (как в лифте) и время в мировых филиалах (Сеул, Лондон, Нью-Йорк, Сингапур) помогут быстро подняться.
- **Страница этажа:** после того как этаж здания засиял, его выносят наружу и он становится **планом этажа**. Каждая комната — это отдельная секция (стойка ресепшн = сводка в 3 строках, переговорные ①②③ = секции, пульт = дашборд, зал поединков, стол итогов, архив). Ходите по ним в том порядке, в каком их осматривает посетитель; нажмите на комнату — и вы спуститесь в эту секцию. Кнопки лифта внизу переносят на этаж выше и ниже (предыдущая и следующая глава) и в вестибюль (оглавление).

| этаж | Отдел (отделение-партнёр) | стр. |
|---|---|---|
| R | Смотровая площадка на крыше | Итоговое резюме и тест |
| 13F | Стратегический отдел · Совет директоров (головной офис, Сеул) | 13 Комплексный проект |
| 12F | Глобальный отдел управления магазинами (Дубай) | 12 Иерархический байесовский анализ |
| 11F | Лаборатория медиа и ИИ для зрения (Париж) | 11 Компьютерное зрение |
| 10F | Глобальный центр VOC (Токио) | 10 Обработка естественного языка |
| 9F | Лаборатория причинного анализа клиентского опыта (Торонто) | 09 Байесовские сети |
| 8F | Отдел цепочек поставок и стратегического планирования (Роттердам) | 08 Монте-Карло |
| 7M | Лаунж промежуточной проверки | Промежуточное резюме и квиз |
| 7F | Центр клиентского пути и CRM (Сидней) | 07 Марковские цепи |
| 6F | Управление кредитами и рисками (Лондон) | 06 Финансовый риск |
| 5F | Команда персонализированных рекомендаций (Сингапур) | 05 Рекомендательные системы |
| 4F | Блок growth-маркетинга (Сан-Франциско) | 04 A/B-тесты |
| 3F | Центр доверия и безопасности (Дублин) | 03 Байесовское мышление |
| 2F | Отдел инвестиционной стратегии (Нью-Йорк) | 02 Вероятность |
| 1F | Глобальный центр маркетинговых исследований (Сеул · Нью-Йорк) | 01 Статистика |
| L | Вестибюль · стойка ресепшн | Просмотр здания (tower.html) · оглавление |

3D рисуется с помощью three.js (CDN jsdelivr). Если его не удаётся загрузить, перемещаться можно и только по указателю справа. Настройки компании и отделений — вымышленные, для объяснения.

## Состав (15 страниц + оглавление)

| стр. | Название | Попробуйте сами | Поединок |
|---|---|---|---|
| [index](index.ru.html) | Оглавление · **Что такое байесовская статистика?** (априорное, правдоподобие, апостериорное; эксперимент с исправлением убеждений; сравнение с частотным подходом) · мозаика обложки (15 страниц + здание) · карточки оглавления по главам · **миниатюра обзора здания → [tower.html](tower.ru.html)** · сборник ключевых мыслей в одну строку (39) · сводный дашборд · схема понятий | — | — |
| [01](01_what_is_statistics.ru.html) | Что такое статистика? — истории из повседневных данных | Стандартное отклонение и коэффициент вариации средних бэттинга, 100 опросов, число застрахованных | 1 000 случайных людей против 20 000 добровольцев |
| [02](02_probability.ru.html) | Что такое вероятность? — от бросания монеты до инвестиций в акции | Условная вероятность по картам, корреляция и портфель, 1 000 бросков монеты | Ошибка игрока |
| [03](03_bayesian_thinking.ru.html) | Байесовский подход — мудрость обновления | Точечная сетка на 10 000 человек, наивный байес для спама, цепочка улик фейковых новостей | Базовая частота |
| [04](04_ab_test.ru.html) | Анализ клиентских данных — освоение A/B-тестов | Воронка покупок, байесовское среднее, бета-распределение P(B>A) | Решение в первый день против достаточной выборки |
| [05](05_recommender.ru.html) | Секрет рекомендательных систем — наука персонализации | Правила ассоциаций, клик против времени просмотра, коллаборативная фильтрация по косинусу | По популярности против коллаборативной фильтрации |
| [06](06_financial_risk.ru.html) | Анализ финансовых рисков — как работать с неопределённостью | Отношение правдоподобий для кредита, гипотетические новости, портфель | Диверсификация против концентрации (условная) |
| [07](07_markov_chain.ru.html) | Цепь Маркова — прогноз изменения состояний | Стационарное распределение, PageRank, пожизненная ценность клиента | Текущая выручка против удержания |
| [07m](07m_midterm_review.ru.html) | **Промежуточное резюме и тест** (главы 1–7) | 32 вопроса из учебного пособия, 7 рабочих расчётов, баллы по главам | — |
| [08](08_monte_carlo.ru.html) | Монте-Карло-симуляция — решение сложных задач | Ценность P10·P50·P90, цепочка поставок, π, MCMC | 100 раз против 10 000 раз |
| [09](09_bayesian_network.ru.html) | Байесовская сеть — поиск причинных связей | Воронка email-рассылки, диагностический PPV, сеть факторов удовлетворённости | Смешивающий фактор |
| [10](10_nlp_bayes.ru.html) | Обработка естественного языка — байесовский анализ текстовых данных | Тональность отзывов, доверительный интервал доли мнений, определение темы | Правило по одному слову против наивного байеса |
| [11](11_bayesian_vision.ru.html) | Изображения и медиа — байесовское компьютерное зрение | Апостериорная вероятность хэштега, 2×2 для рентгена, MC-dropout | Одно предсказание против просмотра разброса |
| [12](12_hierarchical_bayes.ru.html) | Анализ бизнес-данных — иерархическая байесовская модель | Пуассон, сжатие по магазинам и регионам, калибровка оценщиков | Отдельно против иерархии |
| [13](13_capstone.ru.html) | Итоговый проект — практическая наука о данных | Сегментация по Дирихле, A/B для приложения, сценарии | Сразу применить против пошагового (условная) |
| [13f](13f_final_review.ru.html) | **Итоговое резюме и тест** (главы 8–13) | 30 вопросов из учебного пособия, 6 рабочих расчётов, баллы по главам | — |

Итоги поединка: дрозофила победила 7 раз, АбаБот — 4, условных — 2, поэтому разделено так, чтобы не возникло ошибочного вывода, что «достаточно сомневаться, чтобы выиграть».

## Структура страницы каждой главы (для неспециалистов)

**3D-башня головного офиса (план этого этажа и порядок осмотра)** → обложка → вступление → **Тем, кто здесь впервые — эта страница в 3 строках** (путеводитель по чтению · раскрыть всё) → персонажи → почему эта тема → общая картина → секции ①②③ → **дашборд одним взглядом** → поединок → итоги → финал → индекс знаний → пакет онтологии и библиографии → подвал.

В каждой секции (обновление 2026-11-11 для начинающих): **одна вещь, которую стоит забрать из этой секции** (ключевая мысль в одну строку) · **зачем нужен этот метод** (проблема → ограничение предыдущего метода → решение → проще говоря) · **ассистент, которому трудно с формулами, спрашивает за вас** (тема школьной математики → таблица частей формулы → разбор на числах) · В быту | В статистике · диалог секции · панель экспериментов · разбор и ограничения секции · (только для секций с кодом) свёрнутый код Python · 2 вопроса для проверки.

**Динамические дашборды:** на каждой странице глав 1–13 есть дашборд с ключевыми моделями главы на одном экране (ползунки · ▶ воспроизведение · 4 числовые карточки · 2 графика · интерпретация). В сводном дашборде оглавления кнопками глав можно переключаться между 13 вариантами. Все экраны на белом фоне.

Каждая страница — один файл, открывается без внешних файлов (только шрифты Google Fonts). Можно скачать и открыть двойным щелчком.

## Данные и точность

- Данные всех экспериментов и поединков — **модели для объяснения с фиксированным seed**, а не реальные данные. На каждом графике стоит пометка «примерные значения», «модель для объяснения».
- Числа о компаниях и платформах из учебного пособия, источник которых не удалось проверить, не использованы или помечены «цитата из пособия».
- Финансовые главы (2·6·8) и итоговые страницы — **для обучения, не инвестиционная консультация.**
- Все числа пересчитаны заново; места, где текст отличается от исходника, записаны в подвале каждой страницы под заголовком **«Где я отошёл от исходника»** в виде «в исходнике A, на этой странице — B». Основные пункты:

| Урок | Исходник | В этой серии |
|---|---|---|
| 1·10 | Фразы о целях и содержании обучения из другого курса/главы | Заменено на содержание основного текста |
| 3 | Вероятность спама для двух слов 94,8% | 76,8% (расчёт наивного байеса) |
| 4 | P(B>A) 98.7% | 99,1% (пересчёт бета-распределением), «доверительный интервал» → «кредитный интервал» |
| 6 | Вероятность просрочки кредита 1,8%, одобрено | 2,5%, выше порога → дополнительная проверка |
| 6 | ρ = −0,5, риск двух активов «около 10%» | 7.5% |
| 7 | Нормальное распределение погоды 45·35·20% | По 1/3 (дважды стохастическая матрица) |
| 7 | CLV 183 000 вон | 141 900 вон (пересчитано с раскрытием таблицы переходов) |
| 8 | Средняя годовая выручка $1,6M | $1.83M |
| 9 | PPV (распространённость 10%) 68,7% | 67.9% |
| 11 | «95% доверительный интервал = вероятность 95%, что истинное значение внутри» | Различение частотного доверительного интервала и байесовского кредитного интервала |
| 5·6·7 | Решение задач совпадает с вопросами других глав | Новые вопросы на основе текста главы |

## Файлы

```
index.html                      목차
01_…html ~ 13_…html             회차 해설 (한 파일, 그림·데이터·코드 포함)
07m_midterm_review.html         중간 요약정리 및 퀴즈
13f_final_review.html           기말 요약정리 및 퀴즈
KG_00_registry.json             시리즈 지식 그래프 등록부 (개념 ID · 한영 이름)
assets/og_series.jpg            시리즈 공유 미리보기(목차 표지 1200×630)
assets/og/cover_*.jpg           페이지별 공유 미리보기 16장
docs/IMG_PROMPTS_all.md         그림 지시문 전체 70장 (시리즈 대표 표지 · 개별 표지 16 · 칸 그림 39 · 대결 그림 13, Genspark용)
docs/COVER_PROMPTS_series.md    표지 16장만 따로 모은 지시문
docs/IMG_00_index.md            이미지 제작 명세서와 매니페스트
src/                            페이지 데이터(pages/*.py)와 빌드 도구(build/, 대시보드는 build/dash.js)
src/build/tower.py·tower.js·tower.css  3D 본사 타워 첫 화면(층·부서·방 데이터와 그리기)
src/build/add_tower.py          빌드된 회차 HTML에 타워 블록만 넣거나 갈아 끼우기
src/build/home.py               목차 첫 화면(베이지안 해설·목차 카드·건물 썸네일)과 tower.html
```

## Пересобрать

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# fruitfly-lab-expressions 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 16쪽 생성
python3 src/build/add_tower.py        # (선택) 이미 빌드된 회차 HTML의 3D 타워 블록만 갈아 끼우기
python3 src/build/patch_home.py       # (선택) 이미 빌드된 index.html 첫 화면 고치기 + tower.html 만들기
python3 src/build/make_docs.py        # docs/ 생성 (src 기준 경로에 맞게 조정)
node src/build/check.js out/*.html    # 390·1280px 가로 넘침·콘솔 오류 점검 (Playwright)
```

## Источник

- Ан Сансун (2025). Курс лекций по байесовской статистике для специалистов по данным, главы 1–13, версия v2.1. Основной источник каждой страницы.
- Фоновые источники по сериям (Bayes 1763, Metropolis 1953, Page·Brin 1999, Blei 2003, Gal·Ghahramani 2016 и др.) включены в файлы CSL-JSON, BibTeX и RIS на каждой странице; сведения о библиографии помечены как «требует проверки».

---

Автор · Ан Сансун ([www.ahnboat.xyz](https://www.ahnboat.xyz)) · генеральный директор M-Robo

Имена, настройки и изображения персонажей (Доктор · ассистент (Хару) · Исследователь-дрозофила · АбаБот) принадлежат Ан Сансуну (физическому лицу) и не могут использоваться без разрешения. Изображения: набор персонажей 1.3 (fruitfly-lab-expressions @ 5269662), стажёрки Сия и Моа и зрители X1–X3 (@ 86d04ac).

---

<a id="vi"></a>

# Thống kê Bayes cho nhà khoa học dữ liệu — giải thích phòng thí nghiệm

![Tiến sĩ, trợ lý (Haru), Nhà nghiên cứu Ruồi giấm và AbaBot đang chỉ bản đồ khái niệm trong phòng thí nghiệm sáng sủa — ảnh bìa chuỗi](assets/og_series.jpg)

> Có thể học bằng con số cách bắt đầu từ niềm tin ban đầu và sửa dần khi bằng chứng đến không?

Chuỗi này dựng lại bản thảo bài giảng "Thống kê Bayes cho nhà khoa học dữ liệu" Chương 1–13 thành **trang giải thích phòng nghiên cứu dành cho độc giả không chuyên**. Tiến sĩ · trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt; trong các đối đầu, thực tập sinh Sia·Moa làm trọng tài, còn các thành viên X1·X2·X3 chưa công bố ngồi ở khán đài (mục "Các thành viên phòng nghiên cứu" ở mọi trang giới thiệu đủ chín thành viên; X1~X3 chỉ hiện khi nhấn nút 🔒).   Mọi thí nghiệm đều có thể chạy trực tiếp trên trình duyệt.

- **Xem ngay:** https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html

## Ngôn ngữ

Chuỗi này có sẵn bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html) |
<!-- /i18n:langtable -->

## Xem tòa nhà — Trụ sở P&E Global (3D)

Trang đầu của mỗi chương là trụ sở P&E Global ở Seoul của tập đoàn đa quốc gia giả định **P&E Global (Prior & Evidence Global)**. Mỗi chương là một phòng ban, và mỗi phòng ban là một tầng.

- **Mục lục (index):** Trang đầu là phần giải thích thống kê Bayes (xác suất tiên nghiệm × khả năng → xác suất hậu nghiệm, thí nghiệm tự sửa niềm tin, so sánh với thống kê tần suất, thẻ mục lục theo chương). Tòa nhà được liên kết qua ô **Tòa nhà** trong ảnh thu nhỏ ở phần mở đầu và thẻ ảnh "Tham quan tòa nhà".
- **Xem tòa nhà ([tower.html](tower.vi.html), sảnh):** Hiển thị toàn bộ tòa nhà ở dạng 3D. Nhấn tầng sẽ mở thẻ giới thiệu phòng ban; bảng chỉ dẫn từng tầng bên phải (như bảng thang máy) và giờ các chi nhánh (Seoul·London·New York·Singapore) giúp bạn lên tầng ngay.
- **Trang theo tầng:** Sau khi tầng đó sáng lên trong tòa nhà, nó được lấy ra ngoài và trở thành **mặt bằng tầng**. Mỗi phòng chính là một ô của tầng đó (quầy lễ tân = tóm tắt 3 dòng, phòng họp ①②③ = ô, phòng điều hành = bảng điều khiển, sảnh đối đầu, quầy tổng kết, phòng tài liệu). Người đi bộ di chuyển theo thứ tự quan sát, và nhấn vào phòng để đi xuống ô đó. Các nút thang máy ở dưới giúp chuyển sang tầng trên/dưới (trang trước/sau) và sảnh (mục lục).

| tầng | Phòng ban (chi nhánh hợp tác) | trang |
|---|---|---|
| R | Đài quan sát trên mái | Tóm tắt cuối kỳ và câu đố |
| 13F | Phòng chiến lược kinh doanh · Hội đồng quản trị (trụ sở Seoul) | 13 Dự án tổng hợp |
| 12F | Bộ phận vận hành cửa hàng toàn cầu (Dubai) | 12 Bayes phân cấp |
| 11F | Phòng AI truyền thông·thị giác (Paris) | 11 Thị giác máy tính |
| 10F | Trung tâm VOC toàn cầu (Tokyo) | 10 Xử lý ngôn ngữ tự nhiên |
| 9F | Phòng phân tích nhân quả trải nghiệm khách hàng (Toronto) | 09 Mạng Bayes |
| 8F | Chuỗi cung ứng·Lập kế hoạch chiến lược (Rotterdam) | 08 Monte Carlo |
| 7M | Sảnh kiểm tra giữa kỳ | Tóm tắt giữa kỳ và câu đố |
| 7F | Trung tâm hành trình khách hàng·CRM (Sydney) | 07 Chuỗi Markov |
| 6F | Bộ phận tín dụng·quản trị rủi ro (London) | 06 Rủi ro tài chính |
| 5F | Nhóm gợi ý cá nhân hóa (Singapore) | 05 Hệ thống gợi ý |
| 4F | Bộ phận tăng trưởng marketing (San Francisco) | 04 Kiểm định A/B |
| 3F | Trung tâm tin cậy·bảo mật (Dublin) | 03 Tư duy Bayes |
| 2F | Phòng chiến lược đầu tư (New York) | 02 Xác suất |
| 1F | Trung tâm nghiên cứu thị trường toàn cầu (Seoul · New York) | 01 Thống kê |
| L | Sảnh · Quầy lễ tân | Xem tòa nhà (tower.html) · Mục lục |

Phần 3D được vẽ bằng three.js (CDN jsdelivr). Nếu không tải được, bạn vẫn có thể di chuyển bằng bảng chỉ dẫn bên phải. Cấu hình công ty và chi nhánh chỉ là thiết lập minh họa.

## Cấu trúc (15 trang + mục lục)

| trang | Tiêu đề | Tự tay thử | Đối đầu |
|---|---|---|---|
| [index](index.vi.html) | Mục lục · **Thống kê Bayes là gì?** (tiên nghiệm·khả năng·hậu nghiệm, thí nghiệm sửa niềm tin, so sánh với thống kê tần suất) · Khảm bìa (15 trang + tòa nhà) · Thẻ mục lục theo từng buổi · **Ảnh thu nhỏ xem tòa nhà → [tower.html](tower.vi.html)** · Tập hợp điểm chính một dòng (39) · Bảng điều khiển tổng hợp · Sơ đồ khái niệm | — | — |
| [01](01_what_is_statistics.vi.html) | Thống kê học là gì? — Câu chuyện dữ liệu hằng ngày | Độ lệch chuẩn và hệ số biến thiên của tỷ lệ đánh bóng, 100 lần thăm dò ý kiến, số người mua bảo hiểm | 1.000 người ngẫu nhiên so với 20.000 người tự nguyện |
| [02](02_probability.vi.html) | Xác suất là gì? — Từ tung đồng xu đến đầu tư chứng khoán | Xác suất có điều kiện với bộ bài, hệ số tương quan và danh mục đầu tư, tung đồng xu 1.000 lần | Ngụy biện của con bạc |
| [03](03_bayesian_thinking.vi.html) | Tư duy Bayes — Trí tuệ của sự cập nhật | Lưới điểm 10.000 người, Naive Bayes cho thư rác, chuỗi bằng chứng tin giả | Tỷ lệ cơ sở |
| [04](04_ab_test.vi.html) | Phân tích dữ liệu khách hàng — Làm chủ kiểm định A/B | Phễu mua hàng, trung bình Bayes, phân phối Beta P(B>A) | Quyết định ngày đầu vs mẫu đủ lớn |
| [05](05_recommender.vi.html) | Bí mật của hệ thống gợi ý — Khoa học cá nhân hóa | Luật kết hợp, lượt nhấp vs thời gian xem, lọc cộng tác bằng cosine | Theo độ phổ biến vs lọc cộng tác |
| [06](06_financial_risk.vi.html) | Phân tích rủi ro tài chính — cách xử lý bất định | Tỷ số khả năng khoản vay, tin tức giả định, danh mục | Phân tán vs tập trung (có điều kiện) |
| [07](07_markov_chain.vi.html) | Chuỗi Markov — dự đoán biến đổi trạng thái | Phân phối chuẩn dừng, PageRank, giá trị vòng đời khách hàng | Doanh thu hiện tại vs tỷ lệ giữ chân |
| [07m](07m_midterm_review.vi.html) | **Tóm tắt giữa kỳ và câu đố** (buổi 1–7) | 32 câu hỏi trong giáo trình, 7 bài tính nghiệp vụ, điểm theo từng buổi | — |
| [08](08_monte_carlo.vi.html) | Mô phỏng Monte Carlo — Lời giải cho bài toán phức tạp | Giá trị P10·P50·P90, chuỗi cung ứng, π, MCMC | 100 lần so với 10.000 lần |
| [09](09_bayesian_network.vi.html) | Mạng Bayes — tìm quan hệ nhân quả | Phễu email, PPV chẩn đoán, lưới yếu tố hài lòng | Yếu tố gây nhiễu |
| [10](10_nlp_bayes.vi.html) | Xử lý ngôn ngữ tự nhiên — Phân tích Bayes cho dữ liệu văn bản | Cảm xúc đánh giá, khoảng tín dụng tỷ lệ dư luận, phán định chủ đề | Quy tắc một từ vs Naive Bayes |
| [11](11_bayesian_vision.vi.html) | Hình ảnh & truyền thông — Thị giác máy tính Bayes | Hậu xác suất hashtag, ma trận 2×2 X-ray, MC dropout | Dự đoán một lần vs xem độ dao động |
| [12](12_hierarchical_bayes.vi.html) | Phân tích dữ liệu doanh nghiệp — Mô hình Bayes phân cấp | Poisson, co lại theo cửa hàng·khu vực, hiệu chỉnh người đánh giá | Riêng lẻ vs phân cấp |
| [13](13_capstone.vi.html) | Dự án tổng hợp — Khoa học dữ liệu thực chiến | Phân khúc Dirichlet, A/B ứng dụng, kịch bản | Áp dụng ngay vs theo từng bước (có điều kiện) |
| [13f](13f_final_review.vi.html) | **Tóm tắt cuối kỳ và câu đố** (buổi 8–13) | 30 câu hỏi trong giáo trình, 6 bài tính nghiệp vụ, điểm theo từng buổi | — |

Kết quả đối đầu là Ruồi giấm thắng 7 · AbaBot thắng 4 · có điều kiện 2, được phân chia để không gây hiểu lầm rằng "cứ nghi ngờ là thắng".

## Cấu trúc của trang mỗi buổi (cho người không chuyên)

**Tòa nhà trụ sở 3D (đường đi tham quan theo mặt bằng tầng này)** → Bìa → Phần mở đầu → **Gửi người mới — trang này trong 3 dòng** (hướng dẫn đọc · mở rộng toàn bộ nội dung gấp) → Nhân vật → Vì sao chủ đề này → Bức tranh lớn → Ô ①②③ → **Bảng điều khiển nhìn nhanh** → Đối đầu → Tổng kết → Kết → Chỉ mục tri thức → Gói bản thể học·thư mục → Chân trang.

Mỗi ô (bản cập nhật 2026-11-11 cho người mới đọc): **Một điều cần mang đi từ ô này** (điểm chính một dòng) · **Vì sao dùng phương pháp này** (tình huống → hạn chế của phương pháp trước → lời giải → nói dễ hiểu) · **Trợ lý Haru hỏi thay bạn về công thức toán** (đơn nguyên toán phổ thông → bảng các mảnh công thức → thử một lần bằng số) · Trong đời thường | Theo thống kê · hội thoại trong ô · bảng thí nghiệm · lời giải và giới hạn của ô · (chỉ ô có mã) mã Python gấp lại · 2 câu hỏi kiểm tra.

**Bảng điều khiển động:** Mỗi trang buổi 1–13 có một bảng điều khiển tập hợp mô hình cốt lõi của buổi đó trên một màn hình (thanh trượt · ▶ phát · 4 thẻ số · 2 hình vẽ · diễn giải). Trong bảng điều khiển tổng hợp ở mục lục, bạn có thể chuyển qua 13 buổi bằng các nút. Toàn bộ nền màn hình là màu trắng.

Mỗi trang là một tệp và mở được mà không cần tệp ngoài (chỉ phông chữ từ Google Fonts). Bạn cũng có thể tải về và nhấp đúp để mở.

## Dữ liệu và độ chính xác

- Dữ liệu của mọi thí nghiệm·đối đầu là **mô hình minh họa đã cố định hạt giống** và không phải dữ liệu thật. Mỗi hình có con dấu "Giá trị ví dụ" và "Mô hình minh họa".
- Trong các con số về doanh nghiệp·nền tảng mà giáo trình trích dẫn, những số không xác minh được nguồn thì không được dùng, hoặc được đánh dấu "trích từ giáo trình".
- Các buổi tài chính (2·6·8) và trang tóm tắt **chỉ mang tính giáo dục và không phải tư vấn đầu tư.**
- Mọi con số đều đã được tính lại, và những chỗ khác với dữ liệu gốc được ghi ở chân trang mỗi trang với nội dung **"Chỗ dùng khác dữ liệu gốc"**, dạng "A trong dữ liệu gốc được đổi thành B trên trang này". Các mục chính:

| Buổi | Dữ liệu gốc | Trong loạt này |
|---|---|---|
| 1·10 | Câu chữ mục tiêu·nội dung học thuộc khóa/buổi khác | Đổi theo nội dung bài |
| 3 | Xác suất thư rác hai từ 94.8% | 76.8% (tính theo Naive Bayes) |
| 4 | P(B>A) 98.7% | 99.1% (tính lại theo phân phối Beta), "khoảng tin cậy" → "khoảng tín dụng" |
| 6 | Xác suất vỡ nợ khoản vay 1.8%, duyệt | 2.5%, vượt chuẩn → thẩm định thêm |
| 6 | ρ = −0.5 rủi ro hai tài sản "khoảng 10%" | 7.5% |
| 7 | Phân phối chuẩn thời tiết 45·35·20% | Mỗi loại 1/3 (ma trận xác suất kép) |
| 7 | CLV 183.000 won | 141.900 won (tính lại làm rõ bảng chuyển trạng thái) |
| 8 | Doanh thu năm trung bình $1.6M | $1.83M |
| 9 | PPV (tỷ lệ mắc 10%) 68.7% | 67.9% |
| 11 | "Khoảng tin cậy 95% = xác suất 95% chứa giá trị thật" | Phân biệt khoảng tin cậy tần suất và khoảng tín dụng Bayes |
| 5·6·7 | Bài giải trùng với câu hỏi của buổi khác | Câu hỏi mới lấy từ nội dung buổi |

## Tệp

```
index.html                      목차
01_…html ~ 13_…html             회차 해설 (한 파일, 그림·데이터·코드 포함)
07m_midterm_review.html         중간 요약정리 및 퀴즈
13f_final_review.html           기말 요약정리 및 퀴즈
KG_00_registry.json             시리즈 지식 그래프 등록부 (개념 ID · 한영 이름)
assets/og_series.jpg            시리즈 공유 미리보기(목차 표지 1200×630)
assets/og/cover_*.jpg           페이지별 공유 미리보기 16장
docs/IMG_PROMPTS_all.md         그림 지시문 전체 70장 (시리즈 대표 표지 · 개별 표지 16 · 칸 그림 39 · 대결 그림 13, Genspark용)
docs/COVER_PROMPTS_series.md    표지 16장만 따로 모은 지시문
docs/IMG_00_index.md            이미지 제작 명세서와 매니페스트
src/                            페이지 데이터(pages/*.py)와 빌드 도구(build/, 대시보드는 build/dash.js)
src/build/tower.py·tower.js·tower.css  3D 본사 타워 첫 화면(층·부서·방 데이터와 그리기)
src/build/add_tower.py          빌드된 회차 HTML에 타워 블록만 넣거나 갈아 끼우기
src/build/home.py               목차 첫 화면(베이지안 해설·목차 카드·건물 썸네일)과 tower.html
```

## Dựng lại

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# fruitfly-lab-expressions 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 16쪽 생성
python3 src/build/add_tower.py        # (선택) 이미 빌드된 회차 HTML의 3D 타워 블록만 갈아 끼우기
python3 src/build/patch_home.py       # (선택) 이미 빌드된 index.html 첫 화면 고치기 + tower.html 만들기
python3 src/build/make_docs.py        # docs/ 생성 (src 기준 경로에 맞게 조정)
node src/build/check.js out/*.html    # 390·1280px 가로 넘침·콘솔 오류 점검 (Playwright)
```

## Nguồn

- Ahn Sangsun (2025). Bản thảo bài giảng Thống kê Bayes cho nhà khoa học dữ liệu, buổi 1–13 v2.1. Nguồn chính của mỗi trang.
- Фоновые источники по сериям (Bayes 1763, Metropolis 1953, Page·Brin 1999, Blei 2003, Gal·Ghahramani 2016 и др.) включены в файлы CSL-JSON, BibTeX и RIS на каждой странице; сведения о библиографии помечены как «требует проверки».

---

Tác giả · Ahn Sangsun ([www.ahnboat.xyz](https://www.ahnboat.xyz)) · Giám đốc điều hành M-Robo

Tên, thiết lập và bản quyền hình vẽ của các nhân vật (Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot) thuộc về Ahn Sangsun (cá nhân) và không được dùng khi chưa có phép. Hình vẽ: Bộ nhân vật 1.3 (fruitfly-lab-expressions @ 5269662), thực tập sinh Sia·Moa và khán giả X1~X3 (@ 86d04ac).

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Thống kê Bayes cho nhà khoa học dữ liệu — giải thích phòng thí nghiệm

![Tiến sĩ, trợ lý (Haru), Nhà nghiên cứu Ruồi giấm và AbaBot đang chỉ bản đồ khái niệm trong phòng thí nghiệm sáng sủa — ảnh bìa chuỗi](assets/og_series.jpg)

> Có thể học bằng con số cách bắt đầu từ niềm tin ban đầu và sửa dần khi bằng chứng đến không?

Chuỗi này dựng lại bản thảo bài giảng "Thống kê Bayes cho nhà khoa học dữ liệu" Chương 1–13 thành **trang giải thích phòng nghiên cứu dành cho độc giả không chuyên**. Tiến sĩ · trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt; trong các đối đầu, thực tập sinh Sia·Moa làm trọng tài, còn các thành viên X1·X2·X3 chưa công bố ngồi ở khán đài (mục "Các thành viên phòng nghiên cứu" ở mọi trang giới thiệu đủ chín thành viên; X1~X3 chỉ hiện khi nhấn nút 🔒).   Mọi thí nghiệm đều có thể chạy trực tiếp trên trình duyệt.

- **Xem ngay:** https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html

## Ngôn ngữ

Chuỗi này có sẵn bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html) |
<!-- /i18n:langtable -->

## Xem tòa nhà — Trụ sở P&E Global (3D)

Trang đầu của mỗi chương là trụ sở P&E Global ở Seoul của tập đoàn đa quốc gia giả định **P&E Global (Prior & Evidence Global)**. Mỗi chương là một phòng ban, và mỗi phòng ban là một tầng.

- **Mục lục (index):** Trang đầu là phần giải thích thống kê Bayes (xác suất tiên nghiệm × khả năng → xác suất hậu nghiệm, thí nghiệm tự sửa niềm tin, so sánh với thống kê tần suất, thẻ mục lục theo chương). Tòa nhà được liên kết qua ô **Tòa nhà** trong ảnh thu nhỏ ở phần mở đầu và thẻ ảnh "Tham quan tòa nhà".
- **Xem tòa nhà ([tower.html](tower.vi.html), sảnh):** Hiển thị toàn bộ tòa nhà ở dạng 3D. Nhấn tầng sẽ mở thẻ giới thiệu phòng ban; bảng chỉ dẫn từng tầng bên phải (như bảng thang máy) và giờ các chi nhánh (Seoul·London·New York·Singapore) giúp bạn lên tầng ngay.
- **Trang theo tầng:** Sau khi tầng đó sáng lên trong tòa nhà, nó được lấy ra ngoài và trở thành **mặt bằng tầng**. Mỗi phòng chính là một ô của tầng đó (quầy lễ tân = tóm tắt 3 dòng, phòng họp ①②③ = ô, phòng điều hành = bảng điều khiển, sảnh đối đầu, quầy tổng kết, phòng tài liệu). Người đi bộ di chuyển theo thứ tự quan sát, và nhấn vào phòng để đi xuống ô đó. Các nút thang máy ở dưới giúp chuyển sang tầng trên/dưới (trang trước/sau) và sảnh (mục lục).

| tầng | Phòng ban (chi nhánh hợp tác) | trang |
|---|---|---|
| R | Đài quan sát trên mái | Tóm tắt cuối kỳ và câu đố |
| 13F | Phòng chiến lược kinh doanh · Hội đồng quản trị (trụ sở Seoul) | 13 Dự án tổng hợp |
| 12F | Bộ phận vận hành cửa hàng toàn cầu (Dubai) | 12 Bayes phân cấp |
| 11F | Phòng AI truyền thông·thị giác (Paris) | 11 Thị giác máy tính |
| 10F | Trung tâm VOC toàn cầu (Tokyo) | 10 Xử lý ngôn ngữ tự nhiên |
| 9F | Phòng phân tích nhân quả trải nghiệm khách hàng (Toronto) | 09 Mạng Bayes |
| 8F | Chuỗi cung ứng·Lập kế hoạch chiến lược (Rotterdam) | 08 Monte Carlo |
| 7M | Sảnh kiểm tra giữa kỳ | Tóm tắt giữa kỳ và câu đố |
| 7F | Trung tâm hành trình khách hàng·CRM (Sydney) | 07 Chuỗi Markov |
| 6F | Bộ phận tín dụng·quản trị rủi ro (London) | 06 Rủi ro tài chính |
| 5F | Nhóm gợi ý cá nhân hóa (Singapore) | 05 Hệ thống gợi ý |
| 4F | Bộ phận tăng trưởng marketing (San Francisco) | 04 Kiểm định A/B |
| 3F | Trung tâm tin cậy·bảo mật (Dublin) | 03 Tư duy Bayes |
| 2F | Phòng chiến lược đầu tư (New York) | 02 Xác suất |
| 1F | Trung tâm nghiên cứu thị trường toàn cầu (Seoul · New York) | 01 Thống kê |
| L | Sảnh · Quầy lễ tân | Xem tòa nhà (tower.html) · Mục lục |

Phần 3D được vẽ bằng three.js (CDN jsdelivr). Nếu không tải được, bạn vẫn có thể di chuyển bằng bảng chỉ dẫn bên phải. Cấu hình công ty và chi nhánh chỉ là thiết lập minh họa.

## Cấu trúc (15 trang + mục lục)

| trang | Tiêu đề | Tự tay thử | Đối đầu |
|---|---|---|---|
| [index](index.vi.html) | Mục lục · **Thống kê Bayes là gì?** (tiên nghiệm·khả năng·hậu nghiệm, thí nghiệm sửa niềm tin, so sánh với thống kê tần suất) · Khảm bìa (15 trang + tòa nhà) · Thẻ mục lục theo từng buổi · **Ảnh thu nhỏ xem tòa nhà → [tower.html](tower.vi.html)** · Tập hợp điểm chính một dòng (39) · Bảng điều khiển tổng hợp · Sơ đồ khái niệm | — | — |
| [01](01_what_is_statistics.vi.html) | Thống kê học là gì? — Câu chuyện dữ liệu hằng ngày | Độ lệch chuẩn và hệ số biến thiên của tỷ lệ đánh bóng, 100 lần thăm dò ý kiến, số người mua bảo hiểm | 1.000 người ngẫu nhiên so với 20.000 người tự nguyện |
| [02](02_probability.vi.html) | Xác suất là gì? — Từ tung đồng xu đến đầu tư chứng khoán | Xác suất có điều kiện với bộ bài, hệ số tương quan và danh mục đầu tư, tung đồng xu 1.000 lần | Ngụy biện của con bạc |
| [03](03_bayesian_thinking.vi.html) | Tư duy Bayes — Trí tuệ của sự cập nhật | Lưới điểm 10.000 người, Naive Bayes cho thư rác, chuỗi bằng chứng tin giả | Tỷ lệ cơ sở |
| [04](04_ab_test.vi.html) | Phân tích dữ liệu khách hàng — Làm chủ kiểm định A/B | Phễu mua hàng, trung bình Bayes, phân phối Beta P(B>A) | Quyết định ngày đầu vs mẫu đủ lớn |
| [05](05_recommender.vi.html) | Bí mật của hệ thống gợi ý — Khoa học cá nhân hóa | Luật kết hợp, lượt nhấp vs thời gian xem, lọc cộng tác bằng cosine | Theo độ phổ biến vs lọc cộng tác |
| [06](06_financial_risk.vi.html) | Phân tích rủi ro tài chính — cách xử lý bất định | Tỷ số khả năng khoản vay, tin tức giả định, danh mục | Phân tán vs tập trung (có điều kiện) |
| [07](07_markov_chain.vi.html) | Chuỗi Markov — dự đoán biến đổi trạng thái | Phân phối chuẩn dừng, PageRank, giá trị vòng đời khách hàng | Doanh thu hiện tại vs tỷ lệ giữ chân |
| [07m](07m_midterm_review.vi.html) | **Tóm tắt giữa kỳ và câu đố** (buổi 1–7) | 32 câu hỏi trong giáo trình, 7 bài tính nghiệp vụ, điểm theo từng buổi | — |
| [08](08_monte_carlo.vi.html) | Mô phỏng Monte Carlo — Lời giải cho bài toán phức tạp | Giá trị P10·P50·P90, chuỗi cung ứng, π, MCMC | 100 lần so với 10.000 lần |
| [09](09_bayesian_network.vi.html) | Mạng Bayes — tìm quan hệ nhân quả | Phễu email, PPV chẩn đoán, lưới yếu tố hài lòng | Yếu tố gây nhiễu |
| [10](10_nlp_bayes.vi.html) | Xử lý ngôn ngữ tự nhiên — Phân tích Bayes cho dữ liệu văn bản | Cảm xúc đánh giá, khoảng tín dụng tỷ lệ dư luận, phán định chủ đề | Quy tắc một từ vs Naive Bayes |
| [11](11_bayesian_vision.vi.html) | Hình ảnh & truyền thông — Thị giác máy tính Bayes | Hậu xác suất hashtag, ma trận 2×2 X-ray, MC dropout | Dự đoán một lần vs xem độ dao động |
| [12](12_hierarchical_bayes.vi.html) | Phân tích dữ liệu doanh nghiệp — Mô hình Bayes phân cấp | Poisson, co lại theo cửa hàng·khu vực, hiệu chỉnh người đánh giá | Riêng lẻ vs phân cấp |
| [13](13_capstone.vi.html) | Dự án tổng hợp — Khoa học dữ liệu thực chiến | Phân khúc Dirichlet, A/B ứng dụng, kịch bản | Áp dụng ngay vs theo từng bước (có điều kiện) |
| [13f](13f_final_review.vi.html) | **Tóm tắt cuối kỳ và câu đố** (buổi 8–13) | 30 câu hỏi trong giáo trình, 6 bài tính nghiệp vụ, điểm theo từng buổi | — |

Kết quả đối đầu là Ruồi giấm thắng 7 · AbaBot thắng 4 · có điều kiện 2, được phân chia để không gây hiểu lầm rằng "cứ nghi ngờ là thắng".

## Cấu trúc của trang mỗi buổi (cho người không chuyên)

**Tòa nhà trụ sở 3D (đường đi tham quan theo mặt bằng tầng này)** → Bìa → Phần mở đầu → **Gửi người mới — trang này trong 3 dòng** (hướng dẫn đọc · mở rộng toàn bộ nội dung gấp) → Nhân vật → Vì sao chủ đề này → Bức tranh lớn → Ô ①②③ → **Bảng điều khiển nhìn nhanh** → Đối đầu → Tổng kết → Kết → Chỉ mục tri thức → Gói bản thể học·thư mục → Chân trang.

Mỗi ô (bản cập nhật 2026-11-11 cho người mới đọc): **Một điều cần mang đi từ ô này** (điểm chính một dòng) · **Vì sao dùng phương pháp này** (tình huống → hạn chế của phương pháp trước → lời giải → nói dễ hiểu) · **Trợ lý Haru hỏi thay bạn về công thức toán** (đơn nguyên toán phổ thông → bảng các mảnh công thức → thử một lần bằng số) · Trong đời thường | Theo thống kê · hội thoại trong ô · bảng thí nghiệm · lời giải và giới hạn của ô · (chỉ ô có mã) mã Python gấp lại · 2 câu hỏi kiểm tra.

**Bảng điều khiển động:** Mỗi trang buổi 1–13 có một bảng điều khiển tập hợp mô hình cốt lõi của buổi đó trên một màn hình (thanh trượt · ▶ phát · 4 thẻ số · 2 hình vẽ · diễn giải). Trong bảng điều khiển tổng hợp ở mục lục, bạn có thể chuyển qua 13 buổi bằng các nút. Toàn bộ nền màn hình là màu trắng.

Mỗi trang là một tệp và mở được mà không cần tệp ngoài (chỉ phông chữ từ Google Fonts). Bạn cũng có thể tải về và nhấp đúp để mở.

## Dữ liệu và độ chính xác

- Dữ liệu của mọi thí nghiệm·đối đầu là **mô hình minh họa đã cố định hạt giống** và không phải dữ liệu thật. Mỗi hình có con dấu "Giá trị ví dụ" và "Mô hình minh họa".
- Trong các con số về doanh nghiệp·nền tảng mà giáo trình trích dẫn, những số không xác minh được nguồn thì không được dùng, hoặc được đánh dấu "trích từ giáo trình".
- Các buổi tài chính (2·6·8) và trang tóm tắt **chỉ mang tính giáo dục và không phải tư vấn đầu tư.**
- Mọi con số đều đã được tính lại, và những chỗ khác với dữ liệu gốc được ghi ở chân trang mỗi trang với nội dung **"Chỗ dùng khác dữ liệu gốc"**, dạng "A trong dữ liệu gốc được đổi thành B trên trang này". Các mục chính:

| Buổi | Dữ liệu gốc | Trong loạt này |
|---|---|---|
| 1·10 | Câu chữ mục tiêu·nội dung học thuộc khóa/buổi khác | Đổi theo nội dung bài |
| 3 | Xác suất thư rác hai từ 94.8% | 76.8% (tính theo Naive Bayes) |
| 4 | P(B>A) 98.7% | 99.1% (tính lại theo phân phối Beta), "khoảng tin cậy" → "khoảng tín dụng" |
| 6 | Xác suất vỡ nợ khoản vay 1.8%, duyệt | 2.5%, vượt chuẩn → thẩm định thêm |
| 6 | ρ = −0.5 rủi ro hai tài sản "khoảng 10%" | 7.5% |
| 7 | Phân phối chuẩn thời tiết 45·35·20% | Mỗi loại 1/3 (ma trận xác suất kép) |
| 7 | CLV 183.000 won | 141.900 won (tính lại làm rõ bảng chuyển trạng thái) |
| 8 | Doanh thu năm trung bình $1.6M | $1.83M |
| 9 | PPV (tỷ lệ mắc 10%) 68.7% | 67.9% |
| 11 | "Khoảng tin cậy 95% = xác suất 95% chứa giá trị thật" | Phân biệt khoảng tin cậy tần suất và khoảng tín dụng Bayes |
| 5·6·7 | Bài giải trùng với câu hỏi của buổi khác | Câu hỏi mới lấy từ nội dung buổi |

## Tệp

```
index.html                      목차
01_…html ~ 13_…html             회차 해설 (한 파일, 그림·데이터·코드 포함)
07m_midterm_review.html         중간 요약정리 및 퀴즈
13f_final_review.html           기말 요약정리 및 퀴즈
KG_00_registry.json             시리즈 지식 그래프 등록부 (개념 ID · 한영 이름)
assets/og_series.jpg            시리즈 공유 미리보기(목차 표지 1200×630)
assets/og/cover_*.jpg           페이지별 공유 미리보기 16장
docs/IMG_PROMPTS_all.md         그림 지시문 전체 70장 (시리즈 대표 표지 · 개별 표지 16 · 칸 그림 39 · 대결 그림 13, Genspark용)
docs/COVER_PROMPTS_series.md    표지 16장만 따로 모은 지시문
docs/IMG_00_index.md            이미지 제작 명세서와 매니페스트
src/                            페이지 데이터(pages/*.py)와 빌드 도구(build/, 대시보드는 build/dash.js)
src/build/tower.py·tower.js·tower.css  3D 본사 타워 첫 화면(층·부서·방 데이터와 그리기)
src/build/add_tower.py          빌드된 회차 HTML에 타워 블록만 넣거나 갈아 끼우기
src/build/home.py               목차 첫 화면(베이지안 해설·목차 카드·건물 썸네일)과 tower.html
```

## Dựng lại

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# fruitfly-lab-expressions 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 16쪽 생성
python3 src/build/add_tower.py        # (선택) 이미 빌드된 회차 HTML의 3D 타워 블록만 갈아 끼우기
python3 src/build/patch_home.py       # (선택) 이미 빌드된 index.html 첫 화면 고치기 + tower.html 만들기
python3 src/build/make_docs.py        # docs/ 생성 (src 기준 경로에 맞게 조정)
node src/build/check.js out/*.html    # 390·1280px 가로 넘침·콘솔 오류 점검 (Playwright)
```

## Nguồn

- Ahn Sangsun (2025). Bản thảo bài giảng Thống kê Bayes cho nhà khoa học dữ liệu, buổi 1–13 v2.1. Nguồn chính của mỗi trang.
- Các tài liệu nền theo từng tập (Bayes 1763, Metropolis 1953, Page·Brin 1999, Blei 2003, Gal·Ghahramani 2016 v.v.) được đính kèm dưới dạng CSL-JSON, BibTeX và RIS trong gói của từng trang; các chi tiết thư mục được đánh dấu "cần kiểm tra".

---

Tác giả · Ahn Sangsun ([www.ahnboat.xyz](https://www.ahnboat.xyz)) · Giám đốc điều hành M-Robo

Tên, thiết lập và bản quyền hình vẽ của các nhân vật (Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot) thuộc về Ahn Sangsun (cá nhân) và không được dùng khi chưa có phép. Hình vẽ: Bộ nhân vật 1.3 (fruitfly-lab-expressions @ 5269662), thực tập sinh Sia·Moa và khán giả X1~X3 (@ 86d04ac).

---

<a id="en"></a>

# Bayesian Statistics for Data Scientists — Lab Commentary

![Series cover: Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot in a bright lab pointing at a concept map](assets/og_series.jpg)

> Can we learn to start from a prior belief and revise it, using numbers, each time new evidence arrives?

This series remakes the lecture manuscripts "Bayesian Statistics for Data Scientists," Sessions 1–13, as **lab guide pages for non-specialist readers**. The Doctor, Assistant (Haru), Fruit Fly Researcher, and AbaBot guide you; in the showdowns, interns Sia and Moa act as judges, and the not-yet-revealed members X1, X2, and X3 sit in the gallery (all pages' "lab members" introductions feature nine members, and X1–X3 appear only when you press the 🔒 button). Every experiment can be run directly in your browser.

- **Open now:** https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html

## Languages

This series is available in the Korean original and six foreign-language editions.

- How to choose: Pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Automatic switching: On your first visit to a Korean page, if your browser language is supported, you are moved to that language edition. If you enter through a translated address, it opens as is.
- Append `?lang=en` to the end of the address to open directly in that language.
- Language edition files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Languages | File name | Open now |
|---|---|---|
| 한국어 | `index.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.html) |
| English | `index.en.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html) |
| 中文 | `index.zh.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html) |
| 日本語 | `index.ja.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html) |
| Русский | `index.ru.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open now](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html) |
<!-- /i18n:langtable -->

## Building view — P&E Global headquarters tower (3D)

The first screen of each session page is the Seoul headquarters tower of the fictional multinational **P&E Global (Prior & Evidence Global)**. One session is one department, and one department is one floor.

- **Contents (index):** The first screen is the Bayesian statistics guide (prior × likelihood → posterior, a hands-on belief-revision experiment, comparison with frequentism, and session index cards). The building is linked from the **Building** tile in the header thumbnail mosaic and the "Tour the building" thumbnail card.
- **Building view ([tower.html](tower.en.html), lobby):** Shows the whole building in 3D. Tap a floor to open its department guide card, and use the **floor directory** on the right (like an elevator panel) and the overseas office times (Seoul, London, New York, Singapore) to go straight to any floor.
- **Round page:** Once that floor lights up in the building, it's pulled out as a **floor plan**. Each room is a section of that round (the info desk = 3-line summary, meeting rooms ①②③ = sections, the situation room = dashboard, the showdown hall, the wrap-up desk, the archive). You move in the order a visitor would look around, and tapping a room takes you down into that section. The elevator buttons at the bottom move you up or down a floor (the previous and next rounds) or back to the lobby (the table of contents).

| Floor | Department (partner branch) | Page |
|---|---|---|
| R | Rooftop observatory | Final review summary and quiz |
| 13F | Strategy office & Board (Seoul HQ) | 13 Capstone project |
| 12F | Global store operations (Dubai) | 12 Hierarchical Bayes |
| 11F | Media & vision AI lab (Paris) | 11 Computer vision |
| 10F | Global VOC center (Tokyo) | 10 Natural language processing |
| 9F | Customer experience causal analysis (Toronto) | 09 Bayesian networks |
| 8F | Supply chain & strategy planning (Rotterdam) | 08 Monte Carlo |
| 7M | Midterm check lounge | Midterm summary and quiz |
| 7F | Customer journey & CRM center (Sydney) | 07 Markov chains |
| 6F | Credit & risk management (London) | 06 Financial risk |
| 5F | Personalized recommendation team (Singapore) | 05 Recommender systems |
| 4F | Growth marketing (San Francisco) | 04 A/B testing |
| 3F | Trust & security center (Dublin) | 03 Bayesian thinking |
| 2F | Investment strategy office (New York) | 02 Probability |
| 1F | Global market research center (Seoul · New York) | 01 Statistics |
| L | Lobby · info desk | Building view (tower.html) · table of contents |

The 3D view is drawn with three.js (jsdelivr CDN). If it fails to load, you can still navigate using the sign on the right. The company and branch settings are fictional examples for explanation.

## Structure (15 pages + table of contents)

| Page | Title | Try it yourself | Showdown |
|---|---|---|---|
| [index](index.en.html) | Table of contents · **What is Bayesian statistics?** (prior, likelihood, posterior; belief-updating experiment; comparison with frequentism) · cover mosaic (15 pages + building) · per-round contents cards · **building walkthrough thumbnail → [tower.html](tower.en.html)** · one-line key takeaways (39) · overall dashboard · concept flow | — | — |
| [01](01_what_is_statistics.en.html) | What is statistics? A story about data in everyday life | Standard deviation and coefficient of variation of batting averages, 100 opinion polls, number of insurance customers | Random 1,000 people vs 20,000 volunteers |
| [02](02_probability.en.html) | What is probability? From coin tossing to stock investing | Conditional probability with cards, correlation and portfolios, 1,000 coin flips | Gambler's fallacy |
| [03](03_bayesian_thinking.en.html) | The Bayesian way of thinking — the wisdom of updating | A 10,000-point grid, Naive Bayes for spam, a chain of evidence for fake news | Base rate |
| [04](04_ab_test.en.html) | Customer data analysis — mastering A/B testing | Purchase funnel, Bayesian averages, Beta distribution P(B>A) | Deciding on day one vs enough sample |
| [05](05_recommender.en.html) | The secret of recommender systems — the science of personalization | Association rules, clicks vs watch time, cosine collaborative filtering | Popularity ranking vs collaborative filtering |
| [06](06_financial_risk.en.html) | Financial risk analysis — how to handle uncertainty | Likelihood ratio for loans, hypothetical news, portfolios | Diversification vs concentration (conditional) |
| [07](07_markov_chain.en.html) | Markov chains: predicting state changes | Stationary distribution, PageRank, customer lifetime value | Current sales vs retention rate |
| [07m](07m_midterm_review.en.html) | **Midterm summary and quiz** (rounds 1 to 7) | 32 textbook questions, 7 practical calculation problems, scores per round | — |
| [08](08_monte_carlo.en.html) | Monte Carlo simulation — a solution for complex problems | Value P10, P50, P90, supply chain, π, MCMC | 100 times vs 10,000 times |
| [09](09_bayesian_network.en.html) | Bayesian networks — finding causal relationships | Email funnel, diagnostic PPV, a web of satisfaction factors | Confounding factor |
| [10](10_nlp_bayes.en.html) | Natural language processing — Bayesian analysis of text data | Review sentiment, credible intervals for opinion shares, topic judgment | Single-word rules vs Naive Bayes |
| [11](11_bayesian_vision.en.html) | Images & media: Bayesian computer vision | Posterior probability of hashtags, X-ray 2×2, MC dropout | One prediction vs watching the fluctuation |
| [12](12_hierarchical_bayes.en.html) | Corporate data analysis — hierarchical Bayesian models | Poisson, shrinkage across stores and regions, rater calibration | Separately vs hierarchically |
| [13](13_capstone.en.html) | Capstone project — practical data science | Dirichlet segmentation, app A/B, scenarios | Apply right away vs step by step (conditional) |
| [13f](13f_final_review.en.html) | **Final summary and quiz** (rounds 8 to 13) | 30 textbook questions, 6 practical calculation problems, scores per round | — |

The showdown results are split into Fruit Fly wins 7 · AbaBot wins 4 · conditional 2, so no one walks away thinking "just doubting always wins."

## Structure of each round page (for non-specialists)

**3D headquarters tower (this floor plan and the walkthrough order)** → cover → hero → **For first-time visitors: this page in 3 lines** (reading guide · expand all folded content) → characters → why this topic → the big picture → sections ①②③ → **dashboard at a glance** → showdown → wrap-up → outro → knowledge index → ontology & bibliography package → footer.

For each section (beginner-reader revision of 2026-11-11): **one thing to take from this section** (one-line takeaway) · **why this method** (the problem → the limits of the previous method → the solution → in plain words) · **the Assistant asks on behalf of anyone who struggles with math formulas** (school math unit → table of formula pieces → try it once with numbers) · everyday analogy | in statistics · section dialogue · experiment panel · worked solution and this section's limits · (only for sections with code) folded Python code · two check questions.

**Dynamic dashboards:** each round page from 1 to 13 has a dashboard that gathers that round's core model on one screen (sliders · ▶ play · four number cards · two charts · interpretation). In the overall dashboard in the table of contents, you can switch among the 13 rounds with round buttons. All screens have a white background.

Each page is a single file that opens without any external files (only the fonts come from Google Fonts). You can also download it and double-click to open.

## Data and accuracy

- All experiment and showdown data are **explanatory models with fixed seeds** and are not real data. Every chart carries an "example values" or "explanatory model" stamp.
- For company and platform figures cited in the textbook whose sources I could not confirm, I either left them out or marked them "cited in textbook."
- The finance rounds (2, 6, 8) and the summary pages are **for education only and are not investment advice.**
- All figures were recalculated, and where they differ from the source, the footer of each page carries a **"where this differs from the source"** note stating "the source's A is changed to B on this page." Key items:

| Round | Source | This series |
|---|---|---|
| 1·10 | Learning objectives and content wording from other courses/rounds | Changed to match the body content |
| 3 | Two-word spam probability 94.8% | 76.8% (Naive Bayes calculation) |
| 4 | P(B>A) 98.7% | 99.1% (recalculated with Beta distribution), "confidence interval" → "credible interval" |
| 6 | Loan default probability 1.8%, approved | 2.5%, above threshold → additional review |
| 6 | ρ = −0.5, two-asset risk "about 10%" | 7.5% |
| 7 | Weather stationary distribution 45·35·20% | 1/3 each (doubly stochastic matrix) |
| 7 | CLV 183,000 won | 141,900 won (recalculated after revealing the transition table) |
| 8 | Average annual sales $1.6M | $1.83M |
| 9 | PPV (prevalence 10%) 68.7% | 67.9% |
| 11 | "95% confidence interval = 95% probability the true value is inside" | Distinguish frequentist confidence intervals from Bayesian credible intervals |
| 5·6·7 | Problem-solving matched questions from other rounds | New questions written from the round body |

## Files

```
index.html                      목차
01_…html ~ 13_…html             회차 해설 (한 파일, 그림·데이터·코드 포함)
07m_midterm_review.html         중간 요약정리 및 퀴즈
13f_final_review.html           기말 요약정리 및 퀴즈
KG_00_registry.json             시리즈 지식 그래프 등록부 (개념 ID · 한영 이름)
assets/og_series.jpg            시리즈 공유 미리보기(목차 표지 1200×630)
assets/og/cover_*.jpg           페이지별 공유 미리보기 16장
docs/IMG_PROMPTS_all.md         그림 지시문 전체 70장 (시리즈 대표 표지 · 개별 표지 16 · 칸 그림 39 · 대결 그림 13, Genspark용)
docs/COVER_PROMPTS_series.md    표지 16장만 따로 모은 지시문
docs/IMG_00_index.md            이미지 제작 명세서와 매니페스트
src/                            페이지 데이터(pages/*.py)와 빌드 도구(build/, 대시보드는 build/dash.js)
src/build/tower.py·tower.js·tower.css  3D 본사 타워 첫 화면(층·부서·방 데이터와 그리기)
src/build/add_tower.py          빌드된 회차 HTML에 타워 블록만 넣거나 갈아 끼우기
src/build/home.py               목차 첫 화면(베이지안 해설·목차 카드·건물 썸네일)과 tower.html
```

## Rebuild

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# fruitfly-lab-expressions 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 16쪽 생성
python3 src/build/add_tower.py        # (선택) 이미 빌드된 회차 HTML의 3D 타워 블록만 갈아 끼우기
python3 src/build/patch_home.py       # (선택) 이미 빌드된 index.html 첫 화면 고치기 + tower.html 만들기
python3 src/build/make_docs.py        # docs/ 생성 (src 기준 경로에 맞게 조정)
node src/build/check.js out/*.html    # 390·1280px 가로 넘침·콘솔 오류 점검 (Playwright)
```

## Sources

- Ahn Sangsun (2025). Lecture manuscript v2.1 for Bayesian Statistics for Data Scientists, Rounds 1 to 13. The main source for each page.
- Các tài liệu nền theo từng tập (Bayes 1763, Metropolis 1953, Page·Brin 1999, Blei 2003, Gal·Ghahramani 2016 v.v.) được đính kèm dưới dạng CSL-JSON, BibTeX và RIS trong gói của từng trang; các chi tiết thư mục được đánh dấu "cần kiểm tra".

---

Written by Ahn Sangsun ([www.ahnboat.xyz](https://www.ahnboat.xyz)) · CEO, M-Robo Inc.

The names, settings, and artwork of the characters (the Doctor · the Assistant (Haru) · the Fruit Fly Researcher · AbaBot) are copyrighted by Ahn Sangsun (individual) and may not be used without permission. Artwork: Character Pack 1.3 (fruitfly-lab-expressions @ 5269662), Intern Sia and Moa and audience members X1 to X3 (@ 86d04ac).

---

<a id="zh"></a>

# 数据科学家的贝叶斯统计学 — 研究室解说

![博士、助手（Haru）、果蝇研究员、算盘宝在明亮的实验室中指着概念图的系列封面](assets/og_series.jpg)

> 能否从初始信念出发，学会用数字来逐步修正——每当新证据到来？

这是将讲义原稿《面向数据科学家的贝叶斯统计学》第1~13讲重新制作成**面向非专业读者的实验室解说页面**的系列。由博士、助手（Haru）、果蝇研究员和算盘宝主持；在对决中，实习生西娅、茉雅担任裁判，尚未公开的成员 X1、X2、X3 坐在观众席（每页的“实验室成员”介绍中会出现这九位成员，X1~X3 需按 🔒 按钮才能看到）。所有实验都可以在浏览器中直接操作。

- **直接访问：** https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html

## 语言

本系列提供韩语原版和6种外语版本。

- 选择方法：在页面顶部菜单的🌐语言选择框，或右下角的🌐横幅中选择。所选语言会保存在浏览器中。
- 自动切换：首次访问韩语页面时，若浏览器语言为支持的语言，则会切换到该语言版本。通过译文地址访问时则直接打开。
- 在地址末尾添加 `?lang=en` 等参数即可直接以该语言打开。
- 语言版文件名格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接访问 |
|---|---|---|
| 한국어 | `index.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.html) |
| English | `index.en.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html) |
| 中文 | `index.zh.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html) |
| 日本語 | `index.ja.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html) |
| Русский | `index.ru.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接访问](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html) |
<!-- /i18n:langtable -->

## 大楼视图——P&E 全球总部大楼（3D）

每讲页面的首屏是虚构跨国企业 **P&E Global（Prior & Evidence Global）** 的首尔总部大楼。一讲对应一个部门，一个部门对应一层。

- **目录（index）：** 首屏为贝叶斯统计解说（先验概率 × 似然 → 后验概率、亲自体验修正信念的实验、与频率学派的比较、各讲目录卡片）。大楼视图可通过首页缩略图拼贴中的**大楼**栏目及“以大楼浏览”缩略图卡片进入。
- **大楼视图（[tower.html](tower.zh.html)，大堂）：** 以3D展示整栋大楼。点击楼层即可打开部门说明卡，右侧**楼层导览牌**（电梯指示牌）与全球分公司时间（首尔、伦敦、纽约、新加坡）可直接上楼。
- **回次页面：** 从楼里点亮该层后被取出，成为**层平面图**。每个房间就是该页的一个区块（咨询台=3行摘要，会议室①②③=区块，指挥室=仪表盘，对决厅，整理台，资料室）。沿着行走者观看的顺序移动，点击房间即可下到该区块。下方电梯按钮可切换到上下楼层（前后回次）和大堂（目录）。

| 层 | 部门（协作分公司） | 页 |
|---|---|---|
| R | 楼顶观景台 | 期末总结与测验 |
| 13F | 经营战略室 · 董事会（首尔总部） | 13 综合项目 |
| 12F | 全球门店运营本部（迪拜） | 12 分层贝叶斯 |
| 11F | 媒体·视觉AI实验室（巴黎） | 11 计算机视觉 |
| 10F | 全球VOC中心（东京） | 10 自然语言处理 |
| 9F | 客户体验因果分析室（多伦多） | 09 贝叶斯网络 |
| 8F | 供应链·战略规划室（鹿特丹） | 08 蒙特卡洛 |
| 7M | 中期检查休息室 | 中期总结与测验 |
| 7F | 客户旅程·CRM中心（悉尼） | 07 马尔可夫链 |
| 6F | 信贷·风险管理本部（伦敦） | 06 金融风险 |
| 5F | 个性化推荐组（新加坡） | 05 推荐系统 |
| 4F | 增长营销本部（旧金山） | 04 A/B测试 |
| 3F | 信任·安全中心（都柏林） | 03 贝叶斯思维 |
| 2F | 投资战略室（纽约） | 02 概率 |
| 1F | 全球市场调研中心（首尔 · 纽约） | 01 统计学 |
| L | 大堂 · 咨询台 | 楼宇视图（tower.html） · 目录 |

3D 由 three.js（jsdelivr CDN）绘制。若无法加载，仅凭右侧指示牌也能完整移动。公司与分公司设置为说明用虚构设定。

## 构成（15页 + 目录）

| 页 | 标题 | 亲自动手 | 对决 |
|---|---|---|---|
| [index](index.zh.html) | 目录 · **什么是贝叶斯统计？**（先验·似然·后验，改变信念实验，与频率学派对比） · 封面拼贴（15页 + 楼宇） · 各回次目录卡片 · **楼宇导览缩略图 → [tower.html](tower.zh.html)** · 一句话核心汇总（39） · 综合仪表盘 · 概念流程 | — | — |
| [01](01_what_is_statistics.zh.html) | 什么是统计学？——日常数据的故事 | 击球率的标准差与变异系数、民调100次、保险投保人数 | 随机1,000人 vs 自愿2万人 |
| [02](02_probability.zh.html) | 什么是概率？——从抛硬币到股票投资 | 抽牌条件概率、相关系数与投资组合、抛硬币1,000次 | 赌徒谬误 |
| [03](03_bayesian_thinking.zh.html) | 贝叶斯思维方式——更新的智慧 | 1万人点阵、垃圾邮件朴素贝叶斯、假新闻证据链 | 基础比率 |
| [04](04_ab_test.zh.html) | 客户数据分析 — 精通A/B测试 | 购买漏斗、贝叶斯平均、Beta分布 P(B>A) | 第一天决策 vs 充足样本 |
| [05](05_recommender.zh.html) | 推荐系统的秘密——个性化的科学 | 关联规则、点击 vs 观看时长、余弦协同过滤 | 热门排序 vs 协同过滤 |
| [06](06_financial_risk.zh.html) | 金融风险分析——应对不确定性 | 贷款似然比、假新闻、投资组合 | 分散 vs 集中（条件） |
| [07](07_markov_chain.zh.html) | 马尔可夫链 — 状态变化的预测 | 平稳分布、PageRank、客户生命周期价值 | 当前销售额 vs 留存率 |
| [07m](07m_midterm_review.zh.html) | **期中总结与测验**（第1~7回） | 讲义题目32道、业务计算7题、各回次得分 | — |
| [08](08_monte_carlo.zh.html) | 蒙特卡洛模拟——复杂问题的解法 | 价值 P10·P50·P90、供应链、π、MCMC | 100次 vs 1万次 |
| [09](09_bayesian_network.zh.html) | 贝叶斯网络 — 寻找因果关系 | 邮件漏斗、诊断阳性预测值、满意度因素网络 | 混杂因素 |
| [10](10_nlp_bayes.zh.html) | 自然语言处理 — 文本数据的贝叶斯分析 | 评论情感、舆论比例可信区间、主题判定 | 单词规则 vs 朴素贝叶斯 |
| [11](11_bayesian_vision.zh.html) | 图像与媒体——贝叶斯计算机视觉 | 话题标签后验概率、X光2×2、MC Dropout | 单次预测 vs 观察波动 |
| [12](12_hierarchical_bayes.zh.html) | 企业数据分析 — 层次贝叶斯模型 | 泊松、门店·地区收缩、评分者校正 | 分别估计 vs 分层 |
| [13](13_capstone.zh.html) | 综合项目 — 实战数据科学 | 狄利克雷细分、应用A/B、情景 | 立即应用 vs 分阶段（条件） |
| [13f](13f_final_review.zh.html) | **期末总结与测验**（第8~13回） | 讲义题目30道、业务计算6题、各回次得分 | — |

对决结果为果蝇胜 7 · 算盘宝胜 4 · 有条件 2，为避免"只要怀疑就能赢"的误解而分开列出。

## 各回次页面的结构（非专业版）

**3D总部大楼（本层平面及观看顺序）** → 封面 → 首屏 → **致初次访问者——本页3行说明**（阅读指引 · 展开全部折叠内容） → 登场人物 → 为何是这个主题 → 大图景 → 区块①②③ → **一览仪表盘** → 对决 → 总结 → 结语 → 知识索引 → 本体·文献包 → 页脚。

每个区块（2026-11-11 新手阅读修订）：**本区块要带走的一点**（一句话核心） · **为什么用这个方法**（问题情境 → 前一方法的局限 → 解法 → 简单说） · **数学公式让助手替您问**（学校数学单元 → 公式拆解表 → 用数字算一遍） · 用日常比喻 | 统计学角度 · 区块对话 · 实验面板 · 解答与本区块局限 · （仅有代码的区块）折叠的 Python 代码 · 确认测验2题。

**动态仪表盘：** 第1~13回每页都有将该回核心模型汇集于一屏的仪表盘（滑块 · ▶ 播放 · 4个数字卡片 · 2张图 · 解读）。在目录的综合仪表盘中，可通过回次按钮逐一切换这13个。页面均为白色背景。

每页都是单一文件，无需外部文件即可打开（仅字体来自 Google Fonts）。下载后双击即可使用。

## 数据与准确性

- 所有实验与对决的数据均为**固定种子的说明用模型**，并非真实数据。每张图都标有"示例值"与"说明用模型"标记。
- 讲义引用的企业·平台数据中，未能确认出处的未予采用，或标注为"讲义引用"。
- 金融相关回次（2·6·8）与总结页**仅供教育用途，不构成投资建议。**
- 所有数字均已重新计算；与原始资料不同之处，已在各页页脚的**"与原始资料不同之处"**中注明"原始资料的A在本页改为B"。主要项目：

| 回次 | 原始资料 | 本系列 |
|---|---|---|
| 1·10 | 学习目标·学习内容中与其他课程/回次不同的表述 | 改为正文内容 |
| 3 | 两词垃圾邮件概率 94.8% | 76.8%（朴素贝叶斯计算） |
| 4 | P(B>A) 98.7% | 99.1%（Beta分布重新计算），"置信区间" → "可信区间" |
| 6 | 贷款违约概率 1.8%，批准 | 2.5%，超过基准 → 追加审查 |
| 6 | ρ = −0.5 两资产风险"约10%" | 7.5% |
| 7 | 天气平稳分布 45·35·20% | 各1/3（双随机矩阵） |
| 7 | CLV 183,000韩元 | 141,900韩元（说明转移表后重新计算） |
| 8 | 年销售额平均 $1.6M | $1.83M |
| 9 | PPV（患病率10%）68.7% | 67.9% |
| 11 | "95%置信区间 = 真值落在其中的概率为95%" | 区分频率学派置信区间与贝叶斯可信区间 |
| 5·6·7 | 习题与其他回次题目相同 | 依据回次正文新出题 |

## 文件

```
index.html                      목차
01_…html ~ 13_…html             회차 해설 (한 파일, 그림·데이터·코드 포함)
07m_midterm_review.html         중간 요약정리 및 퀴즈
13f_final_review.html           기말 요약정리 및 퀴즈
KG_00_registry.json             시리즈 지식 그래프 등록부 (개념 ID · 한영 이름)
assets/og_series.jpg            시리즈 공유 미리보기(목차 표지 1200×630)
assets/og/cover_*.jpg           페이지별 공유 미리보기 16장
docs/IMG_PROMPTS_all.md         그림 지시문 전체 70장 (시리즈 대표 표지 · 개별 표지 16 · 칸 그림 39 · 대결 그림 13, Genspark용)
docs/COVER_PROMPTS_series.md    표지 16장만 따로 모은 지시문
docs/IMG_00_index.md            이미지 제작 명세서와 매니페스트
src/                            페이지 데이터(pages/*.py)와 빌드 도구(build/, 대시보드는 build/dash.js)
src/build/tower.py·tower.js·tower.css  3D 본사 타워 첫 화면(층·부서·방 데이터와 그리기)
src/build/add_tower.py          빌드된 회차 HTML에 타워 블록만 넣거나 갈아 끼우기
src/build/home.py               목차 첫 화면(베이지안 해설·목차 카드·건물 썸네일)과 tower.html
```

## 重新构建

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# fruitfly-lab-expressions 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 16쪽 생성
python3 src/build/add_tower.py        # (선택) 이미 빌드된 회차 HTML의 3D 타워 블록만 갈아 끼우기
python3 src/build/patch_home.py       # (선택) 이미 빌드된 index.html 첫 화면 고치기 + tower.html 만들기
python3 src/build/make_docs.py        # docs/ 생성 (src 기준 경로에 맞게 조정)
node src/build/check.js out/*.html    # 390·1280px 가로 넘침·콘솔 오류 점검 (Playwright)
```

## 出处

- 安尚宣（2025）。面向数据科学家的贝叶斯统计学第1~13回讲义稿 v2.1。各页的主要资料。
- Các tài liệu nền theo từng tập (Bayes 1763, Metropolis 1953, Page·Brin 1999, Blei 2003, Gal·Ghahramani 2016 v.v.) được đính kèm dưới dạng CSL-JSON, BibTeX và RIS trong gói của từng trang; các chi tiết thư mục được đánh dấu "cần kiểm tra".

---

作者 · 安尚宣（[www.ahnboat.xyz](https://www.ahnboat.xyz)） · M-Robo 公司 CEO

角色（博士 · 助手（Haru） · 果蝇研究员 · 算盘宝）的名称、设定与绘图版权归安尚宣（个人）所有，未经许可不得使用。图像：角色包 1.3（fruitfly-lab-expressions @ 5269662），实习生西娅、茉雅及旁听者 X1~X3（@ 86d04ac）。

---

<a id="ja"></a>

# データサイエンティストのためのベイズ統計学 — 研究室解説

![博士、助手（ハル）、ショウジョウバエ研究員、アバボットが明るい研究室で概念マップを指している、シリーズの表紙](assets/og_series.jpg)

> 事前の信念から始めて、証拠が来るたびに直していく方法を、数字で学べるだろうか？

講義原稿『データサイエンティストのためのベイズ統計学』第1〜13回を**専門知識のない読者向けの研究室解説ページ**として作り直したシリーズです。博士・助手（ハル）・ショウジョウバエ研究員・アバボットが進行し、対決ではインターンのシア・モアが審判を、まだ公開されていない仲間X1・X2・X3が傍聴席を務めます（すべてのページの「研究室の仲間」紹介には9人が出てきて、X1〜X3は🔒ボタンを押すと見えます）。すべての実験をブラウザで直接動かせます。

- **すぐ見る:** https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html

## 言語

このシリーズは韓国語の原本と外国語版6種で読めます。

- 選び方：画面上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて来たとき、ブラウザの言語が対応言語であればその言語版へ移ります。翻訳版のアドレスで開いた場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html) |
<!-- /i18n:langtable -->

## 建物を見る — P&E グローバル本社タワー（3D）

各回ページの最初の画面は、架空の多国籍企業**P&E グローバル（Prior & Evidence Global）**のソウル本社タワーです。1回が1部署、1部署が1フロアです。

- **目次（index）：** 最初の画面はベイズ統計の解説です（事前確率 × 尤度 → 事後確率、自分で試す信念の更新実験、頻度主義との比較、回ごとの目次カード）。建物はトップのサムネイルモザイクの**建物**欄と「建物で見て回る」サムネイルカードからつながっています。
- **建物を見る（[tower.html](tower.ja.html)、ロビー）：** 建物全体を3Dで示します。フロアを押すと部署の案内カードが開き、右の**フロア案内板**（エレベーターの案内板）と世界の支社の時刻（ソウル・ロンドン・ニューヨーク・シンガポール）からそのまま上がれます。
- **回の階：** 建物でその階が光ったあと外に取り出されて**フロア平面**になります。部屋がそのまま区画です（案内デスク＝3行要約、会議室①②③＝区画、状況室＝ダッシュボード、対決ホール、整理デスク、資料室）。歩く人が見回す順番に動き、部屋を押すとその区画へ降りていきます。下のエレベーターボタンで上下の階（前後の回）とロビー（目次）へ移動できます。

| 階 | 部署（協業支社） | ページ |
|---|---|---|
| R | 屋上展望台 | 期末まとめと小テスト |
| 13F | 経営戦略室・取締役会（ソウル本社） | 13 総合プロジェクト |
| 12F | グローバル店舗運営本部（ドバイ） | 12 階層ベイズ |
| 11F | メディア・ビジョンAIラボ（パリ） | 11 コンピュータビジョン |
| 10F | グローバルVOCセンター（東京） | 10 自然言語処理 |
| 9F | 顧客体験因果分析室（トロント） | 09 ベイジアンネットワーク |
| 8F | サプライチェーン・戦略企画室（ロッテルダム） | 08 モンテカルロ |
| 7M | 中間点検ラウンジ | 中間まとめとクイズ |
| 7F | 顧客ジャーニー・CRMセンター（シドニー） | 07 マルコフ連鎖 |
| 6F | 与信・リスク管理本部（ロンドン） | 06 金融リスク |
| 5F | パーソナライズ推薦チーム（シンガポール） | 05 推薦システム |
| 4F | グロース・マーケティング本部（サンフランシスコ） | 04 A/Bテスト |
| 3F | 信頼・セキュリティセンター（ダブリン） | 03 ベイズ的思考 |
| 2F | 投資戦略室（ニューヨーク） | 02 確率 |
| 1F | グローバル市場調査センター（ソウル・ニューヨーク） | 01 統計学 |
| L | ロビー・案内デスク | 建物を見る（tower.html）・目次 |

3Dは three.js（jsdelivr CDN）で描画します。読み込めない場合も右の案内パネルだけで移動できます。会社・支社の設定は説明用の架空の設定です。

## 構成（15ページ＋目次）

| ページ | タイトル | 自分でやってみること | 対決 |
|---|---|---|---|
| [index](index.ja.html) | 目次・**ベイズ統計とは？**（事前・尤度・事後、信念を更新する実験、頻度論との比較）・表紙モザイク（15ページ＋建物）・回ごとの目次カード・**建物で見て回るサムネイル → [tower.html](tower.ja.html)**・一行要点集（39）・総合ダッシュボード・概念の流れ | — | — |
| [01](01_what_is_statistics.ja.html) | 統計学とは？ — 日常のデータの話 | 打率の標準偏差・変動係数、世論調査100回、保険加入者数 | 無作為1,000人 vs 自発的2万人 |
| [02](02_probability.ja.html) | 確率とは？ — コイン投げから株式投資まで | カードの条件付き確率、相関係数とポートフォリオ、コイン1,000回 | ギャンブラーの誤謬 |
| [03](03_bayesian_thinking.ja.html) | ベイズ的な考え方 — 更新する知恵 | 1万人の点格子、スパムのナイーブベイズ、フェイクニュースの証拠連鎖 | 基準率 |
| [04](04_ab_test.ja.html) | 顧客データ分析 — A/Bテストをマスターしよう | 購買ファネル、ベイズ平均、ベータ分布 P(B>A) | 初日の判断 vs 十分な標本 |
| [05](05_recommender.ja.html) | 推薦システムの秘密 — パーソナライズの科学 | アソシエーション規則、クリック vs 視聴時間、コサイン協調フィルタリング | 人気順 vs 協調フィルタリング |
| [06](06_financial_risk.ja.html) | 金融リスク分析 — 不確実性を扱う方法 | 融資の尤度比、仮想ニュース、ポートフォリオ | 分散 vs 集中（条件付き） |
| [07](07_markov_chain.ja.html) | マルコフ連鎖 — 状態変化の予測 | 定常分布、PageRank、顧客生涯価値 | 今の売上 vs 継続率 |
| [07m](07m_midterm_review.ja.html) | **中間まとめと小テスト**（1〜7回） | 講義問題32問、業務計算7問、回ごとのスコア | — |
| [08](08_monte_carlo.ja.html) | モンテカルロ・シミュレーション — 複雑な問題の解法 | 価値 P10・P50・P90、サプライチェーン、π、MCMC | 100回 vs 1万回 |
| [09](09_bayesian_network.ja.html) | ベイジアンネットワーク — 因果関係を探す | メールのファネル、診断のPPV、満足要因のネット | 交絡要因 |
| [10](10_nlp_bayes.ja.html) | 自然言語処理 — テキストデータのベイズ分析 | レビューの感情、世論比率の信用区間、トピック判定 | 単語一つの規則 vs ナイーブベイズ |
| [11](11_bayesian_vision.ja.html) | 画像とメディア — ベイジアンコンピュータビジョン | ハッシュタグの事後確率、X線の2×2、MCドロップアウト | 一度の予測 vs 揺らぎを見る |
| [12](12_hierarchical_bayes.ja.html) | 企業データ分析 — 階層ベイズモデル | ポアソン、店舗・地域の縮約、評価者の補正 | 別々 vs 階層 |
| [13](13_capstone.ja.html) | 総合プロジェクト — 実践データサイエンス | ディリクレ分割、アプリのA/B、シナリオ | すぐ適用 vs 段階的（条件付き） |
| [13f](13f_final_review.ja.html) | **期末まとめと小テスト**（8〜13回） | 講義問題30問、業務計算6問、回ごとのスコア | — |

対決の結果はショウジョウバエの勝ち7・アバボットの勝ち4・条件付き2で、「疑うだけで勝てる」という誤解が生じないように分けました。

## 各回ページの構成（非専攻者向け）

**3D本社タワー（この階の平面と見て回る順番）** → 表紙 → ヒーロー → **初めての方へ — このページを3行で**（読む道しるべ・折りたたみ内容をすべて開く）→ 登場人物 → なぜこのテーマか → 全体像 → 区画①②③ → **一目でわかるダッシュボード** → 対決 → 整理 → アウトロ → 知識索引 → オントロジー・書誌パッケージ → フッター。

区画ごとに（2026-11-11 初心者向け改訂）：**この区画で持ち帰る一つのこと**（一行の要点）・**なぜこの方法を使うのか**（問題状況 → 前の方法の限界 → 解決 → やさしく言えば）・**数式が苦手な助手が代わりに聞きます**（学校の数学の単元 → 式の部品表 → 数字で一度やってみる）・日常でいえば | 統計では・区画の会話・実験パネル・解き方とこの区画の限界・（コードのある区画だけ）折りたたんだPythonコード・確認クイズ2問。

**動的ダッシュボード：** 1〜13回の各ページには、その回の核心モデルを一画面にまとめたダッシュボードがあります（スライダー・▶再生・数値カード4つ・図2つ・解釈）。目次の総合ダッシュボードでは回のボタンで13個を切り替えられます。画面はすべて白背景です。

各ページは一つのファイルで、外部ファイルなしで開けます（フォントのみ Google Fonts）。ダウンロードしてダブルクリックするだけでも大丈夫です。

## データと正確性

- すべての実験・対決のデータは**シードを固定した説明用モデル**で、実データではありません。図には毎回「例示値」「説明用モデル」の印があります。
- 講義が引用した企業・プラットフォームの数値のうち、出典を確認できなかったものは使わないか「講義引用」と表示しました。
- 金融の回（2・6・8）と要約ページは**教育用であり、投資助言ではありません。**
- 数値はすべて計算し直し、原資料と異なる箇所は各ページのフッターの**「原資料と異なる書き方」**に「原資料のAをこのページではBに変えます」と記しました。主な項目：

| 回 | 原資料 | このシリーズ |
|---|---|---|
| 1·10 | 学習目標・学習内容と異なる課程・回の文言 | 本文の内容に合わせて変更 |
| 3 | 二語スパムの確率 94.8% | 76.8%（ナイーブベイズで計算） |
| 4 | P(B>A) 98.7% | 99.1%（ベータ分布で再計算）、「信頼区間」→「信用区間」 |
| 6 | 融資の延滞確率 1.8%、承認 | 2.5%、基準超過 → 追加審査 |
| 6 | ρ = −0.5 の二資産リスク「約10%」 | 7.5% |
| 7 | 天気の定常分布 45・35・20% | 各1/3（二重確率行列） |
| 7 | CLV 183,000ウォン | 141,900ウォン（遷移表を明示して再計算） |
| 8 | 年間売上の平均 $1.6M | $1.83M |
| 9 | PPV（有病率10%）68.7% | 67.9% |
| 11 | 「95%信頼区間 = 真の値がある確率95%」 | 頻度論の信頼区間とベイズの信用区間を区別 |
| 5·6·7 | 問題演習が他の回の問題と同じ | 回の本文から新しい問題を作成 |

## ファイル

```
index.html                      목차
01_…html ~ 13_…html             회차 해설 (한 파일, 그림·데이터·코드 포함)
07m_midterm_review.html         중간 요약정리 및 퀴즈
13f_final_review.html           기말 요약정리 및 퀴즈
KG_00_registry.json             시리즈 지식 그래프 등록부 (개념 ID · 한영 이름)
assets/og_series.jpg            시리즈 공유 미리보기(목차 표지 1200×630)
assets/og/cover_*.jpg           페이지별 공유 미리보기 16장
docs/IMG_PROMPTS_all.md         그림 지시문 전체 70장 (시리즈 대표 표지 · 개별 표지 16 · 칸 그림 39 · 대결 그림 13, Genspark용)
docs/COVER_PROMPTS_series.md    표지 16장만 따로 모은 지시문
docs/IMG_00_index.md            이미지 제작 명세서와 매니페스트
src/                            페이지 데이터(pages/*.py)와 빌드 도구(build/, 대시보드는 build/dash.js)
src/build/tower.py·tower.js·tower.css  3D 본사 타워 첫 화면(층·부서·방 데이터와 그리기)
src/build/add_tower.py          빌드된 회차 HTML에 타워 블록만 넣거나 갈아 끼우기
src/build/home.py               목차 첫 화면(베이지안 해설·목차 카드·건물 썸네일)과 tower.html
```

## 再ビルド

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# fruitfly-lab-expressions 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 16쪽 생성
python3 src/build/add_tower.py        # (선택) 이미 빌드된 회차 HTML의 3D 타워 블록만 갈아 끼우기
python3 src/build/patch_home.py       # (선택) 이미 빌드된 index.html 첫 화면 고치기 + tower.html 만들기
python3 src/build/make_docs.py        # docs/ 생성 (src 기준 경로에 맞게 조정)
node src/build/check.js out/*.html    # 390·1280px 가로 넘침·콘솔 오류 점검 (Playwright)
```

## 出典

- 安尚宣（2025）。データサイエンティストのためのベイズ統計学 第1〜13回 講義原稿 v2.1。各ページの主な資料。
- Các tài liệu nền theo từng tập (Bayes 1763, Metropolis 1953, Page·Brin 1999, Blei 2003, Gal·Ghahramani 2016 v.v.) được đính kèm dưới dạng CSL-JSON, BibTeX và RIS trong gói của từng trang; các chi tiết thư mục được đánh dấu "cần kiểm tra".

---

文 · 安尚宣（[www.ahnboat.xyz](https://www.ahnboat.xyz)）· (株)M-Robo 代表

キャラクター（博士・助手（ハル）・ショウジョウバエ研究員・アバボット）の名前・設定・絵の著作権は安尚宣（個人）にあり、許可なく使用できません。絵：キャラクターパック 1.3（fruitfly-lab-expressions @ 5269662）、インターンのシア・モアと傍聴者X1〜X3（@ 86d04ac）。

---

<a id="uz"></a>

# Maʼlumot olimlari uchun Bayes statistikasi — tadqiqot sharhi

![Doktor, Yordamchi (Haru), Meva pashshasi tadqiqotchisi va AbaBot yorugʻ laboratoriyada tushuncha xaritasini koʻrsatmoqda — seriya muqovasi](assets/og_series.jpg)

> Oldindan ishonchdan boshlab, har bir yangi dalil kelganda uni qanday o'zgartirishni raqamlar bilan o'rganish mumkinmi?

«Maʼlumot fanchilari uchun Bayes statistikasi» ma'ruza matnining 1–13-darslarini **noxassislar uchun laboratoriya sharhi sahifalari** shaklida qayta yaratilgan seriya. Doktor, Yordamchi (Haru), Meva pashshasi tadqiqotchisi va AbaBot olib boradi; bellashuvlarda stajyor Sia va Moa hakam, hali oshkor etilmagan X1, X2, X3 esa tomoshabin boʻlib oʻtiradi (har bir sahifadagi «Laboratoriya aʼzolari» boʻlimida toʻqqiz aʼzo koʻrsatilgan, X1–X3 esa 🔒 tugmasini bosgandan keyin koʻrinadi). Barcha tajribalarni brauzerda oʻzingiz ishga tushirishingiz mumkin.

- **Bevosita koʻrish:** https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html

## Til

Bu seriyani koʻrib chiqish mumkin: asl koreys tilida va 6 ta chet tilida.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash katakchasidan yoki pastki oʻng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreys tilidagi sahifaga birinchi kirganda, brauzer tili qoʻllab-quvvatlangan boʻlsa, oʻsha tildagi variantga oʻtiladi. Tarjima manzili orqali kirilsa, oʻsha holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tilli fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Koʻrish |
|---|---|---|
| 한국어 | `index.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.html) |
| English | `index.en.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html) |
| 中文 | `index.zh.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html) |
| 日本語 | `index.ja.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html) |
| Русский | `index.ru.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Koʻrish](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html) |
<!-- /i18n:langtable -->

## Binoni koʻrish — P&E global bosh ofis minorasi (3D)

Darslar sahifasining birinchi ekrani uydirma koʻp millatli kompaniya **P&E global (Prior & Evidence Global)** Seul bosh ofis minorasidir. Bir dars — bir boʻlim, bir boʻlim — bir qavat.

- **Mundarija (index):** birinchi ekran Bayes statistikasi sharhidir (apriori ehtimollik × oʻxshashlik → aposteriori ehtimollik, oʻzingiz sinab koʻradigan ishonchni yangilash tajribasi, chastotachilik bilan solishtirish, darslar boʻyicha kartalar). Bino bosh sahifadagi mozaikaning «Bino» katagi va «Bino boʻylab sayr» kartasi orqali ochiladi.
- **Binoni koʻrish ([tower.html](tower.uz.html), lobbi):** butun binoni 3D da koʻrsatadi. Qavatni bosganda boʻlim izoh kartasi ochiladi, oʻng tomondagi **qavat koʻrsatkichi** (lift taxtasi) va jahon filiallari vaqti (Seul, London, Nyu-York, Singapur) orqali bevosita yuqoriga chiqish mumkin.
- **Qavat sahifasi:** Binoda bu qavat yoritilgach, tashqariga olinib **qavat rejasi**ga aylanadi. Xona shu sahifaning boʻlimi boʻladi (axborot stoli=3 qatorli xulosa, yigʻilish xonalari ①②③=boʻlimlar, vaziyat xonasi=boshqaruv paneli, bellashuv zali, tartiblash stoli, arxiv). Yurgan odam koʻrib chiqqan tartibda harakat qiladi, xonani bossangiz oʻsha boʻlimga tushasiz. Pastdagi lift tugmalari bilan yuqori va pastki qavatlar (oldingi va keyingi boʻlimlar) hamda lobbiga (mundarijaga) oʻtasiz.

| qavat | boʻlim (hamkor filial) | sahifa |
|---|---|---|
| R | tomdagi kuzatuv maydoni | Yakuniy xulosa va test |
| 13F | Strategiya boshqarmasi · Direktorlar kengashi (Seul bosh ofisi) | 13 Yakuniy loyiha |
| 12F | Global doʻkon boshqaruvi boshqarmasi (Dubay) | 12 Ierarxik Bayes |
| 11F | Media va koʻrish AI laboratoriyasi (Parij) | 11 Kompyuter koʻrishi |
| 10F | Global VOC markazi (Tokio) | 10 Tabiiy tilni qayta ishlash |
| 9F | Mijoz tajribasi sabab-oqibat tahlili boʻlimi (Toronto) | 09 Bayes tarmogʻi |
| 8F | Taʼminot zanjiri va strategik rejalashtirish boʻlimi (Rotterdam) | 08 Monte-Karlo |
| 7M | Oraliq tekshiruv lounji | Oraliq xulosa va test |
| 7F | Mijoz safari va CRM markazi (Sidney) | 07 Markov zanjiri |
| 6F | Kredit va risk boshqaruvi boshqarmasi (London) | 06 Moliyaviy risk |
| 5F | Shaxsiylashtirilgan tavsiya jamoasi (Singapur) | 05 Tavsiya tizimlari |
| 4F | Oʻsish marketingi boshqarmasi (San-Fransisko) | 04 A/B test |
| 3F | Ishonch va xavfsizlik markazi (Dublin) | 03 Bayes tafakkuri |
| 2F | Investitsiya strategiyasi boʻlimi (Nyu-York) | 02 Ehtimollik |
| 1F | Global bozor tadqiqoti markazi (Seul · Nyu-York) | 01 Statistika |
| L | Lobbi · axborot stoli | Binoni koʻrish (tower.html) · mundarija |

3D three.js (jsdelivr CDN) bilan chiziladi. Yuklanmasa ham oʻng tomondagi yoʻriqnoma orqali oddiygina harakatlanishingiz mumkin. Kompaniya va filial sozlamalari tushuntirish uchun oʻylab topilgan.

## Tuzilishi (15 sahifa + mundarija)

| sahifa | Sarlavha | Oʻzingiz qiling | Bellashuv |
|---|---|---|---|
| [index](index.uz.html) | Mundarija · **Bayes statistikasi nima?** (oldingi, ehtimollik, keyingi; ishonchni oʻzgartirish tajribasi; chastotachilik bilan solishtirish) · muqova mozaikasi (15 sahifa + bino) · har bir qavatning mundarija kartochkasi · **binoni koʻrish miniatyurasi → [tower.html](tower.uz.html)** · bir qatorli asosiy fikrlar toʻplami (39) · umumiy boshqaruv paneli · tushunchalar oqimi | — | — |
| [01](01_what_is_statistics.uz.html) | Statistika nima? — kundalik hayotdagi ma’lumotlar haqida hikoya | Zarbalar oʻrtacha oʻzgaruvchanligi va variatsiya koeffitsienti, 100 marta saylov soʻrovi, sugʻurta mijozlari soni | Tasodifiy 1 000 kishi va ixtiyoriy 20 000 kishi |
| [02](02_probability.uz.html) | Ehtimollik nima? — tanga tashlashdan aktsiya investitsiyasigacha | Karta shartli ehtimoli, korrelyatsiya va portfel, tanga 1 000 marta | Qimorbozning xatosi |
| [03](03_bayesian_thinking.uz.html) | Bayes tafakkuri — yangilanuvchi donolik | 10 000 kishilik nuqta toʻri, spam naiv Bayes, soxta xabar dalil zanjiri | Asosiy stavka |
| [04](04_ab_test.uz.html) | Mijoz ma'lumotlarini tahlil qilish — A/B testni o'zlashtirish | Xarid voronkasi, Bayes oʻrtachasi, Beta taqsimoti P(B>A) | Birinchi kunlik qaror va yetarli namuna |
| [05](05_recommender.uz.html) | Tavsiya tizimining siri — shaxsiylashtirish fani | Assotsiatsiya qoidalari, bosish va koʻrish vaqti, kosinus hamkorlikdagi filtrlash | Mashhurlik boʻyicha va hamkorlikdagi filtrlash |
| [06](06_financial_risk.uz.html) | Moliyaviy xavf tahlili — noaniqlik bilan ishlash | Kredit olish nisbati, soxta yangiliklar, portfel | Diversifikatsiya va konsentratsiya (shartli) |
| [07](07_markov_chain.uz.html) | Markov zanjiri — holat oʻzgarishini bashorat qilish | Normal taqsimot, PageRank, mijozning umr boʻyi qiymati | Hozirgi savdo va saqlanish darajasi |
| [07m](07m_midterm_review.uz.html) | **Oraliq xulosa va test** (1–7 boʻlim) | Darslikda 32 ta savol, 7 ta amaliy hisob masalasi, boʻlimlar boʻyicha ball | — |
| [08](08_monte_carlo.uz.html) | Monte-Karlo simulyatsiyasi — murakkab muammolar yechimi | Qiymat P10·P50·P90, taʼminot zanjiri, π, MCMC | 100 marta va 10 000 marta |
| [09](09_bayesian_network.uz.html) | Bayes tarmogʻi — sabab-oqibatni topish | Elektron pochta voronkasi, tashxis PPV, qanoatlanish omillari toʻri | Chalgʻituvchi omillar |
| [10](10_nlp_bayes.uz.html) | Tabiiy tilni qayta ishlash — matn maʼlumotlarining Bayes tahlili | Sharhlar hissiyoti, fikr ulushi ishonch oraligʻi, mavzuni aniqlash | Bitta soʻz qoidasi va naiv Bayes |
| [11](11_bayesian_vision.uz.html) | Tasvir va media — Bayes kompyuter koʻrishi | Xeshteg keyingi ehtimoli, X-ray 2×2, MC dropout | Bir marta bashorat va tebranishni koʻrish |
| [12](12_hierarchical_bayes.uz.html) | Korporativ maʼlumotlar tahlili — ierarxik Bayes modeli | Puasson, doʻkon va hudud siljishi, baholovchini tuzatish | Alohida va ierarxik |
| [13](13_capstone.uz.html) | Yakuniy loyiha — amaliy data science | Dirixle segmentatsiyasi, ilova A/B, stsenariylar | Darhol qoʻllash va bosqichma-bosqich (shartli) |
| [13f](13f_final_review.uz.html) | **Yakuniy xulosa va test** (8–13 boʻlim) | Darslikda 30 ta savol, 6 ta amaliy hisob masalasi, boʻlimlar boʻyicha ball | — |

Bellashuv natijalari: Pashsha gʻolib 7 · AbaBot gʻolib 4 · shartli 2 — «faqat shubha qilsang yutasan» degan noto‘g‘ri tushuncha paydo boʻlmasligi uchun ajratilgan.

## Har bir boʻlim sahifasining tuzilishi (boshlovchilar uchun)

**3D bosh ofis binosi (bu qavat rejasi va koʻrish tartibi)** → muqova → kirish → **Birinchi marta kelganlarga — bu sahifa 3 qatorda**(oʻqish yoʻli · yashirin mazmunni ochish) → qahramonlar → nega bu mavzu → umumiy rasm → xonalar ①②③ → **bir qarashda boshqaruv paneli** → bellashuv → xulosa → xotima → bilimlar indeksi → ontologiya va bibliografiya toʻplami → pastki qism.

Har bir xonada (2026-11-11, boshlovchilar uchun qayta koʻrib chiqilgan): **bu xonadan olinadigan bitta narsa** (bir qatorli asosiy fikr) · **nega shu usul kerak** (muammo → oldingi usulning chegarasi → yechim → oddiy tilda) · **matematik formulalardan qoʻrqadigan yordamchi oʻrniga soʻraydi** (maktab matematikasi mavzusi → formula boʻlaklari jadvali → sonlarda bir marta hisoblash) · kundalik hayotda | statistikada · xona suhbati · tajriba paneli · yechim va bu xonaning chegaralari · (faqat kodli xonalarda) yigʻilgan Python kodi · tekshiruv testi, 2 savol.

**Dinamik boshqaruv paneli:** 1–13 boʻlim sahifalarining har birida oʻsha boʻlimning asosiy modeli bir ekranda jamlangan boshqaruv paneli bor (slayderlar · ▶ ijro · 4 ta raqamli karta · 2 ta rasm · izoh). Mundarijadagi umumiy boshqaruv panelida boʻlim tugmalari bilan 13 tasini almashtirib koʻrish mumkin. Ekranlar hammasi oq fonda.

Har bir sahifa bitta fayl boʻlib, tashqi fayllarsiz ochiladi (faqat shriftlar Google Fonts). Yuklab olib ikki marta bosish ham mumkin.

## Maʼlumotlar va aniqlik

- Barcha tajriba va bellashuvlarning maʼlumotlari **urugʻi qat’iy belgilangan tushuntirish modellari** boʻlib, haqiqiy maʼlumot emas. Har bir rasmda «Misol qiymatlar», «Tushuntirish modeli» belgisi bor.
- Darslikda keltirilgan kompaniya va platforma koʻrsatkichlaridan manbasi tekshirilmagani yozilmagan yoki «darslik keltirgan» deb belgilangan.
- Moliyaviy boʻlimlar (2·6·8) va xulosa sahifalari **faqat taʼlim maqsadida, investitsiya maslahati emas.**
- Barcha raqamlar qayta hisoblangan; asl maʼlumotdan farq qiladigan joylar har bir sahifa pastidagi **«Asl maʼlumotdan farqli joylar»**da «asl maʼlumotdagi A bu sahifada B bilan almashtiriladi» shaklida yozilgan. Asosiy bandlar:

| Boʻlim | Asl maʼlumot | Bu seriyada |
|---|---|---|
| 1·10 | Oʻquv maqsadi/mazmuni boshqa kurs/boʻlim matni boʻlgan joyda | Asosiy matn mazmuniga almashtirildi |
| 3 | Ikki soʻzli spam ehtimoli 94.8% | 76.8% (naiv Bayes hisobi) |
| 4 | P(B>A) 98.7% | 99.1% (Beta taqsimoti qayta hisoblandi), «ishonch oraligʻi» → «ishonch oraligʻi (kredit)» |
| 6 | Kredit qarzdorlik ehtimoli 1.8%, tasdiqlandi | 2.5%, chegaradan oshdi → qoʻshimcha tekshiruv |
| 6 | ρ = −0.5 ikki aktiv xavfi «taxminan 10%» | 7.5% |
| 7 | Ob-havo normal taqsimoti 45·35·20% | Har biri 1/3 (ikki tomonlama ehtimollik matritsasi) |
| 7 | CLV 183 000 won | 141 900 won (o‘tish jadvali ochilib qayta hisoblangan) |
| 8 | Yillik savdo oʻrtacha $1.6M | $1.83M |
| 9 | PPV (kasallik tarqalishi 10%) 68.7% | 67.9% |
| 11 | «95% ishonch oraligʻi = haqiqiy qiymat boʻlish ehtimoli 95%» | Chastotachilik ishonch oraligʻi va Bayes ishonch oraligʻi farqlandi |
| 5·6·7 | Masala yechimi boshqa boʻlim savollari bilan bir xil | Boʻlim matni asosida yangi savollar |

## Fayllar

```
index.html                      목차
01_…html ~ 13_…html             회차 해설 (한 파일, 그림·데이터·코드 포함)
07m_midterm_review.html         중간 요약정리 및 퀴즈
13f_final_review.html           기말 요약정리 및 퀴즈
KG_00_registry.json             시리즈 지식 그래프 등록부 (개념 ID · 한영 이름)
assets/og_series.jpg            시리즈 공유 미리보기(목차 표지 1200×630)
assets/og/cover_*.jpg           페이지별 공유 미리보기 16장
docs/IMG_PROMPTS_all.md         그림 지시문 전체 70장 (시리즈 대표 표지 · 개별 표지 16 · 칸 그림 39 · 대결 그림 13, Genspark용)
docs/COVER_PROMPTS_series.md    표지 16장만 따로 모은 지시문
docs/IMG_00_index.md            이미지 제작 명세서와 매니페스트
src/                            페이지 데이터(pages/*.py)와 빌드 도구(build/, 대시보드는 build/dash.js)
src/build/tower.py·tower.js·tower.css  3D 본사 타워 첫 화면(층·부서·방 데이터와 그리기)
src/build/add_tower.py          빌드된 회차 HTML에 타워 블록만 넣거나 갈아 끼우기
src/build/home.py               목차 첫 화면(베이지안 해설·목차 카드·건물 썸네일)과 tower.html
```

## Qayta qurish

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# fruitfly-lab-expressions 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 16쪽 생성
python3 src/build/add_tower.py        # (선택) 이미 빌드된 회차 HTML의 3D 타워 블록만 갈아 끼우기
python3 src/build/patch_home.py       # (선택) 이미 빌드된 index.html 첫 화면 고치기 + tower.html 만들기
python3 src/build/make_docs.py        # docs/ 생성 (src 기준 경로에 맞게 조정)
node src/build/check.js out/*.html    # 390·1280px 가로 넘침·콘솔 오류 점검 (Playwright)
```

## Manba

- Ahn Sangsun (2025). Maʼlumotlar olimi uchun Bayes statistikasi, 1–13 boʻlim ma’ruza matni v2.1. Har bir sahifaning asosiy manbasi.
- Các tài liệu nền theo từng tập (Bayes 1763, Metropolis 1953, Page·Brin 1999, Blei 2003, Gal·Ghahramani 2016 v.v.) được đính kèm dưới dạng CSL-JSON, BibTeX và RIS trong gói của từng trang; các chi tiết thư mục được đánh dấu "cần kiểm tra".

---

Muallif · Ahn Sangsun ([www.ahnboat.xyz](https://www.ahnboat.xyz)) · M-Robo kompaniyasi rahbari

Qahramonlarning (Doktor · Yordamchi (Haru) · Meva pashshasi tadqiqotchisi · AbaBot) ismlari, sozlamalari va rasmlarining mualliflik huquqi Ahn Sangsunga (shaxsan) tegishli va ruxsatsiz foydalanib boʻlmaydi. Rasmlar: qahramonlar toʻplami 1.3 (fruitfly-lab-expressions @ 5269662), stajyor Sia va Moa hamda tomoshabinlar X1–X3 (@ 86d04ac).

---

<a id="ru"></a>

# Байесовская статистика для специалистов по данным — лабораторный разбор

![Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот в светлой лаборатории указывают на карту понятий — обложка серии](assets/og_series.jpg)

> Можно ли научиться в числах тому, как, начав с исходного убеждения, менять его по мере поступления новых доказательств?

Серия — это «лабораторный разбор» конспектов «Байесовская статистика для специалистов по данным» (уроки 1–13), переработанный для читателей без технического бэкграунда. Ведут Доктор, ассистент (Хару), Исследователь-дрозофила и АбаБот; в поединках судьями выступают стажёры Сия и Моа, а девять сотрудников лаборатории, включая секретных X1, X2, X3 (откроются по кнопке 🔒), сидят в зрительном зале (все они представлены в разделе «Знакомство с сотрудниками» на каждой странице). Все эксперименты можно запустить в браузере.

- **Открыть сразу:** https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html

## Язык

Серия доступна на корейском (оригинал) и шести переводах.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или нажмите баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на переводную версию. Если вы открыли переводной адрес напрямую, он откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу, например, `?lang=en`.
- Файлы переводов имеют вид `имя.код-языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html) |
<!-- /i18n:langtable -->

## Осмотр здания — головной офис P&E Global (3D)

Первый экран страниц уроков — это вымышленный головной офис **P&E Global (Prior & Evidence Global)**, международной компании. Один урок — один отдел, один отдел — один этаж.

- **Оглавление (index):** первый экран — это обзор байесовской статистики (априорная вероятность × правдоподобие → апостериорная вероятность, интерактивный эксперимент с пересмотром убеждений, сравнение с частотным подходом, карточки уроков). Здание открывается через плитку «Здание» в мозаике вступления и через миниатюру «Осмотр здания».
- **Осмотр здания ([tower.html](tower.ru.html), холл):** показывает всё здание в 3D. Нажмите на этаж — откроется карточка отдела; справа **табличка этажей** (как в лифте) и время в мировых филиалах (Сеул, Лондон, Нью-Йорк, Сингапур) помогут быстро подняться.
- **Страница этажа:** после того как этаж здания засиял, его выносят наружу и он становится **планом этажа**. Каждая комната — это отдельная секция (стойка ресепшн = сводка в 3 строках, переговорные ①②③ = секции, пульт = дашборд, зал поединков, стол итогов, архив). Ходите по ним в том порядке, в каком их осматривает посетитель; нажмите на комнату — и вы спуститесь в эту секцию. Кнопки лифта внизу переносят на этаж выше и ниже (предыдущая и следующая глава) и в вестибюль (оглавление).

| этаж | Отдел (отделение-партнёр) | стр. |
|---|---|---|
| R | Смотровая площадка на крыше | Итоговое резюме и тест |
| 13F | Стратегический отдел · Совет директоров (головной офис, Сеул) | 13 Комплексный проект |
| 12F | Глобальный отдел управления магазинами (Дубай) | 12 Иерархический байесовский анализ |
| 11F | Лаборатория медиа и ИИ для зрения (Париж) | 11 Компьютерное зрение |
| 10F | Глобальный центр VOC (Токио) | 10 Обработка естественного языка |
| 9F | Лаборатория причинного анализа клиентского опыта (Торонто) | 09 Байесовские сети |
| 8F | Отдел цепочек поставок и стратегического планирования (Роттердам) | 08 Монте-Карло |
| 7M | Лаунж промежуточной проверки | Промежуточное резюме и квиз |
| 7F | Центр клиентского пути и CRM (Сидней) | 07 Марковские цепи |
| 6F | Управление кредитами и рисками (Лондон) | 06 Финансовый риск |
| 5F | Команда персонализированных рекомендаций (Сингапур) | 05 Рекомендательные системы |
| 4F | Блок growth-маркетинга (Сан-Франциско) | 04 A/B-тесты |
| 3F | Центр доверия и безопасности (Дублин) | 03 Байесовское мышление |
| 2F | Отдел инвестиционной стратегии (Нью-Йорк) | 02 Вероятность |
| 1F | Глобальный центр маркетинговых исследований (Сеул · Нью-Йорк) | 01 Статистика |
| L | Вестибюль · стойка ресепшн | Просмотр здания (tower.html) · оглавление |

3D рисуется с помощью three.js (CDN jsdelivr). Если его не удаётся загрузить, перемещаться можно и только по указателю справа. Настройки компании и отделений — вымышленные, для объяснения.

## Состав (15 страниц + оглавление)

| стр. | Название | Попробуйте сами | Поединок |
|---|---|---|---|
| [index](index.ru.html) | Оглавление · **Что такое байесовская статистика?** (априорное, правдоподобие, апостериорное; эксперимент с исправлением убеждений; сравнение с частотным подходом) · мозаика обложки (15 страниц + здание) · карточки оглавления по главам · **миниатюра обзора здания → [tower.html](tower.ru.html)** · сборник ключевых мыслей в одну строку (39) · сводный дашборд · схема понятий | — | — |
| [01](01_what_is_statistics.ru.html) | Что такое статистика? — истории из повседневных данных | Стандартное отклонение и коэффициент вариации средних бэттинга, 100 опросов, число застрахованных | 1 000 случайных людей против 20 000 добровольцев |
| [02](02_probability.ru.html) | Что такое вероятность? — от бросания монеты до инвестиций в акции | Условная вероятность по картам, корреляция и портфель, 1 000 бросков монеты | Ошибка игрока |
| [03](03_bayesian_thinking.ru.html) | Байесовский подход — мудрость обновления | Точечная сетка на 10 000 человек, наивный байес для спама, цепочка улик фейковых новостей | Базовая частота |
| [04](04_ab_test.ru.html) | Анализ клиентских данных — освоение A/B-тестов | Воронка покупок, байесовское среднее, бета-распределение P(B>A) | Решение в первый день против достаточной выборки |
| [05](05_recommender.ru.html) | Секрет рекомендательных систем — наука персонализации | Правила ассоциаций, клик против времени просмотра, коллаборативная фильтрация по косинусу | По популярности против коллаборативной фильтрации |
| [06](06_financial_risk.ru.html) | Анализ финансовых рисков — как работать с неопределённостью | Отношение правдоподобий для кредита, гипотетические новости, портфель | Диверсификация против концентрации (условная) |
| [07](07_markov_chain.ru.html) | Цепь Маркова — прогноз изменения состояний | Стационарное распределение, PageRank, пожизненная ценность клиента | Текущая выручка против удержания |
| [07m](07m_midterm_review.ru.html) | **Промежуточное резюме и тест** (главы 1–7) | 32 вопроса из учебного пособия, 7 рабочих расчётов, баллы по главам | — |
| [08](08_monte_carlo.ru.html) | Монте-Карло-симуляция — решение сложных задач | Ценность P10·P50·P90, цепочка поставок, π, MCMC | 100 раз против 10 000 раз |
| [09](09_bayesian_network.ru.html) | Байесовская сеть — поиск причинных связей | Воронка email-рассылки, диагностический PPV, сеть факторов удовлетворённости | Смешивающий фактор |
| [10](10_nlp_bayes.ru.html) | Обработка естественного языка — байесовский анализ текстовых данных | Тональность отзывов, доверительный интервал доли мнений, определение темы | Правило по одному слову против наивного байеса |
| [11](11_bayesian_vision.ru.html) | Изображения и медиа — байесовское компьютерное зрение | Апостериорная вероятность хэштега, 2×2 для рентгена, MC-dropout | Одно предсказание против просмотра разброса |
| [12](12_hierarchical_bayes.ru.html) | Анализ бизнес-данных — иерархическая байесовская модель | Пуассон, сжатие по магазинам и регионам, калибровка оценщиков | Отдельно против иерархии |
| [13](13_capstone.ru.html) | Итоговый проект — практическая наука о данных | Сегментация по Дирихле, A/B для приложения, сценарии | Сразу применить против пошагового (условная) |
| [13f](13f_final_review.ru.html) | **Итоговое резюме и тест** (главы 8–13) | 30 вопросов из учебного пособия, 6 рабочих расчётов, баллы по главам | — |

Итоги поединка: дрозофила победила 7 раз, АбаБот — 4, условных — 2, поэтому разделено так, чтобы не возникло ошибочного вывода, что «достаточно сомневаться, чтобы выиграть».

## Структура страницы каждой главы (для неспециалистов)

**3D-башня головного офиса (план этого этажа и порядок осмотра)** → обложка → вступление → **Тем, кто здесь впервые — эта страница в 3 строках** (путеводитель по чтению · раскрыть всё) → персонажи → почему эта тема → общая картина → секции ①②③ → **дашборд одним взглядом** → поединок → итоги → финал → индекс знаний → пакет онтологии и библиографии → подвал.

В каждой секции (обновление 2026-11-11 для начинающих): **одна вещь, которую стоит забрать из этой секции** (ключевая мысль в одну строку) · **зачем нужен этот метод** (проблема → ограничение предыдущего метода → решение → проще говоря) · **ассистент, которому трудно с формулами, спрашивает за вас** (тема школьной математики → таблица частей формулы → разбор на числах) · В быту | В статистике · диалог секции · панель экспериментов · разбор и ограничения секции · (только для секций с кодом) свёрнутый код Python · 2 вопроса для проверки.

**Динамические дашборды:** на каждой странице глав 1–13 есть дашборд с ключевыми моделями главы на одном экране (ползунки · ▶ воспроизведение · 4 числовые карточки · 2 графика · интерпретация). В сводном дашборде оглавления кнопками глав можно переключаться между 13 вариантами. Все экраны на белом фоне.

Каждая страница — один файл, открывается без внешних файлов (только шрифты Google Fonts). Можно скачать и открыть двойным щелчком.

## Данные и точность

- Данные всех экспериментов и поединков — **модели для объяснения с фиксированным seed**, а не реальные данные. На каждом графике стоит пометка «примерные значения», «модель для объяснения».
- Числа о компаниях и платформах из учебного пособия, источник которых не удалось проверить, не использованы или помечены «цитата из пособия».
- Финансовые главы (2·6·8) и итоговые страницы — **для обучения, не инвестиционная консультация.**
- Все числа пересчитаны заново; места, где текст отличается от исходника, записаны в подвале каждой страницы под заголовком **«Где я отошёл от исходника»** в виде «в исходнике A, на этой странице — B». Основные пункты:

| Урок | Исходник | В этой серии |
|---|---|---|
| 1·10 | Фразы о целях и содержании обучения из другого курса/главы | Заменено на содержание основного текста |
| 3 | Вероятность спама для двух слов 94,8% | 76,8% (расчёт наивного байеса) |
| 4 | P(B>A) 98.7% | 99,1% (пересчёт бета-распределением), «доверительный интервал» → «кредитный интервал» |
| 6 | Вероятность просрочки кредита 1,8%, одобрено | 2,5%, выше порога → дополнительная проверка |
| 6 | ρ = −0,5, риск двух активов «около 10%» | 7.5% |
| 7 | Нормальное распределение погоды 45·35·20% | По 1/3 (дважды стохастическая матрица) |
| 7 | CLV 183 000 вон | 141 900 вон (пересчитано с раскрытием таблицы переходов) |
| 8 | Средняя годовая выручка $1,6M | $1.83M |
| 9 | PPV (распространённость 10%) 68,7% | 67.9% |
| 11 | «95% доверительный интервал = вероятность 95%, что истинное значение внутри» | Различение частотного доверительного интервала и байесовского кредитного интервала |
| 5·6·7 | Решение задач совпадает с вопросами других глав | Новые вопросы на основе текста главы |

## Файлы

```
index.html                      목차
01_…html ~ 13_…html             회차 해설 (한 파일, 그림·데이터·코드 포함)
07m_midterm_review.html         중간 요약정리 및 퀴즈
13f_final_review.html           기말 요약정리 및 퀴즈
KG_00_registry.json             시리즈 지식 그래프 등록부 (개념 ID · 한영 이름)
assets/og_series.jpg            시리즈 공유 미리보기(목차 표지 1200×630)
assets/og/cover_*.jpg           페이지별 공유 미리보기 16장
docs/IMG_PROMPTS_all.md         그림 지시문 전체 70장 (시리즈 대표 표지 · 개별 표지 16 · 칸 그림 39 · 대결 그림 13, Genspark용)
docs/COVER_PROMPTS_series.md    표지 16장만 따로 모은 지시문
docs/IMG_00_index.md            이미지 제작 명세서와 매니페스트
src/                            페이지 데이터(pages/*.py)와 빌드 도구(build/, 대시보드는 build/dash.js)
src/build/tower.py·tower.js·tower.css  3D 본사 타워 첫 화면(층·부서·방 데이터와 그리기)
src/build/add_tower.py          빌드된 회차 HTML에 타워 블록만 넣거나 갈아 끼우기
src/build/home.py               목차 첫 화면(베이지안 해설·목차 카드·건물 썸네일)과 tower.html
```

## Пересобрать

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# fruitfly-lab-expressions 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 16쪽 생성
python3 src/build/add_tower.py        # (선택) 이미 빌드된 회차 HTML의 3D 타워 블록만 갈아 끼우기
python3 src/build/patch_home.py       # (선택) 이미 빌드된 index.html 첫 화면 고치기 + tower.html 만들기
python3 src/build/make_docs.py        # docs/ 생성 (src 기준 경로에 맞게 조정)
node src/build/check.js out/*.html    # 390·1280px 가로 넘침·콘솔 오류 점검 (Playwright)
```

## Источник

- Ан Сансун (2025). Курс лекций по байесовской статистике для специалистов по данным, главы 1–13, версия v2.1. Основной источник каждой страницы.
- Các tài liệu nền theo từng tập (Bayes 1763, Metropolis 1953, Page·Brin 1999, Blei 2003, Gal·Ghahramani 2016 v.v.) được đính kèm dưới dạng CSL-JSON, BibTeX và RIS trong gói của từng trang; các chi tiết thư mục được đánh dấu "cần kiểm tra".

---

Автор · Ан Сансун ([www.ahnboat.xyz](https://www.ahnboat.xyz)) · генеральный директор M-Robo

Имена, настройки и изображения персонажей (Доктор · ассистент (Хару) · Исследователь-дрозофила · АбаБот) принадлежат Ан Сансуну (физическому лицу) и не могут использоваться без разрешения. Изображения: набор персонажей 1.3 (fruitfly-lab-expressions @ 5269662), стажёрки Сия и Моа и зрители X1–X3 (@ 86d04ac).

---

<a id="vi"></a>

# Thống kê Bayes cho nhà khoa học dữ liệu — giải thích phòng thí nghiệm

![Tiến sĩ, trợ lý (Haru), Nhà nghiên cứu Ruồi giấm và AbaBot đang chỉ bản đồ khái niệm trong phòng thí nghiệm sáng sủa — ảnh bìa chuỗi](assets/og_series.jpg)

> Có thể học bằng con số cách bắt đầu từ niềm tin ban đầu và sửa dần khi bằng chứng đến không?

Chuỗi này dựng lại bản thảo bài giảng "Thống kê Bayes cho nhà khoa học dữ liệu" Chương 1–13 thành **trang giải thích phòng nghiên cứu dành cho độc giả không chuyên**. Tiến sĩ · trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot dẫn dắt; trong các đối đầu, thực tập sinh Sia·Moa làm trọng tài, còn các thành viên X1·X2·X3 chưa công bố ngồi ở khán đài (mục "Các thành viên phòng nghiên cứu" ở mọi trang giới thiệu đủ chín thành viên; X1~X3 chỉ hiện khi nhấn nút 🔒).   Mọi thí nghiệm đều có thể chạy trực tiếp trên trình duyệt.

- **Xem ngay:** https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html

## Ngôn ngữ

Chuỗi này có sẵn bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên menu đầu trang hoặc biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được trình duyệt ghi nhớ.
- Tự chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt được hỗ trợ thì trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng bản đó.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mã_ngôn_ngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/bayesian-statistics-for-data-scientists/index.vi.html) |
<!-- /i18n:langtable -->

## Xem tòa nhà — Trụ sở P&E Global (3D)

Trang đầu của mỗi chương là trụ sở P&E Global ở Seoul của tập đoàn đa quốc gia giả định **P&E Global (Prior & Evidence Global)**. Mỗi chương là một phòng ban, và mỗi phòng ban là một tầng.

- **Mục lục (index):** Trang đầu là phần giải thích thống kê Bayes (xác suất tiên nghiệm × khả năng → xác suất hậu nghiệm, thí nghiệm tự sửa niềm tin, so sánh với thống kê tần suất, thẻ mục lục theo chương). Tòa nhà được liên kết qua ô **Tòa nhà** trong ảnh thu nhỏ ở phần mở đầu và thẻ ảnh "Tham quan tòa nhà".
- **Xem tòa nhà ([tower.html](tower.vi.html), sảnh):** Hiển thị toàn bộ tòa nhà ở dạng 3D. Nhấn tầng sẽ mở thẻ giới thiệu phòng ban; bảng chỉ dẫn từng tầng bên phải (như bảng thang máy) và giờ các chi nhánh (Seoul·London·New York·Singapore) giúp bạn lên tầng ngay.
- **Trang theo tầng:** Sau khi tầng đó sáng lên trong tòa nhà, nó được lấy ra ngoài và trở thành **mặt bằng tầng**. Mỗi phòng chính là một ô của tầng đó (quầy lễ tân = tóm tắt 3 dòng, phòng họp ①②③ = ô, phòng điều hành = bảng điều khiển, sảnh đối đầu, quầy tổng kết, phòng tài liệu). Người đi bộ di chuyển theo thứ tự quan sát, và nhấn vào phòng để đi xuống ô đó. Các nút thang máy ở dưới giúp chuyển sang tầng trên/dưới (trang trước/sau) và sảnh (mục lục).

| tầng | Phòng ban (chi nhánh hợp tác) | trang |
|---|---|---|
| R | Đài quan sát trên mái | Tóm tắt cuối kỳ và câu đố |
| 13F | Phòng chiến lược kinh doanh · Hội đồng quản trị (trụ sở Seoul) | 13 Dự án tổng hợp |
| 12F | Bộ phận vận hành cửa hàng toàn cầu (Dubai) | 12 Bayes phân cấp |
| 11F | Phòng AI truyền thông·thị giác (Paris) | 11 Thị giác máy tính |
| 10F | Trung tâm VOC toàn cầu (Tokyo) | 10 Xử lý ngôn ngữ tự nhiên |
| 9F | Phòng phân tích nhân quả trải nghiệm khách hàng (Toronto) | 09 Mạng Bayes |
| 8F | Chuỗi cung ứng·Lập kế hoạch chiến lược (Rotterdam) | 08 Monte Carlo |
| 7M | Sảnh kiểm tra giữa kỳ | Tóm tắt giữa kỳ và câu đố |
| 7F | Trung tâm hành trình khách hàng·CRM (Sydney) | 07 Chuỗi Markov |
| 6F | Bộ phận tín dụng·quản trị rủi ro (London) | 06 Rủi ro tài chính |
| 5F | Nhóm gợi ý cá nhân hóa (Singapore) | 05 Hệ thống gợi ý |
| 4F | Bộ phận tăng trưởng marketing (San Francisco) | 04 Kiểm định A/B |
| 3F | Trung tâm tin cậy·bảo mật (Dublin) | 03 Tư duy Bayes |
| 2F | Phòng chiến lược đầu tư (New York) | 02 Xác suất |
| 1F | Trung tâm nghiên cứu thị trường toàn cầu (Seoul · New York) | 01 Thống kê |
| L | Sảnh · Quầy lễ tân | Xem tòa nhà (tower.html) · Mục lục |

Phần 3D được vẽ bằng three.js (CDN jsdelivr). Nếu không tải được, bạn vẫn có thể di chuyển bằng bảng chỉ dẫn bên phải. Cấu hình công ty và chi nhánh chỉ là thiết lập minh họa.

## Cấu trúc (15 trang + mục lục)

| trang | Tiêu đề | Tự tay thử | Đối đầu |
|---|---|---|---|
| [index](index.vi.html) | Mục lục · **Thống kê Bayes là gì?** (tiên nghiệm·khả năng·hậu nghiệm, thí nghiệm sửa niềm tin, so sánh với thống kê tần suất) · Khảm bìa (15 trang + tòa nhà) · Thẻ mục lục theo từng buổi · **Ảnh thu nhỏ xem tòa nhà → [tower.html](tower.vi.html)** · Tập hợp điểm chính một dòng (39) · Bảng điều khiển tổng hợp · Sơ đồ khái niệm | — | — |
| [01](01_what_is_statistics.vi.html) | Thống kê học là gì? — Câu chuyện dữ liệu hằng ngày | Độ lệch chuẩn và hệ số biến thiên của tỷ lệ đánh bóng, 100 lần thăm dò ý kiến, số người mua bảo hiểm | 1.000 người ngẫu nhiên so với 20.000 người tự nguyện |
| [02](02_probability.vi.html) | Xác suất là gì? — Từ tung đồng xu đến đầu tư chứng khoán | Xác suất có điều kiện với bộ bài, hệ số tương quan và danh mục đầu tư, tung đồng xu 1.000 lần | Ngụy biện của con bạc |
| [03](03_bayesian_thinking.vi.html) | Tư duy Bayes — Trí tuệ của sự cập nhật | Lưới điểm 10.000 người, Naive Bayes cho thư rác, chuỗi bằng chứng tin giả | Tỷ lệ cơ sở |
| [04](04_ab_test.vi.html) | Phân tích dữ liệu khách hàng — Làm chủ kiểm định A/B | Phễu mua hàng, trung bình Bayes, phân phối Beta P(B>A) | Quyết định ngày đầu vs mẫu đủ lớn |
| [05](05_recommender.vi.html) | Bí mật của hệ thống gợi ý — Khoa học cá nhân hóa | Luật kết hợp, lượt nhấp vs thời gian xem, lọc cộng tác bằng cosine | Theo độ phổ biến vs lọc cộng tác |
| [06](06_financial_risk.vi.html) | Phân tích rủi ro tài chính — cách xử lý bất định | Tỷ số khả năng khoản vay, tin tức giả định, danh mục | Phân tán vs tập trung (có điều kiện) |
| [07](07_markov_chain.vi.html) | Chuỗi Markov — dự đoán biến đổi trạng thái | Phân phối chuẩn dừng, PageRank, giá trị vòng đời khách hàng | Doanh thu hiện tại vs tỷ lệ giữ chân |
| [07m](07m_midterm_review.vi.html) | **Tóm tắt giữa kỳ và câu đố** (buổi 1–7) | 32 câu hỏi trong giáo trình, 7 bài tính nghiệp vụ, điểm theo từng buổi | — |
| [08](08_monte_carlo.vi.html) | Mô phỏng Monte Carlo — Lời giải cho bài toán phức tạp | Giá trị P10·P50·P90, chuỗi cung ứng, π, MCMC | 100 lần so với 10.000 lần |
| [09](09_bayesian_network.vi.html) | Mạng Bayes — tìm quan hệ nhân quả | Phễu email, PPV chẩn đoán, lưới yếu tố hài lòng | Yếu tố gây nhiễu |
| [10](10_nlp_bayes.vi.html) | Xử lý ngôn ngữ tự nhiên — Phân tích Bayes cho dữ liệu văn bản | Cảm xúc đánh giá, khoảng tín dụng tỷ lệ dư luận, phán định chủ đề | Quy tắc một từ vs Naive Bayes |
| [11](11_bayesian_vision.vi.html) | Hình ảnh & truyền thông — Thị giác máy tính Bayes | Hậu xác suất hashtag, ma trận 2×2 X-ray, MC dropout | Dự đoán một lần vs xem độ dao động |
| [12](12_hierarchical_bayes.vi.html) | Phân tích dữ liệu doanh nghiệp — Mô hình Bayes phân cấp | Poisson, co lại theo cửa hàng·khu vực, hiệu chỉnh người đánh giá | Riêng lẻ vs phân cấp |
| [13](13_capstone.vi.html) | Dự án tổng hợp — Khoa học dữ liệu thực chiến | Phân khúc Dirichlet, A/B ứng dụng, kịch bản | Áp dụng ngay vs theo từng bước (có điều kiện) |
| [13f](13f_final_review.vi.html) | **Tóm tắt cuối kỳ và câu đố** (buổi 8–13) | 30 câu hỏi trong giáo trình, 6 bài tính nghiệp vụ, điểm theo từng buổi | — |

Kết quả đối đầu là Ruồi giấm thắng 7 · AbaBot thắng 4 · có điều kiện 2, được phân chia để không gây hiểu lầm rằng "cứ nghi ngờ là thắng".

## Cấu trúc của trang mỗi buổi (cho người không chuyên)

**Tòa nhà trụ sở 3D (đường đi tham quan theo mặt bằng tầng này)** → Bìa → Phần mở đầu → **Gửi người mới — trang này trong 3 dòng** (hướng dẫn đọc · mở rộng toàn bộ nội dung gấp) → Nhân vật → Vì sao chủ đề này → Bức tranh lớn → Ô ①②③ → **Bảng điều khiển nhìn nhanh** → Đối đầu → Tổng kết → Kết → Chỉ mục tri thức → Gói bản thể học·thư mục → Chân trang.

Mỗi ô (bản cập nhật 2026-11-11 cho người mới đọc): **Một điều cần mang đi từ ô này** (điểm chính một dòng) · **Vì sao dùng phương pháp này** (tình huống → hạn chế của phương pháp trước → lời giải → nói dễ hiểu) · **Trợ lý Haru hỏi thay bạn về công thức toán** (đơn nguyên toán phổ thông → bảng các mảnh công thức → thử một lần bằng số) · Trong đời thường | Theo thống kê · hội thoại trong ô · bảng thí nghiệm · lời giải và giới hạn của ô · (chỉ ô có mã) mã Python gấp lại · 2 câu hỏi kiểm tra.

**Bảng điều khiển động:** Mỗi trang buổi 1–13 có một bảng điều khiển tập hợp mô hình cốt lõi của buổi đó trên một màn hình (thanh trượt · ▶ phát · 4 thẻ số · 2 hình vẽ · diễn giải). Trong bảng điều khiển tổng hợp ở mục lục, bạn có thể chuyển qua 13 buổi bằng các nút. Toàn bộ nền màn hình là màu trắng.

Mỗi trang là một tệp và mở được mà không cần tệp ngoài (chỉ phông chữ từ Google Fonts). Bạn cũng có thể tải về và nhấp đúp để mở.

## Dữ liệu và độ chính xác

- Dữ liệu của mọi thí nghiệm·đối đầu là **mô hình minh họa đã cố định hạt giống** và không phải dữ liệu thật. Mỗi hình có con dấu "Giá trị ví dụ" và "Mô hình minh họa".
- Trong các con số về doanh nghiệp·nền tảng mà giáo trình trích dẫn, những số không xác minh được nguồn thì không được dùng, hoặc được đánh dấu "trích từ giáo trình".
- Các buổi tài chính (2·6·8) và trang tóm tắt **chỉ mang tính giáo dục và không phải tư vấn đầu tư.**
- Mọi con số đều đã được tính lại, và những chỗ khác với dữ liệu gốc được ghi ở chân trang mỗi trang với nội dung **"Chỗ dùng khác dữ liệu gốc"**, dạng "A trong dữ liệu gốc được đổi thành B trên trang này". Các mục chính:

| Buổi | Dữ liệu gốc | Trong loạt này |
|---|---|---|
| 1·10 | Câu chữ mục tiêu·nội dung học thuộc khóa/buổi khác | Đổi theo nội dung bài |
| 3 | Xác suất thư rác hai từ 94.8% | 76.8% (tính theo Naive Bayes) |
| 4 | P(B>A) 98.7% | 99.1% (tính lại theo phân phối Beta), "khoảng tin cậy" → "khoảng tín dụng" |
| 6 | Xác suất vỡ nợ khoản vay 1.8%, duyệt | 2.5%, vượt chuẩn → thẩm định thêm |
| 6 | ρ = −0.5 rủi ro hai tài sản "khoảng 10%" | 7.5% |
| 7 | Phân phối chuẩn thời tiết 45·35·20% | Mỗi loại 1/3 (ma trận xác suất kép) |
| 7 | CLV 183.000 won | 141.900 won (tính lại làm rõ bảng chuyển trạng thái) |
| 8 | Doanh thu năm trung bình $1.6M | $1.83M |
| 9 | PPV (tỷ lệ mắc 10%) 68.7% | 67.9% |
| 11 | "Khoảng tin cậy 95% = xác suất 95% chứa giá trị thật" | Phân biệt khoảng tin cậy tần suất và khoảng tín dụng Bayes |
| 5·6·7 | Bài giải trùng với câu hỏi của buổi khác | Câu hỏi mới lấy từ nội dung buổi |

## Tệp

```
index.html                      목차
01_…html ~ 13_…html             회차 해설 (한 파일, 그림·데이터·코드 포함)
07m_midterm_review.html         중간 요약정리 및 퀴즈
13f_final_review.html           기말 요약정리 및 퀴즈
KG_00_registry.json             시리즈 지식 그래프 등록부 (개념 ID · 한영 이름)
assets/og_series.jpg            시리즈 공유 미리보기(목차 표지 1200×630)
assets/og/cover_*.jpg           페이지별 공유 미리보기 16장
docs/IMG_PROMPTS_all.md         그림 지시문 전체 70장 (시리즈 대표 표지 · 개별 표지 16 · 칸 그림 39 · 대결 그림 13, Genspark용)
docs/COVER_PROMPTS_series.md    표지 16장만 따로 모은 지시문
docs/IMG_00_index.md            이미지 제작 명세서와 매니페스트
src/                            페이지 데이터(pages/*.py)와 빌드 도구(build/, 대시보드는 build/dash.js)
src/build/tower.py·tower.js·tower.css  3D 본사 타워 첫 화면(층·부서·방 데이터와 그리기)
src/build/add_tower.py          빌드된 회차 HTML에 타워 블록만 넣거나 갈아 끼우기
src/build/home.py               목차 첫 화면(베이지안 해설·목차 카드·건물 썸네일)과 tower.html
```

## Dựng lại

```bash
# 캐릭터 그림 묶음 sprites.json 은 저장소에 넣지 않았습니다.
# fruitfly-lab-expressions 캐릭터 팩의 sprites_96.js 에서 alias·facing·img 를 뽑아 src/build/sprites.json 으로 두세요.
python3 src/build/build.py out        # out/ 에 16쪽 생성
python3 src/build/add_tower.py        # (선택) 이미 빌드된 회차 HTML의 3D 타워 블록만 갈아 끼우기
python3 src/build/patch_home.py       # (선택) 이미 빌드된 index.html 첫 화면 고치기 + tower.html 만들기
python3 src/build/make_docs.py        # docs/ 생성 (src 기준 경로에 맞게 조정)
node src/build/check.js out/*.html    # 390·1280px 가로 넘침·콘솔 오류 점검 (Playwright)
```

## Nguồn

- Ahn Sangsun (2025). Bản thảo bài giảng Thống kê Bayes cho nhà khoa học dữ liệu, buổi 1–13 v2.1. Nguồn chính của mỗi trang.
- Các tài liệu nền theo từng tập (Bayes 1763, Metropolis 1953, Page·Brin 1999, Blei 2003, Gal·Ghahramani 2016 v.v.) được đính kèm dưới dạng CSL-JSON, BibTeX và RIS trong gói của từng trang; các chi tiết thư mục được đánh dấu "cần kiểm tra".

---

Tác giả · Ahn Sangsun ([www.ahnboat.xyz](https://www.ahnboat.xyz)) · Giám đốc điều hành M-Robo

Tên, thiết lập và bản quyền hình vẽ của các nhân vật (Tiến sĩ · Trợ lý (Haru) · Nhà nghiên cứu Ruồi giấm · AbaBot) thuộc về Ahn Sangsun (cá nhân) và không được dùng khi chưa có phép. Hình vẽ: Bộ nhân vật 1.3 (fruitfly-lab-expressions @ 5269662), thực tập sinh Sia·Moa và khán giả X1~X3 (@ 86d04ac).
