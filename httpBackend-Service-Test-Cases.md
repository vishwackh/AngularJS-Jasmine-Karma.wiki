```js
'use strict';

describe('Service: departmentSrvc', function () {

    var departmentSrvc, httpBackend, ENV;
    beforeEach(function () {
        angular.mock.module('portalSeedApp');
        inject(function ($httpBackend, departmentSrvc, _ENV_) {
            departmentSrvc = departmentSrvc;
            httpBackend = $httpBackend;
            ENV = _ENV_;
        });
    });

    describe("Get Group List Service",function(){
      it("should exist",inject(function(departmentSrvc){
        expect(departmentSrvc).toBeDefined();
      }));

      it("checking for getGroupList",inject(function(departmentSrvc,ENV){

        var apiURL = ENV.apiUrl;
        var groupListUrl = apiURL + "group/provider/groups/v1";
        var req_paylod = {'serviceProviderId':ENV.serviceProviderName};



        var resultTestStatus = 'S0000';
        var resultActualStatus;

        httpBackend.whenPOST(groupListUrl,req_paylod).respond(resultTestStatus);

        departmentSrvc.getGroupList().then(function(response){
          resultActualStatus = response;
        });


        httpBackend.flush();

        expect(resultTestStatus).toEqual(resultActualStatus);
      }));

    });

    describe("Get Department List Details Service",function(){
      it("checking for getDepartmentListDetails",inject(function(departmentSrvc,ENV){

        var apiURL = ENV.apiUrl;
        var groupListUrl = apiURL + "group/department/getlist/v1";

        var data = { groupId:"DevZone-4",includeEnterpriseDepartments:"true",serviceProviderId:"bsft-connect" };
        // var data = {};
        var resultTestStatus = 'S0000';
        var resultActualStatus;

        httpBackend.whenPOST(groupListUrl,data).respond(resultTestStatus);

        departmentSrvc.getDepartmentListDetails(data).then(function(response){
          resultActualStatus = response;
        });

        httpBackend.flush();
        expect(resultTestStatus).toEqual(resultActualStatus);

      }));

    });

    describe("Create Department Service",function(){
      it("check to Create",inject(function(departmentSrvc,ENV){

        var apiURL = ENV.apiUrl;
        var groupListUrl = apiURL + "group/department/add/v1";

        var data = {
                      callingLineIdName:"Dev Team One",
                      departmentName:"Akshay",
                      groupId:"DevZone-4",
                      serviceProviderId:"bsft-connect"
                    };
        // var data = {};
        var resultTestStatus = 'S0000';
        var resultActualStatus;

        httpBackend.whenPOST(groupListUrl,data).respond(resultTestStatus);

        departmentSrvc.create(data).then(function(response){
          resultActualStatus = response.data;
        });

        httpBackend.flush();
        expect(resultTestStatus).toEqual(resultActualStatus);

      }));


      describe("Get Department Service",function(){
        it("check to Get existing Department",inject(function(departmentSrvc,ENV){

          var apiURL = ENV.apiUrl;
          var groupListUrl = apiURL + "group/department/get/v1";

          var data = {
                        departmentName:"Akshay12",
                        groupId:"DevZone-4",
                        serviceProviderId:"bsft-connect"
                      };
          // var data = {};
          var resultTestStatus = 'S0000';
          var resultActualStatus;

          httpBackend.whenPOST(groupListUrl,data).respond(resultTestStatus);

          departmentSrvc.get(data).then(function(response){
            resultActualStatus = response;
          });

          httpBackend.flush();
          expect(resultTestStatus).toEqual(resultActualStatus);

        }));

      });


      describe("Update Department Service",function(){
        it("check to update existing Department",inject(function(departmentSrvc,ENV){

          var apiURL = ENV.apiUrl;
          var groupListUrl = apiURL + "group/department/update/v1";

          var data = {
                      callingLineIdName:"Dev Team",
                      departmentName:"Akshay12",
                      groupId:"DevZone-4",
                      newDepartmentName:"Akshay123",
                      serviceProviderId:"bsft-connect"
                     };
          // var data = {};
          var resultTestStatus = 'S0000';
          var resultActualStatus;

          httpBackend.whenPOST(groupListUrl,data).respond(resultTestStatus);

          departmentSrvc.update(data).then(function(response){
            resultActualStatus = response.data;
          });

          httpBackend.flush();
          expect(resultTestStatus).toEqual(resultActualStatus);

        }));

      });

      describe("Delete Department Service",function(){
        it("check to delete existing Department",inject(function(departmentSrvc,ENV){

          var apiURL = ENV.apiUrl;
          var groupListUrl = apiURL + "group/department/delete/v1";

          var data = {
                      passDeptName:"Akshay123"
                     };

          var resultTestStatus = 'S0000';
          var resultActualStatus;

          httpBackend.whenPOST(groupListUrl,data).respond(resultTestStatus);

          departmentSrvc.deleteDepartment(data).then(function(response){
            resultActualStatus = response;
          });

          httpBackend.flush();
          expect(resultTestStatus).toEqual(resultActualStatus);

        }));

      });

    });

});
```