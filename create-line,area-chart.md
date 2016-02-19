## Line 차트, Area 차트 생성하기
* Line 차트와 Area 차트의 여러 옵션에 따른 생성 방법에 대해 설명합니다.
* 차트의 기본 설치와 생성은 [Getting start](getting-start)를 참고하시기 바랍니다.

***

### Data type
Line 차트, Area 차트는 기본 Data Type을 사용합니다.

```javascript
var data = {
    categories: ['cate1', 'cate2', 'cate3'],
    series: [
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
    ]
};
```

***

### 기본 차트 생성

##### 예제

```javascript
// line 차트
tui.chart.lineChart(container, data);

// area 차트
tui.chart.areaChart(container, data);
```

***

### Spline 차트 생성하기
spline 차트를 생성하고 싶다면 ```series.spline``` 옵션을 이용하시기 바랍니다.

##### 예제

```javascript
//...
var options = {
      //...
    series: {
        spline: true
    }
};
tui.chart.lineChart(container, data, options);
```
![Spline Line Chart](https://cloud.githubusercontent.com/assets/2888775/13161387/aed38e1e-d6e0-11e5-84f4-fbead6c6445b.png)

* _[Spline Line Chart Sample](https://nhnent.github.io/tui.chart/latest/tutorial-sample03-02-spline-line-chart.html)_

***

### Stacked Area 차트 생성하기
'normal'은 입력 값 그대로를 쌓아서 보여주는 형태이고 'percent'는 값의 비율을 구해 %로<br>
표현해 주는 형태이며, ```series.stacked``` 옵션을 지정하여 사용할 수 있습니다.<br>

##### 예제

```javascript
//...
var options = {
      //...
    series: {
        stacked: 'normal'
    }
};
tui.chart.areaChart(container, data, options);
```
![Stacked Area Chart](https://cloud.githubusercontent.com/assets/2888775/13161453/1d87cb5e-d6e1-11e5-82cc-7f1ba612a7a7.png)

* _[Stacked Area Chart Sample](https://nhnent.github.io/tui.chart/latest/tutorial-sample06-01-area-chart.html)_

***
