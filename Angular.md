* [`Angular Docs`](https://angularjs.org/)  - this example can be found in the docs
* [`Angular 1 UI-Router Example`](https://github.com/drewpchannel/simple-angular-router-example)
* [`Angular 1 Counter Example`](https://github.com/drewpchannel/angular-counter-example)

### How to use:

Starting with a simple index.html and app.js

######In app.js
  add var counterApp = angular.module('counterApp', []); to the body
   - this adds a new app, which allows you to create controllers
  add var counterApp.controller('counterController',
   - controllers can send and receive data from the html page

######In index.html
  I added the module to the body <body ng-app="counterApp">
  Inside the body, <div ng-controller="counterController"> is used

######back in app.js,
  where we left off at counterApp.controller('counterController',
  - ['$scope', function($scope) {  //this is added to pass information from the controller to the html
  - //the scope can be used like an object in JavaScipt
    $scope.count = 0;
    $scope.myFunc = function() {
        $scope.count++;


This should work for most things in angular.  ng-animate, ng-show, ng-if  will be used later on to display dynamic content