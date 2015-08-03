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
<link rel="stylesheet" type="text/css" href="bower_components/ne-application-chart/dist/style.min.css" />
<!-- ... -->
<script src="bower_components/ne-code-snippet/code-snippet.min.js"></script>
<script src="bower_components/raphael/raphael-min.js"></script>
<script src="bower_components/ne-application-chart/dist/application-chart.min.js"></script>
<script>
var container = document.getElementById('container-id'),
    data = [
        ['Groups', 'Group1', 'Group2', 'Group3'],
        ['Legend1', 20, 30, 50],
        ['Legend2', 40, 40, 60],
        ['Legend3', 60, 50, 10],
        ['Legend4', 80, 10, 70]
    ];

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


## Design Theme
### Register Theme
```javascript
var theme = {
    vAxis: {
        tickColor: '#ccbd9a',
        title: {
            color: '#333333'
        },
        label: {
            color: '#6f491d'
        }
    },
    hAxis: {
        tickColor: '#ccbd9a',
        title: {
            color: '#333333'
        },
        label: {
            color: '#6f491d'
        }
    },
    plot: {
        lineColor: '#e5dbc4',
        background: '#f6f1e5'
    },
    series: {
        colors: ['#40abb4', '#e78a31', '#c1c452', '#795224', '#f5f5f5'],
        borderColor: '#8e6535'
    },
    legend: {
        label: {
            color: '#6f491d'
        }
    }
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
        min: 0 // minimal data axis value
    },
    hAxis: {
        title: 'Horizontal Axis' // horizontal axis title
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