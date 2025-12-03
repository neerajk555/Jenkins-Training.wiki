# Multi-Branch Pipeline in Jenkins - Lab Exercise

## Overview
This lab exercise will guide you through setting up a **Multi-Branch Pipeline** in Jenkins. A Multi-Branch Pipeline automatically creates and manages pipelines for different branches in your Git repository, making it ideal for managing development, staging, and production workflows.

**Learning Outcomes:**
- Understand what a Multi-Branch Pipeline is
- Set up Jenkins with required tools (OpenJDK-17, Maven 3.6.3)
- Create a new Maven project with a Jenkinsfile
- Configure a Multi-Branch Pipeline in Jenkins
- Trigger pipeline builds automatically for different Git branches

---

## Prerequisites

Before starting this lab, ensure you have:
- Ubuntu OS (18.04 LTS or higher)
- Jenkins installed and running
- A GitHub account
- Basic understanding of Git concepts (branches, repositories)
- Familiarity with Jenkins basics (freestyle jobs, pipeline basics)

---

## Part 1: Environment Setup on Ubuntu

### Step 1.1: Update System Packages

Open a terminal and run:

```bash
sudo apt update
```

### Step 1.2: Install OpenJDK-17

Jenkins requires Java to run. Install OpenJDK-17:

```bash
sudo apt install -y openjdk-17-jdk openjdk-17-jre
```

Verify the installation:

```bash
java -version
javac -version
```

You should see output showing Java 17.

### Step 1.3: Install Maven 3.6.3

Maven is needed to build Java applications.

1. Download Maven 3.6.3:

```bash
cd /opt
sudo wget https://archive.apache.org/dist/maven/maven-3/3.6.3/binaries/apache-maven-3.6.3-bin.tar.gz
```

2. Extract the archive:

```bash
sudo tar -xzf apache-maven-3.6.3-bin.tar.gz
sudo mv apache-maven-3.6.3 maven
```

3. Set Maven environment variables by editing the `.bashrc` file:

```bash
nano ~/.bashrc
```

Add these lines at the end:

```bash
export MAVEN_HOME=/opt/maven
export PATH=$MAVEN_HOME/bin:$PATH
```

Save and exit (Ctrl+X, then Y, then Enter).

4. Reload the bash profile:

```bash
source ~/.bashrc
```

5. Verify Maven installation:

```bash
mvn -version
```

You should see Maven 3.6.3 in the output.

### Step 1.4: Configure Jenkins with Tools

1. **Start Jenkins** (if not already running):

```bash
sudo systemctl start jenkins
sudo systemctl enable jenkins
```

Access Jenkins at `http://localhost:8080`

2. **Navigate to Manage Jenkins > Tools Configuration:**
   - Go to **Manage Jenkins** → **Tools** (or **Global Tool Configuration**)
   - Find **JDK** section and click **Add JDK**
   - Configure:
     - **Name:** `Java17`
     - **JAVA_HOME:** `/usr/lib/jvm/java-17-openjdk-amd64`
     - Save
   
3. **Configure Maven in Jenkins:**
   - In the same **Tools** page, find **Maven** section and click **Add Maven**
   - Configure:
     - **Name:** `Maven3.6.3`
     - **MAVEN_HOME:** `/opt/maven`
     - Save

---

## Part 2: Clone or Fork the Project Repository

### Step 2.1: Option A - Clone the Existing Repository

If you want to clone the existing project from the main repository:

```bash
cd ~/projects
git clone https://github.com/neerajk555/MultiBranch-Pipeline-Jenkins.git
cd MultiBranch-Pipeline-Jenkins
```

### Step 2.2: Option B - Fork the Repository (Recommended for Students)

If you want to create your own copy and make contributions:

