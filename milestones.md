### milestone-201509
* bar, column, line, pie 차트 로딩 애니메이션 작업
  * https://github.nhnent.com/fe/application-chart/issues/75
  * https://github.nhnent.com/fe/application-chart/issues/76
  * https://github.nhnent.com/fe/application-chart/issues/77
  * https://github.nhnent.com/fe/application-chart/issues/78
  * https://github.nhnent.com/fe/application-chart/issues/79
* bar, column nagative 표현 방식 변경
  * http://www.highcharts.com/demo/column-negative
* bar, column, line series label 표시
  * https://github.nhnent.com/fe/application-chart/issues/84
  * https://github.nhnent.com/fe/application-chart/issues/85
* pie 차트 legend 표현 형식 확장
  * https://github.nhnent.com/fe/application-chart/issues/80
  * https://github.nhnent.com/fe/application-chart/issues/81

### milestone-201510
* 함수 경량화 작업
* 라인차트 개선 작업
  * 외부 라이브러리 검토 - 데이터 구성방식에 따른 라인차트 종류 검토
  * 결정된 구성방식으로 라인차트 개선 작업 진행 
* labelInterval 옵션 작업
* x axis 글자 넘치는 부분 처리 (회전)
* 차트 툴립 방식 변경
  * 외부 차트 라이브러리 검토 - 툴팁이 발생하는 이벤트와 표현방식 검토
  * 결정된 방식으로 차트 전체적으로 툴팁 방식 변경
    * pie 차트 tooltip 위치 표현 방식 변경  
      * https://github.nhnent.com/fe/application-chart/issues/82
* basic area chart 추가
  * http://www.highcharts.com/demo/area-basic

### milestone-201511
* IE7 지원 작업
* 범례 컨트롤 옵션 작업
* 파이차트를 제외한 나머지 차트가 좌표기반으로 동작하도록 작업
* bar, colum 차트 그래프 너비, 간격 조절 옵션 작업
* 차트 리사이즈 기능 작업
* 컬럼 아이템 클릭 이벤트 리스너
* 선택 컬럼 아이템 색상 지정 작업 - 테마 속성 추가 필요
* 툴팁 포지션 동적 도절이 가능하도록 function 형태의 옵션 제공

### milestone-201512
* 범례 선택 시 series show, hide 기능
  * https://github.nhnent.com/fe/tui.chart/issues/126
* area chart stacked 옵션 추가
  * http://ecomfe.github.io/echarts/doc/example/line2.html#-en
  * http://www.highcharts.com/demo/area-stacked
* line chart, area spline 옵션 추가
  * http://www.highcharts.com/demo/spline-plot-bands
  * http://www.highcharts.com/demo/areaspline
* bar 차트 negative stacked 옵션 작업
  * http://www.highcharts.com/demo/bar-negative-stack
  * https://github.nhnent.com/fe/application-chart/issues/83
* legend 위치 옵션
  * right, top, bottom
* 그룹 툴팁 템플릿 옵션
* 카테고리 회전되지 않고 자동 개행되는 옵션 작업

### milestone-201601
* 마우스 동작(오버, 아웃)에 의한 애니메이션 작업
* diverging option 추가
  * http://www.highcharts.com/demo/bar-negative-stack
* 지도 차트 추가

### milestone-201602
* tutorial 개선 작업

### 트렌드 기준으로 신규 차트 추가 일정 재배치
![image](https://cloud.githubusercontent.com/assets/2888775/13213515/e4db7eb4-d98c-11e5-8792-3ce4095a97b2.png)
https://www.google.com/trends/explore#q=radar%20chart%2C%20donut%20chart%2C%20bubble%20chart%2C%20scatter%20chart%2C%20range%20chart&cmpt=q&tz=Etc%2FGMT-9

1. 3월, range
1. 4월, bubble
1. 5월, scatter
1. 6월, radar
1. 6~7월 donut, semidonut

### milstone-201603
* bar, column group stacked 옵션 추가
  * http://www.highcharts.com/demo/column-stacked-and-grouped
* bar, column 차트 range 옵션 추가
  * http://www.highcharts.com/demo/columnrange
* area 차트 range 옵션 추가
  * http://www.highcharts.com/demo/arearange
* Map 차트 작업
  * 스크롤 확대 축소 기능 추가
  * 한국 지도 추가
  * 기타 지도는 요청 사항에 따라 추가 예정

### milstone-201604
* bubble 차트 추가
  * http://www.highcharts.com/demo/bubble
* area range, line combo 추가
  * http://www.highcharts.com/demo/arearange-line

### milstone-201605
* scatter 차트 추가
  * http://www.highcharts.com/demo/scatter
* 에디터 연동

### milstone-201606
* radar(방사형) 차트 추가
  * http://ecomfe.github.io/echarts/doc/example/radar1.html#-en
* donut 차트 추가
  * http://ecomfe.github.io/echarts/doc/example/pie2.html#-en
  * https://github.nhnent.com/fe/application-chart/issues/86

### milstone-201607
* semi circle donut 차트 추가
  * http://www.highcharts.com/demo/pie-semi-circle
  * https://github.nhnent.com/fe/application-chart/issues/87
* line chart inverted axes 옵션 추가
  * http://www.highcharts.com/demo/spline-inverted
* area chart inverted axes 옵션 추가
  * http://www.highcharts.com/demo/area-inverted

### milestone-201608
* line, area 차트 범위 zoom 기능 작업
  * http://www.highcharts.com/demo/line-time-series

### milestone-201609
* ajax loaded data
  * http://www.highcharts.com/demo/line-ajax
* data defined in html table
  * http://www.highcharts.com/demo/column-parsed

### milestone-201610
* 선언적 스타일 지원
  * https://github.nhnent.com/fe/application-chart/issues/58
* dynamic 차트
  * http://www.highcharts.com/demo/dynamic-update

### milestone-201611
* 모바일 지원 계획 수립 및 작업 시작 (d3 plugin 사용 예정)

### milestone-201612
* 모바일 지원 작업 계속

### milestone-2017101 ~
* 모바일 지원
* 3d 차트