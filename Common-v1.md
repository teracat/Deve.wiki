> **Note:** This documentation refers to Version 1.
> For the updated Version 2 documentation, see [Common](https://github.com/teracat/Deve/wiki/Common).

Library used in all the other projects with definitions and methods that are common.

## Constants

There are two classes which defines constants:

- [Constants](https://github.com/teracat/Deve/blob/main/Common/Constants.cs): define constants that can be used in any project (for example, the languages available).
- [ApiConstants](https://github.com/teracat/Deve/blob/main/Common/ApiConstants.cs): contains constants used by the API and SDK projects (for example: the URL to access the APIs from SDK or the paths and methods used for the communication).

## [Utils](https://github.com/teracat/Deve/blob/main/Common/Utils.cs)

Contains methods that can be used in any project. For example, some methods to generate the Result that is returned by every method in DataSource, Core, API and SDK.

## [IDataCommon](https://github.com/teracat/Deve/blob/main/Common/Data/IDataCommon.cs)

Base interface for _IData_ in the Internal and External projects. These will have to be implemented in Core, Api and Sdk projects.

For example, it includes the IAuthenticate which is used to Login.

## [Model](https://github.com/teracat/Deve/tree/main/Common/Model)

Includes classes definitions that can be used in any project. For example: the ClientBasic that is used from both Internal and External implementations.

It also includes the different results that the projects can return in every method execution:

- [Result](https://github.com/teracat/Deve/blob/main/Common/Model/Result/Result.cs): basic result type with error information and if the execution succeeded.
- [ResultGet](https://github.com/teracat/Deve/blob/main/Common/Model/Result/ResultGet.cs): inherits from Result and adds the Data property to get the information that method returns.
- [ResultGetList](https://github.com/teracat/Deve/blob/main/Common/Model/Result/ResultGetList.cs): inherits from Result and adds some extra properties to get a list of objects which can be limited to a maximum number of items (based on the Limit property of the request).

The enum [ResultErrorType](https://github.com/teracat/Deve/blob/main/Common/Model/Result/ResultErrorType.cs) contains the different error types the method executions can contain. If you add a new type, you should also all it to the [Resources](https://github.com/teracat/Deve/tree/main/Common/Resources) so it can return the error message depending on the request language.

## [Criteria](https://github.com/teracat/Deve/tree/main/Common/Criteria)

Classes to define the filters to apply when a Get method is invoked. In the Common you add the Criteria used in both External and Internal projects.

You can see a sample in [Common\Criteria\CriteriaClientBasic](https://github.com/teracat/Deve/blob/main/Common/Criteria/CriteriaClientBasic.cs).

## [Localize](https://github.com/teracat/Deve/tree/main/Common/Localize)

[ErrorLocalize](https://github.com/teracat/Deve/blob/main/Common/Localize/ErrorLocalize.cs) is used to return the error description for a [ResultErrorType](https://github.com/teracat/Deve/blob/main/Common/Model/Result/ResultErrorType.cs) in the preferred language using the [ErrorTypesResource](https://github.com/teracat/Deve/blob/main/Common/Resources/ErrorTypesResource.resx).


## [Log](https://github.com/teracat/Deve/tree/main/Common/Logging/Log.cs)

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