## Pie & Donut Combo chart
* This section describes how to create pie & donut combo chart with options.
* You can refer to the [Getting started](getting-started) for base installation of Toast UI Chart.

***

### Data type

The data type of the pie & donut combo chart is one level deeper than the depth of [data type of pie chart](chart-types-pie#data-type).<br>
Features of this data type, you will need to enter the data for each chart type.

```javascript
var rawData = {
    categories: ['cate1', 'cate2', 'cate3'],
    series: {
        pie: [
            {
                name: 'Legend1',
                data: 20
            },
            {
                name: 'Legend2',
                data: 40
            },
            {
                name: 'Legend3',
                data: 60
            },
            {
                name: 'Legend4',
                data: 80
            }
        ],
        donut: [
            {
                name: 'Legend5',
                data: 10
            },
            {
                name: 'Legend6',
                data: 80
            },
            {
                name: 'Legend7',
                data: 30
            },
            {
                name: 'Legend8',
                data: 50
            }
        ]
    }
};
```

***

### Creating a basic chart

##### Example

```javascript
var rawData = {
    //...
    series: {
        pie: [
            {
                name: 'Chrome',
                data: 40
            },
            //...
        ],
        donut: [
            {
                name: 'Chrome 1',
                data: 30
            },
            {
                name: 'Chrome 2',
                data: 10
            },
            //...
        ]
    }
};
tui.chart.comboChart(container, rawData);
```
![Pie & Donut Combo Chart](https://cloud.githubusercontent.com/assets/2888775/15540328/a7c51ac0-22c1-11e6-8727-224089a3f762.png)

* _[Sample](https://nhnent.github.io/tui.chart/latest/tutorial-sample09-02-pie-donut-combo-chart.html)_
