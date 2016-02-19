## Map 차트
* Map 차트의 생성 방법과 map의 등록 및 사용 방법에 대해 설명합니다.
* 차트의 기본 설치와 생성은 [Getting start](getting-start)를 참고하시기 바랍니다.

***

### Map 정보 include 하기
Map차트는 다른 차트와는 달리 map 정보를 추가로 include해야 합니다.<br>
기본 제공 Map은 dist/maps 폴더에 보관되어있습니다.<br>
라이브러리와 ```chart.min.js``` include 한 후에 {map name}.js(ex: ```dist/maps/world.js```)를 include 하시면 됩니다.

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
Map 차트의 data type은 Map정보에 영향을 받아 다른 차트와는 다른 형태를 갖게 됩니다.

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
##### data 속성 설명
* code: Map정보의 code와 매칭 시키기 위해 필요합니다.
* name: Map정보의 name정보를 label로 표시하게 되는데, 이른 변경하려면 해당 속성을 추가해야 합니다.
* labelCoordinate: label이 그려진 지도의 어느 부분에 표시하는지 지정하는 속성입니다.
  * 0에 가까울 수록 좌측 상단에 표시되고 1에 가까울 수록 우측 하단에 표시됩니다.<br>
  * 기본 값는 0.5로 설정되어 중앙 지점에 표시됩니다.<br>
  * 음수값이나 1을 넘어가는 값을 입력하면 영역 바깥쪽에 표시됩니다.<br>
  * 이 속성 역시 Map정보에서 정의하고 있고, 변경을 원할때 추가하면 됩니다.

***

### Code Table
기본으로 제공하는 Map은 Code Table을 제공합니다.<br>
현재는 세계지도 하나만 제공하고 있습니다.

|이름|파일명|Code Table 링크|
|---|---|---|
|세계지도|world.js|https://github.com/nhnent/tui.chart/wiki/map:world|


***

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

### Custom Map 등록 및 사용하기
기본으로 제공하는 Map 외에 사용자가 원하는 map정보를 등록하여 사용할 수 있습니다.

#### Custom Map 등록하기
```tui.chart.registerMap```을 이용하여 테마를 등록합니다.<br>
첫번째 인자로 입력되는 Map명은(예제에서는 'customMap')은 Map 사용시 필요합니다.

#####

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
##### data 속성 설명
* code: 사용자가 입력하는 data와 매칭 시키기 위해 필요합니다.
* name: Map의 label로 표시됩니다.
* path: Map을 그리는 필수 정보이며, SVG Path 정보를 입력해야 합니다.
* labelCoordinate: label이 그려진 지도의 어느 부분에 표시하는지 지정하는 속성입니다.
  * 0에 가까울 수록 좌측 상단에 표시되고 1에 가까울 수록 우측 하단에 표시됩니다.<br>
  * 기본 값는 0.5로 설정되어 중앙 지점에 표시됩니다.<br>
  * 음수값이나 1을 넘어가는 값을 입력하면 영역 바깥쪽에 표시됩니다.

#### Custom Map 사용하기
Map 등록에서 사용한 Map명('customMap')을 ```map```옵션에 설정하여 Map을 사용합니다.

##### 예제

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
