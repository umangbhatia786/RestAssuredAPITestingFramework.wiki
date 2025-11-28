# CI/CD Integration

The framework includes a comprehensive GitHub Actions workflow that automatically runs tests, generates Allure reports, and deploys them to GitHub Pages.

## Overview

The CI/CD pipeline provides:
- ✅ Automatic test execution on push/PR
- ✅ Allure report generation
- ✅ GitHub Pages deployment
- ✅ Report artifacts
- ✅ Build caching for faster runs

## Workflow File

Location: `.github/workflows/library-api-tests.yml`

## Workflow Triggers

The workflow runs automatically on:

1. **Push Events**
   - Triggers on pushes to `main` or `master` branches

2. **Pull Request Events**
   - Triggers on pull requests targeting `main` or `master` branches

## Workflow Steps

```
1. Checkout Code
   ↓
2. Set up Java 21
   ↓
3. Cache Maven Dependencies
   ↓
4. Run API Tests
   ↓
5. Download Allure CLI
   ↓
6. Generate Allure Report
   ↓
7. Upload Allure Artifact
   ↓
8. Deploy to GitHub Pages
```

## Detailed Steps

### 1. Checkout Code
```yaml
- name: Checkout repository
  uses: actions/checkout@v4
```
Checks out the repository code.

### 2. Set up Java
```yaml
- name: Set up Java
  uses: actions/setup-java@v4
  with:
    distribution: temurin
    java-version: "21"
```
Configures Java 21 using Temurin distribution.

### 3. Cache Maven Dependencies
```yaml
- name: Cache Maven repo
  uses: actions/cache@v4
  with:
    path: ~/.m2/repository
    key: ${{ runner.os }}-maven-${{ hashFiles('**/pom.xml') }}
```
Caches Maven dependencies to speed up builds.

### 4. Run API Tests
```yaml
- name: Run API Tests
  run: mvn -B clean test -DbaseUrl=http://216.10.245.166
```
Executes all tests using Maven.

### 5. Download Allure CLI
```yaml
- name: Download Allure CLI
  run: |
    ALLURE_VERSION=2.27.0
    wget https://repo.maven.apache.org/maven2/io/qameta/allure/allure-commandline/$ALLURE_VERSION/allure-commandline-$ALLURE_VERSION.zip -O allure.zip
    unzip allure.zip -d allure-cli
    echo "$(pwd)/allure-cli/allure-$ALLURE_VERSION/bin" >> $GITHUB_PATH
```
Downloads and installs Allure commandline tool.

### 6. Generate Allure Report
```yaml
- name: Generate Allure Report
  run: |
    allure --version
    allure generate target/allure-results --clean -o allure-report
```
Generates interactive Allure reports.

### 7. Upload Allure Artifact
```yaml
- name: Upload Allure Report Artifact
  uses: actions/upload-artifact@v4
  with:
    name: allure-report
    path: allure-report
```
Uploads report as downloadable artifact.

### 8. Deploy to GitHub Pages
```yaml
- name: Deploy Allure Report to GitHub Pages
  uses: peaceiris/actions-gh-pages@v3
  with:
    github_token: ${{ secrets.GITHUB_TOKEN }}
    publish_dir: allure-report
    publish_branch: gh-pages
```
Publishes report to GitHub Pages.

## Permissions

The workflow requires:
```yaml
permissions:
  contents: write       # needed to push to gh-pages
  pages: write
  id-token: write
```

## Viewing Results

### GitHub Actions Dashboard

1. Navigate to **Actions** tab
2. Click on workflow run
3. View execution logs
4. Check step status

### Allure Reports

**Option 1: GitHub Pages (Recommended)**
- URL: https://umangbhatia786.github.io/RestAssuredAPITestingFramework/
- Automatically updated after each run
- No download required

**Option 2: Download Artifact**
1. Go to Actions → Workflow Run
2. Scroll to Artifacts section
3. Download `allure-report`
4. Extract and open `index.html`

## Enabling GitHub Pages

To enable GitHub Pages:

1. Go to **Settings** → **Pages**
2. Under **Source**, select **Deploy from a branch**
3. Select **gh-pages** branch
4. Select **/ (root)** folder
5. Click **Save**

Reports will be available at:
`https://<username>.github.io/<repository-name>/`

## Customization

### Changing Java Version

Update in workflow file:
```yaml
java-version: "21"  # Change to desired version
```

### Changing Allure Version

Update `ALLURE_VERSION`:
```yaml
ALLURE_VERSION=2.27.0  # Change to desired version
```

### Using Custom Base URL

Use GitHub Secrets:

1. Go to **Settings** → **Secrets and variables** → **Actions**
2. Add secret: `API_BASE_URL`
3. Update workflow:
```yaml
- name: Run API Tests
  run: mvn -B clean test -DbaseUrl=${{ secrets.API_BASE_URL }}
```

### Disabling GitHub Pages

Remove the deployment step:
```yaml
# Comment out or remove this step
# - name: Deploy Allure Report to GitHub Pages
#   ...
```

### Running Specific Tests

Modify Maven command:
```yaml
- name: Run API Tests
  run: mvn -B clean test -Dtest=AddBookTest
```

## Benefits

1. **Automated Testing**: Tests run on every code change
2. **Early Detection**: Issues caught before merging
3. **Consistent Environment**: Clean, standardized runs
4. **Easy Access**: Reports on GitHub Pages
5. **Historical Data**: Track trends over time
6. **Fast Builds**: Maven dependency caching

## Troubleshooting

### Workflow Fails

1. Check Actions tab for error logs
2. Verify Java version compatibility
3. Check API base URL accessibility
4. Review Maven dependency resolution

### Reports Not Published

1. Verify GitHub Pages is enabled
2. Check `gh-pages` branch exists
3. Review deployment step logs
4. Check permissions

### Tests Fail in CI/CD

1. Verify API is accessible from GitHub Actions
2. Check base URL configuration
3. Review test logs in Actions
4. Download and review Allure reports

## Related Pages

- [[Running Tests|Running-Tests]]
- [[Allure Reports|Allure-Reports]]
- [[Troubleshooting|Troubleshooting]]

