## 옵션 정리

```javascript
var options = {
  title: 'Population of Largest U.S. Cities', // 차트 타이틀
  titleOptions: {
    fontSize: 24, // 타이틀 폰트 크기
    color: 'red', // 타이틀 폰트 색상
    background: 'white' // 타이틀 배경 색상
  },
  colors: ['#b0120a', '#ffab91'], //시리즈, 범례 커스텀 색상 배열
  background: '#efefef' // 차트 전체 배경 색상
  vAxis: {
    title: 'Total Population' // 가로 축 타이틀
    titleOptions: {
      fontSize: 12, // 세로 축 폰트 사이즈
      color: 'blue', // 세로 축 폰트 색상
    }
  },
  hAxis: {
    title: 'City',
    minValue: 0 // min value 임의 설정
    format: '0.00' // label format
  },
  plot: {
    background: 'skyblue', // plot 영역 배경색
    lineColor: 'gold' // plot line 색상
  },
  barType: 'bar' // 바차트 타입 bar(horizontal), column(vertical) (기본은 bar)
};
```