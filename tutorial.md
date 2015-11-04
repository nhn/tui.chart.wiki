## Download

To use the Toast UI Chart you will need to download the chart source and associated libraries.
This application is dependent on tui.code-snippet, tui.component-effects and Raphael.js.

There are two ways to download.

#### Bower install
Using the Bower, you can download them easily. The downloaded file will be saved in ```bower_components``` directory.
If you want to know more about the Bower, please refer to the http://bower.io/.
```
bower install tui-chart
```

#### Downloading from Git repasitory
If you are unfamiliar to use "Bower", you can download to source from git repository.

https://github.com/nhnent/tui.chart/archive/master.zip

## Installation
Now, let's include the downloaded files.

### Include JS
You can use following sample, whether used to bower
```html
<!-- include libraries -->
<script src="bower_components/tui-code-snippet/code-snippet.min.js"></script>
<script src="bower_components/tui-component-effects/effects.min.js"></script>
<script src="bower_components/raphael/raphael-min.js"></script>
<!-- include chart.min.js -->
<script src="bower_components/tui-chart/dist/chart.min.js"></script>
```

or downloaded from git.
```html
<!-- include libraries -->
<script src="tui.chart-master/samples/lib/code-snippet.min.js"></script>
<script src="tui.chart-master/samples/lib/effects.min.js"></script>
<script src="tui.chart-master/samples/raphael-min.js"></script>
<!-- include chart.min.js -->
<script src="tui.chart-master/samples/dist/chart.min.js"></script>
```
### Include CSS
You can use following sample, whether used to bower
```html
<!-- include application-chart.min.css -->
<link rel="stylesheet" type="text/css" href="bower_components/tui-chart/dist/chart.min.css" />
```
or downloaded from git.
```html
<!-- include application-chart.min.css -->
<link rel="stylesheet" type="text/css" href="tui.chart-master/samples/dist/chart.min.css" />
```

## Creating Chart

If you complete the installation, now you can create a chart.

인스톨까지 완료되었으면, 다음 코드와 같이 차트를 생성할 수 있다.
다음은 바차트의 생성 예제인다.(옵션에 대해서는 아래의 옵션메뉴를 참고하길 바란다.)
```javascript
var container = document.getElementById('container-id'),
    data = {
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
    },
    options: {
        chart: {
            width: 500,
            height: 400,
            title: 'Chart Title'
        }
        yAxis: {
            title: 'Y Axis Title'
        },
        xAxis: {
            title: 'X Axis Title'
        }
    }

tui.chart.barChart(container, data, options);
```

옵션 없이도 차트를 생성할 수 있다.
```javascript
var container = document.getElementById('container-id'),
    data = ...;
tui.chart.barChart(container, data);
```

## Chart Data
차트는 크게 기본형 데이터, 콤보차트형 데이터, 파이차트형 데이터로 구분된다.

### Basic Type Data
Basic data type is used in bar chart, column chart, line chart and area chart.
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
### Combo Chart Type Data
Combo Chart data is more complicated.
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
### Pie Chart Type Data
Pie Chart data is more simple.
```javascript
var data = {
    series: [
        {
            name: 'Legend1',
            data: 20
        },
        {
            name: 'Legend2',
            data: 50
        },
        {
            name: 'Legend3',
            data: 60
        },
        {
            name: 'Legend4',
            data: 80
        },
        {
            name: 'Legend5',
            data: 10
        },
        {
            name: 'Legend6',
            data: 30
        }
    ]
};
```
## Options

## Themes
