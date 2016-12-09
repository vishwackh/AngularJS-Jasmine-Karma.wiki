### **Jasmine Matchers**

* **toEqual** checks for equality, not necessarily the same object. 
```js
var a=10; 
expect(a).toEqual(10)
```

* **toBe** checks if two objects are the same. 
```js
var a=10,b=10; 
expect(a).toBe(b)
```
* toBeTruthy checks if a value is truthy (not just true ).
* toBeFalsy checks if a value is falsy (not just false ). 
* toContain checks if a value is inside another.
`  Var a= “Hello World”; `
  `expect(a).toContain(“World”)`
* toBeDefined() checks if a value is defined. 
* toBeUndefined() checks if a value is undefined. 
* toBeNull() checks if a value is null. 
* toBeCloseTo() checks decimal proximity.

https://github.com/JamieMason/Jasmine-Matchers