Changes introduced in every version published to NuGet.

Each version is listed in reverse chronological order, highlighting key changes:

- **[Added]** New features introduced.
- **[Changed]** Modifications to existing functionality.
- **[Fixed]** Bug fixes and stability improvements.
- **[Removed]** Deprecated or removed features.

***

## [Version 1.1.1](https://www.nuget.org/packages/Teracat.Deve/1.1.1) (February 8, 2025)
- **[Added]** Tests for the MAUI Client sample.

## [Version 1.1.0](https://www.nuget.org/packages/Teracat.Deve/1.1.0) (February 5, 2025)
- **[Added]** Sample Client apps in WPF & MAUI will use MVVM Toolkit to simplify state management and improve code maintainability.

***

## [Version 1.0.7](https://www.nuget.org/packages/Teracat.Deve/1.0.7) (February 8, 2025)
- **[Removed]** TargetFrameworks to ensure tests pass in GitHub Actions.

## [Version 1.0.6](https://www.nuget.org/packages/Teracat.Deve/1.0.6) (February 8, 2025)
- **[Added]** Tests for the MAUI Client sample.

## [Version 1.0.5](https://www.nuget.org/packages/Teracat.Deve/1.0.5) (February 5, 2025)
- **[Added]** x:DataType to XAML files in the MAUI Client sample.

***

## [Version 1.0.4](https://www.nuget.org/packages/Teracat.Deve/1.0.4) (February 4, 2025)
- **[Added]** Created the VERSION file to check the version used when creating a new project from this template.
- **[Changed]** Refactored the sample client projects in WPF and MAUI to incorporate Dependency Injection.
- **[Changed]** Changed the order of projects in the solution files to place the default project first in each solution.
- **[Changed]** Changes in MAUI and WPF Client samples to simplify data loading in details Views.
- **[Fixed]** Removed the redirection from HTTP to HTTPS and changed the default URLs Constants to use HTTPS to avoid an error when retrieving the clients list in the MAUI Client sample.

***

## [Version 1.0.3](https://www.nuget.org/packages/Teracat.Deve/1.0.3) (February 1, 2025)
- **[Changed]** Refactored the sample client projects in WPF and MAUI to improve ViewModel independence from the View.

***

## [Version 1.0.2](https://www.nuget.org/packages/Teracat.Deve/1.0.2) (January 30, 2025)
- **[Fixed]** Excluded the `bin` and `obj` folders from the package published to NuGet.org.

***

## [Version 1.0.1](https://www.nuget.org/packages/Teracat.Deve/1.0.1) (January 28, 2025)
- **[Added]** Created the NuGet project to pack and publish this template to NuGet.org.
- **[Changed]** Included `//-:cnd` and `//+:cnd` directives to incorporate `#if` statements in the NuGet template.
  
<br>