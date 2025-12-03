# Multi-Branch Pipeline in Jenkins - Lab Exercise (Manual Build Version)

## Overview
This lab teaches you how to set up a **Multi-Branch Pipeline** in Jenkins that **manually builds** different branches from GitHub. Instead of automatic triggers, you'll manually initiate builds and see how Jenkins handles multiple branches independently.

**What You'll Learn:**
- How to configure a Multi-Branch Pipeline job in Jenkins
- How to manually trigger builds for different Git branches
- How each branch builds independently with its own Jenkinsfile
- How to view build results and test outputs per branch

**What You'll Build:**
A Multi-Branch Pipeline that builds the Maven Java application from: `https://github.com/neerajk555/MultiBranch-Pipeline-Jenkins`

---

## Prerequisites

Before starting, you need:
- **Jenkins** installed and running on your machine
- **Java 11 or higher** installed (check with `java -version`)
- **Maven** installed (check with `mvn -version`)
- **Git** installed (check with `git --version`)
- A **GitHub account** (free account works fine)
- A **fork** of the project repository (OR you can use the original repo)

---

## Part 1: Quick Environment Check

### Step 1.1: Verify Java Installation

Open your terminal (Command Prompt on Windows) and run:

```bash
java -version
```

**Expected output:** Java 11 or higher

