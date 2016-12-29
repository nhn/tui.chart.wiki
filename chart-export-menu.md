## Chart export menu Feature
* This section introduces about chart export menu.

***

### Browser compatibility
Chart export menu is using client-side download, which mean download from own web browser client.

Due to deferences between browsers, some browsers not support download methods that we use.

Please confirm supporting browser list below.

||Internet Explorer 8|Internet Explorer 9|Internet Explorer 10| Internet Explorer 11| Edge | Chrome | Firefox | Safari|
|---|---|---|---|---|---|---|---|---|
|Support|X|X|O|O|O|O|O|X|

### Data structure compatibility
And basically chart export menu appear on tabular data structure.

Coordinate data, tree data structure not supported.

<br>
### Option
#### Visible option
Using `chartExportMenu.visible` option to set visibility.

##### Example

``` javascript
var options = {
    chartExportMenu: {
        visible: true  // default is true.
    }
};
```

***

