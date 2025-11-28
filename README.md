# GitHub Wiki Upload Instructions

## Step 1: Initialize Wiki on GitHub

1. Go to your repository: https://github.com/umangbhatia786/RestAssuredAPITestingFramework
2. Click on the **Wiki** tab
3. Click **Create the first page**
4. Add a temporary page (e.g., "Home") and save
5. This will initialize the wiki repository

## Step 2: Clone the Wiki Repository

After initializing the wiki, run:

```bash
cd /Users/ubhatia/IdeaProjects
git clone https://github.com/umangbhatia786/RestAssuredAPITestingFramework.wiki.git
```

## Step 3: Copy Wiki Files

```bash
# Copy all wiki files to the cloned wiki directory
cp RestAssuredSampleFramework/wiki/*.md RestAssuredAPITestingFramework.wiki/
```

## Step 4: Commit and Push

```bash
cd RestAssuredAPITestingFramework.wiki
git add .
git commit -m "Add comprehensive wiki documentation"
git push origin master
```

## Alternative: Manual Upload via GitHub Web Interface

If you prefer not to use Git:

1. Go to your repository Wiki tab
2. For each `.md` file in the `wiki/` folder:
   - Click **New Page**
   - Use the filename (without .md) as the page name
   - Copy and paste the content
   - Click **Save Page**

## Wiki Pages Created

- Home.md - Main entry point
- Getting-Started.md - Installation guide
- Framework-Architecture.md - Architecture details
- Running-Tests.md - Test execution guide
- Allure-Reports.md - Allure integration
- CI-CD-Integration.md - CI/CD workflow
- Best-Practices.md - Best practices
- Troubleshooting.md - Common issues

