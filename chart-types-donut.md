## Donut chart
* This section describes how to create donut chart with options.
* You can refer to the [Getting started](getting-started) for base installation of Toast UI Chart.

***

### Data type
The data type of the donut chart is simpler than the [basic data type](chart-types-bar,column#data-type).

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
tui.chart.donutChart(container, rawData);
```
![Donut Chart](https://cloud.githubusercontent.com/assets/2888775/15539508/e81745fc-22bd-11e6-9631-21e7a834ecb4.png)

* _[Sample](https://nhnent.github.io/tui.chart/latest/tutorial-sample07-01-pie-chart.html)_

***

### Changing size of hole

If you using holeRatio option, you can change size of hole for donut graph.<br>
Value of holeRatio option is ratio about diameter of graph.<br>
Default ratio of holeRatio is 0.7 and max ratio of holeRatio is 0.9.

##### Example

```javascript
//...
var options = {
    series: {
        holeRatio: 0.5
    }
};
tui.chart.donutChart(container, rawData, options);
```

![holeRatio option](https://cloud.githubusercontent.com/assets/2888775/15539894/0c97659a-22c0-11e6-8a49-6be07e4ad0e3.png)

***

### Semi circle donut chart

If you using startAngle and endAngle options, you can make semi circle chart.
These options available pie chart.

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
var options = {
    series: {
        startAngle: -90,
        endAngle: 90
    }
}
tui.chart.donutChart(container, rawData, options);
```

![Semi Circle Donut Chart](https://cloud.githubusercontent.com/assets/2888775/15539472/b105dd62-22bd-11e6-8598-97d446035f60.png)

* _[Sample](https://nhnent.github.io/tui.chart/latest/tutorial-sample08-02-semi-circle-donut-chart.html)_
