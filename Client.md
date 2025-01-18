Client app samples are provided to show how to use the Core or the Sdk + Api to access the data.

## Common
Base implementation used in the Console and Service sample projects.

It contains the class ClientSampleExternal which performs some calls to the External Api using the External Sdk. It also contains the ClientSampleInternal which uses the Internal Sdk and Api.

The difference is the class used as the implementation of IData (Deve.External vs Deve.Internal).

You have to take into account the differences between External.IData and Internal.IData (for example: in the Internal.IData you can perform add, edit or delete actions which cannot be performed in the External.IData).

All the results are added to the registered Log Providers.

## Console

It is a Console project which registers Console provider to Log and performs External, Internal and Embedded sample calls.

## Service

It is a Service project which registers NetCore provider to Log and performs External, Internal and Embedded sample calls.

## MAUI

MAUI template which uses the Sdk to perform calls to the Api.

It contains:

- Some sample Page
- Some sample ViewModel
- Translatable strings
- Colors and Styles 
- Light and Dark Themes

## WPF

WPF template which uses the Core to access the data and to update it.

It contains:

- Some sample Window
- Some sample ViewModel
- Translatable strings
- Colors and Styles
- Some custom Control and Style
- FontAwesome6 icons (Nuget required: FontAwesome6.Svg)

