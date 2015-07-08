### 차트 모델 설명

* ChartModel

  사용자로부터 전달 받은 data를 chart 모델에 맞는 형태로 변환 시키거나 연관된 모델에서 필요로하는 정보(기본 color값)들을 제공하는 메소드들로 구성되어있습니다.

* BarChartModel

  ChartModel를 상속받아 생성하였으며, 각 모델(axis, legend, plot, series)들을 초기화 하고 관리하고 있습니다. setData 메소드를 통해 각 모델들에 data와 option 정보들을 전달하여 초기화 하는 역할을 합니다. 또한 차트 자체의 title, chartArea(사이즈비율정보), bars(가로,세로 차트 결정) 정보들도 관리하고 있습니다.

* AxisModel

  좌측과 하단의 Axis 영역에 필요한 data를 관리하는 모델로, Label 타입과 Value타입으로 구분됩니다. Axis영역에 그려질 label 정보와 tick 최대최소값, tick 갯수, aixs title, axis type등을 관리합니다.

* LegendModel

  범례 부분에 필요한 data를 관리하는 모델로, 범례 label과 color값들을 관리합니다.

* PlotModel

  배경 부분에  필요한 data를 관리하는 모델로, 그려지는 x,y축의 라인수를 관리하고 있습니다.
향후 축 data에 대한 관리도 추가될 것 같습니다.

* SeriesModel

  차트의 실제 역할인 도형부분의 data를 관리하는 모델로, axis모델 계산된 scale max 값에 대한 비율(percent value)로 차트 data를 저장하고 있으며, scale(min, max)정보와 색상 정보등을 관리하고 있습니다. 또한 랜더링 시에 비율 값을 pixel로 변환시켜주는 makePixelValues메소드를 제공하고 있습니다.