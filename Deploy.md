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

1. Create an Azure App Service (Web App) configured for **.NET 10**.

> Official docs:  
> https://learn.microsoft.com/azure/app-service/quickstart-dotnetcore

2. Enable Application Insights (Optional)
If you enable it during creation, the connection string is set automatically.  
If you enable it later, add the environment variable:

| Name | Description
| ------------- | ------------- |
| APPLICATIONINSIGHTS_CONNECTION_STRING | Connection String for Application Insights |

> Official docs:  
> https://learn.microsoft.com/azure/azure-monitor/app/app-insights-overview  
> https://learn.microsoft.com/azure/azure-monitor/app/connection-strings

3. Add these environment variables for **App Settings** in the Azure Web App:

| Name | Description | Format |
| ------------- | ------------- | ------------- |
| AppSettings__JwtKeys__SigningSecretKey | The secret key used to sign the JWT token | 32-character string |
| AppSettings__JwtKeys__EncryptionSecretKey | The secret key used to encrypt the JWT token | 32-character string |

> Official docs (App Settings):  
> https://learn.microsoft.com/azure/app-service/configure-common#configure-app-settings

### GitHub Actions: Environment & Secrets

Create a **GitHub Actions environment** named `production` and add the following:

Secrets:

| Name | Description | Type |
| ------------- | ------------- | ------------- |
| AZURE_WEBAPP_PUBLISH_PROFILE | Publish profile file contents to publish the API project to Azure | Secret |

To obtain the publish profile:

1. Go to your App Service.
2. Ensure **SCM Basic Auth Publishing Credentials** is enabled.
3. Download the publish profile from the App Service overview.

> Official docs:  
> https://learn.microsoft.com/azure/app-service/deploy-github-actions?tabs=applevel%2Caspnetcore#configure-the-github-secret  
> https://learn.microsoft.com/azure/app-service/configure-basic-auth#scm-basic-authentication  

Variables:

| Name | Description | Type |
| ------------- | ------------- | ------------- |
| AZURE_WEBAPP_NAME | name of the Azure Web App | Variable |
| DEPLOY_TYPE | api (this value is required so the workflow only deploys the api project to Azure Web App) | Variable |

> Official docs (GitHub environments & variables):  
> https://docs.github.com/actions/deployment/targeting-different-environments/using-environments-for-deployment  
> https://docs.github.com/actions/learn-github-actions/variables

### How the Workflow Works

- `deploy-api-production.yml` runs on specific **push/tag events**.
- It calls `deploy-azure-api.yml` when `DEPLOY_TYPE=api`.
- The deployment uses the publish profile to push the built API to the **Azure Web App**.

### Deployment Triggers

The following events **trigger API deployment**:

1. For all production (includes API)
- Push to branch: production/all
- Create tags: all/vX.X.X or vX.X.X

2. For API only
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

### Persistence
- PostgreSQL persists data for Keycloak and Grafana.
- Prometheus persists to a PVC.
- Zipkin keeps data in memory (to be improved in future versions).

### Prerequisites
- A GitHub repository with GitHub Actions enabled.
- An Azure subscription.

