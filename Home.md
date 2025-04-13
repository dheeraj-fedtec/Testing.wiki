AmeriCorps MVMS – Getting Started Guide

This guide walks you through setting up your local environment for the AmeriCorps MVMS project — including tooling, repositories, database, and local run instructions.

⚠️ Note: This is a living document. Check back for updates or changes.
1. Prerequisites

Install the following tools:

[Node.js](https://nodejs.org/) (Recommended with [nvm](https://github.com/coreybutler/nvm-windows)):
nvm install 20.11.1
nvm use 20.11.1
.NET 8.0
Git
Docker Desktop
[Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli)
[DBeaver](https://dbeaver.io/) (for connecting to local Postgres DB)
IDE Options:
Visual Studio 2022
Visual Studio Code
Be sure to install:
C#
C# Dev Kit
.NET Install Tool
⚙️ Tip: Always open the .sln file to ensure full solution loading in Visual Studio/VS Code.
2. Clone Repositories

All source code is hosted in [Fedtec-LLC GitHub Org](https://github.com/Fedtec-LLC).

Clone the repository you need:

git clone https://github.com/Fedtec-LLC/fa-americorps-portal.git
3. Frontend Setup (React)

Overview
The front-end lives in AmeriCorps.MemberPortal/ClientApp. It is built using React, Vite, and connects to .NET APIs.

Install Dependencies
cd AmeriCorps.MemberPortal/ClientApp
npm install
(Optional, only after package changes):

npm run build
To run the app locally:

npm run dev
API Proxy for Local Development
Edit vite.config.js:

server: {
  proxy: {
    '/api': {
      target: 'https://app-memberportal-dev-001.azurewebsites.net/api',
      changeOrigin: true,
      rewrite: (path) => path.replace(/^\/api/, ''),
    },
  },
}
Routing
Frontend routes are defined in:

AmeriCorps.MemberPortal/ClientApp/src/utils/Routes.ts
Each route maps to a page in App.jsx.

4. GitHub Artifactory Access (PAT)

To authenticate with GitHub NuGet packages:

Create a Classic PAT with read:packages permission:
GitHub PAT Guide
Set these environment variables:
GITHUB_FT_USERNAME=your-github-username
GITHUB_FT_TOKEN=your-pat-token
If not set, Visual Studio will prompt for credentials.

5. Backend API Setup (.NET)

Project Structure
Each backend service contains:

API project
Unit test project
EF Core Migrations project
Database Updater
Postgres Installation
Install Postgres locally:
https://www.postgresql.org/download/

6. Local Database Setup (EF Core + Docker)

Step 1: Docker Compose
Use the project-provided docker-compose.yml to spin up Postgres:

docker-compose -f ./path/to/docker-compose.yml up -d
Step 2: Connect via DBeaver
Use the following DB credentials (or update based on docker-compose.yml):

Host: localhost
Port: 5432
Username/Password: defined in your Docker config
7. EF Core Migrations

Create appsettings.local.json
In the API project, add a new file named appsettings.local.json:

{
  "ListingsContextOptions": {
    "DefaultConnectionString2": "Host=localhost;Port=5432;Database=mydb;Username=postgres;Password=password"
  }
}
Make sure this file is excluded from source control (.gitignore).
Run EF Migration
Navigate to the migrations project:

dotnet ef database update
8. Running the Backend API

Option 1: Connect to Local DB
Set your local connection string in appsettings.local.json and run:

dotnet run --project AmeriCorps.MyApiName.Api
Option 2: Use Azure Key Vault
Use user secrets to store your Key Vault client secret:

dotnet user-secrets set "KeyVaultOptions:ClientSecret" "your-client-secret"
For more: [ASP.NET Core User Secrets](https://learn.microsoft.com/en-us/aspnet/core/security/app-secrets)

Option 3: Use Azure CLI Login (Recommended)
Instead of using secrets, run:

az login
You’ll be redirected to log in and select your subscription. The app will then access Azure securely using your identity.

9. Verifying Setup

Run Unit Tests
dotnet test
If code coverage is set up (e.g. via Coverlet), follow project-specific steps to generate coverage reports.

Frontend + API Smoke Test
Start API with valid DB connection
Start frontend via npm run dev
Open the browser — your app should now load and interact with the backend
10. Troubleshooting Tips

Ensure .sln is opened to properly load all projects.
If Docker containers don’t start, try docker-compose down && docker-compose up -d.
If database connectivity fails:
Check appsettings.local.json
Verify Docker is running and port 5432 is available
If GitHub packages fail to install, re-check your PAT and environment variables.
✅ You're Ready!

If you've followed this guide:

Your local environment is configured
Frontend and backend apps are running
Your database is set up
You’re authenticated with GitHub and/or Azure
Welcome to the project! 🎉