## Line chart and area chart
* This section describes how to create line chart and area chart with options.
* You can refer to the [Getting start](getting-start) for base installation of Toast UI Chart.

***

### Data type
Line chart and area chart use the default data type.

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

***

### Creating a basic chart

##### Example

```javascript
// line chart
tui.chart.lineChart(container, data);

// area chart
tui.chart.areaChart(container, data);
```

***

### Creating a spline chart

You can create a spline chart by setting the ```series.spline``` option.

##### Example

```javascript
//...
var options = {
      //...
    series: {
        spline: true
    }
};
tui.chart.lineChart(container, data, options);
```
![Spline Line Chart](https://cloud.githubusercontent.com/assets/2888775/13161387/aed38e1e-d6e0-11e5-84f4-fbead6c6445b.png)

* _[Spline Line Chart Sample](https://nhnent.github.io/tui.chart/latest/tutorial-sample03-02-spline-line-chart.html)_

***

### Creating a stacked area chart

You can create a stacked chart by setting the ```series.stacked``` option.<br>
The stacked chart has two types, 'normal' and 'percent'.<br>
'normal' stack data up as a form of absolute values,<br>
while 'percent' as ratio over the sum in the same category.<br>

##### Example

```javascript
//...
var options = {
      //...
    series: {
        stacked: 'normal'
    }
};
tui.chart.areaChart(container, data, options);
```
![Stacked Area Chart](https://cloud.githubusercontent.com/assets/2888775/13161453/1d87cb5e-d6e1-11e5-82cc-7f1ba612a7a7.png)

* _[Stacked Area Chart Sample](https://nhnent.github.io/tui.chart/latest/tutorial-sample06-01-area-chart.html)_

***
