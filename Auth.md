The Auth project is responsible for verifying user credentials and creating and validating tokens for the API. It is also responsible for checking permissions.

## ITokenManager
Responsible to create and validate tokens.
The default implementation uses the ICrypt to encrypt/decrypt the token content.
There is also an implementation to use JWT which is in the project Extra\Auth.Jwt. The API projects are configured to use it. If you remove it, then the Crypt implementation will be used by default.

## ICrypt
Used to encrypt/decrypt strings.
The default implementation uses AES.
If you use it, you MUST change the keys used to encrypt\decrypt defined in the Auth\AuthConstants.cs file.

## IHash
Used to calc the hash of the user password.
The default implementation uses SHA512.

## IAuth
Inherits from IAuthentication and adds some extra properties useful in the Core project. It defines a method to check the permissions for the user (if it is authenticated).
