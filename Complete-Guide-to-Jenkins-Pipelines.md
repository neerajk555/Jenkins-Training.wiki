## Table of Contents
1. [What is a Pipeline in Jenkins?](#what-is-a-pipeline-in-jenkins)
2. [Why Use Pipelines?](#why-use-pipelines)
3. [Types of Pipelines](#types-of-pipelines)
4. [Declarative vs Scripted Pipelines](#declarative-vs-scripted-pipelines)
5. [Pipeline Scripting Language](#pipeline-scripting-language)
6. [Pipeline Stages](#pipeline-stages)
7. [Building a Pipeline - Step by Step](#building-a-pipeline---step-by-step)
8. [Complete Workflow](#complete-workflow)
9. [Key Concepts](#key-concepts)

---

## What is a Pipeline in Jenkins?

A **Jenkins Pipeline** is an automated workflow that defines the complete software delivery process from source code to deployment. It's essentially a recipe or script that tells Jenkins exactly what steps to perform and in what order to build, test, and deploy your application.

### Simple Analogy

Imagine you're making a sandwich:
- **Without Pipeline**: You manually go to the fridge, get bread, butter it, add fillings, cut it—each step manually
- **With Pipeline**: You write instructions once ("get bread → butter → add fillings → cut"), save the recipe, and follow it every time you need a sandwich

Similarly, Jenkins Pipelines automate the entire build process, so you don't have to click buttons in the Jenkins UI for each step.

### Key Characteristics

- **Automated**: No manual intervention needed
- **Repeatable**: Executes the same way every single time
- **Version Controlled**: Stored in Git alongside your code
- **Observable**: You can see exactly what happened at each step
- **Resilient**: Can handle failures and recover gracefully

---

## Why Use Pipelines?

### 1. **Consistency**
Same process runs every time, eliminating human error and variations in build steps.

### 2. **Speed**
Automated processes are much faster than manual builds and deployments.

### 3. **Traceability**
Every build is tracked with logs showing exactly what happened, when, and why it failed (if it did).

### 4. **Scalability**
As your team grows and your project becomes complex, pipelines handle increasing complexity without proportional manual effort.

### 5. **Continuous Delivery**
Pipelines enable automatic testing and deployment, reducing the time between code changes and production releases.

### 6. **Code-as-Configuration**
Your pipeline is stored in a `Jenkinsfile` in your repository, making it version-controlled and reviewable like your application code.

### 7. **Reduced Manual Work**
No need to manually trigger builds, run tests, or deploy—the pipeline does it automatically.

---

## Types of Pipelines

Jenkins supports two main types of pipelines:

### **Type 1: Declarative Pipeline**

**What it is**: A structured, simplified approach using predefined keywords and sections. You declare what you want, not how to do it.

**Best for**: 
- Beginners learning Jenkins
- Straightforward workflows
- Projects with linear build processes
- When simplicity is more important than flexibility

**Characteristics**:
- Easy to read and understand
- Limited programming capabilities
- Follows a strict structure
- Better error messages
- Validated syntax

**Basic Structure**:
```
pipeline {
    agent (where to run)
    stages (what to do)
    post (cleanup/notifications)
}
```

---

### **Type 2: Scripted Pipeline**

**What it is**: A flexible, code-heavy approach using the Groovy programming language. You have full control over the workflow.

**Best for**:
- Complex workflows with conditional logic
- Advanced developers comfortable with programming
- Projects needing loops, variables, and functions
- When flexibility is critical

**Characteristics**:
- Full programming language capabilities
- Highly flexible and powerful
- Steeper learning curve
- Requires knowledge of Groovy
- More error messages can be cryptic

**Basic Structure**:
```
node {
    stage('Name') {
        (step 1)
        (step 2)
    }
}
```

---

## Declarative vs Scripted Pipelines

### Comparison Table

| Feature | Declarative | Scripted |
|---------|-------------|----------|
| **Learning Curve** | Gentle, beginner-friendly | Steep, requires programming knowledge |
| **Syntax** | Structured sections (YAML-like) | Full Groovy language |
| **Flexibility** | Limited to predefined keywords | Unlimited programming logic |
| **Readability** | Very clear and consistent | Can be complex to follow |
| **Error Handling** | Built-in error messages | Requires try/catch blocks |
| **Best For** | Simple to moderate workflows | Complex, dynamic workflows |
| **Code Reusability** | Good through shared libraries | Excellent with custom functions |
| **Performance** | Slightly slower | Slightly faster |
| **Maintenance** | Easy for teams | Harder for non-programmers |

### Quick Decision Guide

**Choose Declarative if**:
- You're new to Jenkins
- Your workflow is linear (stage A → stage B → stage C)
- You need clarity and ease of maintenance
- Your team prefers simplicity

**Choose Scripted if**:
- You need conditional logic (if/else)
- You need loops (for, while)
- You need custom functions and complex logic
- Your workflow is non-linear and dynamic

---

## Pipeline Scripting Language

Both Declarative and Scripted pipelines use **Groovy**, a Java-based scripting language. However, you use different subsets of it:

### Groovy in Declarative Pipelines

Declarative pipelines use **simplified Groovy** with predefined keywords:

```
Keywords: pipeline, agent, stages, stage, steps, post, environment, options, etc.
```

### Groovy in Scripted Pipelines

Scripted pipelines use **full Groovy language features**:

```groovy
// Variables
def myVariable = "value"
def buildNumber = env.BUILD_NUMBER

// String Interpolation
echo "Build #${buildNumber}"

// Conditionals
if (condition) {
    // do something
}

// Loops
for (i = 0; i < 5; i++) {
    echo "Iteration ${i}"
}

// Functions
def sayHello(name) {
    echo "Hello, ${name}!"
}

// Try/Catch
try {
    sh 'some command'
} catch (Exception e) {
    echo "Error occurred: ${e}"
}
```

### Common Groovy Operations in Pipelines

| Operation | Example | Purpose |
|-----------|---------|---------|
| **Define Variable** | `def name = "value"` | Store values |
| **Print Output** | `echo "Hello"` | Display messages in logs |
| **Run Shell Commands** | `sh 'command'` | Execute system commands |
| **String Interpolation** | `echo "Value is ${var}"` | Insert variables into strings |
| **Conditionals** | `if (x > 5) { ... }` | Execute code based on conditions |
| **Loops** | `for (i in 1..10) { ... }` | Repeat code multiple times |
| **Access Environment** | `env.BUILD_NUMBER` | Get Jenkins/system variables |

---

## Pipeline Stages

A **stage** is a named section of your pipeline that groups related steps together. Stages help organize your pipeline logically.

### Common Pipeline Stages

#### **Stage 1: Checkout (Source Control)**
- **Purpose**: Retrieve source code from version control (GitHub, GitLab, etc.)
- **What happens**: Jenkins clones/pulls your latest code
- **Commands**: `git clone`, `svn checkout`, etc.
- **Why it matters**: You need the latest code to build

#### **Stage 2: Build (Compilation)**
- **Purpose**: Compile/prepare your source code
- **What happens**: Translate code to executable form
- **Tools**: Maven, Gradle, npm, gcc, javac
- **Example**: `mvn clean compile` for Java projects
- **Why it matters**: Catch syntax errors early

#### **Stage 3: Test (Quality Assurance)**
- **Purpose**: Run automated tests to verify code quality
- **What happens**: Unit tests, integration tests, code coverage
- **Tools**: JUnit, pytest, Jest, RSpec
- **Example**: `mvn test` for Java projects
- **Why it matters**: Catch bugs before production

#### **Stage 4: Package (Artifact Creation)**
- **Purpose**: Create deployable artifacts
- **What happens**: Create JAR, WAR, Docker image, executable
- **Tools**: Maven, npm, Docker, gradle
- **Example**: `mvn package` creates a JAR file
- **Why it matters**: Package code for deployment

#### **Stage 5: Analysis (Code Quality)**
- **Purpose**: Analyze code for quality, security, bugs
- **What happens**: Run linters, security scanners, coverage reports
- **Tools**: SonarQube, Checkstyle, OWASP, PMD
- **Why it matters**: Maintain code standards

#### **Stage 6: Deploy (Delivery)**
- **Purpose**: Deploy to test/staging/production environments
- **What happens**: Upload artifacts, restart services
- **Tools**: Docker, Kubernetes, SSH, Ansible
- **Why it matters**: Get code to users

#### **Stage 7: Notify (Communication)**
- **Purpose**: Send build status notifications
- **What happens**: Email, Slack messages, webhooks
- **Why it matters**: Team knows build status immediately

### Stage Execution Flow

```
┌─────────────────┐
│  Stage 1: Code  │
│  Checkout       │  ✓ SUCCESS
└────────┬────────┘
         ↓
┌─────────────────┐
│  Stage 2: Build │
│  Compilation    │  ✓ SUCCESS
└────────┬────────┘
         ↓
┌─────────────────┐
│  Stage 3: Test  │
│  Unit Tests     │  ❌ FAILED → STOP PIPELINE
└────────┬────────┘
         ↓
    (Pipeline stops)
    (No deployment)
    (Logs sent to developer)
```

### Post-Pipeline Actions

After all stages complete (successfully or not), you can run post-actions:

- **always**: Run regardless of pipeline result
- **success**: Run only if pipeline succeeded
- **failure**: Run only if pipeline failed
- **unstable**: Run if tests failed but build succeeded
- **cleanup**: Run cleanup operations

---

## Building a Pipeline - Step by Step

### Phase 1: Prepare Your Project

Before writing a pipeline, your project needs:

#### 1. **Source Code**
Your application code (Java, Python, Node.js, Go, etc.)

```
MyProject/
├── src/
│   └── main/
│       └── app.java
├── tests/
│   └── test_app.java
└── pom.xml (or package.json, build.gradle, etc.)
```

#### 2. **Build Configuration File**
Tells build tools how to compile your project:
- Maven: `pom.xml`
- NPM: `package.json`
- Gradle: `build.gradle`
- Python: `setup.py` or `requirements.txt`

#### 3. **Test Files**
Automated tests that verify your code works:
- Unit tests (test individual functions)
- Integration tests (test modules working together)
- Each test is in a dedicated test file

#### 4. **Version Control**
Your project is in Git/GitHub so Jenkins can pull it:
```bash
git init
git add .
git commit -m "Initial commit"
git push origin main
```

---

### Phase 2: Create the Jenkinsfile

A `Jenkinsfile` is a text file (no extension) in your project root that defines the pipeline.

#### **For Beginners: Declarative Pipeline Example**

```groovy
pipeline {
    // Where to run this pipeline
    agent any
    
    // Optional: Set environment variables
    environment {
        BUILD_TIMEOUT = '30'
        JAVA_HOME = '/usr/lib/jvm/java-17'
    }
    
    // Define build stages
    stages {
        stage('Checkout Code') {
            steps {
                echo 'Retrieving code from Git repository...'
                checkout scm
            }
        }
        
        stage('Build Project') {
            steps {
                echo 'Compiling and building the project...'
                sh 'mvn clean compile'
            }
        }
        
        stage('Run Tests') {
            steps {
                echo 'Executing unit tests...'
                sh 'mvn test'
            }
        }
        
        stage('Package Application') {
            steps {
                echo 'Creating JAR file...'
                sh 'mvn package'
            }
        }
    }
    
    // Actions after pipeline completes
    post {
        always {
            echo 'Pipeline execution finished'
        }
        success {
            echo '✓ Build succeeded! Application is ready.'
        }
        failure {
            echo '✗ Build failed! Check the logs above.'
        }
    }
}
```

#### **Breaking Down the Components**

| Component | Purpose | Example |
|-----------|---------|---------|
| `pipeline { }` | Wrapper for entire pipeline | Required for declarative |
| `agent any` | Run on any available Jenkins agent | Could specify specific agents |
| `environment { }` | Global variables available everywhere | `BUILD_TIMEOUT = '30'` |
| `stages { }` | Container for all stages | Required |
| `stage('Name') { }` | Single named stage | `stage('Build')` |
| `steps { }` | Steps within a stage | Contains commands |
| `echo` | Print message to logs | `echo 'Starting build'` |
| `sh` | Execute shell command | `sh 'mvn clean test'` |
| `post { }` | Actions after pipeline | Notifications, cleanup |

---

### Phase 3: Basic Pipeline Steps Explained

#### **Step 1: Checkout (Getting Code)**
```groovy
stage('Checkout') {
    steps {
        checkout scm
    }
}
```
- **What it does**: Clones your Git repository to Jenkins workspace
- **Required**: Yes, always need code first
- **Why**: Can't build code you don't have

#### **Step 2: Build (Compiling)**
```groovy
stage('Build') {
    steps {
        sh 'mvn clean compile'
    }
}
```
- **What it does**: Compiles Java source code to bytecode
- **Command breakdown**:
  - `clean`: Remove previous builds
  - `compile`: Translate Java to bytecode
- **If it fails**: Stop pipeline, don't continue
- **Why**: Catches syntax errors early

#### **Step 3: Test (Verification)**
```groovy
stage('Test') {
    steps {
        sh 'mvn test'
    }
}
```
- **What it does**: Runs all unit tests
- **Commands executed**:
  - Finds all test files
  - Runs test methods
  - Generates test reports
- **If tests fail**: Pipeline fails, deployment blocked
- **Why**: Ensure code works correctly

#### **Step 4: Package (Create Artifact)**
```groovy
stage('Package') {
    steps {
        sh 'mvn package'
    }
}
```
- **What it does**: Creates deployable JAR/WAR file
- **Creates**: `target/app.jar` (or similar)
- **Contains**: Compiled code + dependencies
- **Why**: Ready to deploy to servers

#### **Step 5: Archive Artifacts**
```groovy
stage('Archive') {
    steps {
        archiveArtifacts artifacts: 'target/*.jar'
    }
}
```
- **What it does**: Saves the JAR file for download
- **Where**: Jenkins stores it in build history
- **Why**: Can download and deploy manually if needed

---

### Phase 4: Upload to Version Control

Store your Jenkinsfile in Git:

```bash
# 1. From your project directory
git add Jenkinsfile
git commit -m "Add Jenkins pipeline"
git push origin main
```

**Why?**
- Version control your pipeline changes
- Review pipeline changes in pull requests
- Rollback to previous pipeline versions if needed
- Team can see pipeline history

---

### Phase 5: Configure Jenkins Job

#### **Step 1: Access Jenkins Dashboard**
- Open browser: `http://localhost:8080`
- Login with your credentials

#### **Step 2: Create New Job**
1. Click "+ New Item" (top-left)
2. Enter job name: "MyApp-Pipeline"
3. Select "Pipeline" as job type
4. Click "OK"

#### **Step 3: Configure Pipeline Source**

In the job configuration page:

1. **Definition**: Select "Pipeline script from SCM"
2. **SCM**: Choose "Git"
3. **Repository URL**: Paste your GitHub repo URL
   - Example: `https://github.com/username/myproject.git`
4. **Credentials**: 
   - Click "Add" → Choose credential type
   - Select HTTPS token or SSH key
5. **Branch**: Specify `*/main` or `*/develop`
6. **Script Path**: Enter `Jenkinsfile` (in repository root)

#### **Step 4: Build Triggers (Optional)**

Choose how to trigger builds:

**Option A: Manual Trigger**
- Click "Build Now" manually each time
- Best for testing

**Option B: GitHub Webhook**
- Enable "GitHub hook trigger for GITScm polling"
- Every push to GitHub automatically triggers build
- Best for production

**Option C: Scheduled**
- `H H * * *` - Builds daily
- `H/15 * * * *` - Builds every 15 minutes
- Like a cron job

#### **Step 5: Save Configuration**
- Click "Save"
- Job is ready to run

---

### Phase 6: Execute Pipeline

#### **Manual Build**
1. Go to job page
2. Click "Build Now"
3. See build appear in "Build History"
4. Click on build number to see logs
5. Watch stages execute in real-time

#### **What You See**
```
Build #123

Stage View:
  ✓ Checkout       (5 seconds)
  ✓ Build          (15 seconds)
  ✓ Test           (20 seconds)  
  ✓ Package        (10 seconds)
  ✓ Success!       (2 seconds)

Total Time: 52 seconds
Status: SUCCESS ✓
```

#### **Viewing Logs**
- Click "Console Output" to see full build logs
- Search for errors if build fails
- Share logs with team for debugging

---

## Complete Workflow

### High-Level Overview

```
1. Developer writes code
   ↓
2. Commits and pushes to GitHub
   ↓
3. GitHub sends webhook to Jenkins
   ↓
4. Jenkins receives trigger
   ↓
5. Jenkins creates new build workspace
   ↓
6. Runs Jenkinsfile stages:
   - Checkout code
   - Build project
   - Run tests
   - Package application
   ↓
7. If any stage fails → STOP and ALERT
   ↓
8. If all stages succeed → BUILD SUCCESS
   ↓
9. Archive artifacts (JAR, Docker image, etc.)
   ↓
10. Send notifications (Email, Slack)
   ↓
11. Ready for deployment
```

### Detailed Example: Java Application

```
Step 1: Developer commits code
   └─ Changes to src/Calculator.java
   └─ Pushes to github.com/user/calculator

Step 2: GitHub webhook fires
   └─ Sends POST request to Jenkins
   └─ Jenkins URL: http://jenkins.example.com/github-webhook/

Step 3: Jenkins receives trigger
   └─ Creates new build: Build #42
   └─ Starts pipeline execution

Step 4: Checkout Stage (5 sec)
   └─ Command: git clone https://github.com/user/calculator.git
   └─ Downloads: All source code, pom.xml, tests

Step 5: Build Stage (15 sec)
   └─ Command: mvn clean compile
   └─ Compiles: src/Calculator.java → Calculator.class
   └─ If error: STOP PIPELINE (Report error to developer)

Step 6: Test Stage (20 sec)
   └─ Command: mvn test
   └─ Runs: CalculatorTest.java
   └─ Tests: addition, subtraction, multiplication, division
   └─ If any test fails: STOP PIPELINE (Tests failed!)

Step 7: Package Stage (10 sec)
   └─ Command: mvn package
   └─ Creates: target/calculator-1.0.jar
   └─ Contains: Compiled code + dependencies

Step 8: Post-Pipeline (3 sec)
   └─ Archive: calculator-1.0.jar (available for download)
   └─ Notify: Send success email to team
   └─ Update: Build status on GitHub (green checkmark)

Step 9: Result
   └─ Status: SUCCESS ✓
   └─ Artifact: calculator-1.0.jar ready
   └─ Time: 53 seconds total
   └─ Notification: Team receives success message
```

---

## Key Concepts

### **1. Agent**
The machine/server where pipeline runs
- `agent any` - Run on any available agent
- `agent { label 'linux' }` - Run on agent labeled 'linux'
- Agents can be master or worker nodes

### **2. Stage**
Named section grouping related steps
- Appears in stage view UI
- Can be skipped conditionally
- Help organize pipeline logically

### **3. Step**
Individual command or action
- Examples: `sh`, `echo`, `checkout`, `sh`
- Execute sequentially within stage
- Fail fast (next step only if previous succeeds)

### **4. Environment Variables**
Values available throughout pipeline
- Built-in: `${BUILD_NUMBER}`, `${JOB_NAME}`, `${WORKSPACE}`
- Custom: Defined in `environment` block
- Accessed: `${MY_VAR}` or `env.MY_VAR`

### **5. Artifacts**
Files generated during build
- Created: During package stage (JAR, WAR, etc.)
- Archived: Saved by Jenkins for download
- Deployed: Uploaded to servers
- Kept: For build history

### **6. Build Triggers**
What causes pipeline to run
- **Manual**: Click "Build Now"
- **Webhook**: GitHub push triggers automatically
- **Scheduled**: Run on timer (cron)
- **Upstream**: Other job completion triggers

### **7. Credentials**
Secrets for authentication
- SSH keys for GitHub
- API tokens for accessing services
- Database passwords
- Stored securely in Jenkins

### **8. Success/Failure**
Pipeline outcomes
- **Success**: All stages completed without errors
- **Failure**: Any stage encountered error
- **Unstable**: Tests failed but build succeeded
- **Aborted**: Manually stopped by user

### **9. Pipeline Workspace**
Temporary directory for each build
- Location: `/var/lib/jenkins/workspace/JobName/`
- Contains: Cloned code, compiled artifacts
- Cleaned: Before each build (with clean)
- Isolated: Each build has its own workspace

### **10. SCM (Source Control Management)**
Version control system integration
- Git: Most common (GitHub, GitLab)
- Supports: SSH, HTTPS authentication
- Polling: Jenkins can check for changes
- Webhook: GitHub notifies Jenkins of changes

---

## Quick Reference: Common Pipeline Commands

| Task | Command | Purpose |
|------|---------|---------|
| **Print message** | `echo 'Hello World'` | Logging/debugging |
| **Run shell** | `sh 'command'` | Execute system commands |
| **Checkout code** | `checkout scm` | Get code from Git |
| **Maven build** | `sh 'mvn clean package'` | Build Java projects |
| **NPM build** | `sh 'npm install && npm run build'` | Build Node.js projects |
| **Run tests** | `sh 'mvn test'` | Execute unit tests |
| **Save artifacts** | `archiveArtifacts artifacts: '*.jar'` | Store build output |
| **Define variable** | `def myVar = 'value'` | Store values |
| **Sleep/wait** | `sleep(time: 5, unit: 'SECONDS')` | Pause execution |
| **Email notify** | `emailext(...)` | Send email alerts |

---

## Troubleshooting Common Issues

### **Pipeline Fails at Checkout**
- **Problem**: Git authentication fails
- **Solution**: Verify credentials in Jenkins config, check GitHub SSH keys/tokens

### **Build Fails but Should Pass**
- **Problem**: Different environment (Java version, Maven version)
- **Solution**: Ensure Jenkins agent has same tools as local machine

### **Tests Pass Locally, Fail in Pipeline**
- **Problem**: Missing dependencies or environment setup
- **Solution**: Check all required tools are installed on Jenkins agent

### **Pipeline Hangs/Freezes**
- **Problem**: Command waiting for input or infinite loop
- **Solution**: Add timeout: `options { timeout(time: 1, unit: 'HOURS') }`

### **Can't Find Build Artifacts**
- **Problem**: Forgot to archive artifacts
- **Solution**: Add `archiveArtifacts` step to save files

---

## Best Practices

### ✓ Do This
- Keep pipelines simple and readable
- Use meaningful stage names
- Add meaningful echo statements for logging
- Archive important artifacts
- Set reasonable timeouts
- Use environment variables for configuration
- Test pipeline changes in separate job first
- Document complex stages with comments
- Use proper error handling (try/catch)

### ✗ Don't Do This
- Make stages too complex
- Use unclear variable names
- Skip test stages to speed up builds
- Store secrets in Jenkinsfile (use credentials)
- Ignore pipeline failures
- Use hardcoded paths (use workspace)
- Make pipelines too long without organization
- Forget to clean old builds (disk space)

---

## Summary

| Concept | Key Takeaway |
|---------|---|
| **What** | Automated workflow from code to deployment |
| **Why** | Consistency, speed, reliability |
| **Types** | Declarative (simple) vs Scripted (powerful) |
| **Language** | Groovy (Java-based scripting) |
| **Structure** | Stages → Steps → Commands |
| **Storage** | Jenkinsfile in Git repository |
| **Triggers** | Manual, webhook, scheduled |
| **Output** | Logs, artifacts, notifications |
| **Success** | All stages pass without errors |
| **For Beginners** | Start with Declarative pipeline |

---

## Next Steps

1. **Learn Declarative Syntax**: Practice writing simple pipelines
2. **Understand Groovy Basics**: Learn variables, conditionals, loops
3. **Set Up Jenkins Locally**: Install and configure Jenkins on your machine
4. **Create First Job**: Set up pipeline for a real project
5. **Explore Advanced Features**: Parallel stages, conditional execution, shared libraries
6. **Practice Troubleshooting**: Debug failed builds to understand issues
7. **Learn Scripted Pipelines**: Once comfortable with declarative, explore scripted for complex workflows
