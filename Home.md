# Home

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