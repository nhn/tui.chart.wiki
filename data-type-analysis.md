## 경쟁 차트 라이브러리 Data 입력 타입 및 tick, series 위치 규칙 분석

### 분석 대상 차트
 * Bar, Column, Line, Area

### Data 입력 타입

* high chart (http://www.highcharts.com/)
  * (A1타입) categories, series 분리 타입 : toastUI 차트와 동일
    * xAxis.categories = ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun',...]
    * series = [{
            name: 'legend',
            data: [7.0, 6.9, 9.5, 14.5, 18.2, 21.5, 25.2, 26.5, 23.3, ...]
        }, ...]
  * (A2타입) series data만 존재
    * series = [{
            name: 'legend',
            data: [7.0, 6.9, 9.5, 14.5, 18.2, 21.5, 25.2, 26.5, 23.3, ...]
        }, ...]
    * series의 count를 기준으로 계산하여 xAxis 구성
    * pointStart옵션(기본:0)을 기준으로 pointInterval옵션(기본:1) 만큼씩 증가하며 yAxis 구성
      * 표시되는 scale은 계산된 plot line에 맞춰 표시 (tickInterval옵션이 있어 scale tick 조절 가능)
  * (B1타입) series data 2차원 배열 구성1 - legend가 하나인 경우(legend label 배제)
    * series = [[0, 7.0], [1, 6.9],..]
    * 2차원배열 첫번째 요소가 x축으로 구성됨
  * (B2타입) series data 2차원 배열 구성2 - legend 별 구성
    * series = [{
            name: 'legend',
            data: [[Date.UTC(2015,10,1), 7.0], [Date.UTC(2015,10,2), 6.9], ...]
        }, ...]
    * 2차 배열의 첫번째 요소가 x축으로 구성됨

* e chart (http://ecomfe.github.io/echarts/doc/example-en.html)
  * (A1타입) xAxis.data, series 분리 타입 : toastUI 차트와 동일
    * xAxis.data = ['周一','周二','周三','周四','周五','周六','周日']
    * series = [{name:'最高气温', data: [11, 11, 15, 13, 12, 13, 10]}, ...] 
  * (B1타입) series data 2차원 배열 구성 - legend 별 구성
    * series = [{
            name: '数据',
            data: [[1.5, 10], [5, 7], [8, 8], ...]
        }, ...]
    * 2차 배열의 첫번째 요소가 x축으로 구성됨 - 이때 xAxis.type=datatime

* chartjs (http://www.chartjs.org/)
  * (A1타입) labels, datasets 분리 타입 : toastUI 차트와 동일
    * labels = ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun',...]
    * datasets = [{
            label: "My First dataset",
            data: [65, 59, 80, 81, 56, 55, 40]
        }, ...]

* NVD3(협업시스템개발팀 사용 모듈 - http://nvd3.org/)
  * (B1타입) series data 2차원 배열 구성 - legend 별 구성
    * series = [{
            key: 'Series 1',
            data: [[ 1025409600000 , 0] , [ 1028088000000 , -6.3382185140371] , ...]
        }, ...]
    * 2차 배열의 첫번째 요소가 x축으로 구성됨

### tick과 series의 위치 규칙
* high chart
  * category가 존재하면 tick과 tick 사이에 cateogory와 series가 위치함
  * category없이 data에 의해 추출되거나 증가될 경우에는 tick과 series의 위치가 동일함

* e chart, chartjs
  * line, area chart - series, cateogory, tick의 위치가 동일함
  * bar, column - series, category가 tick 사이에 위치함

* NVD3
  * category 정보를 항시 data에서 추출하며, tick과 series의 위치가 동일함

### 결론
* NVD3에서 사용하는 data 입력방식(2차원 배열 구성)과 tick,series 규칙(data에서 추출할때 tick,series 위치 동일)은 현재 toastUI 차트에서 지원하지 않음
* toastUI 차트에서도 2차원 배열 구성 방법과 tick,series규칙을 적용해야 함
  * A2타입, B1타입에 대한 추가 개발 진행
  * B2타입은 데이터 입력 방식이 완전히 달라지므로 추후 적용 고려