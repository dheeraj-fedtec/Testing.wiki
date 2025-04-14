## Overview

The backend APIs follow a consistent structure:
- API projects
- Unit tests
- Entity Framework migrations
- Database updater projects

## Database Pre-Requisites

- **Postgres:**
  - Download from PostgreSQL.org.
- **DBeaver:** 
  - Download it from the [DBeaver website](https://dbeaver.io/).
- **Entity Framework Tools:**
  - Ensure you have .NET 8 and EF tools installed (see EF CLI instructions).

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

Choose one of the following options:
- Set your local connection string via `appsettings.local.json`
- Configure Azure Key Vault secrets through user secrets if connecting to a shared dev environment. See App Secrets Guide.

### 2. Launch the API

Start the project from your IDE or by running the project via the command line.

### 3. Authentication Flow

Instead of a static client secret, when the API application starts, you will perform an `az login` using the Azure CLI. This will prompt you to select the subscription to which you wish to connect.