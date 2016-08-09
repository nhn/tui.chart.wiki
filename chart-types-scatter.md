## Scatter chart
* This section describes how to create scatter chart with options.
* You can refer to the [Getting started](getting-started) for base installation of Toast UI Chart.

***

### Data type
Scatter chart use the coordinate data type.

#### Coordinate data type
Coordinate data type for scatter chart has only ```x``` and ```y``` values.

```javascript
var rawData = {
    series: [
        {
            name: 'Legend1',
            data: [{
                x: 10,
                y: 30
            }, {
                x: 20,
                y: 20
            }]
        },
        {
            name: 'Legend2',
            data: [{
                x: 5,
                y: 60
            }, {
                x: 50,
                y: 10
            }]
        }
    ]
};
```


***

### Creating a basic chart
A scatter chart is a type of chart that displays values for typically two variables for a set of data.

##### Example

```javascript
tui.chart.scatterChart(container, rawData);
```

![Scatter chart](https://cloud.githubusercontent.com/assets/2888775/15538905/123328d2-22ba-11e6-842f-4daa362bf4ac.png)

* _[Sample](https://nhnent.github.io/tui.chart/latest/tutorial-sample06-01-scatter-chart.html)_
