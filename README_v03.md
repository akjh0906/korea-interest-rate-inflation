# 한국 정책금리와 소비자물가 상승률
[분석 노트](Rate_CPI_03.ipynb) · 2005년 1월~2025년 12월 · AI 활용 학습 프로젝트

![정책금리, 전년 동월 대비 물가상승률과 월말 금리 변동](policy_cpi.png)

월말 정책금리가 전월보다 높은 달은 25개월, 낮은 달은 21개월, 같은 달은 206개월이었다. 2022년 7월에서 8월 사이 금리는 2.25%에서 2.50%로 올랐고 물가상승률은 6.3%에서 5.7%로 낮아졌다. 두 달간 변화만으로 인과관계를 판단할 수 없다.

코랩에서 노트를 실행한 뒤 3번의 start와 end를 수정해 구간을 바꿀 수 있다. 노트에 v0.2 CSV 사본이 들어 있다.

## 자료와 한계
- [한국은행 변동일별 금리](https://www.bok.or.kr/portal/singl/baseRate/list.do?dataSeCd=01&menuNo=200656) · [2008년 3월 제도 변경](https://www.bok.or.kr/portal/main/contents.do?menuNo=200643)
- [OECD, Main Economic Indicators, FRED KORCPIALLMINMEI](https://fred.stlouisfed.org/data/KORCPIALLMINMEI) · 2015=100, 계절조정 전. 2004년 1월부터 2023년 11월까지 지수로 2005년 1월부터 전년비를 계산했다.
- [2023년 12월 통계청 발표](https://www.korea.kr/news/policyNewsView.do?newsId=156608531) 및 [국가데이터처 2026년 1월 소비자물가동향](https://sri.kostat.go.kr/boardDownload.es?bid=213&list_no=443358&seq=2) · 2023년 12월부터 2025년 12월까지 국내 발표 전년비를 사용했다.
- 원지수의 기준연도가 달라 전년비로 연결했다. 발표 시점과 개정 이력에 따라 최신 단일 출처와 차이가 날 수 있다. 장기 해석 전에는 출처 변경과 정책 제도 변경의 영향을 따로 점검한다.