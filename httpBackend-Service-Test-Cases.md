```js
'use strict';

describe('Service: serviceName', function () {

    var serviceName, httpBackend;
    beforeEach(function () {
        angular.mock.module('portalSeedApp');
        inject(function ($httpBackend, serviceName) {
            serviceName= serviceName;
            httpBackend = $httpBackend;
        });
    });

    describe("Get Group List Service",function(){
      it("should exist",inject(function(serviceName){
        expect(serviceName).toBeDefined();
      }));

      it("checking for List",inject(function(serviceName){

        var apiURL = '';
        var getListUrl = apiURL + "getList/";
        var req_data = {'Id':ProviderName};



        var resultTestStatus = 'S0000';
        var resultActualStatus;

        httpBackend.whenPOST(getListUrl,data).respond(resultTestStatus);

        serviceName.getGroupList().then(function(response){
          resultActualStatus = response;
        });


        httpBackend.flush();

        expect(resultTestStatus).toEqual(resultActualStatus);
      }));

    });



});
```