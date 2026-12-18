# 생성형 AI 등장 이후 기존 투자전략의 변화와 포트폴리오 재설계

생성형 AI 등장 이후 미국 주식 팩터 전략의 초과수익과 위험 특성이 어떻게 바뀌었는지 검증하기 위한 프로젝트다.

분석 기간은 2010-01-01부터 2026-09-30까지다. 실제 거래일은 Kenneth French FF3의 Mkt-RF 날짜를 기준으로 하며, 예상 구간은 2010-01-04~2026-09-30, 4,211거래일이다.

대상 팩터는 SMB, HML, MOM, BAB다. 주분석 SMB는 FF3 SMB이고, FF5 SMB는 민감도 분석용으로만 보관한다.

`data/raw/`에 아래 출처에서 받은 파일을 두고 실행한다.

- Kenneth French Data Library: https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html
- AQR Betting Against Beta (Daily): https://www.aqr.com/Insights/Datasets/Betting-Against-Beta-Equity-Factors-Daily
- FRED: https://fred.stlouisfed.org/

## 실행 방법

작업 디렉터리는 프로젝트 루트로 둔다. 노트북은 이 위치에서 `data/raw/`와 `ai_factor_analysis.ipynb`를 함께 찾는다.

필요한 라이브러리는 `requirements.txt`에 있다.

