## Checking test cases of filtered Input:

```js
app.filter('myUpperFilter', function() {
  return function(input) {
    return input.toUpperCase();
  };
});

describe('Testing myUpper Filter', function(){
  var myUpperFilter, $filter;
  
  beforeEach(function(){
    module('appmodule');
    inject(function($injector){
      // append Filter to the filter name
      myUpperFilter = $injector.get('myUpperFilter');
      
      // usign $filter Provider
      $filter = $injector.get('$filter');
    });
  });
  
  it('should uppercase input', function(){
    expect(myUpperFilter('Home')).toEqual('HOME');
    // using $filter
    expect($filter('myUpper')('Home')).toEqual('HOME');
  })
})
```