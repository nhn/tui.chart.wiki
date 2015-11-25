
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
        borderColor: '#8e6535', // color of series border,
        selectionColor: '#cccccc' // color of series selection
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
The combo chart, you can set themes for each sub chart.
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