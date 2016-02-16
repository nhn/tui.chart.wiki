## Public Methods

### .resize
```javascript
var data = {...},
    chart = tui.chart.barChart(data);

chart.resize({
  width: 700,
  height: 800
});
```

### .setTooltipAlign, .resetTooltipAlign
```javascript
var data = {...},
    options = {
      //...
      tooltip: {
        align: 'left top'
      }
    },
    chart = tui.chart.barChart(data, options);

// Set tooltip align.
chart.setTooltipAlign('center middle');

// Reset tooltip align.
chart.resetTooltipAlign(); // left top
```

### .setTooltipPosition, .resetTooltipPosition
```javascript
var data = {...},
    options = {
      //...
      tooltip: {
        position: {
            left: 10,
            top: 10
        }
      }
    },
    chart = tui.chart.barChart(data, options);

// Set position.
chart.setTooltipPosition({
  left: 20,
  top: 30
});

// Reset position.
chart.resetTooltipPosition(); // left:10, top:10
```

### .showSeriesLabel, .hideSeriesLabel
```
var chart = tui.chart.mapChart(data, options);

chart.on('zoom', function(magnification) {
  if (manification > 2) {
    chart.showSeriesLabel();
  } else {
    chart.hideSeriesLabel();
  }
});
```