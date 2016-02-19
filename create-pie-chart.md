## Pie 차트 생성하기
* Pie 차트의 여러 옵션에 따른 생성 방법에 대해 설명합니다.
* 차트의 기본 설치와 생성은 [Getting start](getting-start)를 참고하시기 바랍니다.

***

### Data type
Pie 차트의 data type은 기본 타입에 비해 단순합니다.

```javascript
var data = {
    series: [
        {
            name: 'Legend1',
            data: 20
        },
        {
            name: 'Legend2',
            data: 50
        },
        {
            name: 'Legend3',
            data: 60
        },
        {
            name: 'Legend4',
            data: 80
        },
        {
            name: 'Legend5',
            data: 10
        },
        {
            name: 'Legend6',
            data: 30
        }
    ]
};
```

### 기본 차트 생성하기

##### 예제

```javascript
var data = {
    categories: ['Browser'],
    series: [
        {
            name: 'Chrome',
            data: 46.02
        },
        //...
    ]
};
tui.chart.pieChart(container, data);
```
![Pie Chart](https://cloud.githubusercontent.com/assets/2888775/13131333/2390345e-d62e-11e5-892b-03fb7a8cf5f2.png)

* _[Pie Chart Sample](https://nhnent.github.io/tui.chart/latest/tutorial-sample05-01-pie-chart.html)_

***

### 차트 각 호의 중심에 범례 표시하기
```egend.align```옵션에 'center'값을 설정하면 차트 각 호의 중심에 범례를 표시할 수 있습니다.

##### 예제

```javascript
//...
var options = {
    legend: {
        align: 'center'
    }
};
tui.chart.pieChart(container, data, options);
```
![Center Legend Pie Chart](https://cloud.githubusercontent.com/assets/2888775/13131315/03314216-d62e-11e5-90f2-4e37ac2ec11c.png)

* _[Center Legend Pie Chart Sample](https://nhnent.github.io/tui.chart/latest/tutorial-sample05-02-legend-type-center-show-label-pie-chart.html)_

***

### 차트 외곽에 범례 표시하기
```legend.align```옵션에 'outer'값을 설정하면 차트 외곽에 범례를 표시할 수 있습니다.

##### 예제

```javascript
//...
var options = {
    legend: {
        align: 'outer'
    }
};
tui.chart.pieChart(container, data, options);
```
![Outer Legend Pie Chart](https://cloud.githubusercontent.com/assets/2888775/13131343/387cb7f2-d62e-11e5-8791-a71ab0bed651.png)

* _[Outer Legend Pie Chart Sample](https://nhnent.github.io/tui.chart/latest/tutorial-sample05-03-legend-type-outer-show-label-pie-chart.html)_
