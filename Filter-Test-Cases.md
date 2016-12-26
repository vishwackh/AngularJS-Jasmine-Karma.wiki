## Checking test cases of filtered Input:

```js
app.filter('myUpper', function() {
  return function(input) {
    return input.toUpperCase();
  };
});
```