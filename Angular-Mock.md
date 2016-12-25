Common Methods used in Angular mock: <br/>
- **angular.mock.inject**<br/>
- **angular.mock.module**<br/>
- **angular.mock.dump**<br/>

## **angular.mock.inject**
```js
var myApp = angular.module('myApp', []);

myApp.factory('greet', function (name) {
    return function () {
        return 'Hi ' + name + '!';
    };
});
myApp.value('name', 'example');

describe('Test the angular mock module',function(){
   beforeEach(function(){
       angular.mock.module('myApp');
   });

   it('Test the angular mock inject',inject(function(){
          angular.mock.inject(function ($injector) {
            var greet = $injector.get('greet');
            expect(greet()).toBe('Hi example!');
        });
    }));
});
```


## **angular.mock.module**
```js
describe('Test the angular mock module',function(){
   beforeEach(function(){
      angular.mock.module({
         'customerService': { getCustomerIds: function() { return [4,5,6];  }  }
      });
   });

   it('testing the customerService',inject(function(customerService){
        expect(customerService.getCustomerIds()).toBe([4,5,6]);
    }));
});
```

## **angular.mock.dump**
```js
describe('Test the angular mock dump',function(){
   it('testing the dump of $scope variable',function(){
        var $scope = {};
    $scope.value1 = 'Akshay';
    $scope.value2 = 'Vishwanath';

    var prettier = angular.mock.dump($scope);
    console.log(prettier);
    });
});


Result:
 {
  "value1": "Akshay",
  "value2": "Vishwanath"
 }

`
***
It prettifies the code`
```
***

***

***

***

***

***

***
