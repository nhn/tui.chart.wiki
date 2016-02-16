## Options

### options.series

|option|bar, column|line, area|combo|pie|map|
|---|---|---|---|---|---|
|[options.series.showLabel](#optionsseriesshowlabel)|O|O|O|O|O|
|[options.series.hasSelection](#optionsserieshasselction)|O|O|O|O|O|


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
