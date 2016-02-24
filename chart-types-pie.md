## Pie chart
* This section describes how to create pie chart with options.
* You can refer to the [Getting start](getting-start) for base installation of Toast UI Chart.

***

### Data type
The data type of the pie chart is simpler than the [basic data type](chart-types-bar,column#data-type).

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

### Creating a basic chart

##### Example

```javascript
var data = {
    categories: ['Browser'],
    series: [
        {
            name: 'Chrome',
            data: 46.02
        },
        //...
    ]
};
tui.chart.pieChart(container, data);
```
![Pie Chart](https://cloud.githubusercontent.com/assets/2888775/13131333/2390345e-d62e-11e5-892b-03fb7a8cf5f2.png)

* _[Pie Chart Sample](https://nhnent.github.io/tui.chart/latest/tutorial-sample05-01-pie-chart.html)_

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
tui.chart.pieChart(container, data, options);
```
![Center Legend Pie Chart](https://cloud.githubusercontent.com/assets/2888775/13131315/03314216-d62e-11e5-90f2-4e37ac2ec11c.png)

* _[Center Legend Pie Chart Sample](https://nhnent.github.io/tui.chart/latest/tutorial-sample05-02-legend-type-center-show-label-pie-chart.html)_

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
tui.chart.pieChart(container, data, options);
```
![Outer Legend Pie Chart](https://cloud.githubusercontent.com/assets/2888775/13131343/387cb7f2-d62e-11e5-8791-a71ab0bed651.png)

* _[Outer Legend Pie Chart Sample](https://nhnent.github.io/tui.chart/latest/tutorial-sample05-03-legend-type-outer-show-label-pie-chart.html)_
