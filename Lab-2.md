### Refresh any page using your widget using recordwatcher

1. Open the Dashboard Summary Widget using the widget editor

2. Edit the controller function in the client script block so it looks like this:

```javascript
   function($scope, spUtil, $window) {
```

3. Add the following code to the client script block:

```javascript
spUtil.recordWatch($scope, "sp_widget", "sys_id=" + $scope.widget.sys_id, function() {
		$window.location.reload(true);  
	});
```

4. Save the widget

Now whenever you edit this widget, any page using that widget will automatically refresh.