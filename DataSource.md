> **Note:** This documentation refers to Version 1.
> In Version 2, the project DataSource has been removed. Instead, the Repository class is used in every feature inside every module project.

Contains data access logic from database, files or any other data source.

## [IDataSource](https://github.com/teracat/Deve/blob/main/DataSource/IDataSource.cs)

Methods to access some data out of the IData implementation which are available to the Core. It can inherit from IData, but is not a must.

## [DataSourceMain](https://github.com/teracat/Deve/blob/main/DataSource/DataSourceMain.cs)

It's the implementation of [IDataSource](https://github.com/teracat/Deve/blob/main/DataSource/IDataSource.cs) and it can use the [DataSourceConfig](https://github.com/teracat/Deve/blob/main/DataSource/Config/DataSourceConfig.cs) to create the connection using its properties.

## [DataSourceConfig](https://github.com/teracat/Deve/blob/main/DataSource/Config/DataSourceConfig.cs)

In the provided sample, it contains the _ConnectionString_, but it's not used because in the sample implementation the data is defined in the [Data](https://github.com/teracat/Deve/blob/main/DataSource/Data.cs) class (it's kept in memory) and no configuration is needed.

If you need to use it, you should use the [DataSourceFactory.SetConfig](https://github.com/teracat/Deve/blob/main/DataSource/DataSourceFactory.cs) method so it can be used the the [DataSourceMain](https://github.com/teracat/Deve/blob/main/DataSource/DataSourceMain.cs) constructor. There, you should create the connection to your source and that property could be used from the other DataSourceXXX classes.

## [Data](https://github.com/teracat/Deve/blob/main/DataSource/Data.cs)

Definition of the information that is accessed as a sample from the other projects: Countries, States, Cities, Clients and Users are defined in this class.

This should NOT be used in your own project.

## [DataSourceBaseGet](https://github.com/teracat/Deve/blob/main/DataSource/DataSourceBaseGet.cs)

Base class used to only get data from the source. You can see a class that inherits from it in [DataSourceClientBasic](https://github.com/teracat/Deve/blob/main/DataSource/DataSourceClientBasic.cs).

## [DataSourceBaseAll](https://github.com/teracat/Deve/blob/main/DataSource/DataSourceBaseAll.cs)

Base class used to get, add, update and delete data. See a sample in [DataSourceCountry](https://github.com/teracat/Deve/blob/main/DataSource/DataSourceCountry.cs).

The class used in the Get(criteria) can be different from the class used in the Get(id), Add and Update.

## [CriteriaHandler](https://github.com/teracat/Deve/tree/main/DataSource/CriteriaHandler)

They can be used to apply the criteria in different classes. You can see a sample in [CriteriaHandlerClient](https://github.com/teracat/Deve/blob/main/DataSource/CriteriaHandlers/CriteriaHandlerClient.cs) which is used from [DataSourceClientBasic](https://github.com/teracat/Deve/blob/main/DataSource/DataSourceClientBasic.cs) and [DataSourceClient](https://github.com/teracat/Deve/blob/main/DataSource/DataSourceClient.cs).

The Criteria logic is applied in the DataSource layer for better performance.

## Use cases

**Only used to get some data**

Inherit it from DataSourceBaseGet and implement both methods: Get(criteria) and Get(id).

**You need to get, add, update and delete the data**

Inherit it from DataSourceBaseAll and implement all the methods: Get(criteria), Get(id), Add, Update and Delete.

**You need to get, add, update, delete the data and use some custom method**

Inherit it from DataSourceBaseAll and implement all the methods: Get(criteria), Get(id), Add, Update and Delete.

Then create another interface in Interna\Common\Data and implement it in the same class.

See a sample in [DataSourceClient](https://github.com/teracat/Deve/blob/main/DataSource/DataSourceClient.cs) which implements [IDataClient](https://github.com/teracat/Deve/blob/main/Internal/Common/Data/IDataClient.cs).

**You need to use some custom methods to access data**

Create a new interface in Internal\Common\Data and implement it in the Core and in the DataSource projects.

Check the [IDataClient](https://github.com/teracat/Deve/blob/main/Internal/Common/Data/IDataClient.cs) and its implementation in [DataSourceClient](https://github.com/teracat/Deve/blob/main/DataSource/DataSourceClient.cs). It inherits from [DataSourceBaseAll](https://github.com/teracat/Deve/blob/main/DataSource/DataSourceBaseAll.cs), but you could implement only the IDataClient and inherit from [DataSourceBase](https://github.com/teracat/Deve/blob/main/DataSource/DataSourceBase.cs).

