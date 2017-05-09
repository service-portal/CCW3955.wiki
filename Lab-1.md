### Add recordwatcher to the dashboard-summary-row widget

1. Open the widget "Dashboard summary row" in the widget editor

2. Add the following code to the client script:

```javascript
spUtil.recordWatch($scope, c.options.table, c.options.filter, function() {
		c.data.stats = null;
		c.server.update();
		$scope.$broadcast("trend-chart.refresh");
	});
```

3. Save the widget


### Make recordwatcher an optional flag on the trend-chart widget

1. Open the widget "Trend Chart" in the widget editor

2. Select **Edit option schema** from the widget properties menu.

3. Click the [ + ] button and add the following values:

    Label : **Enable Recordwatcher**

    Name: **enable_recordwatcher**

    Type: **boolean**

    Hint: **Watch the filter and dynamically update when records change**

4. Click **Save**

5. Replace the client script with this code:

```javascript
function($scope, spUtil) {
	var c = this;
	
	if(!c.options.table) { return; }
	
	if (c.options.enable_recordwatcher) {
		spUtil.recordWatch($scope, c.options.table, c.options.filter, function() {
			c.data.chartData = null;
			c.server.update();
		});
	} else {
		$scope.$on("trend-chart.refresh", function(){
			c.data.chartData = null;
			c.server.update();
		});
	}
}
```

6. Save the widget