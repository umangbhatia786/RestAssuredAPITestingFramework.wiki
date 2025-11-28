# Getting Started

This guide will help you set up and run the REST Assured API Testing Framework.

## Prerequisites

Before you begin, ensure you have the following installed:

### Required

- **Java Development Kit (JDK)**: Version 21 or higher
- **Apache Maven**: Version 3.6.0 or higher

### Optional (Recommended)

- **Allure Commandline**: For generating interactive test reports
- **IDE**: IntelliJ IDEA, Eclipse, or VS Code

## Installation Steps

### 1. Verify Prerequisites

Check if Java and Maven are installed:

```bash
# Check Java version
java -version
# Should show: openjdk version "21" or higher

# Check Maven version
mvn -version
# Should show: Apache Maven 3.6.0 or higher
```

### 2. Clone the Repository

```bash
git clone https://github.com/umangbhatia786/RestAssuredAPITestingFramework.git
cd RestAssuredAPITestingFramework
```

### 3. Install Allure (Optional)

**macOS:**
```bash
brew install allure
```

**Windows (using Scoop):**
```bash
scoop install allure
```

**Linux:**
```bash
# Download from: https://github.com/allure-framework/allure2/releases
# Or use your package manager
```

**Verify Installation:**
```bash
allure --version
```

### 4. Build the Project

```bash
mvn clean install
```

This will:
- Download all dependencies
- Compile the source code
- Run tests
- Generate reports

## Running Your First Test

### Run All Tests

```bash
mvn clean test
```

### Run a Specific Test Class

```bash
mvn test -Dtest=AddBookTest
```

### Run with Custom Base URL

```bash
mvn test -DbaseUrl=http://your-api-url.com
```

## Viewing Test Results

### Allure Reports (Recommended)

1. **Generate Report:**
   ```bash
   allure generate target/allure-results -o target/allure-report --clean
   ```

2. **Open Report:**
   ```bash
   allure open target/allure-report
   ```
   This will automatically open the report in your default browser.

### Surefire Reports

Open the HTML file directly:
```
target/surefire-reports/index.html
```

## Project Structure Overview

```
RestAssuredSampleFramework/
├── src/
│   ├── main/java/          # Framework code
│   │   └── org/umangqa/library/
│   │       ├── builders/    # Test data builders
│   │       ├── listeners/   # Retry mechanism
│   │       ├── pojo/        # Request/Response models
│   │       ├── specs/       # Request/Response specs
│   │       └── utils/       # Utility methods
│   └── test/java/           # Test classes
│       └── org/umangqa/library/tests/
├── testng.xml                # TestNG configuration
└── pom.xml                   # Maven configuration
```

## Understanding the Framework

### Test Execution Flow

1. **BaseTest** sets up REST Assured specifications
2. **TestDatabuilder** generates test data
3. **SpecBuilder** provides request/response specifications
4. Tests execute API calls using REST Assured
5. **Allure** captures HTTP requests/responses
6. **RetryAnalyzer** retries failed tests (up to 2 times)
7. Reports are generated

### Key Classes

- **BaseTest**: Base class for all test classes
- **SpecBuilder**: Request/response specifications
- **TestDatabuilder**: Test data generation
- **RetryAnalyzer**: Retry logic for failed tests

## Next Steps

- Read about [[Framework Architecture|Framework-Architecture]]
- Learn about [[Running Tests|Running-Tests]]
- Explore [[Allure Reports|Allure-Reports]]
- Check out [[Best Practices|Best-Practices]]

## Troubleshooting

If you encounter issues, see the [[Troubleshooting|Troubleshooting]] page.

Common issues:
- **Java version mismatch**: Ensure JDK 21+ is installed
- **Maven dependencies**: Run `mvn clean install` to refresh
- **Allure not found**: Install Allure CLI or use Maven plugin

## Need Help?

- Check the main [[Home|Home]] page
- Review the [[Troubleshooting|Troubleshooting]] guide
- Explore the code examples in test classes

