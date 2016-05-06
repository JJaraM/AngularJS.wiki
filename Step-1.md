# Section A

In this section we will learn:

- What's is a module
- What's is a controller
- How comunicate a controller and a view

## The module

Modules in AngularJS serve as containers to help you organize your application into
logical units. Modules tell AngularJS how an application is configured and how it’s
supposed to behave.

```javascript
//app.js
var app = angular.module('app', []);
```
With the 'app' module defined and all of the necessary pieces stubbed out, you can
now bootstrap your AngularJS application, using 'app' as a starting point. The easiest
way to bootstrap an AngularJS application is to add the ```ng-app``` attribute to the
HTML element where you want the AngularJS application to reside. In our case, we
want our application to use the entire page, so we’ll add ```ng-app="app"``` to the
html tag. This will bootstrap AngularJS with the Angello module:

```html
<!-- index.html -->
<html ng-app="app">
```

From here, we’ll flesh out the remaining pieces with commentary on how they work.


## Views and controllers

One of the most critical concepts to understand when learning AngularJS is the separation
of state from the DOM. AngularJS is officially a Model-View-Whatever (MVW)
framework—"Whatever" being whatever pattern helps you be most productive. For
the sake of conversation, let’s assume that AngularJS follows the Model-View-ViewModel
(MVVM) design pattern.

### Controllers

The controller is responsible for providing state for the view to bind to and commands
that the view can issue back to the controller to do units of work. This frees up
the view from having to maintain state (since it only has to display whatever state the
controller is in) and it frees up the view from having to do any work (as the view always
defers to the controller).
 To illustrate this in action, we’ll first instantiate the LoginController by adding it to the
DOM with the ng-controller directive. We use the controller-as syntax by declaring the
controller to be LoginController as login, which means that we’ll reference the LoginController as
main within the HTML file going forward:

```html
<!--index.html-->
<div ng-controller="LoginController as login">
</div>
```

```javascript
//controllers.js
app.controller('LoginController', function($scope) {

});
```

Making a property available for binding within the view is just a matter of declaring it
on the controller. For instance, you could declare a property on LoginController such as
this.email and then immediately bind to it in the view using double curly braces like
this: ```{{login.email}}```. Any changes to the title property would instantly
be reflected in the DOM.

#### Controller as syntax

In AngularJS 1.3, a new convention was introduced for working with controllers known
as the controller-as syntax. In a hypothetical situation, instead of declaring a controller on
the view as ng-controller="StoryboardCtrl", you’d define it as ng-controller
="StoryboardCtrl as storyboard". Throughout the rest of the view, you’d refer to
that controller as storyboard. For instance, if you wanted to bind to someProperty that
existed on the controller, it would look like {{storyboard.someProperty}} and
not {{someProperty}}.
