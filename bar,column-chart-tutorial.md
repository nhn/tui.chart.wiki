## Bar, Column chart tutorial
* Bar Chart
  * Bar Chart는 사용자의 입력값을 가로형의 Bar로 표현해주는 Chart입니다.
* Column Chart
  * Column Chart도 Bar로 표현합니다. 다만 Bar Chart와는 달리 세로형의 Bar로<br>표현합니다.
* Chart의 기본 설치와 생성은 [Getting start](getting-start)를 참고하시기 바랍니다.

***

### Data type
Bar, Column Chart는 기본 Data Type을 사용합니다.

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
```javascript
// bar chart
tui.chart.barChart(container, data, options);

// column chart
tui.chart.columnChart(container, data, options);
```

### Chart의 label 보여주기
기본적으로 차트를 생성하면, 차트의 값은 tooltip에만 표현됩니다.<br>
값을 series위에 label로 표현해주고 싶다면, series.showLabel옵션을 이용하면 됩니다.<br>
다음은 사용 예제입니다.

```javascript
var options = {
      //...
    series: {
        showLabel: true
    }
};
tui.chart.barChart(container, data, options);
```
![Chart label](https://cloud.githubusercontent.com/assets/2888775/12045566/9480963e-aee9-11e5-9fa8-8ae565bd43a8.png)

* _[Chart Label Sample](https://nhnent.github.io/tui.chart/latest/tutorial-sample01-02-negative-bar-chart.html)_

***

### Stacked Chart 생성하기
Stacked Chart는 'normal'과 'percent' 두가지 타입이 있습니다.<br>
'normal'은 입력 값 그대로를 쌓아서 보여주는 형태이고 'percent'는 값의 비율을 구해 %로<br>표현해 주는 형태입니다.<br>
series.stacked 옵션을 지정하여 사용할 수 있습니다. 다음은 사용 예제입니다.

#### Normal Stacked Bar Chart
```javascript
//...
var options = {
      //...
    series: {
        stacked: 'normal'
    }
};
tui.chart.barChart(container, data, options);
```
![Normal Stacked Bar Chart](https://cloud.githubusercontent.com/assets/2888775/12045565/947979bc-aee9-11e5-842e-123190fcb621.png)

* _[Normal Stacked Bar Chart Sample](https://nhnent.github.io/tui.chart/latest/tutorial-sample01-03-normal-stacked-bar-chart.html)_


#### Percent Stacked Column Chart
```javascript
//...
var options = {
      //...
    series: {
        stacked: 'percent'
    }
};
tui.chart.columnChart(container, data, options);
```
![Percent Stacked Bar Chart](https://cloud.githubusercontent.com/assets/2888775/12045573/ac8fd51e-aee9-11e5-8e73-23cf05929034.png)

* _[Percent Stacked Column Chart Sample](https://nhnent.github.io/tui.chart/latest/tutorial-sample02-03-percent-stacked-column-chart.html)_

***

### Diverging Chart 생성하기
series.diverging 옵션을 이용하면 인구분포도와 같이 값이 양방향으로 표현되는 diverging 차트를<br>생성할 수 있습니다.<br>
stacked 옵션과 함께 사용하면 Stacked Diverging Chart를 표현할 수 도 있습니다.<br>다음은 사용 예제입니다.

#### Diverging Bar Chart
diverging 옵션만 있는 경우에는 series에서 앞선 두개의 data 그룹을 추출하여 양방향으로<br>표현합니다.<br>
또한 yAxis옵션을 두개를 설정하여 배열로 넣게되면 yAxis를 양쪽으로 배치시킬 수 있습니다.

```javascript
//...
var data = {
    categories: ['June', 'July', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec'],
    series: [
        {
            name: 'Income',
            data: [3000, 4000, 5000, 5000, 3000, 4000, 5000]
        },
        {
            name: 'Expenses',
            data: [4000, 4000, 3000, 2000, 4000, 5000, 7000]
        }
    ]
};
var options = {
      //...
    yAxis: [{
        "title": "Month"
    }, {
        "title": "Month"
    }],
    series: {
        diverging: true
    }
};
tui.chart.barChart(container, data, options);
```
![Diverging Bar Chart](https://cloud.githubusercontent.com/assets/2888775/12807006/ab5edd8a-cb4e-11e5-88a4-ca9368c147af.png)

* _[Diverging Bar Chart Sample](https://nhnent.github.io/tui.chart/latest/tutorial-sample01-04-diverging-bar-chart.html)_


#### Stacked Diverging Column Chart
diverging 옵션과 stacked옵션을 같이 사용하면 data의 stack값을 기준으로 그룹지어 양방향으로<br>표현합니다.<br>
stack이 3개 이상일 경우에는 앞선 두개의 stack 그룹만 표현합니다.

```javascript
//...
var data = {
    categories: ['May', 'June', 'July', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec'],
    series: [
        {
            name: 'Budget',
            data: [4000, 5000, 3000, 5000, 7000, 6000, 4000, 1000],
            stack: 'stack1'
        },
        {
            name: 'Income',
            data: [7000, 8000, 1000, 7000, 2000, 7000, 3000, 5000],
            stack: 'stack1'
        },
        {
            name: 'Expenses',
            data: [5000, 4000, 4000, 6000, 3000, 4000, 5000, 7000],
            stack: 'stack2'
        },
        {
            name: 'Debt',
            data: [3000, 6000, 3000, 3000, 1000, 2000, 4000, 3000],
            stack: 'stack2'
        }
    ]
};
var options = {
      //...
    series: {
        diverging: true,
        stacked: 'normal'
    }
};
tui.chart.columnChart(container, data, options);
```
![Diverging Stacked Column Chart](https://cloud.githubusercontent.com/assets/2888775/13099310/51caaada-d574-11e5-84a1-89464b76d141.png)

* _[Diverging Stacked Column Chart Sample](https://nhnent.github.io/tui.chart/latest/tutorial-sample02-04-stacked-diverging-column-chart.html)_