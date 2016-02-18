### Tooltip 기본 위치 설정하기
tooltip.align옵션을 사용하면 툴팁의 기본 위치를 설정할 수 있습니다.<br>
기본(default) align의 경우 Bar차트는'center bottom'으로 설정되며, 나머지 차트는 'center top'으로 설정됩니다.

##### 사용 예제

``` javascript
//...
var options = {
    series = {
        align: 'center top'
    }
};
tui.chart.barChart(container, data, options);
```

### Tooltip 세부 위치 설정하기
tooltip.position옵션을 사용하면 툴팁의 세부위치를 설정할 수 있습니다.

##### 사용 예제

``` javascript
//...
var options = {
    series = {
        position: {
            left: 10,
            top: -10
        }
    }
};
tui.chart.barChart(container, data, options);
```

### Group Tooltip 사용하기
그룹툴팁을 사용하려면 tooltip.grouped옵션을 사용하시면 됩니다.

##### 사용 예제

``` javascript
//...
var options = {
    series = {
        grouped: true
    }
};
tui.chart.lineChart(container, data, options);

![Group Tooltip](https://cloud.githubusercontent.com/assets/2888775/12045583/bf466e48-aee9-11e5-9c76-00c3a2a6d687.png)

* _[Group Tooltip Sample](https://nhnent.github.io/tui.chart/latest/tutorial-sample06-01-area-chart.html)_


### Tooltip Template 변경하기



### Tooltip 위치 동적으로 변경하기

### beforeShowTooltip, afterShowTooltip
```javascript
var chart = tui.chart.barChart(data);

chart.on('beforeShowTooltip', function(info) {
  console.log(info);
});

chart.on('afterShowTooltip', function(info) {
  console.log(info);
});
```

### .setTooltipAlign, .resetTooltipAlign
```javascript
var data = {...},
    options = {
      //...
      tooltip: {
        align: 'left top'
      }
    },
    chart = tui.chart.barChart(data, options);

// Set tooltip align.
chart.setTooltipAlign('center middle');

// Reset tooltip align.
chart.resetTooltipAlign(); // left top
```
