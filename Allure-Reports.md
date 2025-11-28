# Allure Reports

Allure is integrated into the framework to generate beautiful, interactive test reports with automatic HTTP request/response capture.

## Overview

Allure provides:
- 📊 Interactive dashboards
- 🔍 Detailed test execution history
- 📡 HTTP request/response details
- 📈 Visual charts and trends
- 🔄 Retry information

## Installation

### Option 1: Allure Commandline (Recommended)

**macOS:**
```bash
brew install allure
```

**Windows (Scoop):**
```bash
scoop install allure
```

**Linux:**
```bash
# Download from: https://github.com/allure-framework/allure2/releases
```

**Verify:**
```bash
allure --version
```

### Option 2: Allure Maven Plugin

Add to `pom.xml`:
```xml
<plugin>
    <groupId>io.qameta.allure</groupId>
    <artifactId>allure-maven</artifactId>
    <version>2.12.0</version>
</plugin>
```

## Framework Integration

### 1. Allure TestNG Listener

Configured in:
- `pom.xml` (maven-surefire-plugin)
- `testng.xml` (listeners section)

Captures:
- Test execution status
- Test steps
- Test duration
- Retry attempts

### 2. Allure REST Assured Filter

Integrated in `SpecBuilder`:
```java
.addFilter(new AllureRestAssured())
```

Automatically captures:
- HTTP request method
- Request URL
- Request headers
- Request body
- Response status code
- Response headers
- Response body
- Request duration

### 3. Allure Properties

Configuration file: `src/test/resources/allure.properties`

```properties
allure.results.directory=target/allure-results
```

## Generating Reports

### Method 1: Using Allure CLI

```bash
# Step 1: Run tests
mvn clean test

# Step 2: Generate report
allure generate target/allure-results -o target/allure-report --clean

# Step 3: Open report
allure open target/allure-report
```

### Method 2: Using Maven Plugin

```bash
# Generate and serve (opens in browser)
mvn allure:serve

# Generate only (no browser)
mvn allure:report
# Report at: target/site/allure-maven-plugin/index.html
```

## Report Structure

After generation:

```
target/
├── allure-results/          # Raw test results (JSON)
│   ├── *.json
│   └── *.html (attachments)
└── allure-report/           # Generated HTML report
    └── index.html           # Main report page
```

## Report Sections

### 1. Overview

- Test execution summary
- Statistics (passed/failed/skipped)
- Duration trends
- Retry statistics

### 2. Suites

- Test suites and their results
- Suite-level statistics

### 3. Behaviors

- Tests organized by features/stories
- Behavior-driven test organization

### 4. Packages

- Tests organized by package structure
- Package-level statistics

### 5. Graphs

- Visual charts showing:
  - Test execution trends
  - Duration trends
  - Status distribution

### 6. Timeline

- Chronological view of test execution
- Parallel execution visualization

### 7. Retries

- Information about retried tests
- Retry attempt details

## HTTP Request/Response Details

Each test automatically includes:

### Request Details
- **Method**: GET, POST, PUT, DELETE
- **URL**: Full endpoint URL
- **Headers**: All request headers
- **Body**: Complete request payload (JSON)

### Response Details
- **Status Code**: HTTP status code
- **Headers**: All response headers
- **Body**: Complete response payload (JSON)
- **Duration**: Request execution time

### Example in Report

```
Request:
POST http://216.10.245.166/Library/Addbook.php
Headers:
  Content-Type: application/json
  Accept: application/json
Body:
{
  "name": "Learn Rest Assured with Java",
  "isbn": "ABC123",
  "aisle": "12345",
  "author": "John Doe"
}

Response:
Status: 200 OK
Headers:
  Content-Type: application/json
Body:
{
  "Msg": "successfully added",
  "ID": "ABC12312345"
}
Duration: 234ms
```

## Viewing Reports

### Local Execution

**Using Allure CLI:**
```bash
allure open target/allure-report
```

**Using Maven Plugin:**
```bash
mvn allure:serve
# Opens at http://localhost:4040
```

**Direct HTML:**
- Navigate to `target/site/allure-maven-plugin/index.html`
- Open in any browser

### CI/CD Execution

**GitHub Pages:**
- Automatically published after each workflow run
- Access at: https://umangbhatia786.github.io/RestAssuredAPITestingFramework/
- No download required

**Artifacts:**
1. Go to GitHub Actions
2. Select workflow run
3. Download `allure-report` artifact
4. Extract and open `index.html`

## Benefits

1. **Easy Debugging**: See exact HTTP requests/responses
2. **Visual Analytics**: Charts and trends
3. **Historical Data**: Track test execution over time
4. **Retry Visibility**: See which tests were retried
5. **No Manual Logging**: Automatic capture

## Customization

### Changing Results Directory

Edit `src/test/resources/allure.properties`:
```properties
allure.results.directory=target/custom-allure-results
```

### Adding Attachments

```java
Allure.addAttachment("Custom Data", "text/plain", "Your content");
```

### Adding Steps

```java
@Step("Step name")
public void stepMethod() {
    // Step implementation
}
```

## Troubleshooting

### Report Not Generating

1. Check Allure installation: `allure --version`
2. Verify results directory exists: `target/allure-results/`
3. Check AllureTestNg listener is configured
4. Run `mvn clean test` first

### No HTTP Details in Report

1. Verify `AllureRestAssured` filter is in `SpecBuilder`
2. Check filter is added to request spec
3. Review Allure properties configuration

### Report Empty

1. Ensure tests ran successfully
2. Check `target/allure-results/` has JSON files
3. Verify Allure listener is active

## Related Pages

- [[Getting Started|Getting-Started]]
- [[Running Tests|Running-Tests]]
- [[CI/CD Integration|CI-CD-Integration]]

