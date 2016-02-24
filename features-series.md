## Series Feature
* This section introduces about feature of series.

***

### Showing label on series area

Using ```series.showLabel``` option, you can show label in the series area.

##### Example

```javascript
//...
var options = {
      //...
    series: {
        showLabel: true
    }
};
tui.chart.barChart(container, data, options);
```

![Chart label](https://cloud.githubusercontent.com/assets/2888775/12045566/9480963e-aee9-11e5-9fa8-8ae565bd43a8.png)

* _[Chart Label Sample](https://nhnent.github.io/tui.chart/latest/tutorial-sample01-02-negative-bar-chart.html)_

***

### Changing width of series bar

Using ```series.barWidth``` option, you can resize width of the series bar.<br>
If the optional width wider than the width of a calculated, drawn by the calculated width.

##### Example

```javascript
//...
var options = {
    //...
    series: {
        barWidth: 20
    }
};
tui.chart.barChart(container, data, options);

```

***

### Showing dot on series area

Using ```series.hasDot``` option, you can show dot in the series area.<br>
These option is available in the line, area chart.


##### Example

```javascript
//...
var options = {
      //...
    series: {
        hasDot: true
    }
};
tui.chart.lineChart(container, data, options);
```

![Line Chart](https://cloud.githubusercontent.com/assets/2888775/12045582/bf4638e2-aee9-11e5-9e62-d5e66b842165.png)

* _[Line Chart Sample](https://nhnent.github.io/tui.chart/latest/tutorial-sample03-01-line-chart.html)_

***

### Showing selection of series

Using ```series.hasSelection``` option, you can show selection of series.<br>
The color of the selected series will be changed.

##### Example

```javascript
//...
var options = {
      //...
    series: {
        hasSelection: true
    }
};
tui.chart.pieChart(container, data, options);

```

***

### Getting selection information of series

If you attach ```selectSeries``` custom event, you can get series information when selected series.<br>
And attach ```uselectSeries``` custom event, you can get series information when deselected series.

##### Example

```javascript
var chart = tui.chart.barChart(data);

chart.on('selectSeries', function(info) {
  console.log(info); // {chartType: String, legend: String, legendIndex: Number, index: number}
});

chart.on('unselectSeries', function(info) {
  console.log(info); // {chartType: String, legend: String, legendIndex: Number, index: number}
});
```

***

### Show the label on a particular scale

If you are attaching the ```.showSeriesLabel``` custom event and using the ```.hideSeriesLabel``` mtehod, you can set showing label on particular magnification.


##### Example

```javascript
var chart = tui.chart.mapChart(container, data, options);

chart.on('zoom', function(magnification) {
    if (manification > 2) { //배율이 2 이상이면
        chart.showSeriesLabel(); // label 보이기
    } else {
        chart.hideSeriesLabel(); // label 감추기
    }
});
```
