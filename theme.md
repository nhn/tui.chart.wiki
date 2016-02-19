## Theme
Theme을 이용하여 차트의 디자인 요소를 변경할 수 있습니다.<br>
모든 테마는 기본테마를 기반으로 설정됩니다.<br>
테마를 설정하면 기본테마가 설정된 상태에서 일부분만 변경되게 됩니다.

***

### 테마 사용 방법

#### 테마 등록하기
```tui.chart.registerTheme```을 이용하여 테마를 등록합니다.<br>
첫번째 인자로 입력되는 테마명(예제에서는 'newTheme')은 테마 적용시 필요합니다.

##### 예제

```javascript
var theme = {
    chart: {
        fontFamily: 'Verdana',
        background: 'yellow'
    }
};
tui.chart.registerTheme('newTheme', theme);
```

#### 테마 적용하기
테마 등록에서 사용한 테마명('newTheme')을 ```theme```옵션에 설정하여 테마를 적용합니다.

##### 예제

```javascript
//...
var options = {
    theme: 'newTheme'
};
tui.chart.barChart(container, data, options);
```

***

### 기본 테마 설정하기
차트의 기본 테마를 설정할 수 있습니다.<br>
기본 테마의 fontFamily는 하위 테마에서 설정하지 않을 경우에 기본으로 설정하는 역할을 합니다.

##### 예제

```javascript
var theme = {
    chart: {
        fontFamily: 'Verdana',
        background: 'yellow'
    }
};
tui.chart.registerTheme('newTheme', theme);
```

***

### Chart 제목 영역 테마 설정하기
제목 영역의 테마를 설정할 수 있습니다.<br>
제목의 폰트 크기, 폰트 종류, 폰트 색상, 배경 색상 등을 설정할 수 있습니다.

##### 예제

```javascript
var theme = {
    title: {
        fontSize: 20,
        fontFamily: 'Verdana',
        color: 'blue',
        background: 'yellow'
    }
};
tui.chart.registerTheme('newTheme', theme);
```

***

### Axis 영역 테마 설정하기
xAxis를 예제로 하였지만, yAxis의 설정도 동일합니다.<br>
Plot 설정은 Pie, Map차트에서는 유효하지 않습니다.

#### Axis 영역 제목 테마 설정하기
Axis 제목의 테마를 설정할 수 있습니다.<br>
Axis 제목의 폰트 크기, 폰트 종류, 폰트 색상 등을 설정할 수 있습니다.

##### 예제
```javascript
var theme = {
    xAxis: {
        title: {
            fontSize: 14,
            fontFamily: 'Verdana',
            color: 'blue'
        }
    }
};
tui.chart.registerTheme('newTheme', theme);
```

#### Axis 영역 축 label 테마 설정하기
Axis 영역 label의 테마를 설정할 수 있습니다.<br>
Axis 영역 label의 폰트 크기, 폰트 종류, 폰트 색상등을 설정할 수 있습니다.

##### 예제
```javascript
var theme = {
    xAxis: {
        label: {
            fontSize: 14,
            fontFamily: 'Verdana',
            color: 'blue'
        }
    }
};
tui.chart.registerTheme('newTheme', theme);
```

#### tick color 설정하기
```xAxis.tickColor```, ```yAxis.tickColor```항목을 이용하면, axis의 tick 색상을 설정할 수 있습니다.

##### 예제
```javascript
var theme = {
    xAxis: {
        tickColor: 'red'
    }
};
tui.chart.registerTheme('newTheme', theme);
```

***

### Plot 영역 테마 설정하기
배경 라인을 그리는 plot 영역의 테마를 설정합니다.
Plot 설정은 Pie, Map차트에서는 유효하지 않습니다.

#### line 색상 설정하기
```plot.lineColor```항목을 이용하면, plot 영역의 line 색상을 설정할 수 있습니다.

##### 예제
```javascript
var theme = {
    plot: {
        lineColor: 'skyblue'
    }
};
tui.chart.registerTheme('newTheme', theme);
```

#### background 색상 설정하기
```plot.background```항목을 이용하면, plot 영역의 배경 색상을 설정할 수 있습니다.

##### 예제
```javascript
var theme = {
    plot: {
        background: '#efefef'
    }
};
tui.chart.registerTheme('newTheme', theme);
```

***

### Map 차트를 제외한 나머지 차트에서의 Series영역 테마 설정하기
series색상, series테두리 색상, 선택된 series색상, Map차트의 시작, 끝, 마우스오버 색상 등을 설정할 수 있습니다.

#### Series 색상 배열 설정하기
```series.colors```항목을 이용하면 series의 색상 배열을 설정할 수 있습니다.<br>
series의 색상은 Legend 종류별로 달리 표시해주어야 하기 때문에 색상 배열을 설정해야 합니다.<br>


##### 예제
```javascript
var theme = {
    series: {
        colors: ['red', 'orange', 'yellow', 'green', 'blue']
    }
};
tui.chart.registerTheme('newTheme', theme);
```

#### Series 테두리 색 설정하기
```series.borderColor```항목을 설정하면, series의 테두리색을 지정할 수 있습니다.<br>
해당 설정은 Bar, Column, Line, Area 차트에서만 유효합니다.

##### 예제

```javascript
var theme = {
    series: {
        borderColor: 'brown'
    }
};
tui.chart.registerTheme('newTheme', theme);
```

#### 선택된 Series 색상 변경하기
```series.selectionColor```항목을 설정하면, 선택된 series 색상을 지정할 수 있습니다.<br>
해당 테마는 ```series.hasSelection```옵션이 활성화 되어 있을 경우에만 표현됩니다.<br>

##### 예제

```javascript
var theme = {
    series: {
        borderColor: 'brown'
    }
};
tui.chart.registerTheme('newTheme', theme);
```

***

### Map 차트의 Sereis영역 테마 설정하기
Map 차트의 series 테마는 다른 차트와는 달리 설정됩니다.

#### Series의 시작과 종료 색상을 설정합니다.
```series.startColor```항목을 설정하면, 시작 색상을 지정할 수 있고,<br>
```series.endColor```항목을 설정하면, 시작 색상을 지정할 수 있습니다.

##### 예제

```javascript
var theme = {
    series: {
        startColor: '#efefef',
        endColor: 'blue'
    }
};
tui.chart.registerTheme('newTheme', theme);
```

#### Series의 마우스오버 색상을 설정합니다.
```series.overColor```항목을 설정하면, 마우스 오버 색상을 지정할 수 있습니다.

##### 예제

```javascript
var theme = {
    series: {
        overColor: 'lightgreen'
    }
};
tui.chart.registerTheme('newTheme', theme);
```

***

### Legend 영역 테마 설정하기
Legend 영역의 테마를 설정할 수 있습니다.

#### Legend 영역 label 테마 설정하기
Legend 영역 label의 테마를 설정할 수 있습니다.<br>
Legend 영역 label의 폰트 크기, 폰트 종류, 폰트 색상 등을 설정할 수 있습니다.

##### 예제
```javascript
var theme = {
 legend: {
     label: {
         fontSize: 14,
         fontFamily: 'Verdana',
         color: 'blue'
     }
 }
};
tui.chart.registerTheme('newTheme', theme);
 ```

