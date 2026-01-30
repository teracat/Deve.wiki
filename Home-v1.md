> **Note:** This documentation refers to Version 1.
> For the updated Version 2 documentation, see [Home](https://github.com/teracat/Deve/wiki).

Welcome to the **Deve** project Wiki. This project is a **template for .NET developers** that provides a structure to start new projects. The main goals of the project are to facilitate the creation of new projects and promote best development practices.

It is designed to be flexible and adaptable, allowing you to change data access strategies without needing to overhaul the entire project.

## Main Objectives
- Provide a solid starting point for new .NET projects.
- Encourage the use of best practices in software development.
- Simplify the setup and configuration process.

## Features
- **Modular Structure:** The template is organized into different layers, making it easy to manage and extend. You can change on layer implementation without affecting other layers. For example, you can change the API implementation from Nancy (which is deprecated) to ASP.NET Core and the rest of the projects will stay the same.
- **Flexible Data Access:** Easily switch between different data access methods (SQL Database -SQL Server, Oracle, MySQL, PostgreSQL...-, NoSQL Databases -MongoDB, Cosmos DB...-, using some framework -Entity Framework, Dapper...-, etc.) without significant changes to the codebase.
- **Best Practices:** Implements best practices for data access, ensuring maintainability and scalability.
- **Extensible:** Designed to be extended and customized to fit your specific needs.

## Project Structure

- **/Auth**: Contains definitions used to authenticate the user, to generate and validate tokens and to check permissions.
- **/Client**: Presentation layer (application of any type: Console, Service, MAUI, WPF, Web, etc.).
- **/Common**: Contains definitions used in the other projects and useful methods that can be used in any project.
- **/Common.Api**: Contains common definitions used in the Api projects.
- **/Common.Sdk**: Contains common definitions used in the Sdk projects.
- **/Core**: Contains business logic.
- **/DataSource**: Contains data access logic (from database, files, or any other data source).
- **/External**: Projects for external use (external parties). See next section.
- **/Extra**: Projects that use additional nugget packages like Log Providers that can be included in your projects to use other Log providers (NLog, log4net or NetCore system). In the Common there are some basic Log Providers (Console, Debug and Trace). There is also the Auth.Jwt to use JWT tokens.
- **/Internal**: Projects for internal use.
- **/Tests**: Tests on the other projects.

## Internal vs External

The following projects have two implementations: Internal & External.

- **Api**: Allow communication to the Core from another machine or application.
- **Common**: Definitions used in internal/external projects. The definitions in Internal/Common won't be accessible from External projects.
- **Sdk**: Library used by the Clients to communicate with the Api.

If you plan to use the project for internal use and give access to external parties with restricted functionalities, then you can separate the definitions using both projects.

If you will use it only for internal use, then use only the Internal projects but keep the structure; you might need to add the external projects in the future.

## Client: Embedded vs Sdk

Embedded Clients do not use the SDK; instead, they include the Core in the project so you can deploy an application that does not need an API to be used. This could be an application that accesses a Database which is in the same computer or network.

Sdk Clients use the SDK project, which means that the API will have to be published. It is up to you where the API is published. This is useful if you plan to publish the API project to the cloud. To test it, you may need to change the URL to connect to in [ApiConstants](https://github.com/teracat/Deve/blob/main/Common/ApiConstants.cs) for External SDK or in [ApiInternalConstants](https://github.com/teracat/Deve/blob/main/Internal/Common/ApiInternalConstants.cs) for Internal SDK.

In the Client applications, you should use the IData interface as the connector to the data. This way, you can change your application from Embedded to Sdk, or vice versa, just by changing the referenced project and the class used as the IData implementation. Just take into account to pick the [IData](https://github.com/teracat/Deve/blob/main/Internal/Common/Data/IData.cs) from the Internal/Common project for internal projects.

## Publishable Projects

- Clients
- Internal/Api
- External/Api
- External/Sdk (Internal will be used directly in your internal clients, it doesn't need to be published)

## Docker
You can run Deve.External.Api and Deve.Internal.Api using Docker and docker compose, making it easier to test or deploy the API projects in isolated environments.

### Files
In the .docker directory there are the following files:
- Dockerfile.ApiInternal: used to containerize the Deve.Internal.Api project.
- Dockerfile.ApiExternal: used to containerize the Deve.External.Api project.
- compose.yml: base file to run the APIs and Redis containers.
- compose.override.yml: definitions file for development.
- compose.prod.yml: definitions file for production.
- https/dev_cert.pfx: certificate file to be able to use HTTPS in the development container.

### How to use it
1. Enter the [.docker](https://github.com/teracat/Deve/tree/main/.docker) directory:
   ```bash
   cd .docker
   ```

2. Run the following command to build and start the containers using the development configuration:
   ```bash
   docker compose -f compose.yml -f compose.override.yml up --build
   ```

3. Access External API at: https://localhost:7175/swagger/index.html or http://localhost:8081/swagger/index.html

4. Access Internal API at: https://localhost:7245/swagger/index.html or http://localhost:8080/swagger/index.html

<br><br>
Redis will be available and used automatically.  
<br>

If you want to build and start the production images, run this command instead:
   ```bash
   docker compose -f compose.yml -f compose.prod.yml up --build  
   ```

If you want to build but not start the production images, run this command instead::
   ```bash
   docker compose -f compose.yml -f compose.prod.yml up --build --no-start  
   ```
