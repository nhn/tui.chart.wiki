### 축 영역에 제목 설정하기
```yAxis.title```, ```xAxis.title``` 옵션을 이용하면 각 축에 제목을 설정할 수 있습니다.

### 사용 예제

``` javascript
//...
var options = {
    yAxis: {
        title: 'Y Axis Title'
    },
    xAxis: {
        title: 'X Axis Title'
    }
};
tui.chart.barChart(container, data, options);
```

### 값이 표현되는 축에 min, max 설정하기
Bar 차트는 X축에 값이 표현되며 Column, Line, Area, Combo 차트는 Y축에 값이 표현됩니다.
 
#### X축에 min, max 설정하기
```xAxis.min```, ```xAxis.max```옵션을 사용하며 Bar 차트의 경우에만 유효합니다.

##### 사용 예제

``` javascript
//...
var options = {
    xAxis = {
        min: 0,
        max: 1000
    }
};
tui.chart.barChart(container, data, options);
```

#### Y축에 min, max 설정하기
```yAxis.min```, ```yAxis.max```옵션을 사용하며 Column, Line, Area, Combo 차트에서 유효합니다.

##### 사용 예제

``` javascript
//...
var options = {
    yAxis = {
        min: 0,
        max: 1000
    }
};
tui.chart.columnChart(container, data, options);
```

### X축에서 축 label을 띄엄 띄엄 표시하려면?
```xAxis.labelInterval```을 설정하면 설정된 간격마다 표시합니다.<br>
X축을 category로 사용하는 Column, Line, Area, Combo Chart에서만 유효합니다.<br>

##### 사용 예제

``` javascript
//...
var options = {
    xAxis = {
        labelInterval: 2
    }
};
tui.chart.columnChart(container, data, options);
```
