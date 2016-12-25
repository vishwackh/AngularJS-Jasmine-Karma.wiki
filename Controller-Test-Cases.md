### How to test Controller?
```js
    /* Controller Code */
    angular.module('calculatorApp', []).controller('CalculatorController', function CalculatorController($scope) {
      $scope.sum = function() {
        $scope.z = $scope.x + $scope.y;
      };
    });
    
    /* Test Code */
    describe('calculator', function () {
    
      beforeEach(module('calculatorApp'));
      var $controller;
      beforeEach(inject(function(_$controller_){
        $controller = _$controller_;
      }));
      describe('sum', function () {
        it('1 + 1 should equal 2', function () {
          var $scope = {};
          var controller = $controller('CalculatorController', { $scope: $scope });
          $scope.x = 1;
          $scope.y = 2;
          $scope.sum();
          expect($scope.z).toBe(3);
        }); 
      });
    });

```
Note: 
1) In controller function declaration should either be
```js
var vm =this;
vm.sum = function(){
}
```
or 
```js
$scope.sum = function(){
}
```
 for jasmine testing.

It cannot be normal javascript function
```js 
function sum(){
}
```
