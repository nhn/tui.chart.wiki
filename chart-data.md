### 차트 데이터 입력방식 1
```javascript
// 일반차트
var data1  = {
    categories: ['cate1', 'cate2', 'cate3'],
    series: [{
        name: 'John',
        data: [5, 3, 4, 7, 2]
    }, {
        name: 'Jane',
        data: [2, 2, 3, 2, 1]
    }, {
        name: 'Joe',
        data: [3, 4, 4, 2, 5]
    }]
};

// 콤보차트
var comboData1  = {
    categories: ['cate1', 'cate2', 'cate3'],
    series: {
        column: [{
            name: 'John',
            data: [5, 3, 4, 7, 2]
        }, {
            name: 'Jane',
            data: [2, 2, 3, 2, 1]
        }, {
            name: 'Joe',
            data: [3, 4, 4, 2, 5]
        }],
        line: [{
            name: 'John',
            data: [5, 3, 4, 7, 2]
        }, {
            name: 'Jane',
            data: [2, 2, 3, 2, 1]
        }, {
            name: 'Joe',
            data: [3, 4, 4, 2, 5]
        }]
    }
};
```

### 차트 데이터 입력방식 2
```javascript
// 일반차트
var data  = {
    categories: ['cate1', 'cate2', 'cate3'],
    series: [
        ['John', 5, 3, 4, 7, 2],
        ['Jane' ,2, 2, 3, 2, 1],
        ['Joe', 3, 4, 4, 2, 5]
    ]
};

// 콤보차트
var comboData  = {
    categories: ['cate1', 'cate2', 'cate3'],
    series: {
        column: [
            ['John', 5, 3, 4, 7, 2],
            ['Jane' ,2, 2, 3, 2, 1],
            ['Joe', 3, 4, 4, 2, 5]
        ],
        line: [
            ['John', 5, 3, 4, 7, 2],
            ['Jane' ,2, 2, 3, 2, 1],
            ['Joe', 3, 4, 4, 2, 5]
        ]
    }
};
```