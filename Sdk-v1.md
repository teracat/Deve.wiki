> **Note:** This documentation refers to Version 1.
> For the updated Version 2 documentation, see [Sdk](https://github.com/teracat/Deve/wiki/Sdk).

Library used by the Clients to communicate with the Api.

## [Common](https://github.com/teracat/Deve/tree/main/Common.Sdk)

Project where common definitions are created for both Internal and External projects.

### [ISdkCommon](https://github.com/teracat/Deve/blob/main/Common.Sdk/ISdkCommon.cs)

Definitions available in all Sdk implementations (External & Internal).

### [EnvironmentType](https://github.com/teracat/Deve/blob/main/Common.Sdk/EnvironmentType.cs)

The environments your SDKs can connect to. The following are provided:

- Staging: can be used for testing.
- Production: access to the real environment, no testing should be made with it.

### [InternalsVisibleTo](https://github.com/teracat/Deve/blob/main/Common.Sdk/InternalsVisibleTo.cs)

This definitions allow Internal.Sdk and External.Sdk projects to have access to internal definitions of this project.

### [RequestAuthType](https://github.com/teracat/Deve/blob/main/Common.Sdk/RequestAuthType.cs)

Defines which request authentication type will be used:

- None: no authentication included in the request.
- Default: default authentication will be used (Bearer).

### [RequestBuilder](https://github.com/teracat/Deve/blob/main/Common.Sdk/RequestBuilder.cs)

Class used to create the request that will be sent to the API. Check the [SdkBase](https://github.com/teracat/Deve/blob/main/Common.Sdk/SdkBase.cs) to see some sample.

### [SdkAuth](https://github.com/teracat/Deve/blob/main/Common.Sdk/SdkAuth.cs)

Implements the [IAuthenticate](https://github.com/teracat/Deve/blob/main/Common/Authenticate/IAuthenticate.cs) interface, so it contains the _Login_ and _RefreshToken_ methods implementation.

### [SdkBase](https://github.com/teracat/Deve/blob/main/Common.Sdk/SdkBase.cs)

Base class of all the classes in the SDKs projects.

It contains the _JsonSerializerOptions_ which defines how the responses will be parsed and some helper methods to perform HTTP Get, Post, Put and Delete calls.

### [SdkMainBase](https://github.com/teracat/Deve/blob/main/Common.Sdk/SdkMainBase.cs)

Base class from the SdkMain implementations in Internal and External projects.

### [UriQuery](https://github.com/teracat/Deve/blob/main/Common.Sdk/UriQuery.cs)

Helper class to format URL Query parameters and values.

### [LoggingHandlers](https://github.com/teracat/Deve/tree/main/Common.Sdk/LoggingHandlers)

Used to see the requests sent and the responses received in the calls to the APIs.

- [LoggingHandlerBase](https://github.com/teracat/Deve/blob/main/Common.Sdk/LoggingHandlers/LoggingHandlerBase.cs): base class for logging requests and responses.
- [LoggingHandlerConsole](https://github.com/teracat/Deve/blob/main/Common.Sdk/LoggingHandlers/LoggingHandlerConsole.cs): see the requests and responses in the Console.
- [LoggingHandlerLog](https://github.com/teracat/Deve/blob/main/Common.Sdk/LoggingHandlers/LoggingHandlerLog.cs): see the requests and responses in the Logs (more info in [Log Wiki](https://github.com/teracat/Deve/wiki/Common#log)).



## [External Sdk](https://github.com/teracat/Deve/tree/main/External/Sdk)

SDK to be used by External projects.

### [ISdk](https://github.com/teracat/Deve/blob/main/External/Sdk/ISdk.cs)

Sdk definitions available only for External use. It inherits from [External\IData](https://github.com/teracat/Deve/blob/main/External/Common/Data/IData.cs) and [ISdkCommon](https://github.com/teracat/Deve/blob/main/Common.Sdk/ISdkCommon.cs).

### [InternalsVisibleTo](https://github.com/teracat/Deve/blob/main/External/Sdk/InternalsVisibleTo.cs)

Its internal definitions can also be used in the [Internal.Sdk](https://github.com/teracat/Deve/tree/main/Internal/Sdk) project.

### [SdkBaseGet](https://github.com/teracat/Deve/blob/main/External/Sdk/SdkBaseGet.cs)

Base class used when only Get methods are needed.

### [SdkFactory](https://github.com/teracat/Deve/blob/main/External/Sdk/SdkFactory.cs)

Get an instance of the Sdk main class using the environment defined by the first argument.

You can pass a [LoggingHandlerBase](https://github.com/teracat/Deve/blob/main/Common.Sdk/LoggingHandlers/LoggingHandlerBase.cs) implementation to see the requests sent and the responses received.

### [SdkMain](https://github.com/teracat/Deve/blob/main/External/Sdk/SdkMain.cs)

ISdk implementation and main class used to access the External API.

It contains a property to get the Url that will be used for every environment.


## [Internal Sdk](https://github.com/teracat/Deve/tree/main/Internal/Sdk)

SDK to be used by Internal projects.

### [ISdk](https://github.com/teracat/Deve/blob/main/Internal/Sdk/ISdk.cs)

Sdk definitions available only for Internal use. It inherits from [Internal\IData](https://github.com/teracat/Deve/blob/main/Internal/Common/Data/IData.cs) and [ISdkCommon](https://github.com/teracat/Deve/blob/main/Common.Sdk/ISdkCommon.cs).

### [SdkBaseAll](https://github.com/teracat/Deve/blob/main/Internal/Sdk/SdkBaseAll.cs)

Base class used when Get, Add, Update and Delete methods are needed.

It inherits from [External.Sdk.SdkBaseGet](https://github.com/teracat/Deve/blob/main/External/Sdk/SdkBaseGet.cs).

### [SdkFactory](https://github.com/teracat/Deve/blob/main/Internal/Sdk/SdkFactory.cs)

Get an instance of the Sdk main class using the environment defined by the first argument.

You can pass a [LoggingHandlerBase](https://github.com/teracat/Deve/blob/main/Common.Sdk/LoggingHandlers/LoggingHandlerBase.cs) implementation to see the requests sent and the responses received.

### [SdkMain](https://github.com/teracat/Deve/blob/main/Internal/Sdk/SdkMain.cs)

ISdk implementation and main class used to access the Internal API.

It contains a property to get the Url that will be used for every environment.

### [SdkStats](https://github.com/teracat/Deve/blob/main/Internal/Sdk/SdkStats.cs)

Class to show how to define some extra method which doesn't use the SdkBaseGet or the SdkBaseAll as the base class. It uses the [Common.Sdk\SdkBase](https://github.com/teracat/Deve/blob/main/Common.Sdk/SdkBase.cs) as the base class.

## Use cases

**Methods used in both SDKs (Internal and External)**

Create the class in the [Common.Sdk](https://github.com/teracat/Deve/tree/main/Common.Sdk) project.

See the class [SdkAuth](https://github.com/teracat/Deve/blob/main/Common.Sdk/SdkAuth.cs).

**Methods used in the External project**

Define them in the [External\Common\Data\IData](https://github.com/teracat/Deve/blob/main/External/Common/Data/IData.cs) interface and add the implementation in the SdkMain.

To see a sample, check the properties in the [External\Sdk\SdkMain](https://github.com/teracat/Deve/blob/main/External/Sdk/SdkMain.cs) class.

**Methods used in the Internal project**

Define them in the [Internal\Common\Data\IData](https://github.com/teracat/Deve/blob/main/Internal/Common/Data/IData.cs) interface and add the implementation in the SdkMain.

To see a sample, check the properties in the [Internal\Sdk\SdkMain](https://github.com/teracat/Deve/blob/main/Internal/Sdk/SdkMain.cs) class.

**Method that don't use the DataGet or DataAll**

Create your custom interface in [External\Common\Data](https://github.com/teracat/Deve/tree/main/External/Common/Data) or [Internal\Common\Data](https://github.com/teracat/Deve/tree/main/Internal/Common/Data) and implement it creating a new class that inherits from [Common.Sdk\SdkBase](https://github.com/teracat/Deve/blob/main/Common.Sdk/SdkBase.cs).

Then add it to the IData interface and the implementation in the SdkMain class.

The IData and SdkMain to add the method will depend on whether you want it in the Internal or External SDK. If in both, then add it to the [IDataCommon](https://github.com/teracat/Deve/blob/main/Common/Data/IDataCommon.cs) interface instead.

Check the [Internal\Sdk\SdkStats](https://github.com/teracat/Deve/blob/main/Internal/Sdk/SdkStats.cs) to see a sample.