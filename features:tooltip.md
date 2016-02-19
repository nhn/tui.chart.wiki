## Tooltip Feature
* Tooltip과 관련된 Feature들을 소개합니다.

***

### Tooltip 기본 위치 설정하기
```tooltip.align```옵션을 사용하면 툴팁의 기본 위치를 설정할 수 있습니다.<br>
기본(default) align의 경우 Bar차트는'center bottom'으로 설정되며, 나머지 차트는 'center top'으로 설정됩니다.

##### 예제

```javascript
//...
var options = {
    tooltip: {
        align: 'center top'
    }
};
tui.chart.barChart(container, data, options);
```

***

### Tooltip 세부 위치 설정하기
```tooltip.position```옵션을 사용하면 툴팁의 세부위치를 설정할 수 있습니다.

##### 예제

```javascript
//...
var options = {
    tooltip: {
        position: {
            left: 10,
            top: -10
        }
    }
};
tui.chart.barChart(container, data, options);
```

***

### Group Tooltip 사용하기
그룹툴팁을 사용하려면 ```tooltip.grouped```옵션을 사용하시면 됩니다.

##### 예제

```javascript
//...
var options = {
    tooltip: {
        grouped: true
    }
};
tui.chart.lineChart(container, data, options);
```

![Group Tooltip](https://cloud.githubusercontent.com/assets/2888775/12045583/bf466e48-aee9-11e5-9c76-00c3a2a6d687.png)

* _[Group Tooltip Sample](https://nhnent.github.io/tui.chart/latest/tutorial-sample06-01-area-chart.html)_


***

### Tooltip Template 설정하기
```tooltip.template```옵션을 설정하여 template을 변경할 수 있습니다.<br>
```tooltip.template```옵션은 함수(function)형태로 설정 가능하며,<br>
전달 받은 정보를 가공하여 html로 반환해야 합니다.

#### 단독 Tooltip Template 설정하기
단독 tooltip은 category와 item(```{value: String, legend: String}```)정보를 전달받아 html을 생성해야 합니다.   

##### 예제

```javascript
//...
var options = {
    tooltip: {
        template: function(category, item) {
            var head = '<div>' + category + '</div>',
                body = '<div>' + item.value + ':' + item.legend + '</div>';
            return haed + body;
        }
    }
};
tui.chart.lineChart(container, data, options);
```

#### 그룹 Tooltip Template 설정하기
그룹 tooltip은 category와 items(```Array.<{value: String, legend: String}>```)정보를 전달받아 html을 생성해야 합니다.   

##### 예제


```javascript
//...
var options = {
    tooltip: {
        grouped: true,
        template: function(category, items) {
            var head = '<div>' + category + '</div>',
                body = tui.util.map(items, function(item) {
                    return '<div>' + item.value + ':' + item.legend + '</div>'
                }),join('');
            return haed + body;
        }
    }
};
tui.chart.lineChart(container, data, options);
```

***

### Tooltip 위치 동적으로 변경하기
```.beforeShowTooltip```, ```.afterShowTooltip```등의 사용자 이벤트와 ```.setTooltipPosition```, ```.resetTooltipPosition```등의
API method를 활용하여 tooltip의 위치를 동적으로 변경할 수 있습니다.

##### 예제
본 예제는 첫번째 툴팁(단독 툴팁)이 띄워질 때 첫번째 Legend일 경우 tooltip의 위치를 이동시키는 예제입니다.<br>
툴팁이 뜨기 전에 tooltip.position 옵션을 변경하고 툴팁이 뜨고 난 후에 초기화 시킵니다. 

```javascript
//...
var chart = tui.chart.barChart(data);

chart.on('beforeShowTooltip', function(info) {
    if (info.legendIndex === 0) {
        chart.setTooltipPosition({
            left: 20,
            top: -10
        });
    }
});

chart.on('afterShowTooltip', function(info) {
    chart.resetTooltipPosition();
});

```
