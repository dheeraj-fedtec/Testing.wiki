# Visual Studio Code Extensions

If you are using Visual Studio Code, install the following VS Code extensions to ensure C# code runs smoothly:
- .NET Install Tool
- C#
- C# Dev Kit

**Tip:** When opening a new project in VS Code, open the solution file (`.sln`) to load the entire workspace correctly.

# Database Environment via Docker

For setting up your local database environment:

## 1. Docker Compose File

Use the provided Docker Compose file to spin up your Postgres instance. 

Run this command in your terminal within your AmeriCorps folder where the file resides:
```bash
docker compose up 
```

## 2. Access via DBeaver/Postgres

Once Docker is running, connect to the Postgres container using DBeaver/Postgres with the appropriate connection settings:
- host
- port
- username
- password

### 3. Run the script below once to get the data from the Dev DB to your local DB 