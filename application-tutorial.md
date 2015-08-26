## Bower Install
http://bower.io/
```
bower install ne-codesnippet
bower install raphael
bower install ne-application-chart
```
## Create Chart
### Bar Chart
```html
<!-- ... -->
<link rel="stylesheet" type="text/css" href="bower_components/ne-application-chart/dist/application-chart.min.css" />
<!-- ... -->
<script src="bower_components/ne-code-snippet/code-snippet.min.js"></script>
<script src="bower_components/raphael/raphael-min.js"></script>
<script src="bower_components/ne-application-chart/dist/application-chart.min.js"></script>
<script>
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
    };

ne.application.chart.barChart(container, data);
</script>
```

### Column Chart
```javascript
var container = document.getElementById('container-id'),
    data = [
        //...
    ];

ne.application.chart.columnChart(container, data);
```

### Line Chart
```javascript
var container = document.getElementById('container-id'),
    data = [
        //...
    ];

ne.application.chart.lineChart(container, data);
```

### Combo Chart
```javascript
var container = document.getElementById('container-id'),
    data = {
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

ne.application.chart.comboChart(container, data);
```

### Pie Chart
```javascript
var container = document.getElementById('container-id'),
    data = {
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

ne.application.chart.pieChart(container, data);
```
## Design Theme
### Register Theme
```javascript
var theme = {
    chart: {
        background: '#ffffff',
        fontFamily: 'Verdana'
    },
    //...
};
chart.registerTheme('themeName', theme);
```
### Use Theme
```javascript
//...
var options = {
    theme: 'themeName'
};
chart.lineChart(container, data, options);
```
### Full Theme
```javascript
var theme = {
    chart: {
        background: '#ffffff', // chart background
        fontFamily: 'Verdana' // chart font family
    },
    title: {
        fontSize: 16, // font size of chart title
        fontFamily: 'Arial', // font family of chart title
        color: 'blue', // font color of chart title
        background: 'ivory' // background of chart title area
    },
    vAxis: {
        tickColor: '#ccbd9a', // tick color of vertical axis
        title: {
            fontSize: 12, // font size of vertical axis
            fontFamily: 'courier new', // font family of vertical axis
            color: '#333333' // font color of vertical axis
        },
        label: {
            fontSize: 11, // font size of vertical label
            fontFamily: 'Aria', // font family of vertical label
            color: '#6f491d' // font color of vertical label
        }
    },
    hAxis: {
        tickColor: '#ccbd9a', // tick color of horizontal axis
        title: {
            fontSize: 12, // font size of horizontal axis
            fontFamily: 'courier new', // font family of horizontal axis
            color: '#6f491d' // font color of horizontal axis
        },
        label: {
            fontSize: 11, // font size of horizontal label
            fontFamily: 'Aria', // font family of horizontal label
            color: '#6f491d' // font color of horizontal label
        }
    },
    plot: {
        lineColor: '#e5dbc4', // plot line color
        background: '#f6f1e5' // plot background color
    },
    series: {
        colors: ['#40abb4', '#e78a31', '#c1c452', '#795224', '#f5f5f5'], // series colors
        borderColor: '#8e6535' // series border color
    },
    legend: {
        label: {
            fontSize: 12, // font size of legend label
            fontFamily: 'courier new', // font family of legend label
            color: '#6f491d' // font color of legend label
        }
    }
};
```

### Combo Chart Theme
```javascript
var theme = {
    //...
    "yAxis": {
        "column": {
            "tickColor": "#ccbd9a",
            "title": {
                "color": "#333333"
            },
            "label": {
                "color": "#6f491d"
            }
        },
        "line": {
        //...
        }
    },
    //...
    "series": {
            "column": {
                "colors": ["#40abb4", "#e78a31", "#c1c452", "#795224", "#f5f5f5"],
                "borderColor": "#8e6535"
            },
            "line": {
                //...
            },
    },
    //...
};
```

## Options
```javascript

var options = {
    chart: {
        width: 500, // chart width
        height: 400, // chart height
        title: 'Chart title', // chart title
        format: '1,000' // value format type
    },
    vAxis: {
        title: 'Vertical Axis' // vertical axis title
        min: 0 // minimal value of data axis
    },
    hAxis: {
        title: 'Horizontal Axis' // horizontal axis title
    },
    series: {
        hasDot: true // whether line chart has dot or not
    },
    tooltip: {
        suffix: 'pt' // tooltip content suffix
        template: '<div>{{label}}:{{legendLabel}}:{{value}}:{{suffix}}</div>' // template
    },
    theme: 'themeName' // theme name
};
```

### format option
```javascript
// Decimal format
var value = 1.1122;
options.chart.format = '0.00'; // 1.11

// Comma format
value = 1000000;
options.chart.format = '1,000'; // 1,000,000

// Zero fill format
value = 12;
options.chart.format = '0001'; // 0012
```