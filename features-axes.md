## Axes Feature
* This section introduces about feature of axes.

***

### Setting about each title of axes

Using title options(yAxis.title, xAxis.title), you can set about each title of axes.

### Example

``` javascript
//...
var options = {
    yAxis: {
        title: 'Y Axis Title'
    },
    xAxis: {
        title: 'X Axis Title'
    }
};
tui.chart.barChart(container, data, options);
```
***

### Setting min, max at axis of value type

X axis is value type at only bar chart, but Y axis is value type at column, line, area, combo chart.
 
#### Setting min, max at X axis

Using ```xAxis.min```, ```xAxis.max``` options, you can set about minimum or maximum value of X axis.
These options are available only in the bar chart.

##### Example

``` javascript
//...
var options = {
    xAxis: {
        min: 0,
        max: 1000
    }
};
tui.chart.barChart(container, data, options);
```

#### Setting min, max at Y axis

Using ```yAxis.min```, ```yAxis.max``` options, you can set about minimum or maximum value of Y axis.
These options are available in the column , line, area , combo chart.

##### Example

``` javascript
//...
var options = {
    yAxis: {
        min: 0,
        max: 1000
    }
};
tui.chart.columnChart(container, data, options);
```

***

### How to display the axis label sparsely in the X axis?

Using ```xAxis.labelInterval``` option, you can display the axis label sparsely.<br>
This option is available in the column , line, area , combo chart.

##### Example

``` javascript
//...
var options = {
    xAxis: {
        labelInterval: 2
    }
};
tui.chart.columnChart(container, data, options);
```

***

### How to not rotated label of x axis?

Label of x axis is rotated, when a width for label is wider than the width of the rendering area.<br>
If you do not want rotating label of x axis, you can use ```xAxis.rotateLabel``` option.

##### Example

``` javascript
//...
var options = {
    xAxis: {
        rotateLabel: false
    }
};
tui.chart.columnChart(container, data, options);
```

![rotateLabel option](https://cloud.githubusercontent.com/assets/2888775/15560313/649adae6-2325-11e6-89d9-fcae657277b2.png)

***

### How to not rotated title of y axis?

Title of y axis is rotated, when rendering.<br>
If you do not want rotating title of y axis, you can use ```yAxis.rotateTitle``` option.

##### Example

``` javascript
//...
var options = {
    yAxis: {
        rotateTitle: false
    }
};
tui.chart.columnChart(container, data, options);
```

![rotateTitle option](https://cloud.githubusercontent.com/assets/2888775/15560163/ea8343d4-2323-11e6-9f30-1611bd50686a.png)
