## 2015년 7월 24일 중간 배포 Spec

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
* Chart Title Area O
* Axis Area O
* Plot Area O
* Series Area O
* Popup Area O
* Legend Area O

### 지원 옵션
* Chart Title
  * Title 변경 O
  * Font 변경
  * Font Size 변경 O
  * Font 색상 변경 O
* Axis
  * Title
    * Title 변경 O
    * Font 변경
    * Font Size 변경 O
    * Font 색상 변경 O
  * Label
    * Font 변경
    * Font Size 변경 O
    * Format 설정 (ex: 10.01) O
  * Tick
    * 최소 Tick 설정 O
    * Tick 색상 변경
* Series
  * 색상 변경 O
* Plot
  * 배경색 변경
  * 라인색 변경
* x, y 축 변경 O

### 제약 사항
* 애니메이션 배제
* 각종 Label, Title 길이 관련 처리 (ex: 영역을 넘어 갈 경우의 회전, 글줄임 처리)
* Legend 위치 변경 구현안됨
* - Axis 처리 구현 안됨
* Series Marker 표시 구현안됨
* Stocked Bar 차트 구현안됨
* IE8에서 Vertical Axis Title 회전시 글자 깨짐 현상

