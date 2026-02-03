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

## [Shield](https://github.com/teracat/Deve/tree/main/Core/Shield)

It's used to protect the Login and RefreshToken methods from being used an unlimited number of times.

### [ShieldMain](https://github.com/teracat/Deve/blob/main/Core/Shield/ShieldMain.cs)

Class that implements the protection of a method call to a maximum number of attempts.

It keeps in memory information about the protected calls made from an origin identified by the OriginId in the [DataOptions](https://github.com/teracat/Deve/blob/main/Common/Data/DataOptions.cs). This in memory information is removed after some time using a Timer.

Check the [CoreAuth](https://github.com/teracat/Deve/blob/main/Core/CoreAuth.cs) to see a sample:

`var resShield = await Core.Shield.Protect(Core.Options);`

This call will check if the origin has been locked. It will also check if only the calling method has been locked for that origin.

If it is locked, it will check if the lock time has passed to unlock it.

`await Core.Shield.SetAttemptResult(res.Success, Core.Options);`

This will inform the Shield if the call succeeded or not.

If it didn't succeed, it will increase the number of attempts and will check if the maximum number of attempts has been reached to lock it.

If it succeeded, the number of attempts is reset to 0.

Both methods, Protect and SetAttemptResult, can receive the category and method as arguments, but if not specified the calling class name will be used as the category and the calling method name will be used as the method.

For example, the Login method in CoreAuth don't pass a value to these arguments, so the methods will use "CoreAuth" as the category and "Login" as the method.

For the category argument, the [CallerFilePath] is used, but it will use the full path of the file which made the call, that's why the method BuildConfigKey checks if the category is a fully qualified path and, if so, gets the filename without extension.

### [ShieldConfig](https://github.com/teracat/Deve/blob/main/Core/Shield/ShieldConfig.cs)

Here you can change the configuration for a specific method. See the following class to know what can be configured.

### [ShieldItemConfig](https://github.com/teracat/Deve/blob/main/Core/Shield/ShieldItemConfig.cs)

It defines the default configuration for a protected item.

- MaxInvalidAttempts (default 5): Maximum number of invalid attempts.
- LockSeconds (default 300): seconds to wait to unlock when a call is locked.
- MaxAttemptsLockType (default Origin): What to lock if max invalid attempts is reached. It uses the enum [ShieldMaxAttemptsLockType](https://github.com/teracat/Deve/blob/main/Core/Shield/ShieldMaxAttemptsLockType.cs) which defines:
  - OnlyMethod: only the called method will be locked.
  - Origin: will lock all the protected methods from the same origin.

## Cache

The **Core** layer in Deve includes built-in support for caching to optimize performance and reduce redundant data access operations. This is particularly useful when certain data does not change frequently and can be reused across requests.

### ICache Interface

All cache implementations in Deve follow the [`ICache`](https://github.com/teracat/Deve/blob/main/Common/Cache/ICache.cs) interface. This interface defines the basic contract for a cache service:

- `TryGet<T>(key, out value)`: Attempts to retrieve a cached value.
- `Set<T>(key, value)`: Stores a value with an optional expiration time.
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

### Integration in Core

In [CoreBaseAll](https://github.com/teracat/Deve/blob/main/Core/CoreBaseAll.cs), there are virtual methods to **clear cache entries** after a change (add, update, delete):

```csharp
private Task RemoveFromCache(long id) => Task.Run(() =>
{
  Cache?.Remove(UtilsCore.GetCacheKeyForType<Model>(id));
});

