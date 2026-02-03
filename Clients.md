> **Note:** This documentation refers to Version 2.
> For the old Version 1 documentation, see the [Clients v1](https://github.com/teracat/Deve/wiki/Clients-v1).

Client app samples are provided to show how to use the Core or the Sdk + Api to access the data.

## [Common](https://github.com/teracat/Deve/tree/main/Clients/Common)
Base implementation used in the Console and Service sample projects.

It contains the class [SampleClient](https://github.com/teracat/Deve/blob/main/Clients/Common/SampleClient.cs) which performs some calls to the Api using the Sdk project.

All the results are added to the registered Log Providers.

## [Console](https://github.com/teracat/Deve/tree/main/Clients/Console)

It is a Console project which registers Console provider to Log and performs Sdk and Embedded sample calls.

## [Service](https://github.com/teracat/Deve/tree/main/Clients/Service)

It is a Service project which registers NetCore provider to Log and performs Sdk and Embedded sample calls.

## [MAUI](https://github.com/teracat/Deve/tree/main/Clients/Maui)

MAUI sample client which can be used as a template. It uses the Sdk to perform calls to the Api, so you will need to run the Api to test the MAUI project. You might also need to change the URL of the Api in the [SdkConstants](https://github.com/teracat/Deve/blob/main/Sdk/SdkConstants.cs).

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
