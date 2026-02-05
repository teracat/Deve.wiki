> **Note:** This documentation refers to Version 2.
> Diagnostics were not available in Version 1.

## Open Telemetry

The Api project is prepared to include telemetry (logs, metrics and tracing) data using the library [OpenTelemetry](https://opentelemetry.io/).

Check the _AddDiagnostics_ method in [Common.Api\ApiBuilder](https://github.com/teracat/Deve/blob/main/Common.Api/ApiBuilder.cs#L411).

It uses the method _AddDiagnosticsOpenTelemetry_ defined in [Extra\Diagnostics.OpenTelemetry.AspNetCore\OpenTelemetryWebApplicationBuilderExtensions.cs](https://github.com/teracat/Deve/blob/main/Extra/Diagnostics.OpenTelemetry.AspNetCore/OpenTelemetryWebApplicationBuilderExtensions.cs).

This method configures the logging, metrics and tracing to use Open Telemetry.

By default, it uses the Prometheus and Zipkin exporters, but it will depend on the configuration of the following parameters:

* _PROMETHEUS_SCRAPE_ENDPOINT_: use Prometheus exporter (defaults to /metrics).
* _ZIPKIN_URL_: use Zipkin exporter (when using Docker, it will be set to http://zipkin:9411). 
* _OTEL_EXPORTER_OTLP_ENDPOINT_: use OTLP exporter (by default is disabled).
* _APPLICATIONINSIGHTS_CONNECTION_STRING_: use [Azure Application Insights](https://learn.microsoft.com/es-es/azure/azure-monitor/app/app-insights-overview) as exporter (disabled by default)

> _[Prometheus](https://prometheus.io/docs/introduction/overview/) collects metrics from configured targets at given intervals, evaluates rule expressions, displays the results, and can trigger alerts when specified conditions are observed_

> _Azure Monitor Application Insights is an OpenTelemetry feature of [Azure Monitor](https://learn.microsoft.com/en-us/azure/azure-monitor/overview) that offers application performance monitoring (APM) for live web applications_

> _[Zipkin](https://zipkin.io/) is a distributed tracing system_

<a href="https://raw.githubusercontent.com/teracat/Deve/refs/heads/main/diagnostics-traces-zipkin.png" title="Diagnostics - Zipkin"><img src="https://raw.githubusercontent.com/teracat/Deve/refs/heads/main/diagnostics-traces-zipkin.png" width="794" alt="Diagnostics - Zipkin"></a> 

> _[Grafana](https://grafana.com/) is an open and composable observability platform_

<a href="https://raw.githubusercontent.com/teracat/Deve/refs/heads/main/diagnostics-metrics-grafana.png" title="Diagnostics - Grafana"><img src="https://raw.githubusercontent.com/teracat/Deve/refs/heads/main/diagnostics-metrics-grafana.png" width="900" alt="Diagnostics - Grafana"></a> 

## Sentry

[Sentry.io](https://sentry.io/) is an application performance monitoring & error tracking software.

You can create a free account at [https://sentry.io/welcome/](https://sentry.io/welcome/).

If you want to use Sentry, add the project Deve.Diagnostics.Sentry.AspNetCore as a reference in the Common.Api project, uncomment the following line in ApiBuilder and define your DSN in the appsettings:

```csharp
builder.WebHost.AddDiagnosticsSentry();
```

To use OpenTelemetry with Sentry, you need to add the Extra\Sentry.OpenTelemetry package.

You can also use Sentry in the MAUI Client: add the project Deve.Diagnostics.Sentry.Maui as a reference, uncomment the following line and change the DSN with your own.

```csharp
.AddDiagnosticsSentry(sentryDsn: "Use your DSN")
```

You should also modify the [ServiceProviderHelper](https://github.com/teracat/Deve/blob/main/Clients/Maui/Helpers/ServiceProviderHelper.cs) file to use Sentry instead of OpenTelemetry:

```csharp
// If you want to use Sentry, comment the previous two lines and uncomment the next two lines. Use SentryHttpMessageHandler to capture HTTP requests in Sentry.
services.AddSingleton<IDiagnosticsTransactionHandler, TransactionHandlerSentry>();
services.AddSingleton<IData, SdkMain>(provider => new SdkMain(Sdk.EnvironmentType.Staging, new SentryHttpMessageHandler(new LoggingHandlerLog())));
```

<a href="https://raw.githubusercontent.com/teracat/Deve/refs/heads/main/diagnostics-traces-sentry.png" title="Diagnostics - Sentry"><img src="https://raw.githubusercontent.com/teracat/Deve/refs/heads/main/diagnostics-traces-sentry.png" width="485" alt="Diagnostics - Sentry"></a> 


## Azure Application Insights

OpenTelemetry can be configured to send the data to Azure Application Insights. To do so, you need to set the APPLICATIONINSIGHTS_CONNECTION_STRING.

In the [Extra\Diagnostics.OpenTelemetry.AspNetCore\OpenTelemetryWebApplicationBuilderExtensions](https://github.com/teracat/Deve/blob/main/Extra/Diagnostics.OpenTelemetry.AspNetCore/OpenTelemetryWebApplicationBuilderExtensions.cs#L119) you can see how it's added:

```csharp
if (!string.IsNullOrWhiteSpace(azureAppInsightsConnectionString))
{
    Log.Debug("{DiagnosticsProvider} - Enabling Azure Monitor...", DiagnosticsProvider);

    _ = otel.UseAzureMonitor(o => o.ConnectionString = azureAppInsightsConnectionString);
}
```

For the MAUI Client sample, it can also be included by setting the _azureAppInsightsConnectionString_ argument when calling the method _AddDiagnosticsOpenTelemetry_:

```csharp
.AddDiagnosticsOpenTelemetry(azureAppInsightsConnectionString: "", zipkinUrl: null, funcConfigTracing: (tracing) =>
```

This will include the AzureMonitor exporter (see it in [Extra\Diagnostics.OpenTelemetry.Maui\OpenTelemetryServiceCollectionExtensions](https://github.com/teracat/Deve/blob/main/Extra/Diagnostics.OpenTelemetry.Maui/OpenTelemetryServiceCollectionExtensions.cs#L51)):

```csharp
if (!string.IsNullOrWhiteSpace(azureAppInsightsConnectionString))
{
    Log.Debug("{DiagnosticsProvider} - Enabling Azure Monitor...", DiagnosticsProvider);

    _ = otel.UseAzureMonitorExporter(options => options.ConnectionString = azureAppInsightsConnectionString);
}
```

<a href="https://raw.githubusercontent.com/teracat/Deve/refs/heads/main/diagnostics-traces-azure.png" title="Diagnostics - Azure App Insights"><img src="https://raw.githubusercontent.com/teracat/Deve/refs/heads/main/diagnostics-traces-azure.png" width="500" alt="Diagnostics - Azure App Insights"></a> 
