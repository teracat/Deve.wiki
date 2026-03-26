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


## [Log](https://github.com/teracat/Deve/tree/main/Common/Logging)

The ILog interface is used to log messages in any project, you just need to inject the implementation you want to use.

There are some basic providers included in the Common library:

- [Multi](https://github.com/teracat/Deve/blob/main/Common/Logging/MultiLog.cs): it allows to log the messages to different log providers. You can add them creating a new instance of MultiLog and then using the method to add every provider. Check the following lines to see some examples.
- [Console](https://github.com/teracat/Deve/blob/main/Common/Logging/ConsoleLog.cs): it can be added using this code: `multiLog.AddConsole();`
- [Debug](https://github.com/teracat/Deve/blob/main/Common/Logging/DebugLog.cs): it can be added using this code: `multiLog.AddDebug();`
- [Trace](https://github.com/teracat/Deve/blob/main/Common/Logging/TraceLog.cs): it can be added using this code: `multiLog.AddTrace();`

There are some extra Log providers that require additional Nugget packages:

- [Log4net](https://github.com/teracat/Deve/blob/main/Extra/Log.Log4net/Log4NetLog.cs): it can be added using this code (after adding the project [Extra/Log.Log4net](https://github.com/teracat/Deve/tree/main/Extra/Log.Log4net) as a reference): `multiLog.AddLog4net();`
- [NLog](https://github.com/teracat/Deve/blob/main/Extra/Log.NLog/NLogLog.cs): it can be added using this code (after adding the project [Extra/Log.NLog](https://github.com/teracat/Deve/tree/main/Extra/Log.NLog) as a reference): `multiLog.AddNLog();`
- [NetCore](https://github.com/teracat/Deve/blob/main/Extra/Log.NetCore/NetCoreLog.cs): it can be added using this code (after adding the project [Extra/Log.NetCore](https://github.com/teracat/Deve/tree/main/Extra/Log.NetCore) as a reference): `multiLog.AddNetCore(logger);`
- [SeriLog](https://github.com/teracat/Deve/blob/main/Extra/Log.Serilog/SerilogLog.cs): it can be added using this code (after adding the project [Extra/Log.Serilog](https://github.com/teracat/Deve/tree/main/Extra/Log.Serilog) as a reference): `multiLog.AddSerilog();`
- [Sentry](https://github.com/teracat/Deve/blob/main/Extra/Diagnostics.Sentry/SentryLog.cs): it can be added using this code (after adding the project [Extra/Diagnostics.Sentry](https://github.com/teracat/Deve/tree/main/Extra/Diagnostics.Sentry) as a reference): `multiLog.AddSentry();`

MultiLog is the default class used as the ILog implementation, but you can change it to use any of the providers available (or create your own implementation). MultiLog and all the other classes implement the interface ILog, so they all can be used.

To log some message, you can do it like this:

- Debug: `log.Debug("Some text");`
- Error: `log.Error("Some text");`
- Exception: `log.Error(ex);`

You can also include arguments in log messages. Depending on the logging provider, these arguments may be processed (e.g., structured logging) or simply replaced in the message string:

- Debug: `log.Debug("Some text with {Argument}", "Value");`
- Error: `log.Error("Some text with {Argument}", "Value");`


## [Cache](https://github.com/teracat/Deve/blob/main/Common/Cache/)

The **Common** project in Deve includes built-in support for caching to optimize performance and reduce redundant data access operations. This is particularly useful when certain data does not change frequently and can be reused across requests.

### ICache Interface

All cache implementations in Deve follow the [`ICache`](https://github.com/teracat/Deve/blob/main/Common/Cache/ICache.cs) interface. This interface defines the basic contract for a cache service:

- `TryGet<T>(key, out value)`: Attempts to retrieve a cached value.
- `Set<T>(key, value)`: Stores a value.
- `Set<T>(string key, T value, TimeSpan? expiry)`: Stores a value with an optional expiration time.
- `Remove(key)`: Removes a specific key from the cache.
- `DefaultExpiry`: Optional default expiration if none is provided.

This abstraction allows switching between different caching strategies without changing the code that uses the cache.

### Available Implementations

#### SimpleInMemoryCache

This implementation stores data in a thread-safe `ConcurrentDictionary` and supports **automatic cleanup** of expired entries using a `Timer`.

- **Best for:** Lightweight applications and development/testing scenarios.
- **Note:** Cached data is lost when the application restarts.
- **Default behavior:** 5-minute expiration with cleanup every 5 minutes.

[Common\Cache\SimpleInMemoryCaches](https://github.com/teracat/Deve/blob/main/Common/Cache/SimpleInMemoryCache.cs)

#### InMemoryCache (Microsoft.Extensions.Caching.Memory)

This implementation uses the .NET built-in `MemoryCache` for better control over expiration policies and memory usage.

- **Best for:** ASP.NET Core apps or any production app that needs in-memory caching.
- **Customizable:** Supports configuration via `MemoryCacheOptions`.

[Extra\Cache.Memory\InMemoryCache](https://github.com/teracat/Deve/blob/main/Extra/Cache.Memory/InMemoryCache.cs)

#### RedisCache

This implementation uses **Redis** as the backing cache, allowing distributed caching in multi-instance environments.

- **Best for:** Scalable and cloud-based deployments.
- **Serialization:** Uses `System.Text.Json`.
- **Logging & configuration:** Supports custom config and logs via `StackExchange.Redis`.

[Extra\Cache.Redis\RedisCache](https://github.com/teracat/Deve/blob/main/Extra/Cache.Redis/RedisCache.cs)

### Integration

You can see a sample in [Modules\Customers\Clients\GetById\Handler](https://github.com/teracat/Deve/blob/main/Modules/Customers/Clients/GetById/Handler.cs).

```csharp
var cacheKey = Utils.GetCacheKeyForType<ClientResponse>(request.Id);
if (cache.TryGet(cacheKey, out ClientResponse value))
{
    return Result.OkGet(value);
}
```

...

cache.Set(cacheKey, response);
```

When a Client is updated or deleted, the client response data is deleted from the Cache. You can see it in [Modules\Customers\Clients\Notifications\ClientUpdatedDeletedHandler](https://github.com/teracat/Deve/blob/main/Modules/Customers/Clients/Notifications/ClientUpdatedDeletedHandler.cs)

```csharp
var cacheKey = Utils.GetCacheKeyForType<ClientResponse>(id);
cache.Remove(cacheKey);
```


## [Shield](https://github.com/teracat/Deve/tree/main/Common.Modules/Shield)

It's used to protect the Login and RefreshToken methods from being used an unlimited number of times.

### [ShieldMain](https://github.com/teracat/Deve/blob/main/Common.Modules/Shield/ShieldMain.cs)

Class that implements the protection of a method call to a maximum number of attempts.

It keeps in-memory information about the protected calls made from an origin identified by the OriginId in the [DataOptions](https://github.com/teracat/Deve/blob/main/Common/Data/DataOptions.cs). This in-memory information is removed after some time using a Timer.

Check the [Modules\Auth\Login\Handler](https://github.com/teracat/Deve/blob/main/Modules/Auth/Login/Handler.cs) to see a sample:

```csharp
var resShield = await shield.Protect(options, shieldItemConfig);
if (!resShield.Success)
{
    return Result.FailGet<LoginResponse>(resShield);
}
```

This call will check if the origin has been locked. It will also check if only the calling method has been locked for that origin.

If it is locked, it will check if the lock time has passed to unlock it.

```csharp
await shield.SetAttemptResult(succeeded, options, shieldItemConfig);
```

This will inform the Shield if the call succeeded or not.

If it has not been successful, it will increase the number of attempts and will check if the maximum number of attempts has been reached to lock it.

If it succeeded, the number of attempts is reset to 0.

Both methods, Protect and SetAttemptResult, can receive the category and method as arguments, but if not specified the calling class name will be used as the category and the calling method name will be used as the method.

For example, the Login Handler doesn't pass a value to these arguments, so the methods will use "Deve.Auth.Login.Handler" as the category and "HandleAsync" as the method.

For the category argument, the [CallerFilePath] is used, but it will use the full path of the file which made the call, that's why the method BuildConfigKey checks if the category is a fully qualified path and, if so, gets the filename without extension.

### [ShieldItemConfig](https://github.com/teracat/Deve/blob/main/Common.Modules/Shield/ShieldItemConfig.cs)

It defines the default configuration for a protected item.

- MaxInvalidAttempts (default 5): Maximum number of invalid attempts.
- LockSeconds (default 300): seconds to wait to unlock when a call is locked.
- MaxAttemptsLockType (default Origin): What to lock if max invalid attempts is reached. It uses the enum [ShieldMaxAttemptsLockType](https://github.com/teracat/Deve/blob/main/Common.Modules/Shield/ShieldMaxAttemptsLockType.cs) which defines:
  - OnlyMethod: only the called method will be locked.
  - Origin: will lock all the protected methods from the same origin.
