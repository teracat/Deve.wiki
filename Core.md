> **Note:** This documentation refers to Version 2.
> For the old Version 1 documentation, see the [Core v1](https://github.com/teracat/Deve/wiki/Core-v1).

Contains the embedded version of the IData implementation.

## Embedded vs Not Embedded

The Core instance can be shared to be used in Embedded Client projects.

- Embedded: the client will use the [MainCore](https://github.com/teracat/Deve/blob/main/Core/MainCore.cs) instance which will call every module Core implementation. This is used by Embedded Clients (see [Clients\Console\Program](https://github.com/teracat/Deve/blob/main/Clients/Console/Program.cs#L39) or [Clients\Service\Worker](https://github.com/teracat/Deve/blob/main/Clients/Service/Worker.cs#L33), both use [Clients\Common\SampleExecutorsClient](https://github.com/teracat/Deve/blob/main/Clients/Common/SampleExecutorsClient.cs#L17)).

> For example:  
> [MainCore](https://github.com/teracat/Deve/blob/main/Core/MainCore.cs) -> ICustomersData ([Customers.Core](https://github.com/teracat/Deve/blob/main/Modules/Customers/Core.cs)) -> ICountryData ([Countries.Core](https://github.com/teracat/Deve/blob/main/Modules/Customers/Countries/Core.cs)) -> [Countries.GetList.Handler](https://github.com/teracat/Deve/blob/main/Modules/Customers/Countries/GetList/Handler.cs) which gets called by the mediator  


- Not Embedded: all requests will be made from the Sdk project to the Api project, which will receive the request in the endpoint, and it will use the Core implementation in that feature to finally call the Handler.

> For example:  
> [MainSdk](https://github.com/teracat/Deve/blob/main/Sdk/MainSdk.cs) -> ICustomersData ([CustomersSdk](https://github.com/teracat/Deve/blob/main/Sdk/Customers/CustomersSdk.cs)) -> ICountryData ([CountrySdk](https://github.com/teracat/Deve/blob/main/Sdk/Customers/CountrySdk.cs)) -> Http call -> [Countries.GetList.Endpoint](https://github.com/teracat/Deve/blob/main/Modules/Customers/Countries/GetList/Endpoint.cs) -> ICountryData ([Countries.Core](https://github.com/teracat/Deve/blob/main/Modules/Customers/Countries/Core.cs)) -> [Countries.GetList.Handler](https://github.com/teracat/Deve/blob/main/Modules/Customers/Countries/GetList/Handler.cs) which gets called by the mediator  

The [Login.Handler](https://github.com/teracat/Deve/blob/main/Modules/Auth/Login/Handler.cs) will update the UserIdentity property in the [IUserIdentityService](https://github.com/teracat/Deve/blob/main/Common.Modules/Auth/UserIdentityService/IUserIdentityService.cs), so when in Embedded project, the [EmbeddedUserIdentityService](https://github.com/teracat/Deve/blob/main/Common.Modules/Auth/UserIdentityService/EmbeddedUserIdentityService.cs) will get updated and the user identity will be used in the following calls.

## [MainCore](https://github.com/teracat/Deve/blob/main/Core/MainCore.cs)

It implements the [IData](https://github.com/teracat/Deve/blob/main/Common/Data/IData.cs) interface.


