## 기존 차트 프로젝트 분석을 통한 이슈 정리

### 참고 자료
* https://github.nhnent.com/fe/Application-Chart
* http://wiki.nhnent.com/display/org/Chart

### ISSUE

1. 도형(그래프) 이외의 요소의 랜더링은 외부 라이브러리를 사용할 것인가?
  * html, css만을 사용하여 내부 모듈로 개발.

1. 도형 플러그인 구현 및 연동 방식은?
  * 컨버팅, 렌더링 위치
  * 차트 종류별 처리 방법?

1. 외부 라이브러리 이벤트 바인딩은 어떻게 할것인가? (모델 정보 전달 방법 고민 필요)
  * currying?

1. Combo chart는 어떻게 구현할 것인가?


