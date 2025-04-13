# Overview

The React JS application is responsible for the front-end of the AmeriCorps Member Portal. In addition to the user interface, it includes the proxy code to route requests to different backend microservices. Every proxy and backend microservice comes with Swagger documentation enabled. Just append `/swagger` to the application URL after launch to view all endpoints and interact with the API.

#### Tools & Versions

- **.NET:** 8.0
- **Node.js:** 20.11.1

#### Setting Up .NET 8.0

- **Download:** Get .NET 8.0 from the [official Microsoft download page](https://dotnet.microsoft.com/).
- **IDE Options:** Use Visual Studio 2022, Visual Studio Code, or Rider as per your preference.

#### Setting Up Node

1. **Install nvm:** Install [nvm for Windows](https://github.com/coreybutler/nvm-windows) or the equivalent for your operating system.
2. **Install Node.js version 20.11.1:**  
   ```bash
   nvm install 20.11.1
   nvm use 20.11.1
*Tip:* Ensure you are using the correct version as required by the project; minor version differences can occur.

## Setting Up a GitHub Personal Access Token (PAT)

To access GitHub package feeds or protected repositories:

- **Create a PAT:** Follow the appropriate guide for generating your token. Use the Classic token with the `read:packages` permission.
- **Secure Your PAT:** Once created, store it securely.
- **Environment Variables:** The project’s `NuGet.config` file reads these values from environment variables. Set the following:
  - `GITHUB_FT_USERNAME`: Your GitHub username.
  - `GITHUB_FT_TOKEN`: Your generated PAT.

> If these variables are not set, Visual Studio will prompt you for credentials.

# Running the React Application

## 1. Install Dependencies

Navigate to the client application directory:
```bash
cd {solution location}/AmeriCorps.MemberPortal/ClientApp
npm i
```

## 2. Build and Launch

If packages have been added, run:
```bash
npm run build
npm run dev
```

**Note:** If no new packages have been added, only `npm run dev` is needed.

## 3. Local API Proxy Configuration

In the `vite.config.js` file, adjust the API proxy target if you're developing locally:

```javascript
server: {
    proxy: {
      '/api': {
        target: 'https://app-memberportal-dev-001.azurewebsites.net/api',
        changeOrigin: true,
        rewrite: (path) => path.replace(/^\/api/, ''),
      },
    },
}
```

## 4. Routing

Routes are configured in:
- File path: `{solution location}/AmeriCorps.MemberPortal/ClientApp/src/utils/Routes.ts`
- Components are matched in: `~/src/App.jsx`