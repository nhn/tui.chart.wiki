## Options

### options.chart
* 차트의 너비/높이, 제목, 포맷등을 설정할 수 있습니다.

##### options.chart.width, options.chart.height
``` javascript
var options = {
  series = {
    width: 500,
    height: 400
  }
};
```
* 차트의 너비와 높이를 설정합니다.

##### options.chart.title
``` javascript
var options = {
  series = {
    title: 'Chart Title'
  }
};
```
* 차트의 제목을 설정합니다.
* 설정된 제목은 차트 상단에 위치하게 됩니다.

##### options.chart.format
``` javascript
var options = {
  series = {
    format: '1,000' // '0011', '0.000'
  }
};
```
* 입력 데이터를 포맷팅 합니다.
* '1,000', '0011', '0.000'등의 세가지 타입을 지원합니다.

### options.yAxis
* Y축 영역을 다양하게 표현할 수 있는 옵션입니다.
* 차트의 종류에 따라 허용되는 옵션이 다릅니다.

|option|bar|column|line|area|combo|pie|map|
|---|---|---|---|---|---|---|---|
|[title](#optionsyaxistitle)|O|O|O|O|O|X|X|
|[min](#optionsyaxismin-optionsyaxismax)|X|O|O|O|O|X|X|
|[max](#optionsyaxismin-optionsyaxismax)|X|O|O|O|O|X|X|

##### options.yAxis.title
``` javascript
var options = {
  yAxis = {
    tiltle: 'Y Axis Title'
  }
};
```
* Y축의 제목을 설정합니다.

##### options.yAxis.min, options.yAxis.max
``` javascript
var options = {
  yAxis = {
    min: 0,
    max: 1000
  }
};
```
* Y축의 min, max값을 설정합니다.
* Y축을 data로 사용하는 Column, Line, Area, Combo Chart에서 설정 가능합니다.


### options.xAxis
* X축 영역을 다양하게 표현할 수 있는 옵션입니다.
* 차트의 종류에 따라 허용되는 옵션이 다릅니다.

|option|bar|column|line|area|combo|pie|map|
|---|---|---|---|---|---|---|---|
|[title](#optionsxaxistitle)|O|O|O|O|O|X|X|
|[min](#optionsxaxismin-optionsxaxismax)|O|X|X|X|X|X|X|
|[max](#optionsxaxismin-optionsxaxismax)|O|X|X|X|X|X|X|
|[labelInterval](#optionsxaxislabelinterval)|X|O|O|O|O|X|X|

##### options.xAxis.title
``` javascript
var options = {
  yAxis = {
    tiltle: 'X Axis Title'
  }
};
```
* X축의 제목을 설정합니다.

##### options.xAxis.min, options.xAxis.max
``` javascript
var options = {
  yAxis = {
    min: 0,
    max: 1000
  }
};
```
* X축의 min, max값을 설정합니다.
* X축을 data로 사용하는 Bar Chart에서 설정 가능합니다.

##### options.xAxis.labelInterval
``` javascript
var options = {
  yAxis = {
    labelInterval: 2
  }
};
```
* X축의 label을 설정된 간격마다 표시합니다.
* X축을 category로 사용하는 Column, Line, Area, Combo Chart에서 설정 가능합니다.

### options.series
* 시리즈 영역을 다양하게 표현할 수 있는 옵션입니다.
* 차트 종류에 따라 허용되는 옵션이 다릅니다.

|option|bar|column|line|area|combo|pie|map|
|---|---|---|---|---|---|---|---|
|[showLabel](#optionsseriesshowlabel)|O|O|O|O|O|O|O|
|[hasSelection](#optionsserieshasselction)|O|O|O|O|O|O|X|
|[stacked](#optionsseriesstacked)|O|O|X|X|O|X|X|
|[diverging](#optionsseriesdiverging)|O|O|X|X|X|X|X|
|[barWidth](#optionsseriesbarWidth)|O|O|X|X|O|X|X|
|[hasDot](#optionsserieshasdot)|X|X|O|O|O|X|X|
|[spline](#optionsseriesspline)|X|X|O|O|O|X|X|

##### options.series.showLabel
``` javascript
var options = {
  series = {
    showLabel: true
  }
};
```
* 모든 차트에 공통으로 적용되는 옵션으로, 차트 로딩 후에 해당 값에 대하여 레이블로 보여줍니다.

##### options.series.hasSelection
``` javascript
var options = {
  series = {
    hasSelection: true
  }
};
```
* 모든 차트에 공통으로 적용되는 옵션으로, 시리즈 클릭 시 해당 시리즈의 색상을 밝게 표시합니다.
* 테마의 theme.sereis.selectionColor 색상 설정을 통해 선택 색상을 지정할 수 있습니다.


##### options.series.stacked
``` javascript
var options = {
  series = {
    stacked: 'normal' // or 'percent'
  }
};
```
* Bar, Column 차트에만 적용되는 옵션으로, 여러 같은 카테고리의 series를 stack으로 쌓아서 보여줍니다.
* normal 옵션의 경우는 수치값 그대로 적용하여 쌓아주고 percent 옵션의 경우는 수치를 비율로 계산하여 쌓아줍니다.

##### options.series.diverging
``` javascript
var options = {
  series = {
    diverging: true
  }
};
```
* Bar, Column 차트에만 적용되는 옵션으로, 그래프가 대칭으로 배치되는 diverging 차트로 만들어줍니다.

##### options.series.barWidth
``` javascript
var options = {
  series = {
    barWidth: 20
  }
};
```
* Bar, Column 차트에만 적용되는 옵션으로, 렌더되는 bar의 너비를 지정할 수 있습니다.
* 기본 bar 너비보다 넓을 경우 기본 bar 너비로 표현됩니다.

##### options.series.hasDot
``` javascript
var options = {
  series = {
    hasDot: true
  }
};
```
* Line, Area 차트에만 적용되는 옵션으로, 값 지점에 dot를 표시합니다.

##### options.series.hasDot
``` javascript
var options = {
  series = {
    spline: true
  }
};
```
* Line, Area 차트에만 적용되는 옵션으로, 라인의 꺽이는 지점을 곡선으로 처리합니다.

### options.tooltip
* 툴팁 옵션을 통해 툴팁을 다양하게 표현할 수 있습니다.

##### options.tooltip.grouped
``` javascript
var options = {
  series = {
    grouped: true
  }
};
```
* 그룹 툴팁으로 지정할 수 있는 옵션입니다.

##### options.tooltip.align
``` javascript
var options = {
  series = {
    align: 'center top'
  }
};
```
* 툴팁의 정렬 위치를 설정하는 옵션입니다.
* 기본(default) align의 경우 Bar차트는'center bottom'으로 설정되며, 나머지 차트는 'center top'으로 설정됩니다.

##### options.tooltip.position
``` javascript
var options = {
  series = {
    position: {
      left: 10,
      top: -10
    }
  }
};
```
* 툴팁의 세부적인 위치를 조절할 수 있는 옵션입니다.
