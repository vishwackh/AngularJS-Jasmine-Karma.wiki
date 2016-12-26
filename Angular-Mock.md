Common Methods used in Angular mock: <br/>
- **angular.mock.inject**<br/>
- **angular.mock.module**<br/>
- **angular.mock.dump**<br/>
- **Spies jasmine**<br/>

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

`It prettifies the code`
```

## **Spy(Spies)**:
Jasmine uses spies to mock asynchronous and synchronous function calls.  As with most mocking frameworks, you can set the externally observed behavior of the code you are mocking. 

```js
// Code under test
var MyApp = function () {
    var flag = false;
    
    var setFlag = function () {
        flag = true;
    };

    return {
        flag: flag,
        setFlag: setFlag
    };
};

// Specs
describe("Testing spies", function () {

    it("Should skip over the function being spied on", function () {
        // Arrange
        var myApp = new MyApp();
        spyOn(myApp, "setFlag");

        // Act
        // Should set flag to true, but it's spied on
        myApp.setFlag(); 
        
        // Assert
        // So the flag is still set to false
        expect(myApp.flag).toEqual(false);
    });

});
```
<div style="border:1px solid black">
- Edit the above code here: <h3><a href="https://jsfiddle.net/joewilson/cvo1nps5/?utm_source=website&utm_medium=embed&utm_campaign=cvo1nps5">Example</a></h3>.
</div>