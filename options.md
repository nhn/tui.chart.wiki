## Options

### options.series

|option|bar|column|line|area|combo|pie|map|
|---|---|---|---|---|---|---|---|
|[options.series.showLabel](#optionsseriesshowlabel)|O|O|O|O|O|O|O|
|[options.series.hasSelection](#optionsserieshasselction)|O|O|O|O|O|O|X|
|[options.series.stacked](#optionsseriesstacked)|O|O|X|X|O|X|X|
|[options.series.diverging](#optionsseriesdiverging)|O|O|X|X|X|X|X|
|[options.series.barWidth](#optionsseriesbarWidth)|O|O|X|X|O|X|X|
|[options.series.hasDot](#optionsserieshasdot)|X|X|O|O|O|X|X|
|[options.series.spline](#optionsseriesspline)|X|X|O|O|O|X|X|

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