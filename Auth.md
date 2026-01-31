> **Note:** This documentation refers to Version 2.
> For the old Version 1 documentation, see the [Auth v1](https://github.com/teracat/Deve/wiki/Auth-v1).

The [Auth](https://github.com/teracat/Deve/tree/main/Auth) module is responsible for verifying user credentials and creating and validating tokens for the API projects. It is also responsible for checking permissions.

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

In version 2, each endpoint is responsible to check if the user is authorized to perform that action.

Every endpoint is responsible to check the permissions in every method to decide if an anonymous user can make that call or if the authenticated user is granted to call it. Two classes are provided to simplify it:  

* [Common.Modules\Behaviors\MustBeAdminBehavior](https://github.com/teracat/Deve/blob/main/Common.Modules/Behaviors/MustBeAdminBehavior.cs): Used to required the user to have the Admin role (Example: to add a new User the Admin role is required using the class [Modules\Identity\Users\Add\IsAdminBehavior](https://github.com/teracat/Deve/blob/main/Modules/Identity/Users/Add/IsAdminBehavior.cs))  

* [Common.Modules\Behaviors\MustBeAuthenticatedBehavior](https://github.com/teracat/Deve/blob/main/Common.Modules/Behaviors/MustBeAuthenticatedBehavior.cs): Used to required the user to have the Admin role (Example: to get a client's information the user must be authenticated [Modules\Customers\Clients\GetById\IsAuthenticatedBehavior](https://github.com/teracat/Deve/blob/main/Modules/Customers/Clients/GetById/IsAuthenticatedBehavior.cs))  
