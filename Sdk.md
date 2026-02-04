> **Note:** This documentation refers to Version 2.
> For the old Version 1 documentation, see the [Sdk v1](https://github.com/teracat/Deve/wiki/Sdk-v1).

Library used by the Clients to communicate with the Api.

### [EnvironmentType](https://github.com/teracat/Deve/blob/main/Sdk/EnvironmentType.cs)

The environments your SDKs can connect to. The following are provided:

- Staging: can be used for testing.
- Production: access to the real environment, no testing should be made with it.

### [InternalsVisibleTo](https://github.com/teracat/Deve/blob/main/Sdk/InternalsVisibleTo.cs)

This definitions allow Tests.Sdk project to have access to internal definitions of this project.

### [RequestAuthType](https://github.com/teracat/Deve/blob/main/Sdk/RequestAuthType.cs)

Defines which request authentication type will be used:

- None: no authentication included in the request.
- Default: default authentication will be used (Bearer).

### [RequestBuilder](https://github.com/teracat/Deve/blob/main/Sdk/RequestBuilder.cs)

Class used to create the request that will be sent to the API. Check the [BaseSdk](https://github.com/teracat/Deve/blob/main/Sdk/BaseSdk.cs) to see some sample.

### [AuthSdk](https://github.com/teracat/Deve/blob/main/Sdk/Auth/AuthSdk.cs)

Implements the [IAuthData](https://github.com/teracat/Deve/blob/main/Common/Auth/IAuthData.cs) interface, so it contains the _Login_ and _RefreshToken_ methods implementation.

### [BaseSdk](https://github.com/teracat/Deve/blob/main/Sdk/BaseSdk.cs)

Base class of all the classes in the Sdk project.

It contains the _JsonSerializerOptions_ which defines how the responses will be parsed and some helper methods to perform HTTP Get, Post, Put, Patch and Delete calls.

### [UriQuery](https://github.com/teracat/Deve/blob/main/Sdk/UriQuery.cs)

Helper class to format URL Query parameters and values.

### [LoggingHandlers](https://github.com/teracat/Deve/tree/main/Sdk/LoggingHandlers)

Used to see the requests sent and the responses received in the calls to the APIs.

- [BaseLoggingHandler](https://github.com/teracat/Deve/blob/main/Sdk/LoggingHandlers/BaseLoggingHandler.cs): base class for logging requests and responses.
- [ConsoleLoggingHandler](https://github.com/teracat/Deve/blob/main/Sdk/LoggingHandlers/ConsoleLoggingHandler.cs): see the requests and responses in the Console.
- [LogLoggingHandler](https://github.com/teracat/Deve/blob/main/Sdk/LoggingHandlers/LogLoggingHandler.cs): see the requests and responses in the Logs (more info in [Log Wiki](https://github.com/teracat/Deve/wiki/Common#log)).

### [SdkBuilder](https://github.com/teracat/Deve/blob/main/Sdk/SdkBuilder.cs)

Get an instance of the Sdk main class using the environment defined by the first argument.

You can pass a _HttpMessageHandler_ implementation to see the requests sent and the responses received.

### [MainSdk](https://github.com/teracat/Deve/blob/main/Sdk/MainSdk.cs)

ISdk implementation and main class used to access the Api. The ISdk interface inherits from IData.

It contains a property to get the Url that will be used for every environment.
