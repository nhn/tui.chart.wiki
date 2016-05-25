## Legend Feature
* This section introduces about feature of legend.

***

### Changing legend align

Using ```legend.align``` option, you can change align of legend.<br>
Kind of align options are 'top', 'bottom', 'left', 'right'.<br>
The [pie chart](create-pie-chart#displaying-a-legend-label-to-each-center-of-a-piece-of-the-pie-graph) can be used in addition to the type of option values ​​, such as the 'center', 'outer'.

##### Example

```javascript
//...
var options = {
    legend: {
        align: 'top'
    }
};
tui.chart.barChart(container, data, options);
```

***

### Hiding legend

Using ```legend.visible``` option, you can hide legend.

##### Example

```javascript
//...
var options = {
    legend: {
        visible: false
    }
};
tui.chart.barChart(container, data, options);
```

***

### Hiding checkbox of legend
Using ```legend.showCheckbox``` option, you can hide checkbox of legend.<br>
The default value for this option is ```true``` and will be hidden when you set up ```false```.

##### Example

```javascript
//...
var options = {
    legend: {
        showCheckbox: false
    }
};
tui.chart.barChart(container, data, options);
```

***

### Getting information of legend when selecting legend
If you attach ```selectLegend``` event handler, you can getting information of legend when selecting legend.

##### Example

```javascript
//...
var chart = tui.chart.barChart(data);

chart.on('selectLegend', function(info) {
  console.log(info);
});
```
