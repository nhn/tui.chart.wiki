## Bar 차트, Column 차트 생성하기
* Bar 차트와 Column 차트의 여러 옵션에 따른 생성 방법에 대해 설명합니다.
* 차트의 기본 설치와 생성은 [Getting start](getting-start)를 참고하시기 바랍니다.

***

### Data type
Bar, Column 차트는 기본 Data Type을 사용합니다.

```javascript
var data = {
    categories: ['cate1', 'cate2', 'cate3'],
    series: [
        {
            name: 'Legend1',
            data: [20, 30, 50]
        },
        {
            name: 'Legend2',
            data: [40, 40, 60]
        },
        {
            name: 'Legend3',
            data: [60, 50, 10]
        },
        {
            name: 'Legend4',
            data: [80, 10, 70]
        }
    ]
};
```

***

### 기본 차트 생성하기

##### 예제

```javascript
// bar chart
tui.chart.barChart(container, data);

// column chart
tui.chart.columnChart(container, data);
```

***

### Stacked 차트 생성하기
Stacked 차트는 'normal'과 'percent' 두가지 타입이 있습니다.<br>
'normal'은 입력 값 그대로를 쌓아서 보여주는 형태이고 'percent'는 값의 비율을 구해 %로<br>표현해 주는 형태입니다.<br>
```series.stacked``` 옵션을 지정하여 사용할 수 있습니다. 다음은 사용 예제입니다.

#### Normal Stacked Bar 차트

##### 예제

```javascript
//...
var options = {
      //...
    series: {
        stacked: 'normal'
    }
};
tui.chart.barChart(container, data, options);
```

![Normal Stacked Bar Chart](https://cloud.githubusercontent.com/assets/2888775/13161327/60cfc75a-d6e0-11e5-9771-9c625c39d9eb.png)

* _[Normal Stacked Bar Chart Sample](https://nhnent.github.io/tui.chart/latest/tutorial-sample01-03-normal-stacked-bar-chart.html)_


#### Percent Stacked Column 차트

##### 예제

```javascript
//...
var options = {
      //...
    series: {
        stacked: 'percent'
    }
};
tui.chart.columnChart(container, data, options);
```

![Percent Stacked Bar Chart](https://cloud.githubusercontent.com/assets/2888775/13161350/7d84b504-d6e0-11e5-854f-f4672fdb4c36.png)

* _[Percent Stacked Column Chart Sample](https://nhnent.github.io/tui.chart/latest/tutorial-sample02-03-percent-stacked-column-chart.html)_

***

### Diverging 차트 생성하기
```series.diverging``` 옵션을 이용하면 인구분포도와 같이 값이 양방향으로 표현되는 diverging 차트를<br>생성할 수 있습니다.<br>
stacked 옵션과 함께 사용하면 Stacked Diverging 차트를 표현할 수 도 있습니다.

#### Diverging Bar 차트
```diverging``` 옵션만 있는 경우에는 series에서 앞선 두개의 data 그룹을 추출하여 양방향으로<br>표현합니다.<br>
또한 ```yAxis```옵션 두개를 설정하여 배열로 넣게되면 Y Axis를 양쪽으로 배치시킬 수 있습니다.

##### 예제

```javascript
//...
var data = {
    categories: ['100 ~', '90 ~ 99', '80 ~ 89', '70 ~ 79', '60 ~ 69', '50 ~ 59', '40 ~ 49', '30 ~ 39', '20 ~ 29', '10 ~ 19', '0 ~ 9'],
    series: [
        {
            name: 'Male',
            data: [3832, 38696, 395906, 1366738, 2482657, 4198869, 4510524, 3911135, 3526321, 2966126, 2362433]
        },
        {
            name: 'Female',
            data: [12550, 128464, 839761, 1807901, 2630336, 4128479, 4359815, 3743214, 3170926, 2724383, 2232516]
        }
    ]
};
var options = {
      //...
    yAxis: [{
        title: 'Age Group'
    }, {
        title: 'Age Group'
    }],
    series: {
        diverging: true
    }
};
tui.chart.barChart(container, data, options);
```
![Diverging Bar Chart](https://cloud.githubusercontent.com/assets/2888775/13161827/9dab5ef2-d6e3-11e5-9716-fe54b5acb864.png)

* _[Diverging Bar Chart Sample](https://nhnent.github.io/tui.chart/latest/tutorial-sample01-04-diverging-bar-chart.html)_


#### Stacked Diverging Column 차트
```diverging``` 옵션과 ```stacked```옵션을 같이 사용하면 data의 stack값을 기준으로 그룹지어 양방향으로<br>표현합니다.<br>
stack이 3개 이상일 경우에는 앞선 두개의 stack 그룹만 표현합니다.

##### 예제

```javascript
//...
var data = {
   categories: ["0 ~ 9", "10 ~ 19", "20 ~ 29", "30 ~ 39", "40 ~ 49", "50 ~ 59", "60 ~ 69", "70 ~ 79", "80 ~ 89", "90 ~ 99", "100 ~"],
   series: [
       {
           name: 'Seoul Male',
           data: [400718, 506749, 722122, 835851, 850007, 773094, 496232, 267037, 67004, 7769, 1314],
           stack: 'Male'
       },
       {
           name: 'Seoul Female',
           data: [380595, 472893, 724408, 829149, 853032, 812687, 548381, 316142, 127406, 22177, 3770],
           stack: 'Female'
       },
       {
           name: 'Incheon Male',
           data: [139283, 167132, 209256, 233977, 261195, 251151, 127721, 61452, 17138, 1974, 194],
           stack: 'Male'
       },
       {
           name: 'Incheon Female',
           data: [132088, 155895, 192760, 221250, 255601, 243374, 130406, 80763, 38005, 6057, 523],
           stack: 'Female'
       }
   ]
};
var options = {
      //...
    series: {
        diverging: true,
        stacked: 'normal'
    }
};
tui.chart.columnChart(container, data, options);
```
![Diverging Stacked Column Chart](https://cloud.githubusercontent.com/assets/2888775/13162206/95824e7c-d6e6-11e5-8b6b-3b729b8a9fe7.png)

* _[Diverging Stacked Column Chart Sample](https://nhnent.github.io/tui.chart/latest/tutorial-sample02-04-stacked-diverging-column-chart.html)_
