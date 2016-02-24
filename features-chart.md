## Chart Feature
* This section introduces about common feature of the chart.

***

### Setting dimension of the chart
Using ```chart.width```, ```chart.height``` options, you can setting dimension of the chart.

##### Example

``` javascript
var options = {
  chart: {
    width: 500,
    height: 400
  }
};
```

***

### Setting title of the chart
Using ```chart.title``` option, you can set the title of the chart.<br>
The title of the chart is placed at a top of the chart.

##### Example

``` javascript
var options = {
  chart: {
    title: 'Chart Title'
  }
};
```

***

### formatting values

Using ```chart.format``` option, you can format about inserted values.<br>
Kind of format are '1,000', '0011', '0.000'.

##### Example

```javascript
var options = {
  chart: {
    format: '1,000' // '0011', '0.000'
  }
};
```

***

### Resizing chart

Using ```.resize``` method, you can resize chart.

##### Example

```javascript
//...
var chart = tui.chart.barChart(data);

chart.resize({
    width: 700,
    height: 800
});
```
