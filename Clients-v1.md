> **Note:** This documentation refers to Version 1.
> For the updated Version 2 documentation, see [Clients](https://github.com/teracat/Deve/wiki/Clients).

Client app samples are provided to show how to use the Core or the Sdk + Api to access the data.

## [Common](https://github.com/teracat/Deve/tree/main/Clients/Common)
Base implementation used in the Console and Service sample projects.

It contains the class [ClientSampleExternal](https://github.com/teracat/Deve/blob/main/Clients/Common/ClientSampleExternal.cs) which performs some calls to the External Api using the External Sdk. It also contains the [ClientSampleInternal](https://github.com/teracat/Deve/blob/main/Clients/Common/ClientSampleInternal.cs) which uses the Internal Sdk and Api.

The difference is the class used as the implementation of IData ([Deve.External.IData](https://github.com/teracat/Deve/blob/main/External/Common/Data/IData.cs) vs [Deve.Internal](https://github.com/teracat/Deve/blob/main/Internal/Common/Data/IData.cs)).

You have to take into account the differences between External.IData and Internal.IData (for example: in the Internal.IData you can perform add, edit or delete actions which cannot be performed in the External.IData).

All the results are added to the registered Log Providers.

## [Console](https://github.com/teracat/Deve/tree/main/Clients/Console)

It is a Console project which registers Console provider to Log and performs External, Internal and Embedded sample calls.

## [Service](https://github.com/teracat/Deve/tree/main/Clients/Service)

It is a Service project which registers NetCore provider to Log and performs External, Internal and Embedded sample calls.

## [MAUI](https://github.com/teracat/Deve/tree/main/Clients/Maui)

MAUI sample client which can be used as a template. It uses the Internal.Sdk to perform calls to the Internal.Api, so you will need to run the Internal.Api to test the MAUI project. You might also need to change the URL of the Api in the [ApiInternalConstants](https://github.com/teracat/Deve/blob/main/Internal/Common/ApiInternalConstants.cs).

To test it on an Android device or emulator, you might need to use a tool like [ngrok](https://ngrok.com/).

`ngrok http https://localhost:7245 --host-header=localhost:7245`

It has been tested in Android and Windows.

It contains:

- Some sample Page
- Some sample ViewModel
- Translatable strings
- Colors and Styles 
- Light and Dark Themes
- Dependency Injection

If you get an error on the MAUI project when building the Deve.All solution, try performing a Rebuild on the MAUI project.

### Screenshots

<a href="https://raw.githubusercontent.com/teracat/Deve/refs/heads/main/client-maui-login-windows.png" title="Windows: Login View"><img src="https://raw.githubusercontent.com/teracat/Deve/refs/heads/main/client-maui-login-windows.png" width="500" alt="Windows: Login View"></a> 
<a href="https://raw.githubusercontent.com/teracat/Deve/refs/heads/main/client-maui-cities-windows.png" title="Windows: Cities View"><img src="https://raw.githubusercontent.com/teracat/Deve/refs/heads/main/client-maui-cities-windows.png" width="500" alt="Windows: Cities View"></a><br>
<a href="https://raw.githubusercontent.com/teracat/Deve/refs/heads/main/client-maui-login-android.png" title="Android: Login View"><img src="https://raw.githubusercontent.com/teracat/Deve/refs/heads/main/client-maui-login-android.png" width="200" alt="Android: Login View"></a>
<a href="https://raw.githubusercontent.com/teracat/Deve/refs/heads/main/client-maui-cities-android.png" title="Android: Cities View"><img src="https://raw.githubusercontent.com/teracat/Deve/refs/heads/main/client-maui-cities-android.png" width="200" alt="Android: Cities View"></a>

## [WPF](https://github.com/teracat/Deve/tree/main/Clients/Wpf)

WPF sample client which can be used as a template. Is uses the Core (Embedded) to access the data and to update it (it can add, update and delete countries and states).

It contains:

- Some sample Window
- Some sample ViewModel
- Translatable strings
- Colors and Styles
- Some custom Control and Style
- FontAwesome6 icons (Nuget required: FontAwesome6.Svg)
- Dependency Injection


### Screenshots

<a href="https://raw.githubusercontent.com/teracat/Deve/refs/heads/main/client-wpf-login.png" title="Login Window"><img src="https://raw.githubusercontent.com/teracat/Deve/refs/heads/main/client-wpf-login.png" width="200" alt="Login Window"></a> 
<a href="https://raw.githubusercontent.com/teracat/Deve/refs/heads/main/client-wpf-main.png" title="Main Window"><img src="https://raw.githubusercontent.com/teracat/Deve/refs/heads/main/client-wpf-main.png" width="300" alt="Main Window"></a>
