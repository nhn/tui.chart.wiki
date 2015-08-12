### 1번째 포맷
```javascript
var barData = [
      ['Groups', 'Group1', 'Group2', 'Group3'],
      ['Legend1', 20, 30, 50],
      ['Legend2', 40, 40, 60],
      ['Legend3', 60, 50, 10],
      ['Legend4', 80, 10, 70],
    ],
    lineData = [
      ['Groups', 'Group1', 'Group2', 'Group3'],
      ['Legend1', 2, 3, 50],
      ['Legend2', 4, 40, 60],
      ['Legend3', 6, 5, 10],
      ['Legend4', 8, 1, 70],
    ],
    options = {
      series: {
        comoboJoin: true
      },
      theme: ['default', 'newTheme']
    };
ne.util.application.chart.comboChart(barData, lineData, options);
```

### 2번째 포맷
