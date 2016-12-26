## **Why Karma?**

Karma is a direct product of the AngularJS team from struggling to test their own framework features with existing tools. As a result of this, they made Karma and rightly suggest it as their preferred test runner within the AngularJS documentation.

Aside from the initial setup and configuration your typical interaction with Karma will be to run **karma start** in a terminal window.

```js
   karma start (to view the testCases with their respective browsers)
```

## **Why Jasmine?**

Jasmine is a behavior-driven development framework for testing JavaScript code that plays very well with Karma. Similar to Karma, it’s also the recommended testing framework within the AngularJS **<a href="https://docs.angularjs.org/guide/unit-testing">documentation</a>**. Jasmine is also dependency free and doesn’t require a DOM. 

## **Commands to setup karma with jasmine framework:**
```js
   npm install gulp-karma --save-dev (karma in gulp).
   npm install jasmine-core --save-dev (jasmine framework).
   npm install karma-jasmine --save-dev (karma with jasmine framework).

 ```

## **Generating the config file after above mentioned commands:**
```js
 * karma init <optional-karma conf file name>
   or 
 * karma init
   
 * Which testing framework do you want to use?
   Press tab to list possible options. Enter to move to the next question.
   > jasmine

 * Do you want to use Require.js?
   This will add Require.js plugin.
   Press tab to list possible options. Enter to move to the next question.
   > no

 * Do you want to capture a browser automatically?
   Press tab to list possible options. Enter empty string to move to the next question.
   > Chrome
   > Firefox
   > PhantomJS
   >

 * What is the location of your source and test files?
   You can use glob patterns, eg. "js/*.js" or "test/**/*Spec.js".
   Press Enter to move to the next question.
   > *.js (location of your javascript files).
   > test/**/*.js (location of your testcase javascript files).
   > (add all the bower_components file path here one after another).
      ex: bower_components/angular/angular.js,
          bower_components/angular-mocks/angular-mocks.js

 * Should any of the files included by the previous patterns be excluded?
   You can use glob patterns, eg. "**/*.swp".
   Press Enter to move to the next question.
   >

 * Do you want Karma to watch all the files and run the tests on change?
   Press tab to list possible options.
   > yes


```

## **Installing required plugin to lahunch the browsers**
```js
   npm install karma-chrome-launcher --save-dev (required to launch Chrome).
   npm install karma-firefox-launcher --save-dev (required to launch Firefox).
   npm install karma-phantomjs-launcher --save-dev (required to launch PhantomJS).
```


## **Setting up  <b>basePath</b> in the karma.conf.js: **
```js
  basePath: ''    (If the karma.conf.js is in the <b>rootPath</b>)
  basePath: '../' (If the karma.conf.js is inside the <b>test</b> folder of the <b>rootPath</b>)
```