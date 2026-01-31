> **Note:** This documentation refers to Version 1.
> For the updated Version 2 documentation, see [Auth](https://github.com/teracat/Deve/wiki/Auth).

The [Auth](https://github.com/teracat/Deve/tree/main/Auth) project is responsible for verifying user credentials and creating and validating tokens for the API projects. It is also responsible for checking permissions.

## [ITokenManager](https://github.com/teracat/Deve/blob/main/Auth/TokenManagers/ITokenManager.cs)
Responsible to create and validate tokens.
The default implementation uses the ICrypt to encrypt/decrypt the token content: [Auth\TokenManagers\TokenManagerCrypt](https://github.com/teracat/Deve/blob/main/Auth/TokenManagers/TokenManagerCrypt.cs).
There is also an implementation to use JWT: [Extra\Auth.Jwt\TokenManagerJwt](https://github.com/teracat/Deve/blob/main/Extra/Auth.Jwt/TokenManagerJwt.cs) in the project [Extra\Auth.Jwt](https://github.com/teracat/Deve/tree/main/Extra/Auth.Jwt). The API projects are configured to use it. If you remove it, then the TokenManagerCrypt implementation should be used with DataProtectionProvider ([see comments in code](https://github.com/teracat/Deve/blob/0d74fbc3b865a11376b8e6cae15a5a685f659e72/Common.Api/Program.cs#L169)).

## [ICrypt](https://github.com/teracat/Deve/blob/main/Auth/Crypt/ICrypt.cs)
Used to encrypt/decrypt strings.
The default implementation uses AES: [Auth\Crypt\CryptAes](https://github.com/teracat/Deve/blob/main/Auth/Crypt/CryptAes.cs).
The default constructor (used by the default constructor of TokenManagerCrypt) auto generates Key and IV to encrypt/decrypt data, so if you don't use your own keys, new keys will be used on every instance.

## [IHash](https://github.com/teracat/Deve/blob/main/Auth/Hash/IHash.cs)
Used to calc the hash of the user password.
The default implementation uses SHA512.

## [IAuth](https://github.com/teracat/Deve/blob/main/Auth/IAuth.cs)
Inherits from [Common\Authenticate\IAuthentication](https://github.com/teracat/Deve/blob/main/Common/Authenticate/IAuthenticate.cs) and adds some extra properties useful in the [Core](https://github.com/teracat/Deve/tree/main/Core) project. It defines a method to check the permissions for the user (if it is authenticated):

`Task<PermissionResult> IsGranted(UserIdentity? user, PermissionType type, PermissionDataType dataType);`

## Permissions

- [Auth\Permissions\PermissionType](https://github.com/teracat/Deve/blob/main/Auth/Permissions/PermissionType.cs): defines the type of action the user is trying to perform.
- [Auth\Permissions\PermissionDataType](https://github.com/teracat/Deve/blob/main/Auth/Permissions/PermissionDataType.cs): defines the type of data the user is trying to perform the action on.
- [Auth\Permissions\PermissionResult](https://github.com/teracat/Deve/blob/main/Auth/Permissions/PermissionResult.cs): defines the result of the permission check.

Check the implementation of the _IsGranted_ method in [Auth\AuthMain](https://github.com/teracat/Deve/blob/main/Auth/AuthMain.cs#L85).

In the sample implementation:

- Users, Clients & Stats: only Admins can perform any action on these types of data. 
- ClientBasic: can be accessed only by authenticated users.
- City, State & Country: anyone (authenticated and unauthenticated) can Get the data from these types of data but only Admins can Add, Update and Delete them.

The Core uses this method to verify if the caller is granted to call that method.

You can see a sample in the Add method of [CoreBaseAll](https://github.com/teracat/Deve/blob/main/Core/CoreBaseAll.cs). This is the base class of, for example, [CoreClient](https://github.com/teracat/Deve/blob/main/Core/CoreClient.cs).

More information about how the Core works in the [Core Wiki](https://github.com/teracat/Deve/wiki/Core).