## Line, Area chart tutorial
* Line Chart
  * Line Chart는 사용자의 입력값을 선으로 표현해주는 Chart입니다.
* Area Chart
  * Area Chart는 Line Chart기반에 ...
* Chart의 기본 설치와 생성은 [Getting start](getting-start)를 참고하시기 바랍니다.

***

### Data type
Line, Area Chart는 기본 Data Type을 사용합니다.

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

### 기본 Chart 생성
```javascript
// line chart
tui.chart.barChart(container, data);

// area chart
tui.chart.areaChart(container, data);
```

***

### Dot 표현하기
기본 Chart에서는 dot없이 선(line)으로만 표현합니다.<br>
dot를 표현하고 싶다면, series.hasDot 옵션을 사용하면 됩니다.<br>
다음은 사용 예제입니다.

```javascript
var options = {
      //...
    series: {
        hasDot: true
    }
};
tui.chart.lineChart(container, data, options);
```
![Line Chart](https://cloud.githubusercontent.com/assets/2888775/12045582/bf4638e2-aee9-11e5-9e62-d5e66b842165.png)

* _[Line Chart Sample](https://nhnent.github.io/tui.chart/latest/tutorial-sample03-01-line-chart.html)_

***

### Spline Chart 생성
spline chart를 생성하고 싶다면 series.spline 옵션을 이용하시기 바랍니다.
다음은 사용 예제입니다.

```javascript
var options = {
      //...
    series: {
        spline: true
    }
};
tui.chart.lineChart(container, data, options);
```
![Spline Line Chart](https://cloud.githubusercontent.com/assets/2888775/12045581/bf45f788-aee9-11e5-8fe4-5a7d264d941b.png)

* _[Spline Line Chart Sample](https://nhnent.github.io/tui.chart/latest/tutorial-sample03-02-spline-line-chart.html)_

***

### 그룹툴팁 사용하기
그룹툴팁을 사용하려면 
다음은 사용 예제입니다.

```javascript
var options = {
      //...
    series: {
        spline: true
    }
};
tui.chart.lineChart(container, data, options);
```
![Spline Line Chart](https://cloud.githubusercontent.com/assets/2888775/12045581/bf45f788-aee9-11e5-8fe4-5a7d264d941b.png)

* _[Spline Line Chart Sample](https://nhnent.github.io/tui.chart/latest/tutorial-sample03-02-spline-line-chart.html)_

***
