Common Methods used in Angular mock: <br/>
- **angular.mock.inject**<br/>
- **angular.mock.module**<br/>
- **angular.mock.value**<br/>
- **angular.mock.dump**<br/>

## **angular.mock.module**
```js
beforeEach(function(){
   angular.mock.module(function($provide) {
	$provide.value('discountPercentage', 0.10);
    });
});
```