1. Go to [https://github.com/neerajk555/MultiBranch-Pipeline-Jenkins](https://github.com/neerajk555/MultiBranch-Pipeline-Jenkins)
2. Click the **Fork** button in the top-right corner
3. This creates a copy under your GitHub account: `https://github.com/YOUR_USERNAME/MultiBranch-Pipeline-Jenkins`
4. Clone your forked repository locally:

```bash
cd ~/projects
git clone https://github.com/YOUR_USERNAME/MultiBranch-Pipeline-Jenkins.git
cd MultiBranch-Pipeline-Jenkins
```

### Step 2.3: Verify Project Structure

After cloning/forking, verify you have all files:

```bash
ls -la
```

You should see:
- `pom.xml` - Maven project configuration
- `Jenkinsfile` - Pipeline definition
- `README.md` - Project documentation
- `.gitignore` - Git ignore rules
- `src/` - Source code directory with main and test folders

### Step 2.4: Explore the Project Code

**Main Application Class** - `src/main/java/com/example/Application.java`

Contains:
- `main()` - Entry point that displays branch information
- `greet(String name)` - Returns greeting message
- `add(int a, int b)` - Addition functionality
- `subtract(int a, int b)` - Subtraction functionality
- `multiply(int a, int b)` - Multiplication functionality

**Unit Tests** - `src/test/java/com/example/ApplicationTest.java`

Contains 10 comprehensive tests covering:
- Basic functionality tests
- Edge cases (zero, negative numbers)
- Exception handling (null/empty input)
- Multiple scenarios for each method

**Pipeline Definition** - `Jenkinsfile`

Declarative pipeline with 5 stages:
1. Checkout - Clones code from the specified branch
2. Build - Compiles code with Maven
3. Test - Runs unit tests
4. Package - Creates JAR artifact
5. Archive - Stores build outputs

### Step 2.5: Build Project Locally

Test the project builds correctly on your machine:

```bash
mvn clean install
```

Run tests locally:

```bash
mvn test
```

Expected output: All 10 tests should pass ✓

---

## Part 3: Create and Push Multiple Branches to GitHub

### Step 3.1: Create Multiple Branches Locally

After cloning/forking the repository, create the development and feature branches:

```bash
cd ~/projects/MultiBranch-Pipeline-Jenkins
git branch
```

You should see at least the `main` branch. Now create additional branches:

```bash
# Create develop branch
git checkout -b develop

# Create feature branch
git checkout -b feature/enhancement

# List all branches
git branch -a
```

Expected output:
```
  develop
  feature/enhancement
* main
  remotes/origin/main
```

### Step 3.2: Push Branches to GitHub

Push all branches to your GitHub repository (original or forked):

**For cloned repository:**
```bash
git push origin main
git push origin develop
git push origin feature/enhancement
```

**For forked repository:**
```bash
git push origin main
git push origin develop
git push origin feature/enhancement
```

Verify branches on GitHub:
1. Go to your repository on GitHub
2. Click the **Branch** button (shows "main" or number of branches)
3. You should see: `main`, `develop`, `feature/enhancement`

### Step 3.3: Verify Multi-Branch Setup

Check that each branch has the Jenkinsfile:

```bash
git checkout develop
git log --oneline | head -5
cat Jenkinsfile | head -10
```

The Jenkinsfile should be present on all branches since they are copies of main.

---

## Part 4: Configure Multi-Branch Pipeline in Jenkins

### Step 4.1: Understanding Multi-Branch Pipeline

A **Multi-Branch Pipeline** is a special Jenkins job type that:
- Automatically scans your Git repository for branches
- Creates a separate pipeline job for each branch found
- Runs the Jenkinsfile from each branch independently
- Maintains separate build history per branch

This allows teams to:
- Build and test multiple branches simultaneously
- Have different pipelines for main, develop, and feature branches
- Automatically clean up old branches

### Step 4.2: Create New Multi-Branch Pipeline Job

1. **Open Jenkins** at `http://localhost:8080`
2. Click **New Item** (top left)
3. Enter name: `MultiBranchPipeline-App`
4. Select **Multibranch Pipeline** from the list
5. Click **OK**

### Step 4.3: Configure Branch Sources

1. In the job configuration page, scroll down to **Branch Sources** section
2. Click **Add source** and select **GitHub**
3. Configure the following fields:

   **Repository Configuration:**
   - **Repository HTTPS URL:** 
     - If using original: `https://github.com/neerajk555/MultiBranch-Pipeline-Jenkins.git`
     - If using fork: `https://github.com/YOUR_USERNAME/MultiBranch-Pipeline-Jenkins.git`

   **Credentials Setup:**
   - Click the **Credentials** dropdown
   - If you haven't set up credentials:
     - Click **Add** → **Jenkins**
     - Select **Username with password**
     - **Username:** Your GitHub username
     - **Password:** Your GitHub personal access token (NOT your password)
       - To create a token: GitHub → Settings → Developer settings → Personal access tokens → Generate new token
       - Scopes needed: `repo`, `admin:repo_hook`
     - Click **Add**
   - Select your credential from the dropdown

4. Under **Behaviors**, ensure these are selected:
   - ✓ Discover branches
   - ✓ Discover pull requests from forks

### Step 4.4: Configure Scan Triggers

Jenkins needs to know when to scan for new branches:

1. Scroll down to **Scan Repository Triggers** section
2. Check **Periodically if not otherwise run**
3. Set interval to: `1 minute` (for faster testing)
   - In production, use `5 minutes` or `1 hour` to reduce server load
4. Format: `H/1 * * * *` (every 1 minute)

### Step 4.5: Configure Build Triggers (Optional - GitHub Webhook)

For immediate builds when code is pushed (instead of waiting for scan):

1. In **Build Triggers** section, check: **Build whenever a change is pushed to GitHub**
2. Go to your GitHub repository → Settings → Webhooks
3. Click **Add webhook**
   - **Payload URL:** `http://YOUR_JENKINS_URL:8080/github-webhook/`
   - **Content type:** `application/json`
   - **Events:** Push events, Pull requests
   - Click **Add webhook**

### Step 4.6: Save Configuration

Click **Save** at the bottom of the page.

---

## Part 5: Monitor Multi-Branch Pipeline Execution

### Step 5.1: Initial Repository Scan

After saving, Jenkins will immediately scan the repository:

1. You'll see a page showing: **"Scanning organization"**
2. Jenkins discovers all branches: `main`, `develop`, `feature/enhancement`
3. A pipeline job is created for each branch automatically
4. Wait 30-60 seconds for the scan to complete

### Step 5.2: View Multi-Branch Pipeline Dashboard

The dashboard shows:
- **Branches** tab - List of all detected branches
- **Pull Requests** tab - Any open PRs (if enabled)
- Scan status and last scan time

Navigate through the UI:
```
Jenkins Home 
  → MultiBranchPipeline-App (main job)
    → Branch: main
    → Branch: develop
    → Branch: feature/enhancement
```

### Step 5.3: View Branch-Specific Builds

1. Click on **MultiBranchPipeline-App**
2. You should see branches listed with status:
   ```
   ✓ main      (Green - Successful)
   ✓ develop   (Green - Successful)
   ✓ feature/enhancement (Green - Successful)
   ```

3. Click on a branch (e.g., `main`) to see:
   - Build history for that branch only
   - Latest build status
   - Console output
   - Test results
   - Artifacts

### Step 5.4: View Individual Build Details

Click on a build number (e.g., **#1**) to see:

**Console Output:**
```
Checking out code from branch: origin/main
Building the application...
Running unit tests...
Packaging the application...
Archiving artifacts...
Pipeline execution completed!
Build successful!
```

**Test Results:**
- Shows all 10 unit tests
- Each test marked as ✓ Pass or ✗ Fail

**Artifacts:**
- `multibranch-app-1.0.0.jar` - Built JAR file
- Available for download

### Step 5.5: Verify All Branches Built Successfully

Check each branch individually:

```bash
# In Jenkins UI:
# 1. Click MultiBranchPipeline-App
# 2. Verify these branches exist with builds:
#    - main (Build #1)
#    - develop (Build #1)
#    - feature/enhancement (Build #1)
```

---

## Part 6: Test Multi-Branch Pipeline with Code Changes

### Step 6.1: Make Changes to the Develop Branch

Test how Multi-Branch Pipeline handles changes across different branches:

```bash
cd ~/projects/MultiBranch-Pipeline-Jenkins
git checkout develop
```

Edit `src/main/java/com/example/Application.java` and add a new method:

```bash
# Open the file in your editor and add this method to the Application class:
# 
# public static int divide(int a, int b) {
#     if (b == 0) {
#         throw new IllegalArgumentException("Cannot divide by zero");
#     }
#     return a / b;
# }
```

### Step 6.2: Create Corresponding Test

Add test for the new method in `src/test/java/com/example/ApplicationTest.java`:

```bash
# Add this test:
#
# @Test
# public void testDivide() {
#     assertEquals(5, Application.divide(25, 5));
# }
#
# @Test(expected = IllegalArgumentException.class)
# public void testDivideByZero() {
#     Application.divide(10, 0);
# }
```

### Step 6.3: Commit and Push Changes

```bash
git add .
git commit -m "Add divide method to develop branch"
git push origin develop
```

### Step 6.4: Monitor Jenkins Build

1. Go to **MultiBranchPipeline-App** → **develop** branch
2. Jenkins will detect the change and automatically trigger a new build
3. Watch the build progress in real-time:
   - Build #2 should start automatically
   - Console output shows each stage
   - New test results displayed

4. Expected result:
   - Build Status: ✓ Success
   - Tests: 12 tests passed (10 original + 2 new)
   - New JAR artifact created

### Step 6.5: Verify Main Branch Unchanged

The main branch should not be affected:

1. Go to **MultiBranchPipeline-App** → **main** branch
2. Build #1 still shows original code
3. This demonstrates branch isolation in Multi-Branch Pipeline

### Step 6.6: Create Feature Branch Modification

Test with feature branch:

```bash
git checkout feature/enhancement

# Add another method
# public static int power(int base, int exponent) {
#     return (int) Math.pow(base, exponent);
# }
```

Commit and push:

```bash
git add .
git commit -m "Add power calculation feature"
git push origin feature/enhancement
```

Monitor the build in Jenkins - you should see Build #2 for feature/enhancement branch automatically trigger.

### Summary of Multi-Branch Behavior

After these changes, your Jenkins dashboard shows:

```
MultiBranchPipeline-App
├── main (Build #1)
│   └── Status: ✓ Success
│   └── Tests: 10 passed
├── develop (Build #1, Build #2)
│   └── Status: ✓ Success
│   └── Tests: 12 passed (with divide method)
└── feature/enhancement (Build #1, Build #2)
    └── Status: ✓ Success
    └── Tests: 11 passed (with power method)
```

Each branch builds independently without affecting others!

---

## Part 7: Understanding the Multi-Branch Pipeline

### How Multi-Branch Pipeline Works

**Step-by-Step Flow:**

1. **Repository Scan** (Every 1 minute or on webhook)
   - Jenkins scans GitHub repository
   - Lists all branches: main, develop, feature/enhancement
   - Checks for Jenkinsfile in each branch

2. **Job Creation** (Automatic)
   - One pipeline job per branch created
   - Each branch gets its own build history
   - Jenkinsfile determines build steps

3. **Build Execution** (On code push)
   ```
   Branch: main
   ├── Stage: Checkout
   ├── Stage: Build
   ├── Stage: Test
   ├── Stage: Package
   └── Stage: Archive
   
   Branch: develop (runs independently)
   ├── Stage: Checkout
   ├── Stage: Build
   ├── Stage: Test
   ├── Stage: Package
   └── Stage: Archive
   
   Branch: feature/enhancement (runs independently)
   ├── Stage: Checkout
   ├── Stage: Build
   ├── Stage: Test
   ├── Stage: Package
   └── Stage: Archive
   ```

4. **Results Tracking**
   - Build artifacts stored separately per branch
   - Test reports isolated per branch
   - Build history maintained per branch

### Key Features of Our Multi-Branch Setup

**Environment:**
- OpenJDK-17
- Maven 3.6.3
- Ubuntu OS

**Pipeline Stages:**
1. **Checkout** - Clones specific branch
2. **Build** - `mvn clean compile`
3. **Test** - `mvn test` (Runs 10 unit tests)
4. **Package** - `mvn package` (Creates JAR)
5. **Archive** - Stores `multibranch-app-1.0.0.jar`

**Expected Test Results:**

All 10 tests pass per branch:
- ✓ testGreet
- ✓ testGreetMultipleNames
- ✓ testAdd
- ✓ testAddNegative
- ✓ testAddZero
- ✓ testSubtract
- ✓ testMultiply
- ✓ testMultiplyByZero
- ✓ testGreetWithNullName
- ✓ testGreetWithEmptyName

**Artifacts Generated:**
- Location: `target/multibranch-app-1.0.0.jar`
- Available in build artifacts
- Can be downloaded for each branch build

### Repository Structure

```
MultiBranch-Pipeline-Jenkins/
├── Jenkinsfile                           # Pipeline definition (all branches)
├── pom.xml                               # Maven config
├── README.md                             # Documentation
├── .gitignore                            # Git rules
└── src/
    ├── main/java/com/example/
    │   └── Application.java              # 5 math methods
    └── test/java/com/example/
        └── ApplicationTest.java          # 10 unit tests
```

### Git Branch Strategy

**Main Branch** (`main`)
- Production branch
- Stable code only
- Builds on every commit
- Deployment ready

**Develop Branch** (`develop`)
- Development branch
- Latest features
- All tests must pass
- Base for feature branches

**Feature Branches** (`feature/*`)
- Individual features
- Short-lived
- Merged to develop when ready
- Can be tested independently

### Console Output Example

```
Started by user admin
Checking out code from branch: origin/main
Building the application...
[INFO] Compiling 1 source file
Running unit tests...
[INFO] Running com.example.ApplicationTest
[INFO] Tests run: 10, Failures: 0, Errors: 0, Skipped: 0
Packaging the application...
[INFO] Building jar: .../multibranch-app-1.0.0.jar
Archiving artifacts...
Pipeline execution completed!
Build successful!
```

---

## Troubleshooting Guide

| Issue | Solution |
|-------|----------|
| **No branches detected** | 1. Verify GitHub URL is correct. 2. Check credentials are valid. 3. Click "Scan Multibranch Pipeline Now" from job page. 4. Check Jenkins logs for errors. |
| **Build fails with Java version error** | Run `java -version` to verify Java 17 is installed. Verify Jenkins tool config: **Manage Jenkins** → **Tools** → **JDK** should point to `/usr/lib/jvm/java-17-openjdk-amd64` |
| **Maven command not found** | Run `mvn -version` in terminal. If error, add to `~/.bashrc`: `export PATH=$PATH:/opt/maven/bin` then run `source ~/.bashrc` |
| **Permission denied on git push** | 1. Don't use GitHub password. 2. Generate personal access token at GitHub Settings → Developer settings → Tokens. 3. Use token in Jenkins credentials. |
| **Tests fail in Jenkins but pass locally** | 1. Check Java version matches (17). 2. Run `mvn clean test` locally to reproduce. 3. Review Jenkins console output. 4. Check for environment-specific issues. |
| **Artifact not archived** | 1. Ensure `package` stage completes successfully. 2. Check Jenkins workspace permissions. 3. Verify path in Jenkinsfile: `target/*.jar` |
| **Builds not triggering on push** | 1. Set up GitHub webhook if periodic scan too slow. 2. Manual trigger: Click branch → **Build Now**. 3. Check scan interval configuration (should be 1 minute). |
| **Webhook fails with "Connection refused"** | 1. Verify Jenkins URL is accessible from GitHub. 2. Firewall may block GitHub IPs - check firewall rules. 3. Use ngrok or similar for local Jenkins. |
| **Multiple branches not appearing** | 1. Verify branches exist on GitHub: `git branch -a` and push all. 2. Manually trigger scan: Job page → **Scan Repository Now**. 3. Wait 1-2 minutes for scan to complete. |
| **Build succeeds but tests show 0 tests run** | Check Jenkinsfile has correct test command: `mvn test`. Ensure test files exist in `src/test/java/`. Run `mvn test` locally to verify. |
| **Forked repo issues with credentials** | 1. Use YOUR forked repo URL, not original. 2. Create credentials with YOUR GitHub token. 3. Ensure token has `repo` scope. 4. Test connection in Jenkins. |

### Debugging Commands

**Check Jenkins Logs:**
```bash
sudo tail -f /var/log/jenkins/jenkins.log
```

**Test Maven Locally:**
```bash
mvn clean install
mvn test
```

**Verify Git Branches:**
```bash
git branch -a
git log --oneline
```

**Manually Trigger Scan:**
```
Jenkins UI → MultiBranchPipeline-App → "Scan Multibranch Pipeline Now"
```

---

## Key Concepts Learned

1. **Multi-Branch Pipeline:** Automatically manages pipelines for multiple Git branches
2. **Branch Discovery:** Jenkins scans repository and detects branches automatically
3. **Jenkinsfile:** Pipeline-as-Code approach for defining build steps
4. **Declarative Pipeline:** Simple, structured syntax for pipeline definitions
5. **Build Triggers:** Automatic scanning and triggering based on repository changes
6. **Artifact Management:** Archiving build outputs for later use

---

## Advanced: Multi-Branch Pipeline Best Practices

### Branch Naming Conventions

Follow consistent naming patterns:

```
main              # Production branch (stable)
develop           # Integration branch (latest features)
feature/name      # New features
bugfix/name       # Bug fixes
hotfix/name       # Production hotfixes
release/version   # Release branches
```

Example:
```bash
git checkout -b feature/login-auth
git checkout -b bugfix/test-failures
git checkout -b hotfix/security-patch
```

### Conditional Pipeline Execution

Modify Jenkinsfile to run different stages based on branch:

```groovy
stages {
    stage('Deploy') {
        when {
            branch 'main'  // Only deploy from main
        }
        steps {
            sh './deploy.sh'
        }
    }
}
```

### Handling Pull Requests

Multi-Branch Pipeline can build pull requests:

1. In **Branch Sources** → **Behaviors**
2. Check: **Discover pull requests from forks**
3. When PR is created, Jenkins automatically:
   - Creates PR build
   - Runs Jenkinsfile
   - Reports status back to GitHub
   - Comments on PR with results

### Scaling to Many Branches

For repositories with many branches:

1. Filter branches in **Branch Sources** → **Behaviors**
   - Add **Filter by name** to build only specific patterns
   - Example: `^(main|develop|feature/.*)$`

2. Set appropriate scan interval:
   - Development: 1 minute
   - Production: 5-10 minutes
   - Large teams: Use GitHub webhooks instead

### Webhook Configuration for Instant Builds

Instead of periodic scans, use webhooks for real-time builds:

1. **GitHub Setup:**
   ```
   Repository → Settings → Webhooks → Add webhook
   Payload URL: http://YOUR_JENKINS:8080/github-webhook/
   Content type: application/json
   Events: Push events, Pull requests
   Active: ✓
   ```

2. **Jenkins Setup:**
   ```
   MultiBranchPipeline-App → Configure
   → Build Triggers → Check "Build whenever change pushed to GitHub"
   ```

### Cleanup Old Branches

Configure Jenkins to delete old branch pipelines:

```
MultiBranchPipeline-App → Configure
→ Orphaned Item Strategy
→ Check "Delete old items"
→ Days to keep: 30 days
```

This automatically removes pipelines for deleted branches.

### Monitoring and Notifications

Add notifications to your pipeline:

**Email Notifications:**
```groovy
post {
    success {
        emailext(
            to: '${DEFAULT_RECIPIENTS}',
            subject: 'Build ${BUILD_NUMBER} Success on ${GIT_BRANCH}',
            body: 'Build completed successfully!'
        )
    }
    failure {
        emailext(
            to: '${DEFAULT_RECIPIENTS}',
            subject: 'Build ${BUILD_NUMBER} Failed on ${GIT_BRANCH}',
            body: 'Check console output for details.'
        )
    }
}
```

**Slack Integration:**
```groovy
post {
    success {
        slackSend(color: 'good', message: "Build Passed: ${env.JOB_NAME} [${env.BUILD_NUMBER}] on ${env.GIT_BRANCH}")
    }
    failure {
        slackSend(color: 'danger', message: "Build Failed: ${env.JOB_NAME} [${env.BUILD_NUMBER}] on ${env.GIT_BRANCH}")
    }
}
```

---

## Lab Completion Checklist

✓ **Environment Setup**
- [ ] Ubuntu OS (18.04 LTS or higher) installed
- [ ] OpenJDK-17 installed (`java -version` shows 17)
- [ ] Maven 3.6.3 installed (`mvn -version` shows 3.6.3)
- [ ] Jenkins installed and running on http://localhost:8080

✓ **Jenkins Configuration**
- [ ] Java17 tool configured in Jenkins
- [ ] Maven3.6.3 tool configured in Jenkins
- [ ] GitHub credentials set up in Jenkins

✓ **Repository Setup**
- [ ] Cloned or Forked MultiBranch-Pipeline-Jenkins repository
- [ ] All three branches created: main, develop, feature/enhancement
- [ ] All branches pushed to GitHub

✓ **Multi-Branch Pipeline Job**
- [ ] MultiBranchPipeline-App job created
- [ ] GitHub source configured with correct URL
- [ ] All branches discovered by Jenkins
- [ ] Scan triggers configured (1 minute interval)

✓ **Build Verification**
- [ ] All three branches have successful builds
- [ ] Each branch shows Build #1 (minimum)
- [ ] Test results show 10 tests passed per branch
- [ ] JAR artifacts archived correctly

✓ **Multi-Branch Testing**
- [ ] Made changes to develop branch
- [ ] Build #2 automatically triggered
- [ ] Main branch remained unaffected
- [ ] Feature branch shows independent build history

✓ **Advanced Features (Optional)**
- [ ] GitHub webhook configured (instant builds)
- [ ] Branch filtering applied
- [ ] Orphaned item cleanup configured
- [ ] Email/Slack notifications added


