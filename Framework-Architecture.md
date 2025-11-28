# Framework Architecture

This page explains the architecture and design patterns used in the REST Assured API Testing Framework.

## Architecture Overview

The framework follows a **layered architecture pattern** that promotes:

- ✅ Separation of concerns
- ✅ Code reusability
- ✅ Maintainability
- ✅ Testability

## Architecture Layers

### 1. Test Layer

**Location**: `src/test/java/org/umangqa/library/tests/`

**Components**:
- `BaseTest` - Base class with common setup
- `AddBookTest` - Add book test cases
- `GetBookTest` - Get book test cases
- `DeleteBookTest` - Delete book test cases

**Responsibilities**:
- Define test methods
- Execute API calls
- Assert test results
- Manage test data flow

### 2. Builder Layer

**Location**: `src/main/java/org/umangqa/library/builders/` and `specs/`

**Components**:
- `TestDatabuilder` - Creates test data objects
- `SpecBuilder` - Builds request/response specifications

**Responsibilities**:
- Generate test data
- Create request specifications
- Create response specifications
- Configure Allure integration

### 3. POJO Layer

**Location**: `src/main/java/org/umangqa/library/pojo/`

**Components**:
- Request POJOs: `AddBookRequest`, `DeleteBookRequest`
- Response POJOs: `AddBookResponse`, `GetBookByIdResponse`, etc.

**Responsibilities**:
- Type-safe data models
- JSON serialization/deserialization
- Data validation

### 4. Utility Layer

**Location**: `src/main/java/org/umangqa/library/utils/`

**Components**:
- `TestUtils` - Utility methods for test data generation

**Responsibilities**:
- Generate random strings
- Generate random numbers
- Helper methods

### 5. Listeners Layer

**Location**: `src/main/java/org/umangqa/library/listeners/`

**Components**:
- `RetryTransformer` - Applies retry analyzer to tests
- `RetryAnalyzer` - Implements retry logic

**Responsibilities**:
- Automatic retry mechanism
- Test execution hooks
- Allure integration

### 6. Resources Layer

**Location**: `src/main/resources/` and `src/test/resources/`

**Components**:
- JSON schemas for validation
- Allure properties configuration

**Responsibilities**:
- Response validation
- Allure configuration

## Component Details

### BaseTest

```java
public abstract class BaseTest {
    @BeforeClass
    public void setup() {
        RestAssured.requestSpecification = SpecBuilder.getRequestSpec();
    }
}
```

**Purpose**: Initializes REST Assured with default request specifications before test execution.

**Benefits**:
- Centralized configuration
- DRY principle (Don't Repeat Yourself)
- Easy to modify base URL or headers

### SpecBuilder

```java
public static RequestSpecification getRequestSpec() {
    String baseUrl = System.getProperty("baseUrl", "http://216.10.245.166");
    return new RequestSpecBuilder()
        .setBaseUri(baseUrl)
        .setContentType(ContentType.JSON)
        .addFilter(new AllureRestAssured())  // Allure integration
        .addHeader("Accept", "application/json")
        .build();
}
```

**Features**:
- Configurable base URL via system property
- Allure REST Assured filter for HTTP capture
- Reusable across all tests
- Centralized header management

### TestDatabuilder

```java
public static AddBookRequest addBookRequestRandomPayload() {
    String randomISBN = TestUtils.generateRandomString(5);
    String randomAisle = TestUtils.generateRandomNumberString(5);
    
    AddBookRequest request = new AddBookRequest();
    request.setName("Learn Rest Assured with Java");
    request.setIsbn(randomISBN);
    request.setAisle(randomAisle);
    request.setAuthor("John Doe");
    
    return request;
}
```

**Benefits**:
- Centralized test data creation
- Random data generation to avoid conflicts
- Easy to maintain test data

### Retry Mechanism

**RetryTransformer**: Automatically applies retry analyzer to all tests

**RetryAnalyzer**: Implements retry logic (max 2 retries)

```java
public class RetryAnalyzer implements IRetryAnalyzer {
    private int retryCount = 0;
    private static final int maxRetryCount = 2;
    
    @Override
    public boolean retry(ITestResult result) {
        if (retryCount < maxRetryCount) {
            retryCount++;
            return true; // Retry the test
        }
        return false; // No more retries
    }
}
```

## Data Flow

```
Test Method
    ↓
TestDatabuilder (generates test data)
    ↓
SpecBuilder (creates request spec)
    ↓
REST Assured (sends HTTP request)
    ↓
AllureRestAssured Filter (captures request/response)
    ↓
API Endpoint
    ↓
Response Validation (schema + assertions)
    ↓
Allure Report (includes HTTP details)
```

## Design Patterns Used

### 1. Builder Pattern
- `RequestSpecBuilder` / `ResponseSpecBuilder`
- `TestDatabuilder`

### 2. Factory Pattern
- `TestDatabuilder` creates test data objects

### 3. Singleton Pattern
- `SpecBuilder.getRequestSpec()` returns singleton instance

### 4. Template Method Pattern
- `BaseTest` provides template for test setup

### 5. Strategy Pattern
- `RetryAnalyzer` implements retry strategy

## Benefits of This Architecture

1. **Maintainability**: Clear separation of concerns
2. **Reusability**: Components can be reused across tests
3. **Testability**: Easy to test individual components
4. **Scalability**: Easy to add new tests or features
5. **Readability**: Clear structure and naming conventions

## Extending the Framework

### Adding a New Test

1. Create test class extending `BaseTest`
2. Use `TestDatabuilder` for test data
3. Use `SpecBuilder` for specifications
4. Add to `testng.xml`

### Adding a New Endpoint

1. Create request/response POJOs
2. Add builder method in `TestDatabuilder`
3. Create test class
4. Add JSON schema if needed

### Customizing Retry Logic

Modify `maxRetryCount` in `RetryAnalyzer` class.

## Related Pages

- [[Getting Started|Getting-Started]]
- [[Running Tests|Running-Tests]]
- [[Best Practices|Best-Practices]]

