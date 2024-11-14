Contains the logic implementation. All calls received by API projects are forwarded to the Core.

## [CoreMain](https://github.com/teracat/Deve/blob/main/Core/CoreMain.cs)

It implements the [ICore](https://github.com/teracat/Deve/blob/main/Core/ICore.cs) which inherits from [Internal.IData](https://github.com/teracat/Deve/blob/main/Internal/Common/Data/IData.cs).

For internal client projects, the [Internal.IData](https://github.com/teracat/Deve/blob/main/Internal/Common/Data/IData.cs) is the interface that should be used to access the data because it's implemented by the [ICore](https://github.com/teracat/Deve/blob/main/Core/ICore.cs) and the [Internal ISdk](https://github.com/teracat/Deve/blob/main/Internal/Sdk/ISdk.cs).

It has to implement all the methods available for Internal and External projects.

The ICore interface is used by Api projects to pass the requests to the Core project by using the 

## [CoreBaseGet](https://github.com/teracat/Deve/blob/main/Core/CoreBaseGet.cs)

Implements the [External\Common\Data\IDataGet](https://github.com/teracat/Deve/blob/main/External/Common/Data/IDataGet.cs) to only get data of any type. That interface is defined in the External project, but it can also be used in the Internal projects (Internal\Common references the External\Common).

Check the [CoreClientBasic](https://github.com/teracat/Deve/blob/main/Core/CoreClientBasic.cs) to see a sample. This is used only by the External Api project.

## [CoreBaseAll](https://github.com/teracat/Deve/blob/main/Core/CoreBaseAll.cs)

Implements the [Internal\Common\Data\IDataAll](https://github.com/teracat/Deve/blob/main/Internal/Common/Data/IDataAll.cs) which inherits from [External\Common\Data\IDataGet](https://github.com/teracat/Deve/blob/main/External/Common/Data/IDataGet.cs) so it can get data but it can also add, update and delete the data.

Check the [CoreCountry](https://github.com/teracat/Deve/blob/main/Core/CoreCountry.cs) to see a sample.

The External API project will use it as IDataGet, but the Internal API project will use as IDataAll.

## [Shield](https://github.com/teracat/Deve/tree/main/Core/Shield)

It's used to protect the Login and RefreshToken methods from being used and unlimited number of times.

Check the [CoreAuth](https://github.com/teracat/Deve/blob/main/Core/CoreAuth.cs) to see how it works:

`var resShield = await Core.Shield.Protect(Core.Options);`

This call will check if the origin has been locked and, if not, will check if the maximum number of attempts has been achieved to lock it.

`await Core.Shield.SetAttemptResult(res.Success, Core.Options);`

This will inform the Shield if the call succeded or not to count the attempts. If it succeeded, the number of attempts is reset.

### [ShieldMain](https://github.com/teracat/Deve/blob/main/Core/Shield/ShieldMain.cs)

Class that implements the protection of a method call to a maximum number of attempts.

### [ShieldConfig](https://github.com/teracat/Deve/blob/main/Core/Shield/ShieldConfig.cs)

Here you can change the configuration for a specific method. See the following class to know what can be configured.

### [ShieldItemConfig](https://github.com/teracat/Deve/blob/main/Core/Shield/ShieldItemConfig.cs)

It defines the default configuration for a protected item.

- MaxInvalidAttempts (default 5): Maximum number of invalid attempts.
- LockSeconds (default 300): seconds to wait to unlock when a call is locked.
- MaxAttemptsLockType (default Origin): What to lock if max invalid attempts is reached. It uses the enum [ShieldMaxAttemptsLockType](https://github.com/teracat/Deve/blob/main/Core/Shield/ShieldMaxAttemptsLockType.cs) which defines:
  - OnlyMethod: only the called method will be locked.
  - Origin: will lock all the protected methods from the same origin.

