# Running Tests

This guide covers all the ways to run tests in the REST Assured API Testing Framework.

## Prerequisites

Before running tests, ensure:
- ✅ Java 21+ is installed
- ✅ Maven 3.6.0+ is installed
- ✅ Dependencies are downloaded (`mvn clean install`)

## Running Tests Locally

### Method 1: Using Maven (Recommended)

#### Run All Tests

```bash
mvn clean test
```

This will:
- Clean previous build artifacts
- Compile source and test code
- Run all tests
- Generate reports in `target/surefire-reports/`
- Generate Allure results in `target/allure-results/`

#### Run Specific Test Class

```bash
mvn test -Dtest=AddBookTest
```

#### Run Multiple Test Classes

```bash
mvn test -Dtest=AddBookTest,GetBookTest
```

#### Run Tests Matching a Pattern

```bash
mvn test -Dtest=*BookTest
```

#### Run with Custom Base URL

```bash
mvn test -DbaseUrl=http://your-api-url.com
```

#### Run with Custom TestNG XML

```bash
mvn clean test -DsuiteXmlFile=testng.xml
```

### Method 2: Using TestNG XML

#### Via Maven

```bash
mvn clean test -DsuiteXmlFile=testng.xml
```

#### Via IDE

1. Right-click on `testng.xml`
2. Select "Run" or "Run As TestNG Suite"

### Method 3: Running from IDE

#### IntelliJ IDEA

1. Open test class
2. Right-click on test method or class
3. Select "Run" or "Debug"
4. Or use green play button next to test

#### Eclipse

1. Open test class
2. Right-click → Run As → TestNG Test

#### VS Code

1. Install Java Test Runner extension
2. Click "Run Test" above test method

## Test Execution Order

Tests are executed in the following order based on TestNG annotations:

```
Priority 0: AddBookTest.addBookTest()
    ↓
Priority 1: GetBookTest.getBookByIdTest() (depends on AddBookTest)
    ↓
Priority 2: GetBookTest.getBookByAuthorTest()
    ↓
Priority 3: DeleteBookTest.deleteBookTest() (depends on AddBookTest)
```

**Test Dependencies**:
- `GetBookByIdTest` and `DeleteBookTest` depend on `AddBookTest` to create a book first
- `GetBookByAuthorTest` runs independently

## TestNG Configuration

The `testng.xml` file configures:

```xml
<suite name="Library API Suite">
    <listeners>
        <listener class-name="org.umangqa.library.listeners.RetryTransformer"/>
        <listener class-name="io.qameta.allure.testng.AllureTestNg"/>
    </listeners>
    <test name="API Tests">
        <classes>
            <class name="org.umangqa.library.tests.AddBookTest"/>
            <class name="org.umangqa.library.tests.GetBookTest"/>
            <class name="org.umangqa.library.tests.DeleteBookTest"/>
        </classes>
    </test>
</suite>
```

**Listeners**:
- `RetryTransformer`: Automatically applies retry logic
- `AllureTestNg`: Captures test execution for Allure reports

## Retry Mechanism

Failed tests are automatically retried:
- **Maximum retries**: 2 attempts
- **Automatic**: No manual configuration needed
- **Logged**: Retry attempts are logged

Example output:
```
[RetryAnalyzer] Retrying test addBookTest again, attempt 2
```

## Viewing Test Results

### During Execution

Tests log request/response details:
```bash
mvn clean test
```

Output includes:
- Request details (method, URL, headers, body)
- Response details (status code, headers, body)
- Test execution status

### After Execution

#### Allure Reports

```bash
# Generate report
allure generate target/allure-results -o target/allure-report --clean

# Open report
allure open target/allure-report
```

#### Surefire Reports

Open in browser:
```
target/surefire-reports/index.html
```

## Running Tests in CI/CD

Tests run automatically via GitHub Actions on:
- Push to `main` or `master` branch
- Pull requests to `main` or `master` branch

**View Results**:
- GitHub Actions: Check workflow runs
- GitHub Pages: https://umangbhatia786.github.io/RestAssuredAPITestingFramework/
- Artifacts: Download from Actions tab

## Common Commands

| Command | Description |
|---------|-------------|
| `mvn clean test` | Run all tests |
| `mvn test -Dtest=ClassName` | Run specific test class |
| `mvn test -DbaseUrl=http://url.com` | Run with custom base URL |
| `mvn clean test -DsuiteXmlFile=testng.xml` | Run using TestNG XML |
| `mvn clean install` | Build and run tests |

## Troubleshooting

### Tests Not Running

1. Check Java version: `java -version`
2. Check Maven version: `mvn -version`
3. Clean and rebuild: `mvn clean install`
4. Check testng.xml configuration

### Tests Failing

1. Verify API is accessible
2. Check base URL configuration
3. Review test logs for errors
4. Check Allure reports for HTTP details

### Retry Not Working

1. Verify `RetryTransformer` is in testng.xml
2. Check `RetryAnalyzer` implementation
3. Review retry logs

## Related Pages

- [[Getting Started|Getting-Started]]
- [[Allure Reports|Allure-Reports]]
- [[CI/CD Integration|CI-CD-Integration]]
- [[Troubleshooting|Troubleshooting]]

