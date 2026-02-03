> **Note:** This documentation refers to Version 1.
> For the updated Version 2 documentation, see [Core](https://github.com/teracat/Deve/wiki/Core).

Contains the logic implementation. All calls received by API projects are forwarded to the Core.

## Embedded vs Not Embedded 

The Core instance can be shared to be used in Embedded Client projects.

- Embedded: all requests will use the same [CoreMain](https://github.com/teracat/Deve/blob/main/Core/CoreMain.cs) instance. This is used by Embedded Clients (see [Clients\Console\Program](https://github.com/teracat/Deve/blob/main/Clients/Console/Program.cs#L52) or [Clients\Service\Worker](https://github.com/teracat/Deve/blob/main/Clients/Service/Worker.cs#L40), both use [Clients\Common\ClientSampleExecutors](https://github.com/teracat/Deve/blob/main/Clients/Common/ClientSampleExecutors.cs#L30)).
- Not Embedded: all requests will use its own implementation of the Core instance. This is used by the APIs projects so every call is treated with its own [DataOptions](https://github.com/teracat/Deve/blob/main/Common/Data/DataOptions.cs).

When the Shared is used, the [CoreAuth](https://github.com/teracat/Deve/blob/main/Core/CoreAuth.cs) will set the User property of the Core when a Login succeeded. This is done so the following calls are authenticated.

## [CoreMain](https://github.com/teracat/Deve/blob/main/Core/CoreMain.cs)

It implements the [ICore](https://github.com/teracat/Deve/blob/main/Core/ICore.cs) which inherits from [Internal.IData](https://github.com/teracat/Deve/blob/main/Internal/Common/Data/IData.cs).

For internal client projects, the [Internal.IData](https://github.com/teracat/Deve/blob/main/Internal/Common/Data/IData.cs) is the interface that should be used to access the data because it's implemented by the [ICore](https://github.com/teracat/Deve/blob/main/Core/ICore.cs) and the [Internal ISdk](https://github.com/teracat/Deve/blob/main/Internal/Sdk/ISdk.cs).

It has to implement all the methods available for Internal and External projects.

The ICore interface is used by Api projects to pass the requests to the Core project by using the 

## [CoreBaseGet](https://github.com/teracat/Deve/blob/main/Core/CoreBaseGet.cs)

Implements the [External\Common\Data\IDataGet](https://github.com/teracat/Deve/blob/main/External/Common/Data/IDataGet.cs) to only get data of any type. That interface is defined in the External project, but it can also be used in the Internal projects (Internal\Common references the External\Common).

It needs the following types:

- ModelList: class that will be returned in the Get list method. 
- Model: class returned in the Get by id.
- Criteria: class that contains the filters to apply in the Get list method. Criteria is applied in the DataSource layer for better performance.

Classes that inherit from it must define the following properties:

- DataGet: access to the IDataSource property which implements the access to that data.
- DataType: which data type use to check the permissions on the data.

Check the [CoreClientBasic](https://github.com/teracat/Deve/blob/main/Core/CoreClientBasic.cs) to see a sample. This is used only by the External Api project.

## [CoreBaseAll](https://github.com/teracat/Deve/blob/main/Core/CoreBaseAll.cs)

Implements the [Internal\Common\Data\IDataAll](https://github.com/teracat/Deve/blob/main/Internal/Common/Data/IDataAll.cs) which inherits from [External\Common\Data\IDataGet](https://github.com/teracat/Deve/blob/main/External/Common/Data/IDataGet.cs) so it can get data but it can also add, update and delete the data.

It needs the following types:

- ModelList: class that will be returned in the Get list method. 
- Model: class returned in the Get by id and in the Add/Update methods.
- Criteria: class that contains the filters to apply in the Get list method. Criteria is applied in the DataSource layer for better performance.

Classes that inherit from it must define the same properties defined for CoreBaseGet and also the following methods:

- CheckRequired: check that the required fields to add or update that data are not missing in the object that is being added or updated. For example, the [CoreCountry](https://github.com/teracat/Deve/blob/main/Core/CoreCountry.cs) checks that the Name and IsoCode fields are not null or empty.
- CheckDuplicated: check that the data that is being added or updated doesn't contain some property that's already used in another data of the same type. For example, the [CoreUser](https://github.com/teracat/Deve/blob/main/Core/CoreUser.cs) checks that the Username is not duplicated.

Check the [CoreCountry](https://github.com/teracat/Deve/blob/main/Core/CoreCountry.cs) to see a sample.

The External API project will use it as IDataGet, but the Internal API project will use as IDataAll.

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

## [DataSourceWrappers](https://github.com/teracat/Deve/tree/main/Core/DataSourceWrappers)

They are used to convert from the class used in the Api and Core projects to the class used in the DataSource project.

For example, the [DataSourceWrapperUser](https://github.com/teracat/Deve/blob/main/Core/DataSourceWrappers/DataSourceWrapperUser.cs) is used in the class [CoreUser](https://github.com/teracat/Deve/blob/main/Core/CoreUser.cs) to process the requests received in the Core, which uses the class [UserPlainPassword](https://github.com/teracat/Deve/blob/main/Internal/Common/Model/UserPlainPassword.cs), and converts it to/from the class used by the [DataSourceUser](https://github.com/teracat/Deve/blob/main/DataSource/DataSourceUser.cs).

The class UserPlainPassword will be used as the class to add or update a User and it will contain the plain password. The DataSourceWrapperUser will convert that plain password received to the password hash that will be stored and that uses the [DataSourceUser](https://github.com/teracat/Deve/blob/main/DataSource/DataSourceUser.cs).

To achieve this, both UserPlainPassword and User inherits from [UserBase](https://github.com/teracat/Deve/blob/main/Internal/Common/Model/UserBase.cs) which contains all the fields of a user but the password.

## Use cases

**You just need to access some data**

Inherit from [CoreBaseGet](https://github.com/teracat/Deve/blob/main/Core/CoreBaseGet.cs).

You can see a sample in [CoreClientBasic](https://github.com/teracat/Deve/blob/main/Core/CoreClientBasic.cs).

**You need to access the data but also to be able to add, update and delete**

Inherit from [CoreBaseAll](https://github.com/teracat/Deve/blob/main/Core/CoreBaseAll.cs).

You can see a sample in [CoreCountry](https://github.com/teracat/Deve/blob/main/Core/CoreCountry.cs).

**You need to get, add, update, delete and some additional method**

Inherit from [CoreBaseAll](https://github.com/teracat/Deve/blob/main/Core/CoreBaseAll.cs) and implement some custom interface defined in Internal/Common/Data.

You can see a sample in [CoreClient](https://github.com/teracat/Deve/blob/main/Core/CoreClient.cs).

**You need to return some data which doesn't come from the DataSource**

Inherit from [CoreBase](https://github.com/teracat/Deve/blob/main/Core/CoreBase.cs), create your own interface in Internal\Common\Data and implement it.

You can see a sample in [CoreStats](https://github.com/teracat/Deve/blob/main/Core/CoreStats.cs) where the method _GetClientStatus_ gets the the clients and calculate some statistics which are returned using the class [ClientStats](https://github.com/teracat/Deve/blob/main/Internal/Common/Model/ClientStats.cs) defined in Internal\Common\Model.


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

