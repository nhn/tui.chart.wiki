
### Data 타입

* high chart
  * 별도 카테고리 입력 타입 : 현재 구현된 차트와 동일
    * tick과 tick 사이에 category와 series가 위치함
  * 2차원 배열 타입
    * tick과 같은 위치에 category와 series가 위치함
    * legends = [x축, legend1, legend2], series = [[x축data, legend1 data, legend2 data], [x축data, legend1 data, legend2 data], ...]
    * ex) legneds = [month, legned1, legend2], series = [[201501, 20, 30], [201502, 40, 50], [201503, 20, 10]....]
    * 단일 legend의 경우 legend값 없이 data만 입력받음
      * ex) series = [[201501, 10], [201502, 20],...]

### Tick과 series 위치
* label type 축이 자동으로 생성되거나 2차원 배열 data로 입력 받았을 때 tick과 일치함

### category가 없을 때 자동 생성 로직 및 start option

### data type axis

### axis label 자동 증가 옵션 ? tickInterval 고려 필요...

### axis label 표시 간격 옵션?

### tick width 옵션
