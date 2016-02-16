## Bar, Column chart tutorial
* Bar Chart
  * A bar chart displays a series of data in the form of a horizontal bar.
* Column Chart
  * A column chart is a type of bar chart. Unlike a bar chart, a column chart, position the vertical bar.
* 차트의 기본 설치와 생성은 [Getting start](getting-start)를 참고하시기 바랍니다.

### Data type
Bar, Column 차트는 Basic Data Type을 사용합니다.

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

### Series Options
series 옵션은 차트의 그래프 영역에 변화를 줄 수 있는 옵션입니다.<br>
기본 옵션은 [options.series](https://github.nhnent.com/fe/tui.chart/wiki/options#optionsseries)를 참고하시기 바랍니다.

##### [options.series.showLabel](https://github.nhnent.com/fe/tui.chart/wiki/options#optionsseriesshowlabel)

##### [options.series.hasSelection](https://github.nhnent.com/fe/tui.chart/wiki/options#optionsserieshasselection)

##### options.series.stacked
``` javascript
var options = {
  series = {
    stacked: 'normal' // or 'percent'
  }
};
```
* Bar, Column 차트에만 적용되는 옵션으로, 여러 같은 카테고리의 series를 stack으로 쌓아서 보여줍니다.
* normal 옵션의 경우는 수치값 그대로 적용하여 쌓아주고 percent 옵션의 경우는 수치를 비율로 계산하여 쌓아줍니다.

##### options.series.diverging
``` javascript
var options = {
  series = {
    diverging: true
  }
};
```
* Bar, Column 차트에만 적용되는 옵션으로, 그래프가 대칭으로 배치되는 diverging 차트로 만들어줍니다.

##### options.series.barWidth
``` javascript
var options = {
  series = {
    barWidth: 20
  }
};
```
* 렌더되는 bar의 너비를 지정할 수 있습니다.
* 기본 bar 너비보다 넓을 경우 기본 bar 너비로 표현됩니다.



### samples
데이터와 옵션 설정에 따른 여러 샘플입니다.<br>
차트 데이터 변경과 옵션 적용에 참고하시기 바랍니다.

* Bar charts samples
  * [Basic Bar Chart Sample](https://nhnent.github.io/tui.chart/latest/tutorial-sample01-01-bar-chart.html)
  * [Negative Bar Chart Sample](https://nhnent.github.io/tui.chart/latest/tutorial-sample01-02-negative-bar-chart.html)
  * [Stacked Bar Chart Sample](https://nhnent.github.io/tui.chart/latest/tutorial-sample01-03-normal-stacked-bar-chart.html)
  * [Diverging Bar Chart Sample](https://nhnent.github.io/tui.chart/latest/tutorial-sample01-04-diverging-bar-chart.html)
* Column charts samples
  * [Basic Column Chart Sample](https://nhnent.github.io/tui.chart/latest/tutorial-sample02-01-column-chart.html)
  * [Negative Column Chart Sample](https://nhnent.github.io/tui.chart/latest/tutorial-sample02-02-negative-column-chart.html)
  * [Percent Stacked Column Chart Sample](https://nhnent.github.io/tui.chart/latest/tutorial-sample02-03-percent-stacked-column-chart.html)
  * [Diverging Stacked Column Chart Sample](https://nhnent.github.io/tui.chart/latest/tutorial-sample02-04-stacked-diverging-column-chart.html)