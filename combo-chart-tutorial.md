## Combo Chart Tutorial
* Combo Chart는 Column chart와 Line chart를 결합하여 보여주는 차트입니다.
* Chart의 기본 설치와 생성은 [Getting start](getting-start)를 참고하시기 바랍니다.

***

### Data Type
Combo Chart의 data type은 기본 data type보다 조금더 복잡합니다.<br>
categories는 기본 data type과 동일하지만 series는 data그룹을 chart타입 별로 입력하게 되어있습니다.

```javascript
var data = {
    categories: ['cate1', 'cate2', 'cate3'],
    series: {
        column: [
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
        ],
        line: [
            {
                name: 'Legend2_1',
                data: [1, 2, 3]
            }
        ]
    }
};
```

***

### 기본 Combo chart 생성하기
```javascript
var data = {
    categories: ['cate1', 'cate2', 'cate3'],
    series: {
        column: [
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
        ],
        line: [
            {
                name: 'Legend2_1',
                data: [1, 2, 3]
            }
        ]
    }
};
//...
tui.chart.comboChart();
```