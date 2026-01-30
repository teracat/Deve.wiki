> **Note:** This documentation refers to Version 2.
> For the old Version 1 documentation, see the [Home v1](https://github.com/teracat/Deve/wiki/Home-v1).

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

- **/Api**: Allow communication to the Core from another machine or application.
- **/Client**: Client apps (application of any type: Console, Service, MAUI, WPF, Web, etc.).
- **/Common**: Contains definitions used in the other projects and useful methods that can be used in any project.
- **/Common.Api**: Contains common definitions used in the Api project.
- **/Core**: Contains core IData implementation to be used in embedded applications.
- **/Extra**: Projects that use additional nugget packages like Log Providers that can be included in your projects to use other Log providers (NLog, log4net or NetCore system). In the Common there are some basic Log Providers (Console, Debug and Trace). There is also the Auth.Jwt to use JWT tokens.
- **Sdk**: Library used by the Clients to communicate with the Api (Http).
- **/Tests**: Tests on the other projects.

## Client: Embedded vs Sdk

Embedded Clients do not use the SDK; instead, they include the Core in the project so you can deploy an application that does not need an API to be used. This could be an application that accesses a Database which is in the same computer or network.

Sdk Clients use the SDK project, which means that the API will have to be published. It is up to you where the API is published. This is useful if you plan to publish the API project to the cloud. To test it, you may need to change the URL to connect to in [ApiConstants](https://github.com/teracat/Deve/blob/main/Common/ApiConstants.cs) for External SDK or in [ApiInternalConstants](https://github.com/teracat/Deve/blob/main/Internal/Common/ApiInternalConstants.cs) for Internal SDK.

In the Client applications, you should use the IData interface as the connector to the data. This way, you can change your application from Embedded to Sdk, or vice versa, just by changing the referenced project and the class used as the IData implementation.

## Publishable Projects

- Clients
- Api

## Docker
You can run Deve.Api using Docker and docker compose, making it easier to test or deploy the API project in an isolated environment.

### Files
In the .docker directory there are the following files:
- Dockerfile.Api: used to containerize the Deve.Api project.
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

3. Access API at: https://localhost:7245/swagger/index.html or http://localhost:8080/swagger/index.html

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
