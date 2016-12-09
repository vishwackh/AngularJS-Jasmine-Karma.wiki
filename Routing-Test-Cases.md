### How to test Routing?

          /* Router */
      ```js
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
        });

       /* Test Case */

      describe('App UI Routing', function() {
	var $state;

	// load the controller's module
	beforeEach(module('portalSeedApp'));

	// Initialize the controller and a mock scope
	beforeEach(inject(function($injector) {
		$state = $injector.get('$state');
		// place here mocked dependencies
		// spyOn(state, 'go');
	}));

	// Login State
	describe("Checking Login Routing", function() {

		var state;

		it("should have the correct URL", function() {
			state = $state.get('login');
			expect(state.url).toEqual('/login');
		});

		it("should have the correct template", function() {
			expect(state.templateUrl).toEqual('modules/login/views/login.html');
		});

		it("should have the correct URL", function() {
			expect(state.controller).toEqual('loginCtrl');
		});

	});
    ```