## Pie chart
* This section describes how to create pie chart with options.
* You can refer to the [Getting started](getting-started) for base installation of Toast UI Chart.

***

### Data type
The data type of the pie chart is simpler than the [basic data type](chart-types-bar,column#data-type).

```javascript
var rawData = {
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

### Creating a basic chart

##### Example

```javascript
var rawData = {
    categories: ['Browser'],
    series: [
        {
            name: 'Chrome',
            data: 46.02
        },
        //...
    ]
};
tui.chart.pieChart(container, rawData);
```
![Pie Chart](https://cloud.githubusercontent.com/assets/2888775/13131333/2390345e-d62e-11e5-892b-03fb7a8cf5f2.png)

* _[Sample](https://nhnent.github.io/tui.chart/latest/tutorial-sample07-01-pie-chart.html)_

***

### Displaying a legend label to each center of a piece in the pie graph

If you set 'center' to series.align option, you can display a legend label to each center of a piece of the pie graph.

##### Example

```javascript
//...
var options = {
    legend: {
        align: 'center'
    }
};
tui.chart.pieChart(container, rawData, options);
```
![Center Legend Pie Chart](https://cloud.githubusercontent.com/assets/2888775/13131315/03314216-d62e-11e5-90f2-4e37ac2ec11c.png)

* _[Sample](https://nhnent.github.io/tui.chart/latest/tutorial-sample07-02-legend-type-center-show-label-pie-chart.html)_

***

### Displaying a legend label to outer of pie graph
If you set 'outer' to ```series.align``` option, you can display a legend label to outer of pie graph.

##### Example

```javascript
//...
var options = {
    legend: {
        align: 'outer'
    }
};
tui.chart.pieChart(container, rawData, options);
```
![Outer Legend Pie Chart](https://cloud.githubusercontent.com/assets/2888775/13131343/387cb7f2-d62e-11e5-8791-a71ab0bed651.png)

* _[Sample](https://nhnent.github.io/tui.chart/latest/tutorial-sample07-03-legend-type-outer-show-label-pie-chart.html)_

***

### Changing size of radius

If you using radiusRatio option, you can change size of radius for pie graph.<br>
Value of radiusRatio option is ratio about max radius.<br>
This option available donut chart.

##### Example

```javascript
//...
var options = {
    series: {
        radiusRatio: 0.5
    }
};
tui.chart.pieChart(container, rawData, options);
```

![radiusRatio option](https://cloud.githubusercontent.com/assets/2888775/15539764/4246cb46-22bf-11e6-8c25-1ed9bff44bca.png)
