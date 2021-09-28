# Overview

In this page you can find:
+ Exact ERP operations what coolOrange expects with parameters.
  + [Here "API minimum functions"]() you can find only a general overview, but here more detailed!
+ Exact ERP properties


If you are the ERP Developer and ready for implementing the ERP API for coolOrange then:
1. Select first your technology for example "Webservices"
1. Read below the section of this technology.

## REST webservices

To make it simple what we as coolOrange expect, we created a public accessible Postman collection:
+ 

### REST Authentication

We expect [BASIC authentication](https://en.wikipedia.org/wiki/Basic_access_authentication):
![image](https://user-images.githubusercontent.com/36075173/135048951-bbedc268-8570-4b9d-8d55-c9eaaea282b4.png)

In POSTMAN its configurable via GUI but at the end it sets the following headers in each request:
![image](https://user-images.githubusercontent.com/36075173/135049041-80d046af-88c1-4163-b1b3-911299539350.png)




## C#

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