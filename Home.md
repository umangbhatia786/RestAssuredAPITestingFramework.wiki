# REST Assured API Testing Framework - Wiki

Welcome to the REST Assured API Testing Framework wiki! This framework provides a comprehensive, maintainable solution for API testing using REST Assured, TestNG, and Maven.

## Quick Links

- [[Getting Started|Getting-Started]]
- [[Framework Architecture|Framework-Architecture]]
- [[Running Tests|Running-Tests]]
- [[Allure Reports|Allure-Reports]]
- [[CI/CD Integration|CI-CD-Integration]]
- [[Best Practices|Best-Practices]]
- [[Troubleshooting|Troubleshooting]]

## Overview

This framework is designed for testing Library Management API endpoints with the following key features:

### Core Features

- ✅ **REST Assured Integration** - Powerful API testing with fluent assertions
- ✅ **POJO-based Request/Response** - Type-safe data models
- ✅ **JSON Schema Validation** - Automatic response structure validation
- ✅ **Reusable Specifications** - Centralized request/response specifications
- ✅ **Test Data Builders** - Dynamic test data generation
- ✅ **Automatic Retry Mechanism** - Failed tests retry up to 2 times
- ✅ **Allure Reports** - Interactive test reports with HTTP request/response capture
- ✅ **CI/CD Integration** - GitHub Actions workflow with GitHub Pages deployment
- ✅ **TestNG Integration** - Advanced test execution and reporting

### API Endpoints Tested

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/Library/Addbook.php` | Add a new book to the library |
| GET | `/Library/GetBook.php?ID={bookId}` | Get book by ID |
| GET | `/Library/GetBook.php?AuthorName={authorName}` | Get books by author name |
| POST | `/Library/DeleteBook.php` | Delete a book from the library |

## Framework Architecture

The framework follows a **layered architecture pattern** for better maintainability:

```
┌─────────────────────────────────────┐
│         Test Layer                  │
│  (AddBookTest, GetBookTest, etc.)   │
└─────────────────────────────────────┘
              ↓
┌─────────────────────────────────────┐
│         Builder Layer               │
│  (TestDatabuilder, SpecBuilder)     │
└─────────────────────────────────────┘
              ↓
┌─────────────────────────────────────┐
│         POJO Layer                  │
│  (Request/Response Models)           │
└─────────────────────────────────────┘
              ↓
┌─────────────────────────────────────┐
│         Utility Layer                │
│  (TestUtils)                         │
└─────────────────────────────────────┘
              ↓
┌─────────────────────────────────────┐
│         Listeners Layer             │
│  (RetryTransformer, RetryAnalyzer)   │
└─────────────────────────────────────┘
```

## Quick Start

### Prerequisites

- **Java**: JDK 21 or higher
- **Maven**: 3.6.0 or higher
- **Allure** (Optional): For generating interactive reports

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/umangbhatia786/RestAssuredAPITestingFramework.git
   cd RestAssuredAPITestingFramework
   ```

2. Verify installation:
   ```bash
   java -version
   mvn -version
   ```

3. Run tests:
   ```bash
   mvn clean test
   ```

4. Generate Allure report:
   ```bash
   allure generate target/allure-results -o target/allure-report --clean
   allure open target/allure-report
   ```

## Project Structure

```
RestAssuredSampleFramework/
├── src/
│   ├── main/
│   │   ├── java/org/umangqa/library/
│   │   │   ├── builders/          # Test data builders
│   │   │   ├── listeners/          # Retry mechanism
│   │   │   ├── pojo/               # Request/Response POJOs
│   │   │   ├── specs/              # Request/Response specs
│   │   │   └── utils/              # Utility methods
│   │   └── resources/schemas/      # JSON schemas
│   └── test/
│       ├── java/org/umangqa/library/tests/  # Test classes
│       └── resources/
│           └── allure.properties    # Allure configuration
├── .github/workflows/              # CI/CD workflows
├── testng.xml                       # TestNG configuration
└── pom.xml                          # Maven dependencies
```

## Key Components

### 1. BaseTest
Base class for all test classes that initializes REST Assured specifications.

### 2. SpecBuilder
Centralized builder for request and response specifications with Allure integration.

### 3. TestDatabuilder
Factory class for creating test data objects with random data generation.

### 4. Retry Mechanism
Automatic retry logic for failed tests (up to 2 retries).

### 5. Allure Integration
Automatic HTTP request/response capture for comprehensive test reports.

## Test Execution

### Running Tests Locally

**Using Maven:**
```bash
# Run all tests
mvn clean test

# Run specific test class
mvn test -Dtest=AddBookTest

# Run with custom base URL
mvn test -DbaseUrl=http://your-api-url.com
```

**Using TestNG XML:**
```bash
mvn clean test -DsuiteXmlFile=testng.xml
```

### CI/CD Execution

Tests run automatically on every push/PR via GitHub Actions:
- ✅ Automatic test execution
- ✅ Allure report generation
- ✅ GitHub Pages deployment
- ✅ Report artifacts

**View Reports:**
- GitHub Pages: https://umangbhatia786.github.io/RestAssuredAPITestingFramework/
- Artifacts: Download from GitHub Actions

## Test Reports

The framework generates multiple types of reports:

1. **Allure Reports** (Recommended)
   - Interactive dashboards
   - HTTP request/response details
   - Test execution history
   - Visual charts and graphs

2. **Surefire/TestNG Reports**
   - Standard Maven test reports
   - Available at: `target/surefire-reports/`

3. **CI/CD Reports**
   - Published to GitHub Pages
   - Available as downloadable artifacts

## Dependencies

| Dependency | Version | Purpose |
|------------|---------|---------|
| rest-assured | 5.5.1 | API testing framework |
| testng | 7.11.0 | Test execution framework |
| allure-testng | 2.27.0 | Allure TestNG integration |
| allure-rest-assured | 2.27.0 | HTTP request/response capture |
| jackson-databind | 2.20.0 | JSON serialization |
| json-schema-validator | 5.5.6 | JSON schema validation |

See `pom.xml` for complete dependency list.

## Example Test

```java
@Test(priority = 0)
public void addBookTest() {
    // 1. Generate test data
    AddBookRequest payload = TestDatabuilder.addBookRequestRandomPayload();
    
    // 2. Send request and validate response
    AddBookResponse res = given().log().all()
            .body(payload)
            .when()
            .post("/Library/Addbook.php")
            .then().log().all()
            .spec(SpecBuilder.getResponseSpec(200))
            .body(matchesJsonSchemaInClasspath("schemas/addBookResponse.json"))
            .extract().body().as(AddBookResponse.class);
    
    // 3. Assert business logic
    Assert.assertEquals(res.getMsg(), "successfully added");
    
    // 4. Save data for dependent tests
    createdBookId = res.getID();
}
```

## Resources

- **Main Repository**: [GitHub Repository](https://github.com/umangbhatia786/RestAssuredAPITestingFramework)
- **Allure Reports**: [GitHub Pages](https://umangbhatia786.github.io/RestAssuredAPITestingFramework/)
- **REST Assured Documentation**: https://rest-assured.io/
- **TestNG Documentation**: https://testng.org/doc/
- **Allure Documentation**: https://docs.qameta.io/allure/

## Contributing

This is a sample framework for educational purposes. Feel free to fork and customize for your needs.

## Author

**Umang Bhatia**

---

**Happy Testing! 🚀**

