## Credentials
You can use the following credentials to test the APIs:

* User: teracat
* Password: teracat

## Projects

* **Common.Api**: Contains the Program implementation and Controllers used in both Internal and External. The Middlewares, Filters, Authentication and more are defined in this project and are shared between Internal and External. If you need to differentiate them in some way, you can add a new argument to Program.Main.
* **External.Api**: Contains Controllers used only for External projects (third parties).
* **Internal.Api**: Contains Controllers used only for Internal projects.

## Authentication

They use, by default, the _TokenManagerJwt_ implementation of _ITokenManager_ (which is responsible of the token creation and validation). To use the JWT implementation, the Extra\Auth.Jwt projects is added to Common.Api. 
If you don't want to use JWT, you can remote that project from the references and remove the following line from _Program.Main_:

`TokenManagerFactory.Set(ApiConstants.AuthDefaultScheme, new TokenManagerJwt());`

If you remove it, the default _TokenManagerCrypt_ implementation will be used to generate and validate the tokens.

In both options, you should change the key used to encrypt/decrypt the key.

The token will expire after the hours defined in the following constant defined in the class _AuthConstants_ in the project _Auth_:

`public const int TokenExpiresInHours = 24;`

The class _DefaultAuthenticationHandler_ in _Common.Api_ project (folder _Auth_) will take the token from the _Authorization_ header and will use the _ITokenManager_ assigned to the scheme.

## Use cases

**Methods used in both Internal and External**

Create the Controller in the _Common.Api\Controllers_ folder. Check the _ControllerAuth_ for an example.

**Methods only for External access**

Create the Controller in the _External\Api\Controllers_ folder. Check existing classes there.

**Methods only for Internal access**

Create the Controller in the _Internal\Api\Controllers_ project. Check existing classes there.

**Methods to get some data**

Check the controllers in _External\Api\Controllers_ folder. You can also check the Controller _ControllerStats_ in _Internal\Api\Controllers_.

**Methods to get, add, update and delete some data**

Check the controllers in _Internal\Api\Controllers_ folder.

**Methods to get, add, update and delete some data with some extra method**

Check the controller _ControllerClient_ in _Internal\Api\Controllers_.