> **Note:** This documentation refers to Version 2. This page has been generated with the help of the AI [Codex](https://chatgpt.com/codex)  
> Continuous Delivery was not available in Version 1.

> **This page is not finished yet...**

The project comes with some GitHub workflows to help you deploy its services. These are the options included and how to use them as a starting point:

## Azure App Service

The Api project can be deployed to an Azure App Service using the workflows:
- `.github/workflows/deploy-api-production.yml` (trigger)
- `.github/workflows/deploy-azure-api.yml` (build + deploy)

It applies **when `DEPLOY_TYPE=api`**.

### Prerequisites (Azure)

#### 1. Create an Azure Web App (.NET 10)
Create an Azure App Service (Web App) configured for **.NET 10**.

> Official docs:  
> https://learn.microsoft.com/azure/app-service/quickstart-dotnetcore

#### 2. Enable Application Insights (Optional)
If you enable it during creation, the connection string is set automatically.  
If you enable it later, add the environment variable:

| Name | Description |
| ------------- | ------------- |
| APPLICATIONINSIGHTS_CONNECTION_STRING | Connection String for Application Insights |

> Official docs:  
> https://learn.microsoft.com/azure/azure-monitor/app/app-insights-overview  
> https://learn.microsoft.com/azure/azure-monitor/app/connection-strings

#### Azure App Service Configuration (App Settings)

Add these **App Settings** (environment variables) in the Azure Web App:

| Name | Description | Format |
| ------------- | ------------- | ------------- |
| AppSettings__JwtKeys__SigningSecretKey | The secret key used to sign the JWT token | 32-character string |
| AppSettings__JwtKeys__EncryptionSecretKey | The secret key used to encrypt the JWT token | 32-character string |


> Official docs (App Settings):  
> https://learn.microsoft.com/azure/app-service/configure-common#configure-app-settings

### GitHub Actions: Environment & Secrets

Create a **GitHub Actions environment** named `production` and add the following:

#### Secrets (production environment)

| Name | Description |
| ------------- | ------------- |
| AZURE_WEBAPP_PUBLISH_PROFILE | Publish profile file contents to publish the API project to Azure |

To obtain the publish profile:

1. Go to your App Service.
2. Ensure **SCM Basic Auth Publishing Credentials** is enabled.
3. Download the publish profile from the App Service overview.

> Official docs:  
> https://learn.microsoft.com/azure/app-service/deploy-github-actions?tabs=applevel%2Caspnetcore  
> https://learn.microsoft.com/azure/app-service/deploy-github-actions?tabs=applevel%2Caspnetcore#configure-the-github-secret  
> https://learn.microsoft.com/azure/app-service/configure-basic-auth#scm-basic-authentication

#### Environment Variables (production environment)

| Name | Description | 
| ------------- | ------------- |
| AZURE_WEBAPP_NAME | name of the Azure Web App |
| DEPLOY_TYPE | api (this value is required so the workflow only deploys the api project to Azure Web App) |


> Official docs (GitHub environments & variables):  
> https://docs.github.com/actions/deployment/targeting-different-environments/using-environments-for-deployment  
> https://docs.github.com/actions/learn-github-actions/variables

### How the Workflow Works

- `deploy-api-production.yml` runs on specific **push/tag events**.
- It calls `deploy-azure-api.yml` when `DEPLOY_TYPE=api`.
- The deployment uses the publish profile to push the built API to the **Azure Web App**.

### Deployment Triggers

The following events **trigger API deployment**:

#### 1. For all production (includes API)
- Push to branch: production/all
- Create tags: all/vX.X.X or vX.X.X

#### 2. For API only
- Push to branch: production/api
- Create tags: api/vX.X.X

<br><br>
***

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
