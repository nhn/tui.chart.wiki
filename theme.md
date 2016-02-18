## Theme
Theme을 이용하여 차트의 디자인 요소를 변경할 수 있습니다.<br>
모든 테마는 기본테마를 기반으로 설정됩니다.<br>
테마의 일부분만 변경하게 되면 기본테마가 설정된 상태에서 일부분만 변경되게 됩니다.

### Chart 기본 테마 설정하기
차트의 테마를 설정할 수 있습니다.<br>
기본 테마의 fontFamily는 하위 테마에서 설정하지 않을 경우에 기본으로 설정하는 역할을 합니다.

##### 사용 예제

```javascript
var theme = {
    chart: {
        fontFamily: 'Verdana',
        background: 'yellow'
    }
};
tui.chart.registerTheme('newTheme', theme);
```

### Chart 제목 영역 테마 설정하기
제목 영역의 테마를 설정할 수 있습니다.<br>

##### 사용 예제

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

### 축 영역 테마 설정하기

#### 축 영역 제목 테마 설정하기
축 제목의 테마를 설정할 수 있습니다.<br>
yAxis도 설정은 동일합니다.

##### 사용 예제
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

#### 축 영역 축 label 테마 설정하기
축 label의 테마를 설정할 수 있습니다.

##### 사용 예제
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
축의 tick 색상을 지정할 수 있습니다.

##### 사용 예제
```javascript
var theme = {
    xAxis: {
        tickcolor: 'red'
    }
};
tui.chart.registerTheme('newTheme', theme);
```


### Series영역 테마 설정하기

#### Series 색상 변경하기
#### 선택된 Series 색상 변경하기