1. Create a GitHub environment named **production** (or adjust workflows if you don't use environments).  

> Official docs  
> - Create/manage environments: https://docs.github.com/en/actions/deployment/targeting-different-environments/using-environments-for-deployment  
> - Configure GitHub secrets: https://docs.github.com/en/actions/security-guides/encrypted-secrets  
> - Configure GitHub variables: https://docs.github.com/en/actions/learn-github-actions/variables

2. Create an Azure Account if you do not have one.  

> Official docs  
> - Azure account creation: https://azure.microsoft.com/free/

3. Create an Azure Container Registry (ACR) and save the following values for GitHub:  

| Name | Description | Example | Type |
| ------------- | ------------- | ------------- | ------------- |
| ACR_LOGIN_SERVER | The login server URL of your Azure Container Registry | myacr.azurecr.io | Variable |
| ACR_USERNAME | The username for accessing the ACR (usually the registry name) | myacr | Variable |
| ACR_PASSWORD | The password or access key for the ACR |  | Secret |

> Official docs  
> - Create an ACR: https://learn.microsoft.com/azure/container-registry/container-registry-get-started-portal

4. Create an AKS cluster and save:  

| Name | Description | Example | Type |
| ------------- | ------------- | ------------- | ------------- |
| AKS_CLUSTER_NAME | The name of the AKS cluster to deploy to | myaks | Variable |
| AKS_RESOURCE_GROUP | The name of the Azure resource group containing the AKS cluster | aks | Variable |

During integrations, select the ACR from the previous step and **disable managed Grafana and Prometheus**.

> Official docs  
> - Create an AKS cluster: https://learn.microsoft.com/azure/aks/kubernetes-walkthrough-portal
> - Integrate ACR with AKS: https://learn.microsoft.com/azure/aks/cluster-container-registry-integration

5. Create Azure Credentials for GitHub Actions and save that JSON.

Run in Azure Cloud Shell (replace `<SubscriptionId>` with your Azure subscription id):
```
az ad sp create-for-rbac --name "github-actions-deploy" --role Contributor --scopes /subscriptions/<SubscriptionId> --json-auth
```
> Official docs
> - Create a service principal for GitHub Actions: https://learn.microsoft.com/azure/developer/github/connect-from-azure?tabs=azure-portal%2Clinux#create-a-service-principal

| Name | Description | Format | Type |
| ------------- | ------------- | ------------- | ------------- |
| AZURE_CREDENTIALS | The Azure credentials to authenticate when deploying | JSON | Secret |

6. Create the following GitHub secrets:  

| Name | Description | Format | Type |
| ------------- | ------------- | ------------- | ------------- |
| AZURE_CREDENTIALS | The Azure credentials created in the previous step | JSON | Secret |
| JWT_SIGNING_SECRET_KEY | The secret key used to sign the JWT token | 32-character string | Secret |
| JWT_ENCRYPTION_SECRET_KEY | The secret key used to encrypt the JWT token | 32-character string | Secret |
| COOKIE_SECRET | Key used by oauth2-proxy to encrypt and sign session cookies | 32-byte secrets (Base64) | Secret |
| SECRET_GRAFANA | Secret for Grafana in Keycloak | 32-byte secrets (Base64) | Secret |
| SECRET_PROMETHEUS | Secret for Prometheus in Keycloak | 32-byte secrets (Base64) | Secret |
| SECRET_ZIPKIN | Secret for Zipkin in Keycloak | 32-byte secrets (Base64) | Secret |

> Official docs  
> - OAuth2 Proxy secret generation: https://oauth2-proxy.github.io/oauth2-proxy/configuration/overview/

7. Find the AKS public IP resource in the **MC_*** resource group and set this environment variable to GitHub:

| Name | Description | Format | Type |
| ------------- | ------------- | ------------- | ------------- |
| AKS_PUBLIC_IP | Public IP for AKS | IP | Variable |

Then configure DNS for your domain and map all subdomains to the AKS public IP (recommended: CNAME to Azure Public IP DNS label).

> Official docs  
> - Azure Public IP + DNS label: https://learn.microsoft.com/azure/virtual-network/ip-services/public-ip-addresses
> - Azure DNS setup: https://learn.microsoft.com/azure/dns/dns-getstarted-portal

8. Set the Keycloak admin password in the GitHub secret:

| Name | Description | Type |
| ------------- | ------------- | ------------- |
| KEYCLOAK_ADMIN_PASSWORD | Password for the admin user to access to the keycloak portal | Secret |

The admin user is used to manage monitoring access in Keycloak.

Monitoring realm and groups:
- Realm: `monitoring`
- Groups: `monitoring_admin`, `monitoring_editor`, `monitoring_viewer`, `grafana-only-viewer`
- Roles inside groups: `grafana-admin`, `grafana-editor`, `grafana-viewer`, `prometheus-access`, `zipkin-access`

> Official docs  
> - Keycloak documentation: https://www.keycloak.org/documentation

9. Configure PostgreSQL Users Password  
Set the GitHub secret:

| Name | Description | Type |
| ------------- | ------------- | ------------- |
| DB_USERS_PASSWORD | PostgreSQL password for all the users (if you prefer to use a different password for each user, you'll need a secret for each service and the superuser) | Secret |

This password is used by the PostgreSQL users for Keycloak and Grafana persistence.

10. Required GitHub Variables  

| Name | Description | Example | Type |
| ------------- | ------------- | ------------- | ------------- |
| DEPLOY_TYPE | The value must be aks to deploy to AKS | aks | Variable |
| LETSENCRYPT_EMAIL | Email for certificate issuance | youremail@domain.com | Variable |
| HOST_API | Host name for the Api endpoint | api.deve.teracat.com | Variable |
| HOST_GRAFANA | Host name for the Grafana endpoint | grafana.deve.teracat.com | Variable |
| HOST_KEYCLOAK | Host name for the Keycloak endpoint | auth.deve.teracat.com | Variable |
| HOST_OAUTH2 |  | oauth2.deve.teracat.com | Variable |
| HOST_PROMETHEUS | Host name for the Prometheus endpoint | prometheus.deve.teracat.com | Variable |
| HOST_ZIPKIN | Host name for the Zipkin endpoint | zipkin.deve.teracat.com | Variable |
| HOST_ROOT | (leading dot) | .deve.teracat.com | Variable |


### Workflows and Services

Once all the secrets an variables are set in GitHub environment, you can deploy the services to your AKS.

#### Services deployed by the AKS workflow
- **api**: publishes the API service and its dedicated Redis.
- **monitoring**: publishes PostgreSQL, OAuth2 Proxy, Cert Manager, Keycloak, Prometheus, Grafana, and Zipkin.

#### Deployment triggers
- **All services (api + monitoring)**
  - Push to `production/all`
  - Tag `all/vX.X.X` or `vX.X.X`
- **API only**
  - Push to `production/api`
  - Tag `api/vX.X.X`
- **Monitoring only**
  - Push to `production/monitoring`
  - Tag `monitoring/vX.X.X`

#### Tag behavior
- Tags define the image version in ACR and the Helm release version.
- Branch pushes use the commit SHA for image tags and the Helm release has no explicit version.

### Rollbacks and Troubleshooting
- Helm failures will trigger a rollback. Re-run the deployment to try again.
- If a Helm deployment hangs or fails, check the logs using the following commands:

```
az login
az aks get-credentials --resource-group <your-aks-resource-group> --name <your-aks-service-name>
kubectl logs <pod-name> -n <namespace>
```

### Namespaces in AKS
- `ingress-nginx`: entrypoint and authentication for monitoring services (first-time only).
- `cert-manager`: SSL certificate issuance/renewal (first-time only).
- `monitoring`: postgresql, keycloak, grafana, prometheus, zipkin.
- `api`: API service and Redis.

### Local Execution

#### Act

You can test workflows execution using the [act](https://github.com/nektos/act) command to deploy all services:

```bash
act.exe -j deploy-all-aks --secret-file .github/production.secrets --env-file .github/production.env -e .github/push-tag.json
```

Example `.github/production.secrets`
```
ACR_PASSWORD=
AZURE_CREDENTIALS=

JWT_SIGNING_SECRET_KEY=
JWT_ENCRYPTION_SECRET_KEY=

KEYCLOAK_ADMIN_PASSWORD=
DB_USERS_PASSWORD=

COOKIE_SECRET=
SECRET_GRAFANA=
SECRET_PROMETHEUS=
SECRET_ZIPKIN=

YOURMODULE_DATASOURCE_CONNECTIONSTRING=
```

Example `.github/production.env`
```
DEPLOY_TYPE=aks
ACR_LOGIN_SERVER=xxxx.azurecr.io
ACR_USERNAME=
AKS_PUBLIC_IP=
AKS_CLUSTER_NAME=
AKS_RESOURCE_GROUP=
HOST_API=api.yourdomain.com
HOST_GRAFANA=grafana.yourdomain.com
HOST_KEYCLOAK=auth.yourdomain.com
HOST_OAUTH2=oauth2.yourdomain.com
HOST_PROMETHEUS=prometheus.yourdomain.com
HOST_ZIPKIN=zipkin.yourdomain.com
HOST_ROOT=.yourdomain.com
LETSENCRYPT_EMAIL=
IMAGE_TAG=latest
```

Example `.github/push-tag.json`
```json
{
  "ref": "refs/tags/v1.2.3",
  "event_name": "push"
}
```

#### ACR
To use the Docker images with Helm, you will need to push the images to ACR.

ACR Log in (before executing, change the ACR name):

```bash
az acr login -n <your-acr-name>
```

Build monitoring services (run them from the project root):

```bash
docker compose -f .docker/compose.yml -f .docker/compose.prod.yml --project-directory .docker --env-file .github/production.env build prometheus zipkin grafana
```

Push monitoring services:

```bash
docker compose -f .docker/compose.yml -f .docker/compose.prod.yml --project-directory .docker --env-file .github/production.env push prometheus zipkin grafana
```

Build API:

```bash
docker compose -f .docker/compose.yml -f .docker/compose.prod.yml --project-directory .docker --env-file .github/production.env build api
```

Push API:

```bash
docker compose -f .docker/compose.yml -f .docker/compose.prod.yml --project-directory .docker --env-file .github/production.env push api
```

#### Helm
You can also use [Helm](https://github.com/helm/helm) to deploy the services (run them from the project root):

First, you will need to login to Azure and get the AKS credentials:

```bash
az login
az aks get-credentials --resource-group <your-aks-resource-group> --name <your-aks-service-name>
```

Install ingress-nginx (before executing, change the AKS public IP):

```bash
helm upgrade --install ingress-nginx .github/helm/ingress-nginx -f .github/helm/ingress-nginx/values.yaml --set ingress-nginx.controller.service.loadBalancerIP=x.x.x.x --dependency-update --namespace ingress-nginx --create-namespace --wait --timeout 20m --debug --atomic
```

Install cert-manager:  

```bash
helm upgrade --install cert-manager .github/helm/cert-manager -f .github/helm/cert-manager/values.yaml --dependency-update --namespace cert-manager --create-namespace --wait --timeout 20m --debug --atomic
```
Install let's encrypt:  

```bash
helm upgrade --install letsencrypt .github/helm/letsencrypt -f .github/helm/letsencrypt/values.yaml -f .github/helm/letsencrypt/values.override.yaml --debug --wait --timeout 20m
```

Example `.github/helm/letsencrypt/values.override.yaml`
```
letsEncrypt:
  email: 'youremail@domain.com'
```

Install monitoring services (before executing, change the ACR server):  

```bash
helm upgrade --install monitoring .github/helm/monitoring -f .github/helm/monitoring/values.yaml -f .github/helm/monitoring/values.override.yaml --dependency-update --namespace monitoring --create-namespace --debug --set "acrLoginServer=xxxx.azurecr.io" --set namespace.name=monitoring --wait --timeout 20m --atomic
```

Example `.github/helm/monitoring/values.override.yaml`
```
oauth2:
  host: 'oauth2.yourdomain.com'
  hostRoot: '.yourdomain.com'
  cookieSecret: '32-byte secrets (Base64). Read above how to generate one'
postgres:
  superPassword: 'UseAStrongPassword!'
keycloak:
  host: 'auth.yourdomain.com'
  adminUser: 'admin'
  adminPassword: 'grafana'
  dbPassword: 'UseAStrongPassword!'
grafana:
  host: 'grafana.yourdomain.com'
  adminPassword: 'UseAStrongPassword!'
  clientSecret: '32-byte secrets (Base64). Read above how to generate one'
  dbPassword: 'UseAStrongPassword!'
prometheus:
  host: 'prometheus.yourdomain.com'
  clientSecret: '32-byte secrets (Base64). Read above how to generate one'
zipkin:
  host: 'zipkin.yourdomain.com'
  clientSecret: '32-byte secrets (Base64). Read above how to generate one'
```

Install Api (before executing, change the ACR server):  

```bash
helm upgrade --install api .github/helm/api -f .github/helm/api/values.yaml -f .github/helm/api/values.override.yaml --namespace "api" --create-namespace --install --set "acrLoginServer=xxxx.azurecr.io" --set "image.tag=latest" --wait --timeout 20m --debug --atomic
```

Example `.github/helm/api/values.override.yaml`
```
api:
  host: 'api.yourdomain.com'
  port: 8080
  yourModuleConnectionString: ''
  jwtSigningSecretKey: 'YouShouldChangeThisKey_MustBe32B'
  jwtEncryptionSecretKey: 'YouShouldChangeThisKey_MustBe32B'
```

To test the API, you can access it using the Swagger (if not disabled in the project source code): https://api.yourdomain.com/swagger/index.html

You will have access to diagnostics, read more about it in the [Diagnostics](https://github.com/teracat/Deve/wiki/Diagnostics) section. But first, you will need to create a user using the Keycloak portal in auth.yourdomain.com, assign a Group and a password. After creating the user, you will use it to access the monitoring services:

- Prometheus: prometheus.yourdomain.com
- Grafana: grafana.yourdomain.com
- Zipkin: zipkin.yourdomain.com
