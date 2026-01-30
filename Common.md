> **Note:** This documentation refers to Version 2.
> For the old Version 1 documentation, see the [Common v1](https://github.com/teracat/Deve/wiki/Common-v1).

Library used in all the other projects with definitions and methods that are common.

## Constants

There are two classes which defines constants:

- [Constants](https://github.com/teracat/Deve/blob/main/Common/Constants.cs): define constants that can be used in any project (for example, the languages available).
- [SdkConstants](https://github.com/teracat/Deve/blob/main/Sdk/SdkConstants.cs): contains constants used by the SDK project (for example: the URL to access the APIs from SDK or the paths and methods used for the communication).
- ModuleConstants: each module has its own Constants file (for example: [CustomersConstants](https://github.com/teracat/Deve/blob/main/Common/Customers/CustomersConstants.cs))

## [Utils](https://github.com/teracat/Deve/blob/main/Common/Utils.cs)

Contains methods that can be used in any project.

## [IData](https://github.com/teracat/Deve/blob/main/Common/Data/IData.cs)

Interface used to access all the methods. It will contain a property for every module which will have its own interface.

For example, it includes the [IAutData](https://github.com/teracat/Deve/blob/main/Common/Auth/IAuthData.cs) which is used to Login.

## [Dto](https://github.com/teracat/Deve/tree/main/Common/Dto)

It includes the different results that the projects can return in every method execution:

- [IResult](https://github.com/teracat/Deve/blob/main/Common/Dto/Responses/Results/IResult.cs): interface that must be implemented by all the Result classes.
- [Result](https://github.com/teracat/Deve/blob/main/Common/Dto/Responses/Results/Result.cs): basic result type with error information and if the execution succeeded.
- [ResultGet](https://github.com/teracat/Deve/blob/main/Common/Dto/Responses/Results/ResultGet.cs): adds the Data property to get the information that method returns.
- [ResultGetList](https://github.com/teracat/Deve/blob/main/Common/Dto/Responses/Results/ResultGetList.cs): adds some extra properties to get a list of objects which can be limited to a maximum number of items (based on the Limit property of the request).

The enum [ResultErrorType](https://github.com/teracat/Deve/blob/main/Common/Dto/Responses/Results/ResultErrorType.cs) contains the different error types the method executions can contain. If you add a new type, you should also all it to the [Resources](https://github.com/teracat/Deve/tree/main/Common/Resources) so it can return the error message depending on the request language.

## Requests & Responses

Classes to define the request and response of every method are in every module folder.

You can see a sample in [Common\Customers\Countries](https://github.com/teracat/Deve/tree/main/Common/Customers/Countries).

## [Localize](https://github.com/teracat/Deve/tree/main/Common/Localize)

[ErrorLocalize](https://github.com/teracat/Deve/blob/main/Common/Localize/ErrorLocalize.cs) is used to return the error description for a [ResultErrorType](https://github.com/teracat/Deve/blob/main/Common/Model/Result/ResultErrorType.cs) in the preferred language using the [ErrorTypesResource](https://github.com/teracat/Deve/blob/main/Common/Resources/ErrorTypesResource.resx).


## [Log](https://github.com/teracat/Deve/blob/main/Common/Logging/Log.cs)

The Log class allows to generate logs in any project, you just need to add the Providers you want to use.

There are some basic providers included in the Common library:

- [Console](https://github.com/teracat/Deve/blob/main/Common/Logging/LogProviderConsole.cs): it can be added using this code: `Log.Providers.AddConsole();`
- [Debug](https://github.com/teracat/Deve/blob/main/Common/Logging/LogProviderDebug.cs): it can be added using this code: `Log.Providers.AddDebug();`
- [Trace](https://github.com/teracat/Deve/blob/main/Common/Logging/LogProviderTrace.cs): it can be added using this code: `Log.Providers.AddTrace();`

There are some extra Log providers that require additional Nugget packages:

- [Log4net](https://github.com/teracat/Deve/blob/main/Extra/Log.Log4net/LogProviderLog4net.cs): it can be added using this code (after adding the project [Extra/Log.Log4net](https://github.com/teracat/Deve/tree/main/Extra/Log.Log4net) as a reference): `Log.Providers.AddLog4net();`
- [NLog](https://github.com/teracat/Deve/blob/main/Extra/Log.NLog/LogProviderNLog.cs): it can be added using this code (after adding the project [Extra/Log.NLog](https://github.com/teracat/Deve/tree/main/Extra/Log.NLog) as a reference): `Log.Providers.AddNLog();`
- [NetCore](https://github.com/teracat/Deve/blob/main/Extra/Log.NetCore/LogProviderNetCore.cs): it can be added using this code (after adding the project [Extra/Log.NetCore](https://github.com/teracat/Deve/tree/main/Extra/Log.NetCore) as a reference): `Log.Providers.AddNetCore(logger);`
- [SeriLog](https://github.com/teracat/Deve/blob/main/Extra/Log.Serilog/LogProviderSerilog.cs): it can be added using this code (after adding the project [Extra/Log.Serilog](https://github.com/teracat/Deve/tree/main/Extra/Log.Serilog) as a reference): `Log.Providers.AddSerilog();`

To log some message, you can do it like this:

- Debug: `Log.Debug("Some text");`
- Error: `Log.Error("Some text");`
- Exception: `Log.Error(ex);`

You can also include arguments in log messages. Depending on the logging provider, these arguments may be processed (e.g., structured logging) or simply replaced in the message string:

- Debug: `Log.Debug("Some text with {Argument}", "Value");`
- Error: `Log.Error("Some text with {Argument}", "Value");`


This messages with be sent to all the providers registered in _Log.Providers_.