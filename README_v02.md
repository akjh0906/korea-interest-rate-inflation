# 02　한국 정책금리와 물가상승률 2005–2025
**252개월의 월별 데이터 만들기** · AI 활용 학습 프로젝트

[실행 노트](Rate_CPI_02.ipynb) · [월별 표](korea_monthly.csv) · [첫 실습](Rate_CPI_01.ipynb)

코랩에서 두 번째 노트만 열고 위에서부터 실행한다. 코드에 원자료가 포함돼 있다. 학습 목표는 2008년 10월처럼 금리가 두 번 바뀐 달을 한 행으로 요약하고 검산하는 것이다.

| 열 | 뜻 |
|---|---|
| month | 관측월 |
| regime | call_target은 콜금리 목표, base_rate는 한국은행 기준금리 |
| rate_pct | 월말 정책금리 (%) |
| change_pp | 직전 월말 대비 변동폭 (%p) |
| inflation_yoy_pct | 전국 소비자물가 전년 동월 대비 상승률 (%), 한 자리 반올림 |
| source | 물가 출처 구분 |

금리와 물가의 관측 시점을 맞춘 표다. 이 표만으로 금리 변동이 물가를 얼마나 바꿨는지 판단할 수 없다.

## 자료와 한계
- [한국은행 변동일별 금리](https://www.bok.or.kr/portal/singl/baseRate/list.do?dataSeCd=01&menuNo=200656) · [2008년 3월 제도 변경](https://www.bok.or.kr/portal/main/contents.do?menuNo=200643)
- [OECD, Main Economic Indicators, FRED KORCPIALLMINMEI](https://fred.stlouisfed.org/data/KORCPIALLMINMEI) · 2015=100, 계절조정 전. 2004년 1월부터 2023년 11월까지 지수로 2005년 1월부터 전년비를 계산했다.
- [2023년 12월 통계청 발표](https://www.korea.kr/news/policyNewsView.do?newsId=156608531) 및 [국가데이터처 2026년 1월 소비자물가동향](https://sri.kostat.go.kr/boardDownload.es?bid=213&list_no=443358&seq=2) · 2023년 12월부터 2025년 12월까지 국내 발표 전년비를 사용했다.
- 원지수의 기준연도가 달라 전년비로 연결했다. 발표 시점과 개정 이력에 따라 최신 단일 출처와 차이가 날 수 있다. 장기 해석 전에는 출처 변경과 정책 제도 변경의 영향을 따로 점검한다.