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


### []()