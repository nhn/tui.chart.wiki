## User Event ??

### selectLegend
```javascript
var chart = tui.chart.barChart(data);

chart.on('selectLegend', function(info) {
  console.log(info);
});
```

### selectSeries, unselectSereis
```javascript
var chart = tui.chart.barChart(data);

chart.on('selectSeries', function(info) {
  console.log(info);
});

chart.on('unselectSeries', function(info) {
  console.log(info);
});
```

### beforeShowTooltip, afterShowTooltip
```javascript
var chart = tui.chart.barChart(data);

chart.on('beforeShowTooltip', function(info) {
  console.log(info);
});

chart.on('afterShowTooltip', function(info) {
  console.log(info);
});
```

### zoom
```javascript
var chart = tui.chart.mapChart(data, options);

chart.on('zoom', function(magnification) {
  if (manification > 2) {
    chart.showSeriesLabel();
  } else {
    chart.hideSeriesLabel();
  }
});
```
