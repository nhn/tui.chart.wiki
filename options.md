## 옵션 정리

```javascript
var options = {
  title: 'Population of Largest U.S. Cities', // 차트 타이틀
  chartArea: {width: '50%'}, // 전체 크기 중 차트가 차지하는 크기 (나머지는 legend와 hAxis가 차지함)
  isStacked: true, // stack 형태로 그래프를 표현할 것인가
  colors: ['#b0120a', '#ffab91'], //시리즈, 범례 커스텀 색상 배열
  hAxis: {
    title: 'Total Population'
  },
  vAxis: {
    title: 'City',
    minValue: 0 // min value 임의 설정
    format: '0.00' // label format
  },
  bars: 'vertical' // 바차트 타입 horizontal, vertical
};
```