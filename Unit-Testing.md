## Unit Testing

Unit tests for each service are located in corresponding projects ending with `.Tests`. For example, the unit test project for the Users service is named `AmeriCorps.Users.Api.Tests`.

## 1. Running Unit Tests

To run the unit tests, open your IDE or run the test project(s) via the command line using:
```bash
dotnet test
```

## 2. Code Coverage

We use Coverlet for code coverage reporting. To generate and view a coverage report, follow these steps:

### 1. Install the Report Generator
```bash
dotnet tool install -g dotnet-reportgenerator-globaltool
export PATH="$PATH:/Users/[your user]/.dotnet/tools"
```
This installs the reportgenerator command-line tool for generating coverage reports.

### 2. Run Tests with Code Coverage
```bash
dotnet test ./AmeriCorpsUsers.sln --no-restore --collect:"XPlat Code Coverage" --settings coverlet.runsettings.xml
```
This command runs your tests using the `coverlet.runsettings.xml` configuration and stores the results in each project's `*.Tests/TestResults/` directory.

### 3. Generate Coverage Reports
```bash
reportgenerator -reports:"*.Tests/TestResults/*/coverage.cobertura.xml" -targetdir:"coveragereport" -reporttypes:TextSummary
reportgenerator -reports:"*.Tests/TestResults/*/coverage.cobertura.xml" -targetdir:"coveragereport" -reporttypes:html
```
These commands generate a human-readable summary and a full HTML report inside the `coveragereport` directory at the root of your project.

### 4. View the Report
Navigate to the `coveragereport` folder and open the `index.html` file in your browser to explore detailed code coverage insights.
> Note: Before regenerating the report, delete the existing coveragereport folder and the contents inside each .Tests/TestResults/ directory to ensure accurate and clean results.