
### Chart의 label 보여주기
기본적으로 차트를 생성하면, 차트의 값은 tooltip에만 표현됩니다.<br>
값을 series위에 label로 표현해주고 싶다면, series.showLabel옵션을 이용하면 됩니다.<br>
다음은 사용 예제입니다.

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

### Chart Series 선택 기능
### Chart Series 선택 시 해당 Series정보 얻어오기
### Chart Legend 선택 시 선택 Legend정보 얻어오기
