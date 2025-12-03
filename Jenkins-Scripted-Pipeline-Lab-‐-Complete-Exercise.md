**A comprehensive, flow-based learning experience for mastering Jenkins CI/CD automation with Scripted Pipelines and GitHub integration.**

---

## Table of Contents

1. [Course Overview](#course-overview)
2. [Module 1: Understanding the Project](#module-1-understanding-the-project)
3. [Module 2: Setting Up Your Environment](#module-2-setting-up-your-environment)
4. [Module 3: GitHub Integration](#module-3-github-integration)
5. [Module 4: Creating the Pipeline Job](#module-4-creating-the-pipeline-job)
6. [Module 5: Understanding the Jenkinsfile](#module-5-understanding-the-jenkinsfile)
7. [Module 6: Running Your First Build](#module-6-running-your-first-build)
8. [Module 7: Advanced Concepts & Enhancements](#module-7-advanced-concepts--enhancements)
9. [Module 8: Troubleshooting Guide](#module-8-troubleshooting-guide)
10. [Best Practices & Next Steps](#best-practices--next-steps)

---

## Course Overview

### Welcome to Jenkins Scripted Pipeline Lab 🚀

This is a hands-on, flow-based learning journey designed to take you from **zero to hero** with Jenkins CI/CD automation. You'll work with a real GitHub repository containing a fully functional Java Calculator application with comprehensive testing.

**Duration**: 2-3 hours  
**Difficulty**: Beginner to Intermediate  
**Format**: Practical, guided exercises with real code examples

### What You'll Build

By completing this lab, you'll have:
- ✅ A working Jenkins Scripted Pipeline integrated with GitHub
- ✅ Automated builds triggered by code changes
- ✅ Comprehensive understanding of pipeline execution flow
- ✅ Knowledge of error handling and notifications
- ✅ Experience with real CI/CD automation

### Key Outcomes

1. **Understand Jenkins Fundamentals**
   - Know what Jenkins does and why it matters
   - Understand Scripted vs Declarative Pipelines
   - Grasp the concept of stages and pipeline flow

2. **Master GitHub Integration**
   - Configure Jenkins with GitHub authentication
   - Set up webhooks for automatic builds
   - Understand repository synchronization

3. **Build Production-Ready Pipelines**
   - Write effective Groovy-based Jenkinsfiles
   - Implement proper error handling
   - Archive and manage build artifacts

4. **Debug and Troubleshoot**
   - Read and interpret console output
   - Handle common pipeline failures
   - Configure build notifications

### The Project: Calculator Application

You'll work with the official **Scripted-Pipeline-Lab** repository on GitHub:  
**Repository**: https://github.com/neerajk555/Scripted-Pipeline-Lab

This repository contains:
- **Calculator.java**: A Java class implementing arithmetic operations
- **CalculatorTest.java**: Comprehensive unit tests using JUnit
- **Jenkinsfile**: A production-ready Scripted Pipeline
- **pom.xml**: Maven build configuration for Java 17

### Why Scripted Pipelines?

| Aspect | Scripted Pipeline | Declarative Pipeline |
|--------|-------------------|----------------------|
| **Syntax** | Full Groovy language | Pipeline DSL |
| **Flexibility** | Maximum control | Structured/Opinionated |
| **Complexity** | Steeper learning curve | Beginner-friendly |
| **Best for** | Complex logic | Standard workflows |

**We chose Scripted Pipelines** because they teach underlying concepts and provide maximum power.

---

## Module 1: Understanding the Project

### 1.1: The GitHub Repository

The **neerajk555/Scripted-Pipeline-Lab** repository contains a complete, ready-to-use project:

```
Scripted-Pipeline-Lab/
├── Jenkinsfile                              ← Pipeline definition (Groovy)
├── pom.xml                                  ← Maven build configuration
├── README.md                                ← Project documentation
└── src/
    ├── main/java/com/example/
    │   └── Calculator.java                  ← Main application (4 operations)
    └── test/java/com/example/
        └── CalculatorTest.java              ← Unit tests (5 test methods)
```

### 1.2: The Calculator Application

```java
public class Calculator {
    public int add(int a, int b) { return a + b; }
    public int subtract(int a, int b) { return a - b; }
    public int multiply(int a, int b) { return a * b; }
    public int divide(int a, int b) {
        if (b == 0) throw new IllegalArgumentException("Division by zero");
        return a / b;
    }
}
```

**Why this application?**
- Simple enough to understand quickly
- Complex enough to demonstrate real testing
- Uses standard Java/Maven practices
- Demonstrates error handling

### 1.3: The Pipeline Flow

When you commit code to GitHub, this automation happens:

```
Code Push to GitHub
    ↓
Jenkins Webhook (Automatic Notification)
    ↓
Stage 1: Checkout         → Clone repository
    ↓
Stage 2: Build            → Compile Java code
    ↓
Stage 3: Test             → Run unit tests
    ↓
Stage 4: Package          → Create JAR file
    ↓
Stage 5: Archive          → Save artifacts
    ↓
Stage 6: Success          → Final messages
    ↓
BUILD COMPLETE ✅
```

### 1.4: Technology Stack

| Component | Version | Purpose |
|-----------|---------|---------|
| **Java** | 17 (OpenJDK) | Application language |
| **Maven** | 3.6.3+ | Build automation |
| **JUnit** | 4.13.2 | Unit testing |
| **Jenkins** | 2.387+ | CI/CD automation |
| **Groovy** | Latest | Scripting language |
| **Git** | Latest | Version control |

---

## Module 2: Setting Up Your Environment

### 2.1: Prerequisites Checklist

Ensure you have the following installed:

**Required Software:**
- [ ] **Git** - https://git-scm.com/
- [ ] **OpenJDK 17** - https://adoptium.net/
- [ ] **Maven 3.6.3+** - https://maven.apache.org/
- [ ] **Jenkins** - https://www.jenkins.io/

**Accounts:**
- [ ] **GitHub Account** (free) - https://github.com/signup
- [ ] **Jenkins Access** (local or remote)

### 2.2: Verify Your Installations

Run these commands:

```bash
git --version
# Output: git version 2.x.x or higher

java -version
# Output: openjdk version "17" or higher

mvn --version
# Output: Maven 3.6.3 or higher
```

### 2.3: Quick Installation (if needed)

**Ubuntu/Debian - OpenJDK 17:**
```bash
sudo apt-get update && sudo apt-get install -y openjdk-17-jdk
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
```

**Ubuntu/Debian - Maven 3.6.3:**
```bash
cd /tmp && wget https://archive.apache.org/dist/maven/maven-3/3.6.3/binaries/apache-maven-3.6.3-bin.tar.gz
tar -xzf apache-maven-3.6.3-bin.tar.gz && sudo mv apache-maven-3.6.3 /opt/maven
export M2_HOME=/opt/maven && export PATH=$M2_HOME/bin:$PATH
```

**Jenkins - Docker (Easiest):**
```bash
docker run -d -p 8080:8080 -p 50000:50000 -v jenkins_home:/var/jenkins_home --name jenkins jenkins/jenkins:latest
docker logs jenkins | grep "initialAdminPassword"
```

### 2.4: Jenkins Initial Setup

1. Open `http://localhost:8080` in your browser
2. Get initial admin password (from logs or `/var/lib/jenkins/secrets/initialAdminPassword`)
3. Click "Install suggested plugins" and wait
4. Create admin user (username: `admin`, choose strong password)
5. Keep default Jenkins URL: `http://localhost:8080/`
6. Click "Save and Finish"

**Jenkins is ready!**

---

## Module 3: GitHub Integration

### 3.1: The Repository

The **Scripted-Pipeline-Lab** repository is already complete and ready to use:
- ✅ Full source code
- ✅ Ready-to-use Jenkinsfile
- ✅ Maven configuration
- ✅ Comprehensive tests

You don't modify this repo - you fork it or work with the original.

### 3.2: Fork the Repository (Recommended)

Forking creates your own copy on GitHub:

1. Go to https://github.com/neerajk555/Scripted-Pipeline-Lab
2. Click **"Fork"** button (top-right)
3. GitHub creates your copy at `https://github.com/YOUR_USERNAME/Scripted-Pipeline-Lab`

### 3.3: Clone Locally

```bash
# If you forked it:
git clone https://github.com/YOUR_USERNAME/Scripted-Pipeline-Lab.git
cd Scripted-Pipeline-Lab

# If using original:
git clone https://github.com/neerajk555/Scripted-Pipeline-Lab.git
cd Scripted-Pipeline-Lab
```

### 3.4: Verify the Contents

```bash
ls -la
# Should show: Jenkinsfile, pom.xml, README.md, src/

find src -type f
# Should show: Calculator.java and CalculatorTest.java
```

### 3.5: Test Build Locally

Before Jenkins, verify locally:

```bash
mvn clean package

# Expected output:
# [INFO] BUILD SUCCESS
# [INFO] Total time: 15.234 s
```

**Success indicators:**
- ✅ No compilation errors
- ✅ All 5 unit tests pass
- ✅ JAR file created: `target/scripted-pipeline-lab-1.0.0.jar`

### 3.6: Set Up GitHub Credentials in Jenkins

Jenkins needs to authenticate with GitHub. Choose **ONE** method:

#### Method A: HTTPS with Personal Access Token (Easier)

**Step 1: Create Token**
1. Go to https://github.com/settings/tokens
2. Click **"Generate new token"**
3. Name: `Jenkins-Lab`
4. Expiration: 90 days
5. Select scopes: `repo` and `admin:repo_hook`
6. Click **"Generate token"**
7. **Copy immediately** (you won't see it again)

**Step 2: Add to Jenkins**
1. In Jenkins, click **"Manage Jenkins"** → **"Manage Credentials"**
2. Click **"System"** → **"Global credentials"**
3. Click **"+ Add Credentials"**
4. **Kind**: "Username with password"
5. **Username**: Your GitHub username
6. **Password**: Paste the token
7. **ID**: `github-credentials`
8. Click **"Create"**

#### Method B: SSH Keys (More Secure)

**Step 1: Generate SSH Key**
```bash
ssh-keygen -t ed25519 -C "your.email@github.com"
# Save as: ~/.ssh/github_jenkins
# Passphrase: Optional
```

**Step 2: Add to GitHub**
1. Copy public key: `cat ~/.ssh/github_jenkins.pub`
2. Go to https://github.com/settings/keys
3. Click **"New SSH key"**
4. Title: `Jenkins Server`
5. Paste the public key
6. Click **"Add SSH key"**

**Step 3: Test Connection**
```bash
ssh -T git@github.com
# Output: "Hi USERNAME! You've successfully authenticated..."
```

**Step 4: Add to Jenkins**
1. **Manage Jenkins** → **Manage Credentials** → **System** → **Global credentials**
2. Click **"+ Add Credentials"**
3. **Kind**: "SSH Username with private key"
4. **Username**: `git`
5. **Private Key**: Paste contents of `~/.ssh/github_jenkins`
6. **Passphrase**: If set, enter it
7. **ID**: `github-ssh-key`
8. Click **"Create"**

---

## Module 4: Creating the Pipeline Job

### 4.1: Prerequisites Check

Before proceeding:
- ✅ Jenkins is running
- ✅ You're logged in as admin
- ✅ GitHub credentials are configured

### 4.2: Create New Pipeline Job

1. From Jenkins home, click **"+ New Item"**
2. **Item name**: `Calculator-Pipeline`
3. **Type**: Select **"Pipeline"** (NOT "Freestyle Job")
4. Click **"OK"**

### 4.3: Configure Pipeline Source

In the **"Pipeline"** section:

1. **Definition**: Select **"Pipeline script from SCM"**
   - Tells Jenkins to read the Jenkinsfile from your repository

2. **SCM**: Select **"Git"**
   - Specifies Git as version control

### 4.4: Configure Git Repository

Fill in these fields:

1. **Repository URL**:
   - If forked: `https://github.com/YOUR_USERNAME/Scripted-Pipeline-Lab.git`
   - If original: `https://github.com/neerajk555/Scripted-Pipeline-Lab.git`

2. **Credentials**:
   - Click dropdown, select: `github-credentials` or `github-ssh-key`

3. **Branches to build**: `*/main`

4. **Script Path**: `Jenkinsfile`

### 4.5: Configure Build Triggers

1. Scroll to **"Build Triggers"** section
2. Check ☑ **"GitHub hook trigger for GITScm polling"**

### 4.6: Optional - Build Timeout

1. **Build Environment** section
2. Check ☑ **"Add timestamps to the Console Output"**
3. Set build timeout: 30 minutes

### 4.7: Save the Job

Click **"Save"** at the bottom.

**Your pipeline job is ready!**

### 4.8: Set Up GitHub Webhook

GitHub needs to know where to send notifications:

1. Go to your GitHub repository
2. Click **"Settings"** → **"Webhooks"**
3. Click **"Add webhook"**
4. **Payload URL**: `http://YOUR_JENKINS_URL/github-webhook/`
   - Local: `http://localhost:8080/github-webhook/`
   - Remote: `http://YOUR_IP:8080/github-webhook/`
5. **Content type**: `application/json`
6. **Which events?**: "Just the push event"
7. **Active**: ☑ checked
8. Click **"Add webhook"**

**Test Webhook:**
1. Go back to Webhooks page
2. Click your webhook
3. Check "Recent Deliveries" - should show green checkmarks (✓)

---

## Module 5: Understanding the Jenkinsfile

### 5.1: What is a Jenkinsfile?

A **Jenkinsfile** is a text file defining your CI/CD pipeline in code using **Groovy** language.

**Benefits:**
- 📝 Stored in version control with your code
- 🔄 Reproducible "Infrastructure as Code"
- 👥 Team can review via pull requests
- 🛡️ Changes require approval

### 5.2: The Complete Jenkinsfile

```groovy
// Jenkins Scripted Pipeline for Calculator Application
node {
    def workspace = pwd()
    def buildNumber = env.BUILD_NUMBER
    def jobName = env.JOB_NAME
    
    try {
        // Stage 1: Checkout
        stage('Checkout') {
            echo "========== Stage: Checkout =========="
            echo "Job: ${jobName}"
            echo "Build Number: ${buildNumber}"
            echo "Workspace: ${workspace}"
            
            checkout scm
            
            echo "Repository checked out successfully"
        }
        
        // Stage 2: Build
        stage('Build') {
            echo "========== Stage: Build =========="
            echo "Compiling Java source code using Maven..."
            
            sh 'mvn clean compile'
            
            echo "Build completed successfully"
        }
        
        // Stage 3: Test
        stage('Test') {
            echo "========== Stage: Test =========="
            echo "Running unit tests..."
            
            sh 'mvn test'
            
            junit testResults: 'target/surefire-reports/*.xml', 
                  allowEmptyResults: false
            
            echo "Unit tests passed successfully"
        }
        
        // Stage 4: Package
        stage('Package') {
            echo "========== Stage: Package =========="
            echo "Creating JAR package..."
            
            sh 'mvn package -DskipTests'
            
            echo "JAR package created successfully"
        }
        
        // Stage 5: Archive
        stage('Archive') {
            echo "========== Stage: Archive =========="
            echo "Archiving build artifacts..."
            
            archiveArtifacts artifacts: 'target/*.jar', 
                            fingerprint: true,
                             allowEmptyArchive: false
            
            archiveArtifacts artifacts: 'target/surefire-reports/**', 
                             allowEmptyArchive: true
            
            echo "Artifacts archived successfully"
        }
        
        // Stage 6: Success
        stage('Success') {
            echo "========== Pipeline Execution Complete =========="
            echo "Pipeline Status: SUCCESS ✓"
            echo "Build Number: ${buildNumber}"
            echo "Duration: ${currentBuild.durationString}"
        }
        
    } catch (Exception e) {
        echo "========== Pipeline Execution Failed =========="
        echo "Error: ${e.getMessage()}"
        echo "Build Status: FAILURE ✗"
        
        currentBuild.result = 'FAILURE'
        throw e
        
    } finally {
        echo "========== Cleanup =========="
        echo "Pipeline execution finished"
        echo "Check console output for details"
    }
}
```

### 5.3: Breaking Down Each Component

#### **Node Block**
```groovy
node {
    // All code runs on a Jenkins agent
}
```
- Allocates a Jenkins executor/agent
- Creates workspace directory
- All pipeline code runs within this context

#### **Variables**
```groovy
def workspace = pwd()           // Current directory
def buildNumber = env.BUILD_NUMBER  // Build #1, #2, #3...
def jobName = env.JOB_NAME      // Job name
```

#### **Stage 1: Checkout**
```groovy
stage('Checkout') {
    checkout scm  // Clone repository using configured credentials
}
```
- Clones code from GitHub
- Creates local copy in Jenkins workspace
- Uses credentials from job configuration

#### **Stage 2: Build**
```groovy
stage('Build') {
    sh 'mvn clean compile'
}
```
- `clean`: Remove old builds from target/
- `compile`: Compile Java files to .class files
- Output: target/classes/

#### **Stage 3: Test**
```groovy
stage('Test') {
    sh 'mvn test'
    junit testResults: 'target/surefire-reports/*.xml'
}
```
- Runs unit tests
- Parses test results as XML
- Shows test metrics in Jenkins UI

**Tests Run:**
1. `testAdd()` - Addition tests
2. `testSubtract()` - Subtraction tests
3. `testMultiply()` - Multiplication tests
4. `testDivide()` - Division tests
5. `testDivideByZero()` - Error handling

#### **Stage 4: Package**
```groovy
stage('Package') {
    sh 'mvn package -DskipTests'
}
```
- Creates JAR file from compiled code
- `-DskipTests`: Skip tests (already ran in Stage 3)
- Output: target/scripted-pipeline-lab-1.0.0.jar

#### **Stage 5: Archive**
```groovy
stage('Archive') {
    archiveArtifacts artifacts: 'target/*.jar'
    archiveArtifacts artifacts: 'target/surefire-reports/**'
}
```
- Saves JAR file for download
- Saves test reports
- Available in Jenkins UI under "Build Artifacts"

#### **Error Handling**
```groovy
try {
    // Normal execution
} catch (Exception e) {
    echo "Pipeline failed: ${e.getMessage()}"
    currentBuild.result = 'FAILURE'
    throw e
} finally {
    echo "Cleanup happens here"
}
```
- `try`: Normal pipeline
- `catch`: Handle errors
- `finally`: Always runs, even on error

### 5.4: Maven Commands Explained

| Command | What It Does |
|---------|--------------|
| `mvn clean` | Delete target/ directory (clean slate) |
| `mvn compile` | Compile src/main/java/ → target/classes/ |
| `mvn test` | Compile tests + run them + generate reports |
| `mvn package` | Create JAR file |
| `mvn clean package` | Clean + compile + test + package (full build) |

### 5.5: Key Groovy Concepts

**String Interpolation:**
```groovy
echo "Job: ${jobName}"       // Variable interpolation
echo 'Job: ${jobName}'       // Single quotes - NO interpolation!
```

**Variables:**
```groovy
def workspace = pwd()        // Function call
def buildNumber = env.BUILD_NUMBER  // Environment variable
```

**Try-Catch:**
```groovy
try {
    sh 'mvn test'
} catch (Exception e) {
    echo "Tests failed: ${e.getMessage()}"
}
```

---

## Module 6: Running Your First Build

### 6.1: Trigger Your First Build

1. Go to your Jenkins job: `Calculator-Pipeline`
2. Click **"Build Now"** button on the left
3. In "Build History", you'll see a new build starting

### 6.2: Monitor the Build

1. Click on build number (e.g., `#1`) to see details
2. Click **"Console Output"** to watch execution in real-time

**Console Output Example:**
```
Started by user admin
[Pipeline] Start of Pipeline
[Pipeline] node
Running on Jenkins in /var/lib/jenkins/workspace/Calculator-Pipeline

[Pipeline] stage
[Pipeline] { (Checkout)
[Pipeline] echo
========== Stage: Checkout ==========
[Pipeline] checkout
 > git init ...
 > git fetch origin +refs/heads/main:refs/remotes/origin/main
Repository checked out successfully

[Pipeline] stage
[Pipeline] { (Build)
[Pipeline] echo
========== Stage: Build ==========
[Pipeline] sh
 > mvn clean compile
[INFO] Scanning for projects...
[INFO] Building scripted-pipeline-lab 1.0.0
[INFO] BUILD SUCCESS

[Pipeline] stage
[Pipeline] { (Test)
[Pipeline] echo
========== Stage: Test ==========
[Pipeline] sh
 > mvn test
[INFO] Tests run: 5, Failures: 0, Errors: 0
[Pipeline] junit
Recording test results

[Pipeline] stage
[Pipeline] { (Package)
[Pipeline] sh
 > mvn package -DskipTests
[INFO] BUILD SUCCESS

[Pipeline] stage
[Pipeline] { (Archive)
[Pipeline] archiveArtifacts
Archiving artifacts

[Pipeline] stage
[Pipeline] { (Success)
========== Pipeline Execution Complete ==========
Pipeline Status: SUCCESS ✓

Finished: SUCCESS ✅
```

### 6.3: Understanding Console Output

**Key Sections to Look For:**

1. **Checkout Stage**
   - `git fetch origin...` - Code downloaded from GitHub
   - Successfully fetched = Repository access OK

2. **Build Stage**
   - `mvn clean compile` - Compiling Java code
   - `BUILD SUCCESS` - Code compiles without errors

3. **Test Stage**
   - `mvn test` - Running unit tests
   - `Tests run: 5, Failures: 0` - All tests passed
   - `[Pipeline] junit` - Test results recorded

4. **Package Stage**
   - `mvn package` - Creating JAR file
   - `BUILD SUCCESS` - JAR created successfully

5. **Archive Stage**
   - `archiveArtifacts` - Saving files for download
   - "Archiving artifacts" message = Success

6. **Final Status**
   - `Finished: SUCCESS ✅` - Overall build succeeded

### 6.4: View Test Results

After a successful build:

1. Click on build number (#1)
2. Look for **"Test Result"** section (if tests ran)
3. Click to see detailed test information:
   - Total tests run
   - Pass/fail counts
   - Individual test results

### 6.5: Download Build Artifacts

Your JAR file is available for download:

1. Click on build number
2. Scroll to **"Build Artifacts"** section
3. Click the JAR file to download
4. Run it locally (optional):
   ```bash
   java -jar scripted-pipeline-lab-1.0.0.jar
   ```

### 6.6: Trigger Automatic Build via GitHub Push

Now test the webhook:

1. Clone your fork locally (if not already)
2. Make a small change:
   ```bash
   echo "# Updated" >> README.md
   git add README.md
   git commit -m "Update README"
   git push origin main
   ```
3. Watch Jenkins automatically start a build!
4. Check the GitHub webhook delivery logs to verify it worked

**Success**: Push code → Webhook notifies Jenkins → Pipeline runs automatically ✅

---

## Module 7: Advanced Concepts & Enhancements

### 7.1: Adding Post-Build Actions

Extend your Jenkinsfile with post-build steps:

```groovy
post {
    always {
        echo "Cleanup tasks..."
        // Always runs
    }
    success {
        echo "Build succeeded!"
        // Runs only on success
    }
    failure {
        echo "Build failed!"
        // Runs only on failure
    }
}
```

### 7.2: Adding Email Notifications

```groovy
post {
    failure {
        emailext(
            subject: "Build Failed: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
            body: "Check console output at ${env.BUILD_URL} to view results",
            to: "your-email@example.com"
        )
    }
}
```

### 7.3: Adding Code Coverage

Add to Jenkinsfile:

```groovy
stage('Code Coverage') {
    sh 'mvn jacoco:report'
    publishCoverage adapters: [coberturaAdapter('**/coverage.xml')]
}
```

### 7.4: Extending the Calculator Application

1. Add new method to Calculator.java:
   ```java
   public int modulo(int a, int b) {
       if (b == 0) throw new IllegalArgumentException("Modulo by zero");
       return a % b;
   }
   ```

2. Add test in CalculatorTest.java:
   ```java
   @Test
   public void testModulo() {
       assertEquals(1, calculator.modulo(10, 3));
       assertEquals(0, calculator.modulo(10, 5));
   }
   ```

3. Push to GitHub - pipeline automatically builds!

### 7.5: Adding a Stage for Code Quality

```groovy
stage('Code Quality') {
    echo "Running Checkstyle..."
    sh 'mvn checkstyle:check'
}
```

### 7.6: Multi-Branch Pipeline

To build multiple branches automatically:

1. Create new job type: **Multibranch Pipeline**
2. Configure Git project URL
3. Jenkins discovers branches automatically
4. Each branch gets its own pipeline

---

## Module 8: Troubleshooting Guide

### Issue: "Repository not found"

**Error**: `fatal: repository 'https://github.com/.../repo.git' not found`

**Solutions:**
1. Verify repository URL is correct
2. Test locally: `git clone https://github.com/YOUR_USERNAME/Scripted-Pipeline-Lab.git`
3. Check GitHub username in URL
4. Verify repository exists on GitHub

### Issue: "Permission denied (publickey)"

**Error**: `Permission denied (publickey). fatal: Could not read from remote repository.`

**Solutions:**
1. **If using SSH**: Verify SSH key is added to GitHub Settings
2. **If using HTTPS**: Verify token hasn't expired
3. **Wrong credentials**: Check Jenkins job has correct credentials selected
4. **Solution**: Switch to HTTPS if SSH fails

### Issue: "Java/Maven not found"

**Error**: `java: command not found` or `mvn: command not found`

**Solutions:**
```bash
# Verify installations
java -version
mvn --version

# If not installed, install them:
sudo apt-get install -y openjdk-17-jdk
# See Module 2 for Maven installation
```

### Issue: "Tests fail in Jenkins but pass locally"

**Causes:**
- Different Java versions
- Missing environment variables
- Different Maven settings

**Solution:**
```bash
# Check versions locally
java -version && mvn --version

# Run exact same commands as pipeline
mvn clean compile && mvn test && mvn package
```

### Issue: "BUILD FAILURE - Tests failed"

**Steps to debug:**
1. Click build number
2. Click **"Console Output"**
3. Look for test failure details
4. See which test failed and why
5. Fix the test or code
6. Push to GitHub - pipeline rebuilds

### Issue: "Webhook not triggering builds"

**Check GitHub:**
1. Repository Settings → Webhooks
2. Click your webhook
3. Check "Recent Deliveries"
4. Green checkmark (✓) = Success
5. Red X (✗) = Check error details

**Common causes:**
- Wrong Jenkins URL in webhook
- Jenkins URL not accessible from GitHub (if local, use ngrok)
- Build triggers not enabled in Jenkins job

**Solution:**
```bash
# If Jenkins is local, use ngrok to expose it:
ngrok http 8080
# Use ngrok URL in GitHub webhook
```

### Issue: "Build takes too long or hangs"

**Solutions:**
1. Set build timeout in job configuration (30 minutes)
2. Check for hanging tests
3. Check console output for where it's stuck
4. Cancel build if needed: Click build → Click "Stop"

### Common Errors Quick Reference

| Error | Cause | Solution |
|-------|-------|----------|
| Repository not found | Wrong URL or doesn't exist | Verify URL, test `git clone` |
| Permission denied | Wrong credentials or key | Check GitHub creds in Jenkins |
| Java not found | Not installed | Install OpenJDK 17 |
| Maven not found | Not installed | Install Maven 3.6.3 |
| Tests failed | Code error or wrong assertion | Fix code, run `mvn test` locally |
| Webhook not firing | Misconfigured or Jenkins unreachable | Check GitHub settings, verify URL |

---

## Best Practices & Next Steps

### Git Workflow Best Practices

**Before pushing:**
```bash
git pull origin main           # Get latest
git add .                      # Stage changes
git commit -m "Clear message"  # Descriptive message
git push origin main           # Push to GitHub
```

**Meaningful commit messages:**
```
❌ Bad:     "update"
✅ Good:    "Add modulo operation to Calculator

- Implements modulo operator
- Includes zero division error handling
- Adds comprehensive unit tests"
```

**Never commit:**
- Passwords
- API keys
- Tokens
- SSH keys
- `target/` directory
- `.idea/` directory

### Pipeline Best Practices

```groovy
// Bad ❌
stage('1') { ... }

// Good ✅
stage('Checkout Repository') { ... }
stage('Compile Source Code') { ... }
stage('Run Unit Tests') { ... }
```

**Always use error handling:**
```groovy
try {
    sh 'mvn clean compile'
} catch (Exception e) {
    echo "Build failed: ${e.getMessage()}"
    throw e
}
```

**Use meaningful output:**
```groovy
echo "========== Starting Stage =========="
echo "Repository: ${GIT_URL}"
echo "Branch: ${GIT_BRANCH}"
// ... stage code ...
echo "Stage completed successfully"
```

### Testing Best Practices

```bash
# Always run tests locally before pushing
mvn clean test

# Write descriptive test names
// ❌ Bad: public void test1() { }
// ✅ Good: public void testDivideByZeroThrowsException() { }

# Test edge cases
- Zero values
- Negative values
- Boundary values
- Error conditions
```

### Jenkins Job Best Practices

| Practice | Implementation |
|----------|-----------------|
| **Job naming** | `Calculator-Pipeline` (descriptive) |
| **Job description** | Add meaningful description in config |
| **Build timeout** | Set to 30 minutes to prevent hangs |
| **Artifact retention** | Keep last 30 builds or 30 days |
| **Timestamps** | Enable in Build Environment |
| **Test archiving** | `archiveArtifacts 'target/surefire-reports/**'` |

### Security Best Practices

**Credentials:**
- Never hardcode passwords in Jenkinsfile
- Use Jenkins credentials for secrets
- Rotate tokens every 90 days
- Use SSH keys for enhanced security

```groovy
// ❌ Wrong
sh 'curl -u admin:password123 ...'

// ✅ Right
withCredentials([usernamePassword(credentialsId: 'my-creds', usernameVariable: 'USER', passwordVariable: 'PASS')]) {
    sh 'curl -u $USER:$PASS ...'
}
```

### Next Steps After This Lab

1. **Experiment with the Pipeline**
   - Add new stages
   - Try different Maven commands
   - Modify error handling

2. **Extend the Application**
   - Add new Calculator methods
   - Write more comprehensive tests
   - Improve code coverage

3. **Learn Declarative Pipelines**
   - Simpler syntax for standard workflows
   - More structured approach
   - Good for teams

4. **Integrate Code Quality Tools**
   - SonarQube for code analysis
   - JaCoCo for code coverage
   - Checkstyle for style enforcement

5. **Set Up Deployment**
   - Add deployment stage
   - Deploy to different environments
   - Use blue-green deployments

6. **Configure Notifications**
   - Email on build failure
   - Slack notifications
   - Teams/Discord integration

### Practice Exercises

**Exercise 1: Extend Calculator**
- Add `sqrt()` method to Calculator
- Write unit tests
- Push to GitHub
- Watch pipeline build automatically

**Exercise 2: Add Code Quality Stage**
```groovy
stage('Code Quality') {
    sh 'mvn checkstyle:check'
}
```

**Exercise 3: Add Email Notifications**
- Configure email in Jenkins
- Send notifications on failure
- Send notifications on success

**Exercise 4: Create Feature Branch Pipeline**
- Create `develop` branch
- Set up separate pipeline for it
- Learn multi-branch pipelines

**Exercise 5: Performance Optimization**
- Parallel stages for faster builds
- Caching of Maven dependencies
- Build profile optimization

---

## Quick Reference

### Essential Git Commands
```bash
git clone <URL>                 # Clone repository
git status                      # Check status
git add .                       # Stage all changes
git commit -m "message"         # Commit changes
git push origin main            # Push to GitHub
git pull origin main            # Get latest
git checkout -b feature/name    # Create new branch
```

### Essential Maven Commands
```bash
mvn clean                       # Remove old builds
mvn compile                     # Compile source code
mvn test                        # Run unit tests
mvn package                     # Create JAR file
mvn clean package               # Full build
mvn package -DskipTests         # Package without tests
```

### Jenkins Navigation
- **Home**: http://localhost:8080/
- **Manage Jenkins**: Top menu → "Manage Jenkins"
- **Manage Plugins**: Manage Jenkins → Manage Plugins
- **Manage Credentials**: Manage Jenkins → Manage Credentials
- **Create Job**: Home page → "+ New Item"
- **Job Configuration**: Job page → "Configure"
- **Build Console**: Build page → "Console Output"
- **Test Results**: Build page → "Test Result"
- **Build Artifacts**: Build page → "Artifacts"

### Common Paths
- **Jenkins Home**: `/var/lib/jenkins` (Linux) | `C:\Program Files\Jenkins` (Windows)
- **Workspace**: `/var/lib/jenkins/workspace/JOB_NAME`
- **Maven Settings**: `~/.m2/settings.xml`
- **Build Output**: `target/` in your project directory

---

## Resources

### Official Documentation
- **Jenkins**: https://www.jenkins.io/doc/
- **Jenkins Pipeline**: https://www.jenkins.io/doc/book/pipeline/
- **Groovy**: https://groovy-lang.org/documentation.html
- **Maven**: https://maven.apache.org/guides/
- **Git**: https://git-scm.com/doc
- **GitHub**: https://docs.github.com/

### Tools
- **ngrok** (expose local Jenkins): https://ngrok.com/
- **VS Code** (editor): https://code.visualstudio.com/
- **GitHub Desktop** (easier Git): https://desktop.github.com/

### Related Topics
- **Blue Ocean** - Modern Jenkins UI
- **Jenkins Shared Libraries** - Reusable pipeline code
- **Docker** - Containerized Jenkins
- **Kubernetes** - Scalable Jenkins agents

---

## Summary & Congratulations! 🎉

You've completed the **Jenkins Scripted Pipeline Lab**!

**You now understand:**
- ✅ What Jenkins does and why it's important
- ✅ How to integrate Jenkins with GitHub
- ✅ How to write Groovy-based Scripted Pipelines
- ✅ The complete pipeline execution flow
- ✅ How to build, test, and package Java applications
- ✅ How to troubleshoot common issues
- ✅ Best practices for CI/CD automation

**You've built:**
- ✅ A working Jenkins pipeline
- ✅ Automatic builds on GitHub push
- ✅ Complete test execution
- ✅ Artifact management
- ✅ Error handling and notifications

### What's Next?

1. **Experiment**: Try adding stages and features
2. **Practice**: Build with your own projects
3. **Learn**: Explore Declarative Pipelines
4. **Integrate**: Add code quality and deployment
5. **Share**: Help others learn Jenkins!

---

**Thank you for completing this comprehensive Jenkins learning journey!**

*Last Updated: December 3, 2025*  
*Repository: https://github.com/neerajk555/Scripted-Pipeline-Lab*
