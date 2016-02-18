
## Series Feature
* Series 영역과 관련된 Feature들을 소개합니다.

***

### Sereis 영역에 label 보여주기
기본적으로 차트를 생성하면, 차트의 값은 tooltip에만 표현됩니다.<br>
값을 series위에 label로 표현해주고 싶다면, ```series.showLabel```옵션을 이용하면 됩니다.<br>

##### 사용 예제

```javascript
//...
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

### Sereis의 Bar 너비 변경하기
Bar, Column 차트에서 Bar의 너비를 조절하려면, ```series.barWidth``` 옵션을 사용하시면 됩니다.<br>
기본 bar 너비보다 넓을 경우 기본 bar 너비로 표현됩니다.<br>

##### 사용 예제

```javascript
//...
var options = {
    //...
    series = {
        barWidth: 20
    }
};
tui.chart.barChart(container, data, options);

```

***

### Series 영역에 Dot 표현하기
기본적으로 선으로만 표현되는 Line차트, Area차트 에서 dot를 표현하고 싶다면,<br>
```series.hasDot``` 옵션을 사용하면 됩니다.

##### 사용 예제

```javascript
//...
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

### Series 선택 상태
Series선택 시 선택 상태를 보여주려면 ```series.hasSelection``` 옵션을 사용하면됩니다.<br>

##### 예제

```javascript
//...
var options = {
      //...
    series: {
        hasSelection: true
    }
};
tui.chart.pieChart(container, data, options);

```

***

### Series 선택 또는 선택 해제 시 해당 Series정보 얻어오기
선택된 series에 대한 정보를 얻으려면 ```selectSeries``` 이벤트 핸들러를 등록하면되고,
선택 해제된 정보를 얻으려면 ```unselectSereis``` 이벤트 핸들러 등록하면 됩니다.<br>

##### 예제

```javascript
var chart = tui.chart.barChart(data);

chart.on('selectSeries', function(info) {
  console.log(info); // {chartType: String, legend: String, legendIndex: Number, index: number}
});

chart.on('unselectSeries', function(info) {
  console.log(info); // {chartType: String, legend: String, legendIndex: Number, index: number}
});
```

***

### Map차트의 확대/축소 시 특정 배율 이상에서만 label 보이게 하기
```zoom```사용자 이벤트와 ```.showSeriesLabel```, ```.hideSeriesLabel``` API method를 이용하여<br>
 특정 배율 이상에서만 label이 보이게 설정할 수 있습니다.

##### 예제

```javascript
var chart = tui.chart.mapChart(container, data, options);

chart.on('zoom', function(magnification) {
    if (manification > 2) { //배율이 2 이상이면
        chart.showSeriesLabel(); // label 보이기
    } else {
        chart.hideSeriesLabel(); // label 감추기
    }
});
```
