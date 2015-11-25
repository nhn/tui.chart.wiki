## Options

### Basic Option
The following is the basic option used in the chart.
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
        labelInterval: 2 // this option makes it possible to render the labels at specific intervals
    },
    hAxis: {
        title: 'X Axis' // horizontal axis title
        min: 0, // minimum value of x data axis
        max: 90 // maximum value of x data axis
    },
    series: {
        hasDot: true, // whether line chart has dot or not
        stacked: 'normal', // normal or percent
        showLabel: true, // whether show label or not on series,
        hasSelection: true, //
        barWidth: 20 //
    },
    tooltip: {
        suffix: 'pt' // suffix of tooltip value
        template: '<div>{{category}}:{{legend}}:{{value}}:{{suffix}}</div>', // tooltip template
        align: 'left top', // align option of tooltip (ex: left|center|right top|middle|bottom)
        position: {
            left: 10,
            top: 10
        },
        grouped: true // whether group tooltip or not
    },
    legend: {
        align: 'center', // This option is available only for pie charts. (center or outer),
        hidden: true // 
    }
    theme: 'themeName' // theme name
};
```

### Combo Chart Options
The combo chart, you can set options for each sub chart.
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

### Label(Series, Axis) Formatting Option
If you use this option , you can formatted into three types to label of series and axis, as in the following example.
```javascript
// Decimal formatting
var value = 1.1122;
options.chart.format = '0.00'; // 1.11

// Comma formatting
value = 1000000;
options.chart.format = '1,000'; // 1,000,000

// Zero fill formatting
value = 12;
options.chart.format = '0001'; // 0012
```