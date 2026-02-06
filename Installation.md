> **Note:** This documentation refers to Version 2.
> For the old Version 1 documentation, see the [Installation v1](https://github.com/teracat/Deve/wiki/Installation-v1).

## Prerequisites
- .NET 10
- Visual Studio or Visual Studio Code (it has been developed using Visual Studio 2026)

## Step-by-Step Installation Guide

You can install the template from Nuget.org or by downloading the repository:

### Install the template from Nuget.org

using this method, you don't need to download the repository.

1. Install the template:
   ```bash
   dotnet new install Teracat.Deve

### Install the template downloading the repository

1. Clone the repository:
   ```bash
   git clone https://github.com/teracat/Deve.git

2. Navigate to the project directory:
   ```bash
   cd Deve

3. Create new dotnet template:
   ```bash
   dotnet new install ./

### Create a new project from the template

Once the template is installed, you can create new projects using it.

1. Navigate to the base path where you want to create your new project
   ```bash
   cd /path

2. Create the new project:
   ```bash
   dotnet new deve -n MyProject

3. In the folder MyProject you will have the newly created project


**Note:** Don't use punctuation marks in the name, it will also be used as the namespace.

## New commands in Version 2

1. Enter into the new project folder:

```bash
cd MyProject
```

2. Create a new module:

```bash
dotnet new deve-module -n Sales -P MyProject --allow-scripts yes
```

3. Create a new feature with CRUD methods:

```bash
dotnet new deve-feature-crud -n Orders -S Order -M Sales -P MyProject --allow-scripts yes
```

This command will generate the following methods: Add, Delete, GetById, GetList and Update.
It will also create all required classes (Requests, Responses, Core, Mappers, Repository, and Validator).

4. Add a new query to get a list of items:

```bash
dotnet new deve-method-query-list -n GetPending -PL Orders -S Order -M Sales -P MyProject --allow-scripts yes
```

5. Add a new query to get a single response item:

```bash
dotnet new deve-method-query -n GetLast -PL Orders -S Order -M Sales -P MyProject --allow-scripts yes
```

6. Add a new command:

```bash
dotnet new deve-method-command -n UpdateStatus -PL Orders -S Order -M Sales -P MyProject --allow-scripts yes
```

7. Create a new feature with no methods:

```bash
dotnet new deve-feature-empty -n Deliveries -S Delivery -M Sales -P MyProject --allow-scripts yes
```
After creating an empty feature, you must add at least one method, for example:

```bash
dotnet new deve-method-command -n SetDelivered -PL Deliveries -S Delivery -M Sales -P MyProject --allow-scripts yes
```

This will generate the following structure:

<a href="https://raw.githubusercontent.com/teracat/Deve/refs/heads/main/module-structure.png" title="Module structure"><img src="https://raw.githubusercontent.com/teracat/Deve/refs/heads/main/module-structure.png" width="237" alt="Module structure"></a> 


## Uninstall

### If it was installed from Nuget.org

1. Uninstall the template:
   ```bash
   dotnet new uninstall Teracat.Deve

### If it was installed by downloading the repository:

1. Navigate to the path where the project was downloaded:
   ```bash
   cd /path

2. Uninstall the template:
   ```bash
   dotnet new uninstall ./


## Install an Older Version  

If you don't want to use the latest version, you can install an older version of the template:  

1. Choose the version you want (check the [Versions](https://github.com/teracat/Deve/wiki/Versions) section of the Wiki for more details).  

2. Install the template with that version:  
   ```bash  
   dotnet new install Teracat.Deve::x.x.x  

3. Now you can create a new project.

You can also find older version branches in the repository.  

