## Overview

The backend APIs follow a consistent structure:
- API projects
- Unit tests
- Entity Framework migrations
- Database updater projects

## Pre-Requisites
- Ensure you have all of the necessary pre-requisites installed

## Database Environment via Docker

For setting up your local database environment:

### 1. Docker Compose File

Use the provided Docker Compose file to spin up your Postgres instance. 

Run this command in your terminal within your AmeriCorps folder where the file resides:
```bash
docker compose up 
```

### 2. Access via DBeaver/Postgres

Once Docker is running, connect to the Postgres container using DBeaver/Postgres with the appropriate connection settings:
- host
- port
- username
- password

### 3. Run the script below once to get the data from the Dev DB to your local DB 

## Configuration File Setup

The application loads the database connection string from Azure Key Vault by default. For local development, you must create an override file:

### 1. Create appsettings.local.json

Place this file in each API's project folder (commonly excluded via .gitignore).

```json
{
  "ListingsContextOptions": {
    "DefaultConnectionString2": "Your Local Connection String"
  }
}
```

**Note:** Replace "ListingsContextOptions" with the appropriate name used in your API if different.

### 2. Database Schema Migration

Open a terminal in the migrations project directory (e.g., AmeriCorps.AppName.Data.Migrations) and run:

```bash
dotnet ef database update
```

## Running the API Project

### 1. Local Database Connection

- Set your local connection string via `appsettings.local.json`

### 2. Local Database Connection

- Run the command in your terminal to make sure the Dotnet Environment is set to local to use the necessary settings
```bash
export DOTNET_ENVIRONMENT=local
```

### 2. Launch the API

Start the project from your IDE or by running the project via the command line.

### 3. Authentication Flow

- Instead of a static client secret, when the API application starts, you will perform an `az login` using the Azure CLI. 
- You will need to login with your FTSecures account and select the subscription to which you wish to connect

### 4. Swagger

- To view all available endpoints for the service, append `/swagger` to the base URL. This will open the Swagger UI displaying the complete list of endpoints.