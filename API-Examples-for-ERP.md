# Overview

On this page you can find:
+ Exact ERP operations with parameters what coolOrange expects.
  + Look at ["API minimum functions"](https://github.com/coolOrangeLabs/powerGateTemplate/issues/97) there you can find a general overview and here below you can find more details for ERP developers.
+ Exact ERP properties


If you are the ERP Developer and ready for implementing the ERP API for coolOrange then:
1. Select first your technology for example "Webservices"
1. Read below the section on this technology.
   1. For any doubts ask the responsible coolOrange developer
1. When the ERP API is ready, then send coolOrange the test application, _[read "API sample application"](https://github.com/coolOrangeLabs/powerGateTemplate/issues/97)_
   1. The purpose is to verify the API operations against a running development or test system.


## Technology: REST webservices

We have created a public [Postman](https://www.postman.com/) collection to make it simple what we as coolOrange expect:
+ Read the [webservice documentation here](https://documenter.getpostman.com/view/449025/UUxzB87S)
+ To run the requests: [![Open in Postman the collection here](https://run.pstmn.io/button.svg)](https://app.getpostman.com/run-collection/449025-2a87fae5-a69a-44fa-b87e-8543f21a7688?action=collection%2Ffork&collection-url=entityId%3D449025-2a87fae5-a69a-44fa-b87e-8543f21a7688%26entityType%3Dcollection%26workspaceId%3Dada86f7b-de1a-46bd-9f82-5c9689139a8d)

### REST Authentication

We expect a [BASIC authentication](https://en.wikipedia.org/wiki/Basic_access_authentication):
+ In the Postman application the authentication is configurable via GUI, but at the end it sets the headers in each request:

![image](https://user-images.githubusercontent.com/36075173/135048951-bbedc268-8570-4b9d-8d55-c9eaaea282b4.png)

![image](https://user-images.githubusercontent.com/36075173/135049041-80d046af-88c1-4163-b1b3-911299539350.png)

### REST operations in Postman

You can select on the left side the different operations for items, boms and documents in Postman:
+ In `POST` _(Create)_ requests be aware of the `Auth`, `Headers` and `Body` tabs
+ In `PATCH` _(Update)_ requests be aware of the `Auth`, `Headers` and `Body` tabs
+ In `GET` _(Read)_ requests be aware of the `Auth` and `Headers` tabs

![image](https://user-images.githubusercontent.com/36075173/135065555-520129a0-943a-431e-aea5-3d4bd975e521.png)

## Technology: C# SDK

_If we get a .Net DLL for the ERP API, then we have prepared an interface of what we required._

Follow these steps to create your implementation of the interface:
1. Create a new solution in Visual Studio, the new project should have the following settings:
   1. Output Type: `Class Library`
   1. Target `.Net framework: 4.5`
   1. Platform Target: `Any CPU`
1. Reference the assembly powerGateServer.SDK ([download](https://github.com/coolOrangeLabs/powerGateTemplate/files/4831522/powerGateServer.SDK.zip))
1. Copy the interface and required types:
   1. [Interfaces](https://github.com/coolOrangeLabs/powerGateTemplate/tree/master/Files/powerGatePlugin/ErpServices/ErpManager/Interfaces)
   1. [Metadata](https://github.com/coolOrangeLabs/powerGateTemplate/tree/master/Files/powerGatePlugin/ErpServices/Metadata)
1. Create your implementation of `IErpManager`
1. **Very important:** Changes to the interface should be avoided, but if necessary, propose a new interface to coolOrange in order to approve it.