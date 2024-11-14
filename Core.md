Contains the logic implementation. All calls received by API projects are forwarded to the Core.

# [CoreMain](https://github.com/teracat/Deve/blob/main/Core/CoreMain.cs)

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