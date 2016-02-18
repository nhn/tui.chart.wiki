## Chart Feature
* 차트의 기본적인 Fetature들을 소개합니다.

***

### 차트 너비 높이 설정하기
```chart.width```, ```chart.height``` 옵션을 사용하여 차트의 너비와 높이를 설정합니다.

##### 예제
``` javascript
var options = {
  series = {
    width: 500,
    height: 400
  }
};
```

***

### 차트 제목 설정하기
```chart.title``` 옵션을 통해 제목을 설정합니다.<br>
설정된 제목은 차트 상단에 위치하게 됩니다.

##### 예제
``` javascript
var options = {
  series = {
    title: 'Chart Title'
  }
};
```

***

### 입력값 formatting하여 보여주기
입력 값을 특정 포맷으로 포맷팅하여 보여주려면, ```chart.format``` 옵션을 사용하면 됩니다.<br>
현재 지원하는 포맷은 '1,000', '0011', '0.000'입니다.

##### 예제
``` javascript
var options = {
  series = {
    format: '1,000' // '0011', '0.000'
  }
};
```

***

### 차트 resize하기
로드된 차트를 resize하려면 ```.resize``` method를 사용하면 됩니다.

##### 예제

```javascript
var data = {...},
    chart = tui.chart.barChart(data);

chart.resize({
    width: 700,
    height: 800
});
```
