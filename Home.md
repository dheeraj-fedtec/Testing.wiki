# AmeriCorps MVMS Getting Started Guide

This document outlines the steps required to set up your development environment for the AmeriCorps MVMS project. It covers everything from installing prerequisite tools, cloning repositories, configuring application settings, setting up the local database, and verifying that everything is working correctly.

> **Note:** This guide is a starting point and may be updated as requirements change. Check back periodically for updates or additional setup instructions.

---

## 1. Prerequisites

Ensure you have the following tools and libraries installed on your local machine:

- **Node.js and NPM:**
  - Install Node.js (it comes with npm).
  - It is recommended to use [nvm (Node Version Manager)](https://github.com/coreybutler/nvm-windows) to manage Node versions.
  
- **.NET 8.0:**
  - [Download and install here](https://dotnet.microsoft.com/en-us/download/dotnet/8.0).
  
- **IDE:**
  - Visual Studio 2022, Visual Studio Code, or JetBrains Rider are recommended.
  - **For Visual Studio Code Users:**  
    Install the following extensions to work with C# projects:
    - .NET Install Tool
    - C#
    - C# Dev Kit  
    *Opening the solution file (e.g., `.sln`) ensures the project loads correctly with all configurations.*
  
- **Database Tool:**
  - [DBeaver](https://dbeaver.io/) to view and manage your database.
  
- **Docker:**
  - Install [Docker Desktop](https://www.docker.com/products/docker-desktop) for running containerized environments.
  
- **Azure CLI:**
  - [Install from here](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli) to interact with Azure resources (e.g., for authentication).
  
- **Git:**
  - Used for cloning repositories and version control.

---

## 2. Repository Cloning

All project repositories are hosted on GitHub under the **Fedtec-LLC** organization.

**To clone a repository:**

1. Open a terminal or command prompt.
2. Run the following command (replace `<repository-name>` with the desired repository, e.g., `fa-americorps-portal`):

   ```bash
   git clone https://github.com/Fedtec-LLC/fa-americorps-portal.git
