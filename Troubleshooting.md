# Troubleshooting

Common issues and solutions for the REST Assured API Testing Framework.

## Common Issues

### 1. Tests Fail with Connection Error

**Symptoms:**
- `java.net.ConnectException`
- `Connection refused`
- Timeout errors

**Solutions:**
1. Verify the API is accessible:
   ```bash
   curl http://216.10.245.166/Library/GetBook.php
   ```

2. Check base URL in `SpecBuilder`:
   ```java
   String baseUrl = System.getProperty("baseUrl", "http://216.10.245.166");
   ```

3. Use custom base URL:
   ```bash
   mvn test -DbaseUrl=http://your-api-url.com
   ```

4. Check firewall/network settings

### 2. JSON Schema Validation Fails

**Symptoms:**
- `JsonSchemaValidationException`
- Schema mismatch errors

**Solutions:**
1. Verify schema file exists:
   ```
   src/main/resources/schemas/addBookResponse.json
   ```

2. Check schema matches actual response:
   - Compare schema with actual API response
   - Update schema if API changed

3. Validate JSON schema syntax:
   ```bash
   # Use online JSON schema validator
   ```

4. Check schema file is in classpath

### 3. Test Dependencies Fail

**Symptoms:**
- `NullPointerException` when accessing shared data
- Dependent tests fail

**Solutions:**
1. Ensure dependent test runs first:
   ```java
   @Test(dependsOnMethods = "org.umangqa.library.tests.AddBookTest.addBookTest")
   ```

2. Check shared data is set:
   ```java
   public static String createdBookId;  // Must be static
   ```

3. Verify test execution order in `testng.xml`

4. Check test priorities:
   ```java
   @Test(priority = 0)  // Runs first
   ```

### 4. Maven Build Fails

**Symptoms:**
- `mvn clean install` fails
- Dependency resolution errors

**Solutions:**
1. Clean and rebuild:
   ```bash
   mvn clean install
   ```

2. Verify Java version:
   ```bash
   java -version  # Should be JDK 21+
   ```

3. Check `pom.xml` Java version:
   ```xml
   <maven.compiler.source>21</maven.compiler.source>
   <maven.compiler.target>21</maven.compiler.target>
   ```

4. Clear Maven cache:
   ```bash
   rm -rf ~/.m2/repository
   mvn clean install
   ```

5. Check Maven version:
   ```bash
   mvn -version  # Should be 3.6.0+
   ```

### 5. Tests Retry But Still Fail

**Symptoms:**
- Tests retry multiple times
- Still failing after retries

**Solutions:**
1. Check if failure is transient:
   - Network issues
   - Timing problems
   - API temporary unavailability

2. Review retry logs:
   ```
   [RetryAnalyzer] Retrying test addBookTest again, attempt 2
   ```

3. Adjust retry count if needed:
   ```java
   private static final int maxRetryCount = 3;  // Increase from 2
   ```

4. Verify test logic is correct:
   - Check assertions
   - Review test data
   - Validate API contract

### 6. CI/CD Workflow Fails

**Symptoms:**
- GitHub Actions workflow fails
- Tests fail in CI but pass locally

**Solutions:**
1. Check Actions tab for error logs:
   - View detailed execution logs
   - Check each step status

2. Verify Java version compatibility:
   - Workflow uses Java 21
   - Ensure compatibility

3. Check API accessibility:
   - API must be accessible from GitHub Actions runners
   - Check firewall rules

4. Review Maven dependencies:
   - Ensure all dependencies resolve
   - Check for version conflicts

5. Download and review Allure reports:
   - Check HTTP request/response details
   - Review test execution logs

### 7. Allure Report Not Generating

**Symptoms:**
- `allure: command not found`
- Empty report
- No results directory

**Solutions:**
1. Check Allure installation:
   ```bash
   allure --version
   ```

2. Verify results directory exists:
   ```bash
   ls target/allure-results/
   ```

3. Check AllureTestNg listener:
   - Verify in `pom.xml`
   - Verify in `testng.xml`

4. Run tests first:
   ```bash
   mvn clean test
   allure generate target/allure-results -o target/allure-report
   ```

5. Check Allure properties:
   ```
   src/test/resources/allure.properties
   allure.results.directory=target/allure-results
   ```

### 8. No HTTP Details in Allure Report

**Symptoms:**
- Allure report generated
- No request/response details shown

**Solutions:**
1. Verify `AllureRestAssured` filter:
   ```java
   .addFilter(new AllureRestAssured())
   ```

2. Check filter is in `SpecBuilder`:
   - Should be added to request spec
   - Applied to all requests

3. Verify Allure REST Assured dependency:
   ```xml
   <dependency>
       <groupId>io.qameta.allure</groupId>
       <artifactId>allure-rest-assured</artifactId>
       <version>2.27.0</version>
   </dependency>
   ```

### 9. GitHub Pages Not Updating

**Symptoms:**
- Reports not published
- Old reports showing

**Solutions:**
1. Verify GitHub Pages is enabled:
   - Settings → Pages
   - Source: Deploy from branch
   - Branch: gh-pages

2. Check workflow permissions:
   ```yaml
   permissions:
     contents: write
     pages: write
   ```

3. Review deployment step logs:
   - Check for errors
   - Verify `gh-pages` branch created

4. Wait a few minutes:
   - GitHub Pages may take time to update

### 10. TestNG XML Not Working

**Symptoms:**
- Tests not running
- Wrong test execution order

**Solutions:**
1. Verify XML syntax:
   ```xml
   <!DOCTYPE suite SYSTEM "https://testng.org/testng-1.0.dtd">
   ```

2. Check class names are correct:
   ```xml
   <class name="org.umangqa.library.tests.AddBookTest"/>
   ```

3. Verify listeners:
   ```xml
   <listeners>
       <listener class-name="..."/>
   </listeners>
   ```

4. Run with explicit XML:
   ```bash
   mvn clean test -DsuiteXmlFile=testng.xml
   ```

## Debugging Tips

### 1. Enable Verbose Logging

```bash
mvn clean test -X  # Maven debug
```

### 2. Check Test Logs

Review console output for:
- Request/response details
- Error messages
- Stack traces

### 3. Use Allure Reports

Allure reports show:
- Exact HTTP requests/responses
- Test execution timeline
- Error details

### 4. Run Tests Individually

```bash
mvn test -Dtest=AddBookTest
```

### 5. Check TestNG Reports

```
target/surefire-reports/index.html
```

## Getting Help

1. Check the main [[Home|Home]] page
2. Review [[Getting Started|Getting-Started]] guide
3. Explore [[Framework Architecture|Framework-Architecture]]
4. Review test code examples

## Related Pages

- [[Getting Started|Getting-Started]]
- [[Running Tests|Running-Tests]]
- [[Allure Reports|Allure-Reports]]
- [[CI/CD Integration|CI-CD-Integration]]

