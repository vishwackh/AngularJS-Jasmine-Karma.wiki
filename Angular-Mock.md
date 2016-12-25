Common Methods used in Angular mock: <br/>
- **angular.mock.inject**<br/>
- **angular.mock.module**<br/>
- **angular.mock.value**<br/>
- **angular.mock.dump**<br/>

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