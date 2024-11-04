## Prerequisites
- .NET 8
- Visual Studio or Visual Studio Code

## Step-by-Step Installation Guide
1. Clone the repository:
   ```bash
   git clone https://github.com/teracat/Deve.git

2. Navigate to the project directory:
   ```bash
   cd Deve

3. Create new dotnet template
   ```bash
   Windows:
   dotnet new install .\

   Linux:
   dotnet new install ./

4. Navigate to the base path where you want to create your new project
   ```bash
   cd ..

5. Create the new project:
   ```bash
   dotnet new deve -n YourNewProjectName

6. In the folder YourNewProjectName you will have the newly created project


**Note:** Don't use punctuation marks in the name, it will also be used as the namespace.

