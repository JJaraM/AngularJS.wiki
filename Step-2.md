In this section we will learn:

- What's is a service
- Inject a service
- Create a comunication between the controller and the service
- How use ng-hide

## Services

If controllers should be lightweight and specific to the view for which they’re responsible,
what happens if two controllers need to share the same information? Controllers
definitely shouldn’t know about each other. So what happens if some piece of information
starts in one controller and you realize that it needs to be available in another
controller? The answer to these questions is an AngularJS service

```javascript
//serices.js
app.service('LoginService', function () {
  return {
    signIn: function(email, password) {

    }
  };
})
```

## Inject a service 

From here, we’ll make LoginService available to LoginController by passing it into the
constructor function as a parameter. AngularJS uses dependency injection (DI) to provide
dependencies where they’re needed. Dependency injection is fancier in name
than it is in implementation. AngularJS can detect that we need an instance of
LoginService, so it creates an instance for use and injects it into LoginController, thus fulfilling
that dependency:

```javascript
// controllers.js
app.controller('LoginController', function($scope, LoginService) {
  $scope.user = {email: '', password: ''};

  $scope.signIn = function() {
    console.log('Email ' + $scope.user.email);
    console.log('Password ' + $scope.user.password);
  }  
});
```

## ng-hide

The ngIf directive removes or recreates a portion of the DOM tree based on an {expression}. If the expression assigned to ngIf evaluates to a false value then the element is removed from the DOM, otherwise a clone of the element is reinserted into the DOM.

```html
<div ng-hide="isValid">
 ...
</div>
```

```javascript
app.controller('SomeController', function($scope) {
  $scope.isValid = false;
});
```

