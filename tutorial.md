## Bower Install

This application is dependent on tui.code-snippet, tui.component-effects and Raphael.js.
Using the Bower, you can download them easily.
The downloaded file will be saved in ```bower_components``` directory.
If you want to know more about the Bower, please refer to the http://bower.io/.

```
bower install tui-chart
```
## Creating a Chart
You can easily create a chart using the following sample.
Include the following code in your HTML <HTML> tag.
```html
<!-- include application-chart.min.css -->
<link rel="stylesheet" type="text/css" href="bower_components/tui-chart/dist/chart.min.css" />
...
<!-- add div into body -->
<div id="container-id"></div>
...
<!-- include libraries -->
<script src="bower_components/tui-code-snippet/code-snippet.min.js"></script>
<script src="bower_components/tui-component-effects/effects.min.js"></script>
<script src="bower_components/raphael/raphael-min.js"></script>
<!-- include application-chart.min.js -->
<script src="bower_components/tui-chart/dist/chart.min.js"></script>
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
</script>
```

### Basic data type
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

### Creating charts using the basic data type
You can create a chart without options .
``` javascript
var container = document.getElementById('container-id'),
    data = {
        // basic data ...
    };

// Bar chart
tui.chart.barChart(container, data);

// Column chart
tui.chart.columnChart(container, data);

// Line chart
tui.chart.lineChart(container, data);

// Area chart
tui.chart.areaChart(container, data);
```

### Creating a Combo Chart
Combo Chart data is more complicated.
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

tui.chart.comboChart(container, data);
```

### Creating a Pie Chart
Pie Chart data is more simple.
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

tui.chart.pieChart(container, data);
```

## Chart Options
Additional information in the chart can be set as options.

### Basic Options
Here is the full options that you can use.
```javascript

var options = {
    chart: {
        width: 500, // chart width
        height: 400, // chart height
        title: 'Chart title', // chart title
        format: '1,000' // format type of value
    },
    yAxis: {
        title: 'Y Axis' // y axis title
        min: 0, // minimum value of y data axis
        max: 90, // maximum value of y data axis
        labelInterval: 2 // label interval option
    },
    hAxis: {
        title: 'X Axis' // horizontal axis title
        min: 0, // minimum value of x data axis
        max: 90 // maximum value of x data axis
    },
    series: {
        hasDot: true, // whether line chart has dot or not
        stacked: 'normal', // normal or percent
        showLabel: true, // whether show label or not on series
        legendType: 'center' // This option is available only for pie charts. (center or outer)
    },
    tooltip: {
        suffix: 'pt' // suffix of tooltip value
        template: '<div>{{category}}:{{legend}}:{{value}}:{{suffix}}</div>', // tooltip template
        position: 'left top', // base position of tooltip (ex: left|center|right top|middle|bottom)
        addPosition: {
            left: 10,
            top: 10
        },
        grouped: true // whether group tooltip or not
    },
    theme: 'themeName' // theme name
};
```

### Combo Chart Options
You can set the option of each sub chart.
```javascript
var options = {
    yAxis: [
        {
            title: 'Y Axis' // y axis title
            min: 0, // minimum value of y axis
            max: 90, // maximum value of y axis,
            chartType: 'line' // mapping chart type
        },
        {
            title: 'YR Axis' // yr axis title
            min: 0, // minimum value of yr axis
            max: 90 // maximum value of yr axis
        },
    ],
    series: {
        column: {
            stacked: 'normal'
        },
        line: {
            hasDot: true
        }
    },
    tooltip: {
        column: {
            suffix: 'px'
        },
        line: {
            suffix: '%'
        },
        grouped: true
    }
};
```

### Format Option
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


## Design Theme
You can apply design to a chart by using themes.
### Register Theme
The code to register the theme.
```javascript
var theme = {
    chart: {
        background: '#ffffff',
        fontFamily: 'Verdana'
    },
    //...
};
tui.chart.registerTheme('themeName', theme);
```
### Using themes
If you want to use themes, you need to add the 'theme' option.
```javascript
//...
var options = {
    theme: 'themeName'
};
tui.chart.lineChart(container, data, options);
```
### Full Theme
Here is the full theme that you can use.
```javascript
var theme = {
    chart: {
        background: '#ffffff', // background of chart
        fontFamily: 'Verdana' // font family of chart
    },
    title: {
        fontSize: 16, // font size of chart title
        fontFamily: 'Arial', // font family of chart title
        color: 'blue', // font color of chart title
        background: 'ivory' // background of chart title area
    },
    yAxis: {
        tickColor: '#ccbd9a', // tick color of y axis
        title: {
            fontSize: 12, // font size of y axis title
            fontFamily: 'courier new', // font family of y axis title
            color: '#333333' // font color of y axis title
        },
        label: {
            fontSize: 11, // font size of y axis label
            fontFamily: 'Aria', // font family of y axis label
            color: '#6f491d' // font color of y axis label
        }
    },
    xAxis: {
        tickColor: '#ccbd9a', // tick color of x axis
        title: {
            fontSize: 12, // font size of x axis title
            fontFamily: 'courier new', // font family of x axis title
            color: '#6f491d' // font color of x axis title
        },
        label: {
            fontSize: 11, // font size of x axis label
            fontFamily: 'Aria', // font family of x axis label
            color: '#6f491d' // font color of x axis label
        }
    },
    plot: {
        lineColor: '#e5dbc4', // color of plot line
        background: '#f6f1e5' // background color of plot area
    },
    series: {
        colors: ['#40abb4', '#e78a31', '#c1c452', '#795224', '#f5f5f5'], // colors of series
        borderColor: '#8e6535' // color of series border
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
In this combo chart, you can set themes for each chart.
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