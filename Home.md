AmeriCorps MVMS Getting Started Guide

This document outlines the steps required to set up your development environment for the AmeriCorps MVMS project. It covers everything from installing prerequisite tools, cloning repositories, configuring application settings, setting up the local database, and verifying that everything is working correctly.

Note: This guide is a starting point and may be updated as requirements change. Check back periodically for updates or additional setup instructions.
1. Prerequisites

Ensure you have the following tools and libraries installed on your local machine:

Node.js and NPM:
Install [Node.js](https://nodejs.org/). It comes with npm.
It is recommended to use [nvm (Node Version Manager)](https://github.com/coreybutler/nvm-windows) to manage Node versions.
.NET 8.0:
Download and install from [here](https://dotnet.microsoft.com/en-us/download/dotnet/8.0).
IDE:
Visual Studio 2022, Visual Studio Code, or JetBrains Rider are recommended.
For Visual Studio Code Users:
Install the following extensions to work with C# projects:
.NET Install Tool
C#
C# Dev Kit
Opening the solution file (e.g., .sln) ensures the project loads correctly with all configurations.
Database Tool:
[DBeaver](https://dbeaver.io/) to view and manage your database.
Docker:
Install Docker Desktop for running containerized environments.
Azure CLI:
Install from [here](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli) to interact with Azure resources (e.g., for authentication).
Git:
Used for cloning repositories and version control.
2. Repository Cloning

All project repositories are hosted on GitHub under the [Fedtec-LLC organization](https://github.com/Fedtec-LLC).

To clone a repository:

Open a terminal or command prompt.
Run the following command, replacing <repository-name> with the desired repository (for example, fa-americorps-portal):
git clone https://github.com/Fedtec-LLC/fa-americorps-portal.git
You can clone any other repositories from the organization using a similar command.

3. Application-Specific Setup and Configuration

3.1 Frontend (React JS Application)
Overview

The React JS application contains the front-end code for the AmeriCorps member portal as well as a backend to support front-end operations.

Tools & Versions

.NET 8.0
Node.js version 20.11.1
Setting Up .NET 8.0

Download .NET 8.0 from the official [Microsoft download page](https://dotnet.microsoft.com/en-us/download/dotnet/8.0).
Choose an IDE: Visual Studio 2022, Visual Studio Code, or Rider.
Setting Up Node

Install [nvm](https://github.com/coreybutler/nvm-windows) for Windows (or the equivalent for your OS).
With nvm, install and use the specific Node version:
nvm install 20.11.1
nvm use 20.11.1
Tip: You may encounter different minor versions in your commands—ensure consistency with the version required by the project.
Setting Up a GitHub Personal Access Token (PAT)

To access GitHub’s package feeds or protected repositories, you need to create a PAT:

Follow [this guide](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens) to create your token.
Choose the Classic token with permission read:packages.
Once generated, store your PAT securely.
Your project includes a NuGet.config that reads these values from environment variables. Set the following variables:

GITHUB_FT_USERNAME: Your GitHub username.
GITHUB_FT_TOKEN: Your generated PAT.
If these variables are not set, Visual Studio will prompt you for credentials.

Running the React Application

Install Dependencies:
Navigate to the client application directory:
cd {solution location}/AmeriCorps.MemberPortal/ClientApp
npm i
Build and Launch:
If packages have been added, run:
npm run build
npm run dev
If no new packages have been added, only npm run dev is needed.
Local API Proxy Configuration:
In the vite.config.js file, adjust the API proxy target if you’re developing locally:
server: {
    proxy: {
      '/api': {
        target: 'https://app-memberportal-dev-001.azurewebsites.net/api',
        changeOrigin: true,
        rewrite: (path) => path.replace(/^\/api/, ''),
      },
    },
  }
Routing:
Routes are configured in the file {solution location}/AmeriCorps.MemberPortal/ClientApp/src/utils/Routes.ts and matched with components from ~/src/App.jsx.
3.2 API Setup
Overview

The backend APIs follow a consistent structure:

API projects
Unit tests
Entity Framework migrations
Database updater projects
Database Pre-Requisites

Postgres:
Download from [PostgreSQL.org](https://www.postgresql.org/download/).
Entity Framework Tools:
Ensure you have [.NET 8](https://dotnet.microsoft.com/en-us/download/dotnet/8.0) and EF tools installed (see [EF CLI instructions](https://learn.microsoft.com/en-us/ef/core/cli/dotnet#installing-the-tools)).
Configuration File Setup

The application loads the database connection string from Azure Key Vault by default. For local development, you must create an override file:

Create appsettings.local.json:
Place this file in each API’s project folder (commonly excluded via .gitignore).
{
  "ListingsContextOptions": {
    "DefaultConnectionString2": "Your Local Connection String"
  }
}
Replace "ListingsContextOptions" with the appropriate name used in your API if different.
Database Schema Migration:
Open a terminal in the migrations project directory (e.g., AmeriCoeps.ApuName.Data.Migrations) and run:
dotnet ef database update
Running the API Project

Local Database Connection:
Either set your local connection string via appsettings.local.json
Or configure Azure Key Vault secrets through user secrets if connecting to a shared dev environment. See [App Secrets Guide](https://learn.microsoft.com/en-us/aspnet/core/security/app-secrets?view=aspnetcore-8.0&tabs=windows#enable-secret-storage).
Launch the API:
Start the project from your IDE or by running the project via the command line.
Authentication Flow:
Instead of a static client secret, when the API application starts, you will perform an az login using the Azure CLI. This will prompt you to select the subscription to which you wish to connect.
4. Local Development Environment Setup

4.1 Visual Studio Code Extensions
Install the following VS Code extensions to ensure C# code runs smoothly:

.NET Install Tool
C#
C# Dev Kit
Tip: When opening a new project in VS Code, open the solution file (.sln) to load the entire workspace correctly.
4.2 Database Environment via Docker
For setting up your local database environment:

Docker Compose File:
Use the provided Docker Compose file to spin up your Postgres instance. (Paste or reference the file content as needed.)
Example command:

docker-compose -f path/to/docker-compose.yml up -d
Access via DBeaver:
Once Docker is running, connect to the Postgres container using DBeaver with the appropriate connection settings (host, port, username, password).
5. Verification

After completing the setup, verify your environment with the following steps:

5.1 Running Unit Tests and Checking Code Coverage
Unit Tests:
Use your IDE or run the test project(s) via command line using:
dotnet test
Code Coverage:
If code coverage is configured (e.g., using Coverlet or another tool), follow the project-specific instructions to generate a report.
5.2 Running the Application Locally
Backend:
Start the API project (using the configured local or development database connection).
Frontend:
Launch the front-end by running the Node commands mentioned above.
Confirm that:

The front-end properly connects to the backend (use the proxy settings if necessary).
The API endpoints are responsive.
Authentication via az login works as expected for accessing Azure resources.
6. Troubleshooting & Next Steps

Environment Variables:
Verify that your environment variables (e.g., GITHUB_FT_USERNAME and GITHUB_FT_TOKEN) are correctly set.
Solution File:
Always open the solution file in your IDE so that project references and configurations load properly.
Database Connectivity:
If you encounter issues with the local database, ensure:
The connection string in appsettings.local.json is correct.
The Docker container for Postgres is running.
You can connect using DBeaver with the provided credentials.
Further Customization:
Update configuration files and setup scripts as needed for your workflow. Document any changes for future new developers.
Conclusion

You should now have a fully set up development environment for the AmeriCorps MVMS project:

Prerequisite tools installed
Required repositories cloned
Frontend and API applications configured
Local database environment established via Docker
Verification through unit tests and local application runs
Welcome aboard, and happy coding!