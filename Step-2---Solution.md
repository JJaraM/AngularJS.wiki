```javascript
//controllers.js
$scope.signIn = function() {
    $scope.init();
    var error = $scope.validateField($scope.user.email, $scope.user.password);
    if (!error.status) {
      LoginService.signIn($scope.user.email, $scope.user.password);
      $scope.init();
    } else {
      $scope.error = error.status;
      $scope.errorMessage = error.message;
    }
}

$scope.validateField = function(email, password) {
    var error = {status: false, message: ''};
    if (email.trim().length == 0) {
      error.message = 'The email is required';
      error.status = true;
    } else if (password.trim().length == 0) {
      error.message = 'The password is required';
      error.status = true;
    }
    return error;
}
```

```html
<!-- index.html -->
<div class="panel panel-danger" ng-show="error">
     <div class="panel-heading"> {{ errorMessage }}</div>
</div>
```

```javascript
//service.js
signIn: function(email, password) {
      console.log("Success");
}
```