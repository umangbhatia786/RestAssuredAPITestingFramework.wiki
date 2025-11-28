# Best Practices

This page outlines best practices for using and extending the REST Assured API Testing Framework.

## Test Organization

### 1. Extend BaseTest

All test classes should extend `BaseTest`:

```java
public class AddBookTest extends BaseTest {
    // Test methods
}
```

**Benefits**:
- Automatic REST Assured setup
- Consistent configuration
- DRY principle

### 2. Use Descriptive Test Names

```java
// Good
@Test
public void addBookTest() { }

@Test
public void getBookByIdTest() { }

// Bad
@Test
public void test1() { }
```

### 3. Group Related Tests

Group related tests in the same class:
- `AddBookTest` - All add book scenarios
- `GetBookTest` - All get book scenarios
- `DeleteBookTest` - All delete book scenarios

## Test Data Management

### 1. Use TestDatabuilder

Always use `TestDatabuilder` for creating test data:

```java
// Good
AddBookRequest payload = TestDatabuilder.addBookRequestRandomPayload();

// Bad
AddBookRequest payload = new AddBookRequest();
payload.setName("Book");
// ... manual setup
```

### 2. Generate Random Data

Use random data to avoid conflicts:

```java
// Good - generates unique data
TestDatabuilder.addBookRequestRandomPayload();

// Bad - may cause conflicts
TestDatabuilder.addBookRequestPayload("Book", "123", "456", "Author");
```

### 3. Reuse Created Resources

Share data between dependent tests:

```java
public static String createdBookId;

@Test(priority = 0)
public void addBookTest() {
    // ... create book
    createdBookId = res.getID();
}

@Test(dependsOnMethods = "addBookTest")
public void deleteBookTest() {
    // Use createdBookId
}
```

## Assertions

### 1. Use TestNG Assertions

```java
// Good
Assert.assertEquals(actual, expected);
Assert.assertTrue(condition);
Assert.assertNotNull(object);

// Bad
if (actual != expected) {
    throw new AssertionError();
}
```

### 2. Validate Response Structure

Use JSON schema validation:

```java
.then()
    .body(matchesJsonSchemaInClasspath("schemas/addBookResponse.json"))
```

### 3. Validate Business Logic

```java
// Validate response message
Assert.assertEquals(res.getMsg(), "successfully added");

// Validate data integrity
Assert.assertEquals(book.getIsbn() + book.getAisle(), bookId);
```

## Request/Response Specifications

### 1. Use SpecBuilder

Always use `SpecBuilder` for specifications:

```java
// Good
.spec(SpecBuilder.getResponseSpec(200))

// Bad
.expectStatusCode(200)
.expectContentType(ContentType.JSON)
```

### 2. Centralize Configuration

Keep base URL and headers in `SpecBuilder`:

```java
// Good - centralized
SpecBuilder.getRequestSpec()

// Bad - duplicated in each test
.setBaseUri("http://216.10.245.166")
.setContentType(ContentType.JSON)
```

## Test Dependencies

### 1. Use TestNG Dependencies

```java
@Test(dependsOnMethods = "org.umangqa.library.tests.AddBookTest.addBookTest")
public void deleteBookTest() {
    // This test depends on addBookTest
}
```

### 2. Use Priority for Ordering

```java
@Test(priority = 0)  // Runs first
public void addBookTest() { }

@Test(priority = 1)  // Runs second
public void getBookTest() { }
```

### 3. Share Data via Static Variables

```java
public static String createdBookId;

@Test
public void createResource() {
    createdBookId = "123";
}

@Test
public void useResource() {
    // Use createdBookId
}
```

## Logging

### 1. Use Logging During Development

```java
given().log().all()  // Log request
.when()
.post("/endpoint")
.then().log().all()  // Log response
```

### 2. Remove Logging in Production

For production runs, remove `.log().all()` or make it conditional:

```java
if (DEBUG_MODE) {
    given().log().all()
} else {
    given()
}
```

## Error Handling

### 1. Handle Expected Errors

```java
@Test
public void testInvalidInput() {
    given()
        .body(invalidPayload)
    .when()
        .post("/endpoint")
    .then()
        .spec(SpecBuilder.getResponseSpec(400));  // Expect 400
}
```

### 2. Validate Error Messages

```java
.then()
    .statusCode(400)
    .body("error", equalTo("Invalid input"));
```

## Code Organization

### 1. Follow Package Structure

```
org.umangqa.library/
├── builders/      # Test data builders
├── listeners/     # TestNG listeners
├── pojo/          # Request/Response models
├── specs/         # Specifications
└── utils/         # Utility methods
```

### 2. Keep Classes Focused

Each class should have a single responsibility:
- `TestDatabuilder` - Only test data creation
- `SpecBuilder` - Only specifications
- `TestUtils` - Only utility methods

### 3. Use Meaningful Names

```java
// Good
public static AddBookRequest addBookRequestRandomPayload()

// Bad
public static AddBookRequest create()
```

## Extending the Framework

### 1. Adding New Tests

1. Create test class extending `BaseTest`
2. Use `TestDatabuilder` for data
3. Use `SpecBuilder` for specs
4. Add to `testng.xml`

### 2. Adding New Endpoints

1. Create request/response POJOs
2. Add builder method in `TestDatabuilder`
3. Create test class
4. Add JSON schema if needed

### 3. Customizing Retry Logic

Modify `maxRetryCount` in `RetryAnalyzer`:

```java
private static final int maxRetryCount = 3;  // Change from 2 to 3
```

## Performance

### 1. Use Test Dependencies Wisely

Avoid unnecessary dependencies:
```java
// Good - only when needed
@Test(dependsOnMethods = "createResource")

// Bad - unnecessary dependency
@Test(dependsOnMethods = "unrelatedTest")
```

### 2. Clean Up Test Data

If possible, clean up created test data:

```java
@AfterMethod
public void cleanup() {
    // Delete created resources
}
```

## Documentation

### 1. Comment Complex Logic

```java
// Generate unique book ID by combining ISBN and Aisle
String bookId = isbn + aisle;
```

### 2. Use Descriptive Variable Names

```java
// Good
String createdBookId = response.getID();

// Bad
String id = res.getID();
```

## Related Pages

- [[Framework Architecture|Framework-Architecture]]
- [[Running Tests|Running-Tests]]
- [[Troubleshooting|Troubleshooting]]

