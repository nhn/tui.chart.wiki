#### jeykill이란?
* markdown으로 된 문서를 html로 변환시켜 정적 페이지를 만들어 주는 도구
* 템플릿을 이용하여 메뉴, 헤더, 푸터 등의 화면 구성이 가능함
* https://jekyllrb.com/ (한글번역: http://jekyllrb-ko.github.io/)

#### 장점
* markdown으로 된 문서를 바로 활용하여 컨텐츠를 구성할 수 있음
  * github wiki를 그대로 옮겨 넣을 수 있음
* github wiki와는 달리 폴더 구성이 가능함
  * 한글/영문 튜토리얼 구성 시 폴더만 다르고 같은 파일명으로 처리 가능
  * github wiki에서는 한글/영문 튜토리얼의 메뉴구성, 링크 등을 구성하거나 관리하기가 수월하지 않음
* 템플릿을 사용하여 원하는 형태의 레이아웃이 가능함
  * github wiki의 폭 제약(640px) 이슈를 해결할 수 있음 - 차트 옵션의 표 형태 표현이 가능해짐
* github에서도 jekyll을 지원함
  * gh-page에 markdown 컨텐츠만 커밋하면 github에서 변환하여 보여줌
* 좌측이나 상단 영역에 메뉴 구성이 가능하며 검색과 같은 부가기능 구성이 가능
  * 사용자에게 편의를 제공

#### 단점
* 처음 적용하는 부분이기 때문에 기본 레이아웃 구성 등의 시간이 소요됨
  * 기본구성 + 추가작업 총 2day 예상
* ruby문법을 사용하여 약간의 학습비용이 있음
  * ruby문법 자체가 많이 어렵지는 않고 예전에 학습한 경험이 있음
  * 오픈된 템플릿 중 [document관련 템플릿](http://idratherbewriting.com/documentation-theme-jekyll/mydoc/home.html)의 구성된 형태 대로 진행할 예정

#### 적용 예시
* http://idratherbewriting.com/documentation-theme-jekyll/mydoc/home.html
* https://sendgrid.com/blog/creating-sustainable-documentation-with-jekyll/
  * https://sendgrid.com/docs