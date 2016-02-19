## Combo 차트 생성하기
* Combo 차트의 여러 옵션에 따른 생성 방법에 대해 설명합니다.
* 차트의 기본 설치와 생성은 [Getting start](getting-start)를 참고하시기 바랍니다.

***

### Data type
Combo 차트의 data type은 기본 data type보다 조금더 복잡합니다.<br>
categories는 기본 data type과 동일하지만 series는 data 그룹을 차트타입 별로 입력하게 되어있습니다.

```javascript
var data = {
    categories: ['cate1', 'cate2', 'cate3'],
    series: {
        column: [
            {
                name: 'Legend1',
                data: [20, 30, 50]
            },
            {
                name: 'Legend2',
                data: [40, 40, 60]
            },
            {
                name: 'Legend3',
                data: [60, 50, 10]
            },
            {
                name: 'Legend4',
                data: [80, 10, 70]
            }
        ],
        line: [
            {
                name: 'Legend2_1',
                data: [1, 2, 3]
            }
        ]
    }
};
```

***

### 기본 차트 생성하기

##### 예제

```javascript
var data = {
    //...
    series: {
        column: [
            {
                name: 'Seoul',
                data: [11.3, 17.0, 21.0, 24.4, 25.2, 20.4, 13.9]
            },
            //...
        ],
        line: [
            {
                name: 'Average',
                data: [11, 15.1, 17.8, 19.7, 19.5, 16.5, 12.3]
            }
        ]
    }
};
//...
tui.chart.comboChart(container, data);
```
![Combo Chart](https://cloud.githubusercontent.com/assets/2888775/13161281/1c107088-d6e0-11e5-9cb5-c1410ae77e43.png)

* _[Combo Chart Sample](https://nhnent.github.io/tui.chart/latest/tutorial-sample04-01-combo-chart.html)_

***

### yAxis 양쪽으로 배치하기
```yAxis```옵션 두개를 설정하여 배열로 넣게되면 Y Axis를 양쪽으로 배치시킬 수 있습니다.<br>
```yAxis```옵션에 ```chartType```을 지정하면 원하는 차트의 수치를 적용할 수 있습니다.<br>
```chartType```을 지정하지 않으면 기본적으로 좌측은 Column 차트의 data를, 우측은 Line 차트 data를 표현합니다.

##### 예제

```javascript
//...
var options = {
      //...
    yAxis: [{
        title: 'Temperature',
        chartType: 'column'
    }, {
        title: 'Average',
        chartType: 'line'
    }]
};
//...
tui.chart.comboChart(container, data, options);
```
![Combo Chart](https://cloud.githubusercontent.com/assets/2888775/13161259/faefa612-d6df-11e5-8e13-350434b7cf24.png)

* _[Combo Chart Sample](https://nhnent.github.io/tui.chart/latest/tutorial-sample04-01-combo-chart.html)_

***
