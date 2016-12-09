### How to test Routing?

          /* Router */
       app.config(function($stateProvider, $urlRouterProvider, JS_REQUIRES) {
        // Default Route when Page not defined in setup
        $urlRouterProvider.otherwise('login');
        $stateProvider
        .state('login', {
            url: "/login",
            templateUrl: "modules/login/views/login.html",
            resolve: loadSequence('login', 'loginSvc'),
            controller: 'loginCtrl',
            controllerAs: 'login',
        })