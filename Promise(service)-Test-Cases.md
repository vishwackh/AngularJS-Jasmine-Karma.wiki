## Promise Concept:
Before going to Promise Test Case,let us go through some of the required concepts in order to test the Promise.

## $q concept: 
- A service that helps you run functions asynchronously, and use their return values (or exceptions) when they are done      
  processing.
- $q constructor which takes a **resolver** function as the first argument. 

```js
function asyncGreet(name) {
  // perform some asynchronous operation, resolve or reject the promise when appropriate.
  return $q(function(resolve, reject) {
    setTimeout(function() {
      if (okToGreet(name)) {
        resolve('Hello, ' + name + '!');
      } else {
        reject('Greeting ' + name + ' is not allowed.');
      }
    }, 1000);
  });
}

var promise = asyncGreet('Robin Hood');
promise.then(function(greeting) {
  alert('Success: ' + greeting);
}, function(reason) {
  alert('Failed: ' + reason);
});
```

## **The Deferred API:**
A new instance of deferred is constructed by calling **$q.defer()**.

The purpose of the deferred object is to expose the associated Promise instance as well as APIs that can be used for signaling the successful or unsuccessful completion, as well as the status of the task.

## **Methods:**
- <b>resolve(value)</b> – resolves the derived promise with the value. If the value is a rejection constructed via  
                          $q.reject, the promise will be rejected instead.
- <b>reject(reason)</b> – rejects the derived promise with the reason. This is equivalent to resolving it with a rejection 
                          constructed via $q.reject.
- <b>notify(value)</b> -  provides updates on the status of the promise's execution. This may be called multiple times 
                          before the promise is either resolved or rejected.

## Angular Promise: 

project you will find yourself dealing with a lot of callback functions and/or asynchronous calls to retrieve data from the back-end. To keep things smooth promises come to our rescue.

