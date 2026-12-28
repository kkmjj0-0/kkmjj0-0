# Hi, I'm Minji Kim 👋

**데이터 분석가와 BI 엔지니어를 꿈꾸는 김민지입니다.**

데이터 속에서 의미 있는 패턴을 발견하고, 이를 비즈니스 의사결정에 활용할 수 있도록 만드는 과정에 관심이 있습니다.<br>
데이터 수집과 전처리부터 분석, 시각화, 대시보드 구축까지 경험하며 데이터 기반의 문제 해결 역량을 키워가고 있습니다.

- 📊 **Data Analysis** — 데이터 분석 및 비즈니스 인사이트 도출
- 📈 **Business Intelligence** — 핵심 지표 설계 및 대시보드 구축
- 🗄️ **Data Engineering** — 데이터 수집 자동화 및 데이터 마트 구축
- 🌱 **Today I Learned** — 매일 배우고 성장하는 과정을 기록합니다.

[![Naver Blog](badges/naver-blog.svg)](https://blog.naver.com/milin_ji) &nbsp; [![Today I Learned](badges/today-i-learned.svg)](https://github.com/AI-Campus-1st/TIL-kkmjj)

## Tech Stack

| 분야 | 기술 |
| --- | --- |
| **Languages** | ![Python](badges/python.svg) ![SQL](badges/sql.svg) |
| **Data Analysis** | ![pandas](badges/pandas.svg) ![Jupyter Notebook](badges/jupyter-notebook.svg) |
| **Visualization** | ![Matplotlib](badges/matplotlib.svg) ![Plotly](badges/plotly.svg) ![Streamlit](badges/streamlit.svg) |
| **Database** | ![PostgreSQL](badges/postgresql.svg) ![MariaDB](badges/mariadb.svg) |
| **Web Scraping** | ![Requests](badges/requests.svg) ![Beautiful Soup](badges/beautiful-soup.svg) |
| **AI / LLM** | ![LangChain](badges/langchain.svg) ![OpenAI](badges/openai.svg) ![RAG](badges/rag.svg) |
| **Tools** | ![Git](badges/git.svg) ![GitHub](badges/github.svg) ![Docker](badges/docker.svg) |

## 주요 프로젝트

### [농산물 매입 후보 비교와 수익성 분석](https://github.com/AI-Campus-1st/fresh-adventure)

상품기획자(MD)가 어떤 농산물을 먼저 검토할지 판단하도록 가격과 거래량을 비교하는 프로젝트입니다.

<details>
<summary>기획 내용과 담당 역할</summary>

농산물 가격과 거래량을 월별로 비교할 수 있도록 데이터 갱신 과정을 자동화하고, SQL로 소매 가격 분석용 테이블을 구축했습니다.

매입가가 달라질 때 예상 이익이 어떻게 바뀌는지, 매입 물량의 몇 퍼센트를 팔아야 손익분기점에 도달하는지 비교하는 시뮬레이션을 기획했습니다.

[저장소 열기 · fresh-adventure](https://github.com/AI-Campus-1st/fresh-adventure)

</details>

### [광고대행사 AI 사업 발표와 공시 비교](https://github.com/AI-Campus-1st/mid-marketing-insight)

광고대행사 5곳이 뉴스로 발표한 AI 사업을 DART 정기공시에서도 확인할 수 있는지 분석했습니다.

<details>
<summary>분석 방법과 결과</summary>

뉴스 발표일과 공시 접수일을 비교하고, 공시 본문에서 같은 사업을 언급한 시점을 Streamlit 대시보드에 표시했습니다.

분석 대상 25건 중 15건은 다음 공시에서, 1건은 그 이후에 확인됐습니다. 1건은 공시가 앞섰고 8건은 공시에서 확인되지 않았습니다. 공시만으로 사업 실행 여부를 단정하지 않았습니다.

[저장소 열기 · mid-marketing-insight](https://github.com/AI-Campus-1st/mid-marketing-insight)

</details>

### [스마트스토어 판매자를 위한 시장 기회 탐색 · 기획](https://github.com/AI-Campus-1st/growth-lens)

소규모 판매자가 소비자 관심은 커지지만 경쟁 부담은 낮은 상품군을 찾을 수 있도록 분석 방식을 설계했습니다.

<details>
<summary>기획 내용과 담당 역할</summary>

시장 기회 탐지 모듈을 맡아 검색 관심도 상승률과 성장 지속성, 경쟁 강도, 가격 분포를 함께 비교하는 기준을 정리했습니다.

매월 상품군 2~3개와 선정 근거를 제시하는 방안을 기획했습니다. 경쟁 데이터 확보와 추천 성능 검증은 후속 과제로 남겼습니다.

[저장소 열기 · growth-lens](https://github.com/AI-Campus-1st/growth-lens)

</details>

### [글로우픽 메이크업 상품 프로모션 우선순위 분석](https://github.com/AI-Campus-1st/mini-pjt-2-minji)

순위가 오르는 제품 중 소비자 평가도 좋은 상품을 찾기 위해 글로우픽 메이크업 상품 60개를 분석했습니다.

<details>
<summary>분석 방법과 결과</summary>

파운데이션, 아이섀도우, 립 틴트·라커 부문별 상위 20개 상품의 전주 대비 순위 변화와 평점을 비교했습니다.

각 부문에서 우선 검토할 상품을 하나씩 선정했습니다. 아이섀도우 부문에서는 홀리카홀리카 소프튠 무드 팔레트가 1순위였습니다. Streamlit에서 상품별 순위 변화를 확인할 수 있습니다.

[저장소 열기 · mini-pjt-2-minji](https://github.com/AI-Campus-1st/mini-pjt-2-minji)

</details>

### [충남 시군별 인구와 소상공인 상가 분포 분석](https://github.com/AI-Campus-1st/mini-pjt-1-minji)

인구가 많은 지역일수록 상가도 많은지, 인구 규모를 고려하면 지역별 순위가 어떻게 달라지는지 살펴봤습니다.

<details>
<summary>분석 방법과 결과</summary>

SQL로 지역별 인구와 상가 수를 집계하고, Python으로 인구 1만 명당 상가 수를 계산했습니다. 업종별 차이를 살펴보기 위해 편의점 수도 비교했습니다.

편의점은 인구가 가장 많은 천안시에 893개로 가장 많았습니다. 반면 보령시는 공주시보다 인구가 적지만 편의점은 171개로 공주시의 132개보다 39개 많았습니다.

[저장소 열기 · mini-pjt-1-minji](https://github.com/AI-Campus-1st/mini-pjt-1-minji)

</details>

### [AI 반도체 산업과 기업 전략을 조사하는 RAG 챗봇](https://github.com/AI-Campus-1st/mini-pjt-3-minji)

기업 공시, 정부 보도자료, 산업 보고서, 뉴스를 검색해 질문에 답하고 근거가 된 원문을 연결하는 챗봇입니다.

<details>
<summary>분석 방법과 결과</summary>

키워드 검색과 의미 기반 검색을 결합하고, 40개 평가 문항으로 근거 문서 검색과 답변 정확도를 따로 측정했습니다.

정답 문서 검색률은 82.4%에서 97.1%로 높아졌습니다. 답변 가능한 34문항에서 오답은 9건에서 3건으로 줄었고, 근거가 없는 6문항에는 모두 답변을 보류했습니다.

[저장소 열기 · mini-pjt-3-minji](https://github.com/AI-Campus-1st/mini-pjt-3-minji)

</details>
