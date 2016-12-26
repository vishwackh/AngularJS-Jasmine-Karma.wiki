## **Why Karma?**

Karma is a direct product of the AngularJS team from struggling to test their own framework features with existing tools. As a result of this, they made Karma and rightly suggest it as their preferred test runner within the AngularJS documentation.

Aside from the initial setup and configuration your typical interaction with Karma will be to run **karma start** in a terminal window.

```js
$karma start (to view the testCases with their respective browsers)
```

## **Why Jasmine?**

Jasmine is a behavior-driven development framework for testing JavaScript code that plays very well with Karma. Similar to Karma, it’s also the recommended testing framework within the AngularJS **<a href="https://docs.angularjs.org/guide/unit-testing">documentation</a>**. Jasmine is also dependency free and doesn’t require a DOM. 

## **Commands to follow to setup karma and its required plugins:**
```js
- **npm install gulp-karma --save-dev** (karma in gulp).
- **npm install jasmine-core --save-dev** (jasmine framework).
- **npm install karma-jasmine --save-dev** (karma with jasmine framework).

 ```