```powershell
..\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

가상환경에 커널이 없다면 한 번 등록한다.

```powershell
..\.venv\Scripts\python.exe -m ipykernel install --sys-prefix --name bigdata-py --display-name "BigData Python"
```

그다음 `ai_factor_analysis.ipynb`를 열고 첫 셀부터 순서대로 실행한다. 셀을 건너뛰지 않는다.

분석 코드가 직접 불러오는 패키지는 `requirements.txt`의 pandas, numpy, scipy, statsmodels, matplotlib, IPython, openpyxl이다. 노트북 커널로 실행하려면 `ipykernel`이 필요하다.

## 노트북 범위

Step 1은 원본 18개 파일의 구조, 빈도, 기간, 결측, 공통 표본을 검증한다. 월간·주간 원자료의 가용기간 기록은 그대로 둔다.

Step 2는 변수 정의와 일간 전처리다. 수익률은 소수로 통일하고, 월간 팩터 데이터셋은 만들지 않는다. 월간·주간 거시경제 자료는 원래 빈도의 보조 파일로만 저장한다.

Step 3는 일간 자료의 탐색적 분석이다. 기초통계, 누적·연도별 성과, rolling 수익률과 변동성, AI 국면, 구성 포트폴리오, 상관, 일간 거시변수, 2026년 1~9월 비교를 계산한다.

Step 4는 팩터 프리미엄의 HAC 평균 차이, Holm 보정, block bootstrap, 구성 포트폴리오 분해, 시장모형 알파까지다.

Step 5는 다요인 leave-one-out 회귀, ChatGPT·Agentic 전후 Alpha와 Beta 변화, 성과분해, Rolling Alpha·Beta, 거시 통제회귀, 2026년 1~9월 비교까지다. 주 벤치마크는 시장, 다른 핵심 팩터, RMW, CMA를 넣고 종속 팩터 자신은 뺀 Model 3이다.

Step 6는 변동성·상관의 block bootstrap, 시장 하락일 성과, Downside Beta, 1일 Historical VaR·Expected Shortfall, Drawdown, 동일비중 팩터 익스포저의 위험기여도, 2026년 1~9월 위험 비교까지다.

Step 7는 동일비중, 최소분산, 균등 위험기여, Alpha-Aware 위험예산의 분기 Walk-forward 백테스트다. 추정은 의사결정일 이전 756거래일이고, 거래비용 0·10·25·50bp를 함께 계산한다.

Step 8는 그 설정을 유지한 채 기준일, 표본 창, Placebo 구간, 코로나19 제외, 팩터 정의, 추정기간, 리밸런싱 주기, 비중 상한, Alpha 파라미터, 공분산 축소를 하나씩만 바꾼다. 가장 높은 Sharpe를 새 기준으로 고르지 않는다.

Step 8-2는 저장된 백테스트 경로로 전략 간 수익률 기여를 분해하고, 2026년 위험예산 이탈을 변동성과 상관의 효과로 나누며, 공통 벤치마크에서 팩터별 Alpha 변화량이 같은지 검정한다.

## 산출물

| 경로 | 내용 |
| --- | --- |
| `ai_factor_analysis.ipynb` | Step 1 검증부터 Step 8-2 추가분석까지. 165셀 |
| `analysis_summary.md` | 최종 보고서 요약 |
| `outputs/tables/portfolio_*.csv` | Portfolio Redesign 표 31개 |
| `outputs/figures/portfolio_*.png` | Portfolio Redesign 그림 15개, 300dpi |
| `outputs/models/portfolio_backtest_config.json` | Step 7 주분석 설정 |
| `outputs/tables/robustness_*.csv` | Step 8 강건성 표 51개 |
| `outputs/figures/robustness_*.png` | Step 8 강건성 그림 20개, 300dpi |
| `outputs/models/robustness_analysis_config.json` | Step 8 민감도 설정 |
| `outputs/tables/additional_*.csv` | Step 8-2 추가분석 표 21개 |
| `outputs/figures/additional_*.png` | Step 8-2 추가분석 그림 10개, 300dpi |
| `outputs/additional_analysis_report_handoff.md` | Step 8-2 보고서 전달 메모 |
| `outputs/tables/risk_*.csv` | Risk Analysis 표 39개 |
| `outputs/figures/risk_*.png` | Risk Analysis 그림 19개, 300dpi |
| `outputs/tables/beta_*.csv` | Beta Analysis 표 53개 |
| `outputs/figures/beta_*.png` | Beta Analysis 그림 28개, 300dpi |
| `outputs/tables/alpha_*.csv` | Alpha Analysis 검정표 41개 |
| `outputs/figures/alpha_*.png` | Alpha Analysis 그림 20개, 300dpi |
| `outputs/tables/eda_*.csv` | EDA 통계표 23개 |
| `outputs/figures/eda_*.png` | EDA 그림 31개, 300dpi |
| `data/validation/source_list.csv` | 원본 18개 파일의 출처와 해시 |
| `data/validation/data_dictionary.csv` | 원본 변수 사전 |
| `data/validation/data_validation.csv` | 원본 변수별 검증 |
| `data/validation/unit_validation.csv` | 단위 근거와 변환 |
| `data/validation/preprocessing_validation.csv` | 전처리 후 기간과 결측 |
| `data/validation/calendar_alignment.csv` | FF3 달력과의 공통·제외 날짜 |
| `data/validation/bab_excluded_dates.csv` | 핵심 달력에서 제외된 BAB 날짜 |
| `data/validation/processed_data_dictionary.csv` | 전처리 변수 사전 |
| `data/processed/daily_analysis_data.csv` | 일간 통합 분석 데이터 |
| `data/processed/daily_factor_data.csv` | 핵심 일간 팩터와 AI 국면 |
| `data/processed/daily_ff5_data.csv` | FF5 일간 변수 |
| `data/processed/daily_factor_portfolios_vw.csv` | 가치가중 구성 포트폴리오 |
| `data/processed/daily_factor_portfolios_ew.csv` | 동일가중 구성 포트폴리오 |
| `data/processed/daily_portfolio_characteristics.csv` | 종목 수와 평균 기업 규모 |
| `data/processed/daily_macro_data.csv` | FF3 달력에 맞춘 일간 거시변수 |
| `data/processed/auxiliary_monthly_macro_data.csv` | 월간 보조 거시변수 |
| `data/processed/auxiliary_weekly_macro_data.csv` | 주간 보조 거시변수 |
| `data/processed/ai_events.csv` | AI 이벤트와 적용 거래일 |
| `outputs/tables/factor_reconstruction_validation.csv` | 팩터 재현과 장단기 금리차 검증 |
