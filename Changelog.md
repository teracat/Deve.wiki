Changes introduced in every version published to NuGet.

Each version is listed in reverse chronological order, highlighting key changes:

- **[Added]** New features introduced.
- **[Changed]** Modifications to existing functionality.
- **[Fixed]** Bug fixes and stability improvements.
- **[Removed]** Deprecated or removed features.

***

## [Version 2.2.4](https://www.nuget.org/packages/Teracat.Deve/2.2.4) (September 23, 2026)
- **[Added]** Directory.Build.props to the Tests directory.
- **[Added]** Directory.Packages.props to centrally manage package versions.
- **[Added]** Template tests excluded from the generated template.
- **[Added]** OTEL collector to Helm.
- **[Added]** Created new github workflow to test template actions.
- **[Added]** Add global.json for test runner configuration.
- **[Changed]** Migrate Zipkin integration to OTLP.
- **[Changed]** Segregate IRepository into IRepositoryRead and IRepositoryWrite.
- **[Changed]** Update several packages to their latest versions.
- **[Changed]** Increase Zipkin resources in AKS.
- **[Changed]** Rename Log4net to Log4Net to prevent naming issues.
- **[Changed]** Change in github workflow to install maui workload instead of android.
- **[Changed]** Enrich Redis instrumentation to display traces in Zipkin when used by the API service.
- **[Fixed]** Fix cert-manager helm chart and upgrade its version to 1.20.2.
- **[Fixed]** Fix api port in prometheus.prod.yml.
- **[Fixed]** Use the configured scrape endpoint for Prometheus.

## [Version 2.2.3](https://www.nuget.org/packages/Teracat.Deve/2.2.3) (March 26, 2026)
- **[Changed]** Refactor logger to use dependency injection instead of static methods.
- **[Fixed]** Fix issues with Options configuration in sample Service and Console clients.
- **[Fixed]** Fix commented alternative code that does not compile when uncommented.

## [Version 2.2.2](https://www.nuget.org/packages/Teracat.Deve/2.2.2) (February 20, 2026)
- **[Changed]** Rename interface name IModuleItem to IFeature.
- **[Changed]** Move PublishAsync method from IMediator to new IPublisher interface to separate concerns.

## [Version 2.2.1](https://www.nuget.org/packages/Teracat.Deve/2.2.1) (February 6, 2026)
- **[Added]** Missing file in Nuget package which is used in new template commands.

