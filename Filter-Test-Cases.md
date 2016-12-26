## Checking test cases of filtered Input:

```js
app.filter('myUpper', function() {
  return function(input) {
    return input.toUpperCase();
  };
});
```

Filters can be injected using their registered name on the angular DI engine, like myUpperFilter(input, [arguments]), or if we want to test many filters we can inject the $filter Provider once and instantiate each filter using their name, like $filter(‘myUpper’)(input, [arguments]).


```js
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