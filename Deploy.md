> **Note:** This documentation refers to Version 2.
> Continuous Delivery was not available in Version 1.

> This page is still in progress...

The project comes with some GitHub workflows to help you deploy it. These are the options included and how to use them as a starting point:

## Azure App Service

The Api project can be deployed to an Azure App Service.


## AKS

Using the docker images and the Helm templates, you can deploy the following services to AKS (Azure Kubernetes Service):

- Api
- Redis
- Prometheus
- Zipkin
- Grafana

To protect the monitoring services (prometheus, zipkin and grafana) the following services are also deployed:

- Keykloak
- PostgresSQL

All the services will be accessible throw HTTPS using a Let's encrypt certificate.
