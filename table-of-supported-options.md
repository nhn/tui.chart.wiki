## Table of supported options

For more information about options, refer to the [API documentation](https://nhnent.github.io/tui.chart/latest).

* [```chart``` options](#chart-options)
* [```xAxis``` options](#xAxis-options)
* [```yAxis``` options](#yAxis-options)
* [```series``` options for all charts](#series-options-for-all-charts)
* [```series``` options for bar type charts](#series-options-for-bar-type-charts)
* [```series``` options for line type charts](#series-options-for-line-type-charts)
* [```series``` options for pie type charts](#series-options-for-pie-type-charts)
* [```series``` options for treemap chart](#series-options-for-treemap-chart)
* [```tooltip``` options](#tooltip-options)
* [etc. options](#etc-options)


***

### ```chart``` options

```javascript
var options = {
    chart: {
        width: 600, // width of chart
        height: 400, // height of chart
        title: 'Title', // title of chart
        format: '1,000' // formatting value
    }
};
```
|Chart Type|width|height|title|format|
|---|:---:|:---:|:---:|:---:|
|Bar|O|O|O|O|
|Column|O|O|O|O|
|Line|O|O|O|O|
|Area|O|O|O|O|
|Bubble|O|O|O|O|
|Scatter|O|O|O|O|
|Pie|O|O|O|O|
|Column&Line Combo|O|O|O|O|
|Pie&Donut Combo|O|O|O|O|
|Line&Area Combo|O|O|O|O|
|Map|O|O|O|O|
|Heatmap|O|O|O|O|
|Treemap|O|O|O|O|

***

### ```xAxis``` options

```javascript
var options = {
    xAxis: {
        title: 'X Axis Title', // title of xAxis
        min: 0, // minimal tick value
        max: 100, // maximum tick value,
        labelInterval: 2, // interval for representing label
        tickInterval: 'auto', // automatically adjusting count of tick
        rotateLabel: false // whether rotate label or not
    }
};
```

|Chart Type|title|min|max|labelInterval|tickInterval|rotateLabel|
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|Bar|O|O|O|X|X|O|
|Column|O|X|X|O|X|O|
|Line|O|X|X|O|O|O|
|Area|O|X|X|O|O|O|
|Bubble|O|O|O|O|X|O|
|Scatter|O|O|O|O|X|O|
|Column&Line Combo|O|X|X|O|X|O|
|Line&Area Combo|O|X|X|O|O|O|
|Heatmap|O|X|X|O|X|O|

***

### ```yAxis``` options

```javascript
var options = {
    yAxis: {
        title: 'Y Axis Title', // title of yAxis
        align: 'center', // yAxis align
        min: 0, // minimal tick value
        max: 100, // maximum tick value
        rotateTitle: false // whether rotate title or not
    }
};
```

|Chart Type|title|align|min|max|rotateTitle|
|---|:---:|:---:|:---:|:---:|:---:|
|Bar|O|X|X|X|O|
|Column|O|O|O|O|O|
|Line|O|X|O|O|O|
|Area|O|X|O|O|O|
|Bubble|O|X|O|O|O|
|Scatter|O|X|O|O|O|
|Column&Line Combo|O|X|O|O|O|
|Line&Area Combo|O|X|O|O|O|
|Heatmap|O|X|X|X|O|

***

### ```series``` options for all charts

```javascript
var options = {
    series: {
        showLabel: true, // whether show label or not
        allowSelect: true // whether allow select or not
    }
};
```

|Chart Type|showLabel|allowSelect|
|---|:---:|:---:|
|Bar|O|O|
|Column|O|O|
|Line|O|O|
|Area|O|O|
|Bubble|O|O|
|Scatter|O|O|
|Pie|O|O|
|Column&Line Combo|O|O|
|Pie&Donut Combo|O|O|
|Line&Area Combo|O|O|
|Map|O|X|
|Heatmap|O|X|
|Treemap|O|X|

***

### ```series``` options for bar type charts

```javascript
var options = {
    series: {
        stackType: 'normal', // stack type ('normal' or 'percent')
        diverging: true, // whether diverging chart or not
        barWidth: 20 // bar width
    }
};
```

|Chart Type|stackType|diverging|barWidth|
|---|:---:|:---:|:---:|
|Bar|O|O|O|
|Column|O|O|O|
|Column&Line Combo|O|X|O|

***

### ```series``` options for line type charts

```javascript
var options = {
    series: {
        showDot: true, // whether show dot or not
        spline: true, // whether spline chart or not
        zoomable: true, // whether can zoom by mouse drag or not
        shifting: true // whether moving to left or not, when dynamically adding data
    }
};
```

|Chart Type|showDot|spline|zoomable|shifting|
|---|:---:|:---:|:---:|:---:|
|Line|O|O|O|O|
|Area|O|O|O|O|
|Column&Line Combo|O|O|X|X|
|Line&Area Combo|O|O|O|O|

***

### ```series``` options for pie type charts

```javascript
var options = {
    series: {
        radiusRange: ['50%', '90%'], // range of radius
        startAngle: 0, // start angle
        endAngle: 90 // end angle
    }
};
```
|Chart Type|radiusRange|startAngle|endAngle|
|---|:---:|:---:|:---:|
|Pie|O|O|O||
|Pie&Donut Combo|O|O|O|

***

### ```series``` options for treemap chart

```javascript
var options = {
    series: {
        useLeafLabel: true, // whether use label of leaf node or not
        useColorValue: true // whether use colorValue or not
    }
};
```

|Chart Type|useLeafLabel|useColorValue|
|---|:---:|:---:|
|Treemap|O|O|

***

### ```tooltip``` options

```javascript
var options = {
    tooltip: {
        grouped: true, // whether group tooltip or not
        align: 'top', // toolip align
        position: {left: 10, top: -20} // relative position of tooltip
    }
};
```

|Chart Type|grouped|align|position|
|---|:---:|:---:|:---:|
|Bar|O|O|O|
|Column|O|O|O|
|Line|O|O|O|
|Area|O|O|O|
|Bubble|X|O|O|
|Scatter|X|O|O|
|Pie|X|O|O|
|Column&Line Combo|O|O|O|
|Pie&Donut Combo|X|O|O|
|Line&Area Combo|O|O|O|
|Map|X|O|O|
|Heatmap|X|O|O|
|Treemap|X|X|O|

***

### ```legend``` options

```javascript
var options = {
    legend: {
        align: 'top', // legend align
        visible: true, // whether visible or not
        showCheckbox: true // whether show checkbox or not
    }
};
```

|Chart Type|align|visible|showCheckbox|
|---|:---:|:---:|:---:|
|Bar|O|O|O|
|Column|O|O|O|
|Line|O|O|O|
|Area|O|O|O|
|Bubble|O|O|O|
|Scatter|O|O|O|
|Pie|O|O|O|
|Column&Line Combo|O|O|O|
|Pie&Donut Combo|O|O|O|
|Line&Area Combo|O|O|O|
|Map|O|X|X|
|Heatmap|O|X|X|
|Treemap|O|X|X|

***

### etc. options

```javascript
var options = {
    circleLegend: {
        visible: true // whether visible or not
    },
    plot: {
        hideLine: true // whether hide line or not
    }
};
```

|Chart Type|circleLegend.visible|plot.hideLine|
|---|:---:|:---:|
|Bar|X|O|
|Column|X|O|
|Line|X|O|
|Area|X|O|
|Bubble|O|O|
|Scatter|X|O|
|Column&Line Combo|X|O|
|Pie&Donut Combo|X|X|
|Line&Area Combo|X|O|