If you don't have Java:
- **Windows:** Download from [java.com](https://www.java.com)
- **Mac:** `brew install java`
- **Linux:** `sudo apt install default-jdk`

### Step 1.2: Verify Maven Installation

```bash
mvn -version
```

**Expected output:** Maven 3.6+ with Java version

If you don't have Maven:
- **Windows:** Download from [maven.apache.org](https://maven.apache.org/download.cgi)
- **Mac:** `brew install maven`
- **Linux:** `sudo apt install maven`

### Step 1.3: Verify Git Installation

```bash
git --version
```

**Expected output:** git version 2.x or higher

If you don't have Git:
- Download from [git-scm.com](https://git-scm.com)

---

## Part 2: Option A - Use Your Own Fork (Recommended)

**If you want your own copy to experiment with**, follow these steps:

### Step 2A.1: Go to the GitHub Repository

Open your browser and go to:
```
https://github.com/neerajk555/MultiBranch-Pipeline-Jenkins
```

### Step 2A.2: Click "Fork"

In the top-right corner, click **Fork** button. This creates your own copy of the repository.

After forking, you'll be redirected to your forked repository:
```
https://github.com/YOUR_USERNAME/MultiBranch-Pipeline-Jenkins
```

**Save this URL - you'll need it later!**

### Step 2A.3: Clone Your Fork Locally

Open your terminal and run:

```bash
git clone https://github.com/YOUR_USERNAME/MultiBranch-Pipeline-Jenkins.git
cd MultiBranch-Pipeline-Jenkins
```

Replace `YOUR_USERNAME` with your actual GitHub username.

### Step 2A.4: Explore the Project Structure

```bash
ls -la
```

You should see:
- `Jenkinsfile` - The pipeline definition
- `pom.xml` - Maven configuration
- `README.md` - Project documentation
- `src/` - Source code folder

View the Jenkinsfile:

```bash
cat Jenkinsfile
```

This file defines all the build stages that Jenkins will run.

---

## Part 2: Option B - Use the Original Repository (Simpler)

**If you just want to follow along without making changes**, use the original repository directly:

### Step 2B.1: Clone the Original Repository

Open your terminal and run:

```bash
git clone https://github.com/neerajk555/MultiBranch-Pipeline-Jenkins.git
cd MultiBranch-Pipeline-Jenkins
```

### Step 2B.2: Explore the Project Structure

```bash
ls -la
```

You should see:
- `Jenkinsfile` - The pipeline definition
- `pom.xml` - Maven configuration
- `README.md` - Project documentation
- `src/` - Source code folder

View the Jenkinsfile:

```bash
cat Jenkinsfile
```

---

## Part 3: Test Build Locally (Optional but Recommended)

Before setting up Jenkins, verify the project builds on your machine.

### Step 3.1: Build the Project

```bash
cd MultiBranch-Pipeline-Jenkins
mvn clean install
```

**Expected output:**
```
BUILD SUCCESS
```

### Step 3.2: Run the Tests

```bash
mvn test
```

**Expected output:**
```
Tests run: 10, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
```

If tests pass, your environment is correctly set up!

---

## Part 4: Create Multiple Branches (Optional - For Forked Repos Only)

**This section is only needed if you forked the repository.** If you're using the original repository, skip to Part 5.

To test the Multi-Branch Pipeline with different branches on your forked repo, create additional branches:

### Step 4.1: Create Branches Locally

```bash
git checkout -b develop
git checkout -b feature/enhancement
```

### Step 4.2: Push Branches to GitHub

```bash
git push origin develop
git push origin feature/enhancement
```

Verify on GitHub - click the branch selector and you should see:
- `main`
- `develop`
- `feature/enhancement`

---

## Part 5: Create Multi-Branch Pipeline in Jenkins (Manual Builds)

### Step 5.1: Open Jenkins

1. Open your browser
2. Go to `http://localhost:8080`
3. Login with your Jenkins credentials

### Step 5.2: Create New Multi-Branch Job

1. Click **New Item** (top left)
2. Enter job name: `MultiBranchPipeline-App`
3. Select **Multibranch Pipeline**
4. Click **OK**

### Step 5.3: Configure GitHub Source

On the job configuration page:

1. Scroll to **Branch Sources** section
2. Click **Add source** → Select **GitHub**

3. Enter your repository URL:
   ```
   If you forked the repo:
   https://github.com/YOUR_USERNAME/MultiBranch-Pipeline-Jenkins.git
   
   If you're using the original repo:
   https://github.com/neerajk555/MultiBranch-Pipeline-Jenkins.git
   ```
   (Replace YOUR_USERNAME with your actual GitHub username if using a fork)

4. Click **Credentials** dropdown
   - If you don't have GitHub credentials set up:
     - Click **Add** → **Jenkins**
     - Choose **Username with password**
     - **Username:** Your GitHub username
     - **Password:** Your GitHub personal access token
       - To create a token: Go to GitHub → Settings → Developer settings → Personal access tokens → Generate new token
       - Give it `repo` permission
       - Copy the token and paste here
     - Click **Add**
   - Select your credentials from the dropdown

5. Under **Behaviors**, make sure these are checked:
   - ✓ Discover branches
   - ✓ Discover pull requests from forks

### Step 5.4: Disable Automatic Scanning (For Manual Builds)

**Important:** Since we want manual builds, let's disable automatic triggers:

1. Scroll to **Scan Repository Triggers** section
2. **Uncheck** "Periodically if not otherwise run" (if checked)
3. In **Build Triggers** section, **uncheck** "Build whenever change pushed to GitHub"

This ensures builds only start when you manually click "Build Now".

### Step 5.5: Save Configuration

Click **Save** at the bottom.

### Step 5.6: Initial Repository Scan

After saving:

1. Jenkins will automatically scan your repository
2. It will discover all your branches (main, develop, feature/enhancement)
3. Wait 30 seconds for the scan to complete
4. You'll see branches listed on the job page

---

## Part 6: Manually Trigger Builds

### Step 6.1: View Available Branches

1. Go to your **MultiBranchPipeline-App** job in Jenkins
2. You'll see a list of discovered branches:
   - main
   - develop (if you created it)
   - feature/enhancement (if you created it)

### Step 6.2: Manually Build Main Branch

1. Click on the **main** branch
2. Click **Build Now** button
3. Watch the build progress in the console
4. Build should complete with status **SUCCESS**

### Step 6.3: Manually Build Develop Branch

1. Go back to **MultiBranchPipeline-App**
2. Click on the **develop** branch
3. Click **Build Now**
4. Watch the build progress

### Step 6.4: Manually Build Feature Branch

1. Go back to **MultiBranchPipeline-App**
2. Click on the **feature/enhancement** branch
3. Click **Build Now**
4. Watch the build progress

---

## Part 7: View Build Results

### Step 7.1: Check Test Results

After each build completes:

1. Click on the branch name
2. Click on the build number (e.g., **#1**)
3. Click **Test Result** to see:
   - Total tests run: 10
   - All tests passed ✓
   - Individual test details

### Step 7.2: Download Artifacts

To download the built JAR file:

1. After build completes, click the build number
2. Look for **Artifacts** section
3. Download `multibranch-app-1.0.0.jar`

### Step 7.3: View Console Output

To see detailed build logs:

1. Click the build number
2. Click **Console Output**
3. You'll see all stages:
   ```
   Stage: Checkout
   Stage: Build
   Stage: Test
   Stage: Package
   Stage: Archive
   ```

---

## Part 8: Test with Code Changes (Optional)

To see how Multi-Branch Pipeline handles changes independently:

### Step 8.1: Make a Change on Develop Branch

```bash
git checkout develop
# Edit a file
git add .
git commit -m "Test change"
git push origin develop
```

### Step 8.2: Manually Trigger New Build

1. Go to **MultiBranchPipeline-App** → **develop**
2. Click **Build Now**
3. Build #2 starts for the develop branch only
4. Main branch is NOT affected

### Step 8.3: Verify Independence

- **main** branch: Still shows Build #1 with original code
- **develop** branch: Shows Build #2 with your changes
- **feature/enhancement** branch: Unchanged

This demonstrates how each branch builds independently!

---

## Understanding the Multi-Branch Pipeline

### How It Works (Simplified)

```
Your GitHub Repository (3 branches)
    ↓
Jenkins Multi-Branch Job
    ├── main (separate pipeline)
    │   ├── Build #1
    │   ├── Build #2
    │   └── ...
    ├── develop (separate pipeline)
    │   ├── Build #1
    │   ├── Build #2
    │   └── ...
    └── feature/enhancement (separate pipeline)
        ├── Build #1
        └── ...
```

### What Each Build Does

Each build runs these stages from the Jenkinsfile:

1. **Checkout** - Gets code from that specific branch
2. **Build** - Compiles with Maven
3. **Test** - Runs 10 unit tests
4. **Package** - Creates JAR file
5. **Archive** - Stores artifacts

### Key Point

**Each branch is independent:**
- Changes to `develop` don't affect `main`
- Tests on `feature/enhancement` run separate from others
- Build artifacts kept separate per branch
- Failures in one branch don't block another

---

## Quick Reference Guide

### Common Tasks

**Build a specific branch manually:**
1. Go to MultiBranchPipeline-App → [branch name]
2. Click **Build Now**
3. Watch console output appear live

**View build results:**
1. Click on build number (#1, #2, etc.)
2. See all pipeline stages executed
3. Check test results and artifacts

**Download built JAR file:**
1. Click the build number
2. Scroll to **Artifacts**
3. Click on `multibranch-app-1.0.0.jar` to download

**Check what the Jenkinsfile does:**
```bash
cat Jenkinsfile
```

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| **No branches appear** | 1. Check GitHub URL is correct. 2. Verify credentials. 3. Click "Scan Repository Now" on job page. |
| **Build fails with "mvn not found"** | Make sure Maven is installed: `mvn -version` |
| **Tests fail locally but work in Jenkins** | Run `mvn clean test` locally to match Jenkins environment. |
| **Can't find build artifacts** | Artifacts are in Jenkins workspace. Click build number, then "Artifacts" section. |
| **Wrong GitHub URL** | 1. Go to job → Configure. 2. Fix the URL in Branch Sources. 3. Click Save. |
| **Tests show 0 tests run** | Ensure you have test files in `src/test/java/com/example/`. Run `mvn test` locally. |

---

## What You Learned

✓ Fork a GitHub repository
✓ Clone repository locally
✓ Create Multi-Branch Pipeline in Jenkins
✓ Configure GitHub source for Jenkins
✓ Manually trigger builds
✓ View build results and test outputs
✓ Download build artifacts
✓ Understand branch independence

---

## Next Steps (Optional Advanced)

Once comfortable with manual builds, you can:

1. **Enable Automatic Scanning** - Set periodic scan interval so branches build automatically
2. **Add GitHub Webhook** - Builds trigger immediately on push
3. **Add Email Notifications** - Get notified when builds fail
4. **Modify Jenkinsfile** - Add more stages like deployment
5. **Create Pull Request Builds** - Automatically build PRs

---

## Resources

- [Jenkins Multi-Branch Pipeline Docs](https://jenkins.io/doc/book/pipeline/multibranch/)
- [Maven Documentation](https://maven.apache.org/guides/)
- [Git Documentation](https://git-scm.com/doc)
- [GitHub Personal Access Tokens](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token)
