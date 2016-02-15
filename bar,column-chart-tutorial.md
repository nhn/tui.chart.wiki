## Bar, Column chart tutorial
차트의 기본 설치와 생성은 [Getting start](getting-start)를 참고하시기 바랍니다.

### Basic Data type
Basic data type is used in bar chart, column chart, line chart and area chart.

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
series의 기본 옵션은 를 참고하시기 바랍니다.

##### options.series.stacked
``` javascript
var options = {
  series = {
    stacked: 'normal' // or 'percent'
  }
}
```
* Bar, Column 차트에만 적용되는 옵션으로 여러 같은 카테고리의 series를 stack으로 쌓아서 보여줍니다.
* normal 옵션의 경우는 수치값 그대로 적용하여 쌓아주고 percent 옵션의 경우는 수치를 비율로 계산하여 쌓아줍니다.

##### options.series.diverging

##### options.series.showLabel
``` javascript
var options = {
  series = {
    showLabel: true
  }
};
```
* 모든 차트에 공통으로 적용되는 옵션으로 차트 로딩 후에 해당 값에 대하여 레이블로 보여줍니다.

### samples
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