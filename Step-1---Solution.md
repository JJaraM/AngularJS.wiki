```html
<!--index.html-->
<input id="user" type="text" class="form-control" name="user" value="" placeholder="User" ng-model="login.user.email">
<input id="password" type="password" class="form-control" name="password" ng-model="login.user.email">
<button type="submit" ng-click="signIn()" class="btn btn-primary pull-right"><i class="glyphicon glyphicon-log-in"></i>Sign In</button>
```

```javascript
//controllers.js
app.controller('LoginController', function($scope) {
  $scope.user = {email: '', password: ''};

  $scope.signIn = function() {
    console.log('Email ' + $scope.user.email);
    console.log('Password ' + $scope.user.password);
  }

});
```