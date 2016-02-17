## Line, Area chart tutorial
* Line Chart
  * Line Chart는 사용자의 입력값을 선으로 표현해주는 Chart입니다.
* Area Chart
  * Area Chart는 Line Chart기반에 ...
* Chart의 기본 설치와 생성은 [Getting start](getting-start)를 참고하시기 바랍니다.

***

### Data type
Line, Area Chart는 기본 Data Type을 사용합니다.

```javascript
var data = {
    categories: ['cate1', 'cate2', 'cate3'],
    series: [
        {
            name: 'Legend1',
            data: [20, 30, 50]
        },
        {
            name: 'Legend2',
            data: [40, 40, 60]
        },
        {
            name: 'Legend3',
            data: [60, 50, 10]
        },
        {
            name: 'Legend4',
            data: [80, 10, 70]
        }
    ]
};
```