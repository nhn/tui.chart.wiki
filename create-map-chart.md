## Map 차트 생성하기
* Map 차트의 생성 방법과 map의 등록 및 사용 방법에 대해 설명합니다.
* 차트의 기본 설치와 생성은 [Getting start](getting-start)를 참고하시기 바랍니다.

***

### Map 정보 include 하기
Map차트는 다른 차트와는 달리 map 정보를 추가로 include해야 합니다.<br>
기본 제공 map 정보는 dist/maps 폴더에 보관되어있습니다.<br>
라이브러리와 chart.min.js인클루드 한 후에 dist/maps/world.js를 include하시면 됩니다.

> 현재 맵은 세계지도(world.js)하나만 지원하고 있습니다.<br>
> 지원 맵은 정기배포마다 계속해서 추가 될 예정입니다.<br>
> custom map을 등록하는 방법도 있는데, 이는 하단에서 따로 설명하겠습니다.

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
Map차트의 data type은 Map정보에 영향을 받습니다.<br>
Map차트 data는 다른 차트와는 달리 code 정보를 입력받고 있습니다. 이는 Map정보 중 같은 code를 갖고 있는 Map과 매칭 시키기 위함입니다.<br>
label을 표시하게 될 경우에는 Map정보의 name정보를 label로 표시하게 되는데, 이를 변경하려면 name속성에 값을 주면 됩니다.<br>
(world map에 대한 code 정보와 기본 name 정보는 "[Code table of world map](https://github.com/nhnent/tui.chart/wiki/map:world)"을 참고하시기 바랍니다.)<br>
labelCoordinate는 label이 어디에 표시되는지에 대한 정보입니다.<br>
0에 가까울 수록 좌측 상단에 표시되고 1에 가까울 수록 우측 하단에 표시됩니다.<br>
기본 값는 0.5로 설정되어 중앙 지점에 표시됩니다. 음수값이나 1을 넘어가는 값을 입력하면 영역 바깥쪽에 표시됩니다.

##### 예제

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

### 기본 차트 생성하기

##### 예제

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

* _[Map Chart Sample](https://nhnent.github.io/tui.chart/latest/tutorial-sample07-01-map-chart.html)_

***

### Custom map 등록 및 사용하기
* 기본으로 제공하는 map 외에 사용자가 원하는 map정보를 등록하여 사용할 수 있습니다.

#### Custom map 등록하기

##### 예제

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

#### Custom map 사용하기

##### 예제

```javascript
var data = {
  series: [
    {
      code: 'MAP_CODE',
      data: 100
    },
    //...           
};
var options = {
  //...
  map: 'customMap'
}
tui.chart.mapChart(container, data, options);
```
