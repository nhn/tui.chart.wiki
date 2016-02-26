## Map chart
* This section describes how to create a map chart and register map data.
* You can refer to the [Getting start](getting-start) for base installation of Toast UI Chart.

***

### How to include map data

Map chart should include the map data, unlike other charts.<br>
Map data provided by default are stored in a 'dist / maps' folder.<br>
You should include map data(ex: ```dist/maps/world.js```) after include libraries and ```chart.min.js```.

> If you want register custom map, refer to the bottom.


```html
<!-- include libraries -->
<script src="bower_components/tui-code-snippet/code-snippet.min.js"></script>
<script src="bower_components/tui-component-effects/effects.min.js"></script>
<script src="bower_components/raphael/raphael-min.js"></script>
<!-- include chart.min.js -->
<script src="bower_components/tui-chart/dist/chart.min.js"></script>
<!-- include map data (only map chart) -->
<script src="bower_components/tui-chart/dist/maps/world.js"></script>
```

***

### Data type

Data type of map chart has been affected in map data.

```javascript
var data = {
    series: [
        {
            code: 'KR',
            data: 80,
            name: 'South Korea'
        },
        {
            code: 'JP',
            data: 70,
            labelCoordinate: {
                x: 0.6,
                y: 0.7
            }
        },
        //...
    ]
};
```
##### properties
* code: This is key for match with map data.
* name: This is label property, and overrides the attributes of map data.
* labelCoordinate: This is the coordinate property of the label, and overrides the attributes of map data.

***

### Code table for map data

|name|file name|link|
|---|---|---|
|World map|world.js|[Code table of world map](code-table-of-world-map)|
|World map|southKorea.js|[Code table of south korea map](code-table-of-south-korea-map)|
|World map|japan.js|[Code table of japan map](code-table-of-japan-map)|
|World map|china.js|[Code table of world map](code-table-of-china-map)|
|World map|usa.js|[Code table of world map](code-table-of-usa-map)|
|World map|singapore.js|[Code table of singapore map](code-table-of-singapore-map)|
|World map|thailand.js|[Code table of thailand map](code-table-of-thailand-map)|
|World map|taiwan.js|[Code table of taiwan map](code-table-of-taiwan-map)|


***

### Creating a basic chart

##### Example

```javascript
//...
var data = {
    series: [
        {
            code: 'KR',
            data: 80,
            name: 'South Korea'
        },
        //...
    ]
};
var options = {
    //...
    map: 'world'
};
tui.chart.mapChart(container, data, options);
```

![Map Chart](https://cloud.githubusercontent.com/assets/2888775/12806980/6abdd4b6-cb4e-11e5-8214-bf77df4069d4.png)

* _[Sample](https://nhnent.github.io/tui.chart/latest/tutorial-sample07-01-map-chart.html)_

***

### Custom map registration and use

#### Custom map registration

You can register the custom map by using the ```tui.chart.registerMap```

##### Example

```javascript
var mapData = [
    {
        code: 'MAP_CODE',
        name: 'map name',
        path: 'M835.13,346.53L837.55,350.71...', // svg path
        labelCoordinate: {
            x: 0.6,
            y: 0.7
        }
    },
    //...
];
tui.chart.registerMap('customMap', mapData);
```
##### properties
* code: This is key for match with map data.
* name: This is label property, and overrides the attributes of map data.
* path: This is svg path for drawing map.
* labelCoordinate: This is the coordinate property of the label, and overrides the attributes of map data.

#### Using the custom map

You can use the custom map by setting the ```map``` option.

##### Example

```javascript
var data = {
    series: [
        {
            code: 'MAP_CODE',
            data: 100
        },
        //...
   ]
};
var options = {
    //...
    map: 'customMap'
}
tui.chart.mapChart(container, data, options);
```
