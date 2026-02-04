## Open Telemetry

The Api project is prepared to include telemetry and metrics using the library Open Telemetry.

Check the _AddDiagnostics_ method in [Common.Api\ApiBuilder](https://github.com/teracat/Deve/blob/main/Common.Api/ApiBuilder.cs#L411).

It uses the method _AddDiagnosticsOpenTelemetry_ defined in [Extra\Diagnostics.OpenTelemetry.AspNetCore\OpenTelemetryWebApplicationBuilderExtensions.cs](https://github.com/teracat/Deve/blob/main/Extra/Diagnostics.OpenTelemetry.AspNetCore/OpenTelemetryWebApplicationBuilderExtensions.cs).

This method configures the logging, metrics and tracing to use Open Telemetry.

By default, it uses the [Prometheus](https://prometheus.io/docs/introduction/overview/) and [Zipkin](https://zipkin.io/) exporters, but it will depend on the configuration of the following parameters:

* _PROMETHEUS_SCRAPE_ENDPOINT_: use Prometheus exporter (defaults to /metrics).
* _ZIPKIN_URL_: use Zipkin exporter (when using Docker, it will be set to http://zipkin:9411). 
* _OTEL_EXPORTER_OTLP_ENDPOINT_: use OTLP exporter (by default is disabled).
* _APPLICATIONINSIGHTS_CONNECTION_STRING_: use [Azure Application Insights](https://learn.microsoft.com/es-es/azure/azure-monitor/app/app-insights-overview) as exporter (disabled by default)

> _Prometheus collects metrics from configured targets at given intervals, evaluates rule expressions, displays the results, and can trigger alerts when specified conditions are observed_

> _Zipkin is a distributed tracing system_

> _Azure Monitor Application Insights is an OpenTelemetry feature of [Azure Monitor](https://learn.microsoft.com/en-us/azure/azure-monitor/overview) that offers application performance monitoring (APM) for live web applications_

## Sentry

## Azure Application Insights

