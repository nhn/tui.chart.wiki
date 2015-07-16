## 2015년 7월 21일 중간 배포 Spec

*O 표시는 현재 구현된 상태임
### 지원 OS
* Windows XP+
* 최신 iOS

### 지원 브라우저
* IE8+
* 최신 Chrome
* 최신 FF

### 지원 차트
* Bar 차트

### 지원 영역
* Chart Title Area
* Axis Area O
* Plot Area O
* Series Area O
* Legend Area

### 지원 옵션
* Chart Title
  * Title 변경
  * Font 변경
  * Font Size 변경
* Axis
  * Title
    * Title 변경 O
    * Font 변경
    * Font Size 변경 O
  * Label
    * Font 변경
    * Font Size 변경 O
    * Format 설정 (ex: 10.01) O
  * Tick
    * 최소 Tick 설정 O
* Series
  * 색상 변경 O
  * 테두리 색상 변경
* Plot
  * 배경색 변경
  * 라인색 변경
* Legend
  * 배경색 변경
  * 테두리색 변경
* x, y 축 변경 O

### 제약 사항
* 애니메이션 배제
* 각종 Label, Title 길이 관련 처리 (ex: 영역을 넘어 갈 경우의 회전, 글줄임 처리)
* Legend 위치 변경 구현안됨
* - Axis 처리 구현 안됨
* Series 마우스 오버 시 Popup 구현안됨
* Series Marker 표시 구현안됨
* Stocked Bar 차트 구현안됨
* IE8에서 Vertical Axis Title 회전시 글자 깨짐 현상