## [Version 2.2.0](https://www.nuget.org/packages/Teracat.Deve/2.2.0) (February 6, 2026)
- **[Added]** OpenTelemetry, Sentry and Azure Application Insights to the Api and Maui projects. Read more in [Diagnostics](https://github.com/teracat/Deve/wiki/Diagnostics).
- **[Added]** Monitoring services to Docker compose files.
- **[Added]** Continuous Delivery to Azure App Service (only Api project) or to Azure Kubernetes Service (AKS) to deploy Api with Redis and monitoring services: prometheus, zipkin, grafana and keyckoak with postgres to protect monitoring services. Read more in [Deploy](https://github.com/teracat/Deve/wiki/Deploy).
- **[Added]** New template commands to add new Modules, Features and Methods. Read more in [New commands in Version 2](https://github.com/teracat/Deve/wiki/Installation#new-commands-in-version-2).
- **[Changed]** Global refactor to include CQRS, Mediator, Modules and Vertical Slices.
- **[Changed]** The Api will use Minimal APIs instead of Controllers.
- **[Changed]** Solution files from .sln to .slnx.
- **[Fixed]** .docker and .github folders were not included in the nuget package.
- **[Removed]** Internal/External projects.

## [Version 1.2.4](https://www.nuget.org/packages/Teracat.Deve/1.2.4) (October 10, 2025)
- **[Added]** Debug and Error methods with args to Log.
- **[Added]** Serilog as a supported Log provider.
- **[Added]** Tests for Logs.
- **[Fixed]** log4net config by adding filters to each appender.

## [Version 1.2.3](https://www.nuget.org/packages/Teracat.Deve/1.2.3) (July 12, 2025)
- **[Changed]** Update Docker setup to allow dev and prod images simultaneously.

## [Version 1.2.2](https://www.nuget.org/packages/Teracat.Deve/1.2.2) (July 11, 2025)
- **[Fixed]** GetCacheKeyForType method in UtilsCore to generate correct cache keys.
- **[Fixed]** CreateToken in TokenManagerCrypt to use the provided scheme argument instead of AuthDefaultScheme.
- **[Fixed]** some typos in comments and region identifiers.
- **[Fixed]** collection modification issue in CleanOldData method of ShieldMain.
- **[Added]** TestCoreUtils to cover methods in CoreUtils class.
- **[Changed]** Use Redis cache if RedisCacheConnection setting is defined.
- **[Added]** Dockerfiles to containerize External and Internal API projects.

## [Version 1.2.1](https://www.nuget.org/packages/Teracat.Deve/1.2.1) (May 27, 2025)
- **[Added]** Cache layer in Core to reduce repetitive calls to the DataSource.
- **[Added]** API versioning via URL path in API projects.
- **[Added]** Introduced `IUserIdentityService`.
- **[Changed]** Set default value of `TotalCount` to 0 in `ResultGetList`.
- **[Removed]** `ControllerBaseAuth`, since authentication and user context are now handled directly in Core classes via Dependency Injection.
- **[Removed]** Unnecessary NuGet package references from the `Deve.Clients.Console` project.

## [Version 1.2.0](https://www.nuget.org/packages/Teracat.Deve/1.2.0) (March 20, 2025)
- **[Changed]** Migrated WPF and MAUI projects to ReactiveUI, replacing the MVVM Toolkit.

<br><br>
***

## [Version 2.1.4](https://www.nuget.org/packages/Teracat.Deve/2.1.4) (September 23, 2026)
- **[Added]** Directory.Build.props to the Tests directory.
- **[Added]** Directory.Packages.props to centrally manage package versions.
- **[Added]** Template tests excluded from the generated template.
- **[Added]** OTEL collector to Helm.
- **[Added]** Created new github workflow to test template actions.
- **[Added]** Add global.json for test runner configuration.
- **[Changed]** Migrate Zipkin integration to OTLP.
- **[Changed]** Segregate IRepository into IRepositoryRead and IRepositoryWrite.
- **[Changed]** Update several packages to their latest versions.
- **[Changed]** Increase Zipkin resources in AKS.
- **[Changed]** Rename Log4net to Log4Net to prevent naming issues.
- **[Changed]** Change in github workflow to install maui workload instead of android.
- **[Changed]** Enrich Redis instrumentation to display traces in Zipkin when used by the API service.
- **[Fixed]** Fix cert-manager helm chart and upgrade its version to 1.20.2.
- **[Fixed]** Fix api port in prometheus.prod.yml.
- **[Fixed]** Use the configured scrape endpoint for Prometheus.

## [Version 2.1.3](https://www.nuget.org/packages/Teracat.Deve/2.1.3) (March 26, 2026)
- **[Changed]** Refactor logger to use dependency injection instead of static methods.
- **[Fixed]** Fix issues with Options configuration in sample Service and Console clients.
- **[Fixed]** Fix commented alternative code that does not compile when uncommented.

## [Version 2.1.2](https://www.nuget.org/packages/Teracat.Deve/2.1.2) (February 20, 2026)
- **[Changed]** Rename interface name IModuleItem to IFeature.
- **[Changed]** Move PublishAsync method from IMediator to new IPublisher interface to separate concerns.

## [Version 2.1.1](https://www.nuget.org/packages/Teracat.Deve/2.1.1) (February 6, 2026)
- **[Added]** Missing file in Nuget package which is used in new template commands.

## [Version 2.1.0](https://www.nuget.org/packages/Teracat.Deve/2.1.0) (February 6, 2026)
- **[Added]** OpenTelemetry, Sentry and Azure Application Insights to the Api and Maui projects. Read more in [Diagnostics](https://github.com/teracat/Deve/wiki/Diagnostics).
- **[Added]** Monitoring services to Docker compose files.
- **[Added]** Continuous Delivery to Azure App Service (only Api project) or to Azure Kubernetes Service (AKS) to deploy Api with Redis and monitoring services: prometheus, zipkin, grafana and keyckoak with postgres to protect monitoring services. Read more in [Deploy](https://github.com/teracat/Deve/wiki/Deploy).
- **[Added]** New template commands to add new Modules, Features and Methods. Read more in [New commands in Version 2](https://github.com/teracat/Deve/wiki/Installation#new-commands-in-version-2).
- **[Changed]** Global refactor to include CQRS, Mediator, Modules and Vertical Slices.
- **[Changed]** The Api will use Minimal APIs instead of Controllers.
- **[Changed]** Solution files from .sln to .slnx.
- **[Fixed]** .docker and .github folders were not included in the nuget package.
- **[Removed]** Internal/External projects.

## [Version 1.1.9](https://www.nuget.org/packages/Teracat.Deve/1.1.9) (October 10, 2025)
- **[Added]** Debug and Error methods with args to Log.
- **[Added]** Serilog as a supported Log provider.
- **[Added]** Tests for Logs.
- **[Fixed]** log4net config by adding filters to each appender.

## [Version 1.1.8](https://www.nuget.org/packages/Teracat.Deve/1.1.8) (July 12, 2025)
- **[Changed]** Update Docker setup to allow dev and prod images simultaneously.

## [Version 1.1.7](https://www.nuget.org/packages/Teracat.Deve/1.1.7) (July 11, 2025)
- **[Fixed]** GetCacheKeyForType method in UtilsCore to generate correct cache keys.
- **[Fixed]** CreateToken in TokenManagerCrypt to use the provided scheme argument instead of AuthDefaultScheme.
- **[Fixed]** some typos in comments and region identifiers.
- **[Fixed]** collection modification issue in CleanOldData method of ShieldMain.
- **[Added]** TestCoreUtils to cover methods in CoreUtils class.
- **[Changed]** Use Redis cache if RedisCacheConnection setting is defined.
- **[Added]** Dockerfiles to containerize External and Internal API projects.

## [Version 1.1.6](https://www.nuget.org/packages/Teracat.Deve/1.1.6) (May 27, 2025)
- **[Added]** Cache layer in Core to reduce repetitive calls to the DataSource.
- **[Added]** API versioning via URL path in API projects.
- **[Added]** Introduced `IUserIdentityService`.
- **[Changed]** Set default value of `TotalCount` to 0 in `ResultGetList`.
- **[Removed]** `ControllerBaseAuth`, since authentication and user context are now handled directly in Core classes via Dependency Injection.
- **[Removed]** Unnecessary NuGet package references from the `Deve.Clients.Console` project.

## [Version 1.1.5](https://www.nuget.org/packages/Teracat.Deve/1.1.5) (March 19, 2025)
- **[Added]** Null checks and tests for methods in the `Utils` class.
- **[Fixed]** Language was not properly set in `ServiceProvider` in the WPF project, causing errors received from the Core to be in the wrong language.

## [Version 1.1.4](https://www.nuget.org/packages/Teracat.Deve/1.1.4) (February 26, 2025)
- **[Added]** Added comments for clarity.
- **[Changed]** Refactored code to use Dependency Injection for creating `ICore` in the API projects.
- **[Changed]** Refactored code to use Dependency Injection for creating `IData` in the Client sample projects.
- **[Changed]** Refactored code to also use Dependency Injection for `IHash`, `ITokenManager`, `IDataOptions`, `IDataSourceConfig`, `IDataSource`, and `IAuth`, ensuring proper injection when creating `ICore` and `IData` instances.
- **[Changed]** Simplified Fixtures in Tests.
- **[Removed]** Removed some Factory classes that became unnecessary.

## [Version 1.1.3](https://www.nuget.org/packages/Teracat.Deve/1.1.3) (February 16, 2025)
- **[Added]** Curly braces added to single-line if statements.

## [Version 1.1.2](https://www.nuget.org/packages/Teracat.Deve/1.1.2) (February 16, 2025)
- **[Added]** Tests for the WPF Client sample.
- **[Changed]** Improved code quality by addressing issues detected by Codacy. See [PR #25](https://github.com/teracat/Deve/pull/25) for the list of applied changes.
- **[Changed]** ITokenManager is now used with dependency injection (removed TokenManagerFactory).
- **[Changed]** Updated namespaces for clarity and consistency.
- **[Added]** Locking in LogProviders to avoid errors in tests.
- **[Added]** Screenshots of the MAUI cities view to the README.
- **[Added]** Codacy badge in README.

## [Version 1.1.1](https://www.nuget.org/packages/Teracat.Deve/1.1.1) (February 8, 2025)
- **[Added]** Tests for the MAUI Client sample.

## [Version 1.1.0](https://www.nuget.org/packages/Teracat.Deve/1.1.0) (February 5, 2025)
- **[Added]** Sample Client apps in WPF & MAUI will use MVVM Toolkit to simplify state management and improve code maintainability.

<br><br>
***

## [Version 2.0.4](https://www.nuget.org/packages/Teracat.Deve/2.0.4) (September 23, 2026)
- **[Added]** Directory.Build.props to the Tests directory.
- **[Added]** Directory.Packages.props to centrally manage package versions.
- **[Added]** Template tests excluded from the generated template.
- **[Added]** OTEL collector to Helm.
- **[Added]** Created new github workflow to test template actions.
- **[Added]** Add global.json for test runner configuration.
- **[Changed]** Migrate Zipkin integration to OTLP.
- **[Changed]** Segregate IRepository into IRepositoryRead and IRepositoryWrite.
- **[Changed]** Update several packages to their latest versions.
- **[Changed]** Increase Zipkin resources in AKS.
- **[Changed]** Rename Log4net to Log4Net to prevent naming issues.
- **[Changed]** Change in github workflow to install maui workload instead of android.
- **[Changed]** Enrich Redis instrumentation to display traces in Zipkin when used by the API service.
- **[Fixed]** Fix cert-manager helm chart and upgrade its version to 1.20.2.
- **[Fixed]** Fix api port in prometheus.prod.yml.
- **[Fixed]** Use the configured scrape endpoint for Prometheus.

## [Version 2.0.3](https://www.nuget.org/packages/Teracat.Deve/2.0.3) (March 26, 2026)
- **[Changed]** Refactor logger to use dependency injection instead of static methods.
- **[Fixed]** Fix issues with Options configuration in sample Service and Console clients.
- **[Fixed]** Fix commented alternative code that does not compile when uncommented.

## [Version 2.0.2](https://www.nuget.org/packages/Teracat.Deve/2.0.2) (February 20, 2026)
- **[Changed]** Rename interface name IModuleItem to IFeature.
- **[Changed]** Move PublishAsync method from IMediator to new IPublisher interface to separate concerns.

## [Version 2.0.1](https://www.nuget.org/packages/Teracat.Deve/2.0.1) (February 6, 2026)
- **[Added]** Missing file in Nuget package which is used in new template commands.

## [Version 2.0.0](https://www.nuget.org/packages/Teracat.Deve/2.0.0) (February 6, 2026)
- **[Added]** OpenTelemetry, Sentry and Azure Application Insights to the Api and Maui projects. Read more in [Diagnostics](https://github.com/teracat/Deve/wiki/Diagnostics).
- **[Added]** Monitoring services to Docker compose files.
- **[Added]** Continuous Delivery to Azure App Service (only Api project) or to Azure Kubernetes Service (AKS) to deploy Api with Redis and monitoring services: prometheus, zipkin, grafana and keyckoak with postgres to protect monitoring services. Read more in [Deploy](https://github.com/teracat/Deve/wiki/Deploy).
- **[Added]** New template commands to add new Modules, Features and Methods. Read more in [New commands in Version 2](https://github.com/teracat/Deve/wiki/Installation#new-commands-in-version-2).
- **[Changed]** Global refactor to include CQRS, Mediator, Modules and Vertical Slices.
- **[Changed]** The Api will use Minimal APIs instead of Controllers.
- **[Changed]** Solution files from .sln to .slnx.
- **[Fixed]** .docker and .github folders were not included in the nuget package.
- **[Removed]** Internal/External projects.

## [Version 1.0.14](https://www.nuget.org/packages/Teracat.Deve/1.0.14) (October 10, 2025)
- **[Added]** Debug and Error methods with args to Log.
- **[Added]** Serilog as a supported Log provider.
- **[Added]** Tests for Logs.
- **[Fixed]** log4net config by adding filters to each appender.

## [Version 1.0.13](https://www.nuget.org/packages/Teracat.Deve/1.0.13) (July 12, 2025)
- **[Changed]** Update Docker setup to allow dev and prod images simultaneously.

## [Version 1.0.12](https://www.nuget.org/packages/Teracat.Deve/1.0.12) (July 11, 2025)
- **[Fixed]** GetCacheKeyForType method in UtilsCore to generate correct cache keys.
- **[Fixed]** CreateToken in TokenManagerCrypt to use the provided scheme argument instead of AuthDefaultScheme.
- **[Fixed]** some typos in comments and region identifiers.
- **[Fixed]** collection modification issue in CleanOldData method of ShieldMain.
- **[Added]** TestCoreUtils to cover methods in CoreUtils class.
- **[Changed]** Use Redis cache if RedisCacheConnection setting is defined.
- **[Added]** Dockerfiles to containerize External and Internal API projects.

## [Version 1.0.11](https://www.nuget.org/packages/Teracat.Deve/1.0.11) (May 27, 2025)
- **[Added]** Cache layer in Core to reduce repetitive calls to the DataSource.
- **[Added]** API versioning via URL path in API projects.
- **[Added]** Introduced `IUserIdentityService`.
- **[Changed]** Set default value of `TotalCount` to 0 in `ResultGetList`.
- **[Removed]** `ControllerBaseAuth`, since authentication and user context are now handled directly in Core classes via Dependency Injection.
- **[Removed]** Unnecessary NuGet package references from the `Deve.Clients.Console` project.

## [Version 1.0.10](https://www.nuget.org/packages/Teracat.Deve/1.0.10) (March 19, 2025)
- **[Added]** Null checks and tests for methods in the `Utils` class.
- **[Fixed]** Language was not properly set in `ServiceProvider` in the WPF project, causing errors received from the Core to be in the wrong language.

## [Version 1.0.9](https://www.nuget.org/packages/Teracat.Deve/1.0.9) (February 26, 2025)
- **[Added]** Added comments for clarity.
- **[Changed]** Refactored code to use Dependency Injection for creating `ICore` in the API projects.
- **[Changed]** Refactored code to use Dependency Injection for creating `IData` in the Client sample projects.
- **[Changed]** Refactored code to also use Dependency Injection for `IHash`, `ITokenManager`, `IDataOptions`, `IDataSourceConfig`, `IDataSource`, and `IAuth`, ensuring proper injection when creating `ICore` and `IData` instances.
- **[Changed]** Simplified Fixtures in Tests.
- **[Removed]** Removed some Factory classes that became unnecessary.

## [Version 1.0.8](https://www.nuget.org/packages/Teracat.Deve/1.0.8) (February 16, 2025)
- **[Added]** Tests for the WPF Client sample.
- **[Changed]** Improved code quality by addressing issues detected by Codacy. See [PR #25](https://github.com/teracat/Deve/pull/25) for the list of applied changes.
- **[Changed]** ITokenManager is now used with dependency injection (removed TokenManagerFactory).
- **[Changed]** Updated namespaces for clarity and consistency.
- **[Added]** Locking in LogProviders to avoid errors in tests.
- **[Added]** Screenshots of the MAUI cities view to the README.
- **[Added]** Codacy badge in README.

## [Version 1.0.7](https://www.nuget.org/packages/Teracat.Deve/1.0.7) (February 8, 2025)
- **[Removed]** TargetFrameworks to ensure tests pass in GitHub Actions.

## [Version 1.0.6](https://www.nuget.org/packages/Teracat.Deve/1.0.6) (February 8, 2025)
- **[Added]** Tests for the MAUI Client sample.

## [Version 1.0.5](https://www.nuget.org/packages/Teracat.Deve/1.0.5) (February 5, 2025)
- **[Added]** x:DataType to XAML files in the MAUI Client sample.

## [Version 1.0.4](https://www.nuget.org/packages/Teracat.Deve/1.0.4) (February 4, 2025)
- **[Added]** Created the VERSION file to check the version used when creating a new project from this template.
- **[Changed]** Refactored the sample client projects in WPF and MAUI to incorporate Dependency Injection.
- **[Changed]** Changed the order of projects in the solution files to place the default project first in each solution.
- **[Changed]** Changes in MAUI and WPF Client samples to simplify data loading in details Views.
- **[Fixed]** Removed the redirection from HTTP to HTTPS and changed the default URLs Constants to use HTTPS to avoid an error when retrieving the clients list in the MAUI Client sample.

## [Version 1.0.3](https://www.nuget.org/packages/Teracat.Deve/1.0.3) (February 1, 2025)
- **[Changed]** Refactored the sample client projects in WPF and MAUI to improve ViewModel independence from the View.

## [Version 1.0.2](https://www.nuget.org/packages/Teracat.Deve/1.0.2) (January 30, 2025)
- **[Fixed]** Excluded the `bin` and `obj` folders from the package published to NuGet.org.

## [Version 1.0.1](https://www.nuget.org/packages/Teracat.Deve/1.0.1) (January 28, 2025)
- **[Added]** Created the NuGet project to pack and publish this template to NuGet.org.
- **[Changed]** Included `//-:cnd` and `//+:cnd` directives to incorporate `#if` statements in the NuGet template.
  
<br>