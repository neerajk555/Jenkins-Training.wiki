# Complete Guide to Jenkins Pipelines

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
def serverList = ['prod1.example.com', 'prod2.example.com', 'prod3.example.com']

// String Interpolation
echo "Build #${buildNumber}"
echo "Deploying to ${serverList.size()} servers"

// Conditionals
if (buildNumber.toInteger() > 10) {
    echo "This is build number ${buildNumber} - running extended tests"
    sh 'mvn test -P extended-tests'
} else {
    echo "This is an early build - skipping extended tests"
    sh 'mvn test -P basic-tests'
}

// Loops
for (i = 0; i < 5; i++) {
    echo "Iteration ${i}"
}

// For-each loop
for (server in serverList) {
    echo "Deploying to: ${server}"
    sh "ssh user@${server} 'deploy.sh'"
}

// Functions
def sayHello(name) {
    echo "Hello, ${name}!"
    return "Greeted ${name}"
}

def deployToEnvironment(env, version) {
    echo "Deploying version ${version} to ${env}"
    sh "docker pull myapp:${version}"
    sh "docker run -d --name myapp-${env} myapp:${version}"
    return true
}

// Try/Catch
try {
    sh 'some command that might fail'
} catch (Exception e) {
    echo "Error occurred: ${e}"
    sh 'cleanup.sh'
}
```

### Common Groovy Operations in Pipelines

| Operation | Example | Purpose |
|-----------|---------|---------|
| **Define Variable** | `def name = "value"` | Store values |
| **List/Array** | `def servers = ['srv1', 'srv2']` | Store multiple values |
| **Map/Dictionary** | `def config = [host: 'localhost', port: 8080]` | Key-value pairs |
| **Print Output** | `echo "Hello"` | Display messages in logs |
| **Run Shell Commands** | `sh 'command'` | Execute system commands |
| **String Interpolation** | `echo "Value is ${var}"` | Insert variables into strings |
| **Conditionals** | `if (x > 5) { ... }` | Execute code based on conditions |
| **Else-if** | `if (x > 5) { ... } else if (x > 2) { ... }` | Multiple conditions |
| **Loops** | `for (i in 1..10) { ... }` | Repeat code multiple times |
| **For-Each Loop** | `for (item in list) { ... }` | Loop through collection |
| **While Loop** | `while (condition) { ... }` | Repeat while condition is true |
| **Access Environment** | `env.BUILD_NUMBER` | Get Jenkins/system variables |
| **Function Definition** | `def myFunc(param) { ... }` | Reusable code blocks |
| **Return Value** | `return "result"` | Return from function |

### Detailed Examples of Groovy in Pipelines

#### **Example 1: Using Variables and String Interpolation**

```groovy
def projectName = "WebApp"
def version = "2.5.1"
def buildDate = new Date().format('yyyy-MM-dd')

echo "Building ${projectName}"
echo "Version: ${version}"
echo "Build Date: ${buildDate}"
echo "Full identifier: ${projectName}-${version}-${buildDate}"

// Output:
// Building WebApp
// Version: 2.5.1
// Build Date: 2024-01-15
// Full identifier: WebApp-2.5.1-2024-01-15
```

#### **Example 2: Conditional Logic (if/else)**

```groovy
def buildEnvironment = "production"
def runSecurityTests = true

if (buildEnvironment == "production") {
    echo "Running production build"
    sh 'mvn clean package -P production'
    
    if (runSecurityTests) {
        echo "Running security tests..."
        sh 'mvn test -P security-tests'
    }
} else if (buildEnvironment == "staging") {
    echo "Running staging build"
    sh 'mvn clean package -P staging'
} else {
    echo "Running development build"
    sh 'mvn clean package'
}
```

#### **Example 3: Loops - Iterating Over Collections**

```groovy
// Simple for loop
for (i = 1; i <= 3; i++) {
    echo "Processing batch ${i}"
    sh "process-batch.sh ${i}"
}

// For-each loop with list
def environments = ['dev', 'staging', 'production']
for (env in environments) {
    echo "Deploying to ${env}"
    sh "kubectl set image deployment/myapp myapp=myapp:latest --namespace ${env}"
}

// For-each loop with map
def servers = [
    'web1': '192.168.1.10',
    'web2': '192.168.1.11',
    'db1': '192.168.1.20'
]
for (serverName in servers.keySet()) {
    def serverIP = servers[serverName]
    echo "Connecting to ${serverName} at ${serverIP}"
    sh "ssh user@${serverIP} 'status-check.sh'"
}
```

#### **Example 4: Functions with Parameters and Return Values**

```groovy
// Simple function
def greetDeveloper(name) {
    echo "Welcome, ${name}!"
}

// Function with multiple parameters and return value
def runTests(testType, testCount) {
    if (testType == "unit") {
        echo "Running ${testCount} unit tests"
        sh "mvn test -DsuiteTestCount=${testCount}"
        return "unit_tests_passed"
    } else if (testType == "integration") {
        echo "Running ${testCount} integration tests"
        sh "mvn verify -DsuiteTestCount=${testCount}"
        return "integration_tests_passed"
    }
}

// Function that returns boolean
def isDevelopmentBuild() {
    def branchName = env.GIT_BRANCH
    if (branchName.contains("develop")) {
        return true
    }
    return false
}

// Using functions
greetDeveloper("Alice")

def testResult = runTests("unit", 50)
echo "Test result: ${testResult}"

if (isDevelopmentBuild()) {
    echo "This is a development build"
} else {
    echo "This is a production build"
}
```

#### **Example 5: Try-Catch Error Handling**

```groovy
try {
    echo "Starting database backup"
    sh 'mysqldump -u root -p password myapp > backup.sql'
    echo "Backup completed successfully"
} catch (Exception e) {
    echo "Backup failed: ${e.message}"
    sh 'send-alert.sh "Database backup failed"'
    // Continue or stop pipeline
    currentBuild.result = 'FAILURE'
}

// Multiple operations with error handling
try {
    sh 'mvn clean compile'
    sh 'mvn test'
    sh 'mvn package'
    echo "Build successful"
} catch (Exception e) {
    echo "Build failed at: ${e}"
    // Clean up before failing
    sh 'rm -rf target/'
    error("Build pipeline failed")  // Stop pipeline execution
}
```

#### **Example 6: Working with Environment Variables**

```groovy
// Access built-in Jenkins variables
echo "Job Name: ${env.JOB_NAME}"
echo "Build Number: ${env.BUILD_NUMBER}"
echo "Workspace: ${env.WORKSPACE}"
echo "Git Branch: ${env.GIT_BRANCH}"
echo "Build URL: ${env.BUILD_URL}"

// Set custom environment variables
env.DEPLOYMENT_VERSION = "v${env.BUILD_NUMBER}"
env.ARTIFACT_PATH = "${env.WORKSPACE}/target"

// Use them later
sh "echo 'Deploying version: ${env.DEPLOYMENT_VERSION}'"
sh "cp ${env.ARTIFACT_PATH}/*.jar /opt/deploy/"
```

---

## Pipeline Stages

A **stage** is a named section of your pipeline that groups related steps together. Stages help organize your pipeline logically.

## Pipeline Stages

A **stage** is a named section of your pipeline that groups related steps together. Stages help organize your pipeline logically and make it easier to see which part of the build is currently executing.

### Why Stages Matter

1. **Visibility**: You can see which stage is running in the Jenkins UI
2. **Organization**: Logical grouping of related tasks
3. **Debugging**: Easier to identify where failures occur
4. **Metrics**: Jenkins tracks time spent in each stage
5. **Parallel Execution**: Advanced pipelines can run multiple stages simultaneously

### Common Pipeline Stages

#### **Stage 1: Checkout (Source Control)**

**Purpose**: Retrieve source code from version control (GitHub, GitLab, Bitbucket, etc.)

**What happens**: Jenkins clones/pulls your latest code to a temporary workspace

**Commands**: 
- Git: `git clone`, `git pull`
- SVN: `svn checkout`
- Mercurial: `hg clone`

**Why it matters**: You need the latest code to build anything

**Detailed Example**:
```groovy
stage('Checkout Code') {
    steps {
        echo 'Retrieving latest code from GitHub...'
        checkout scm  // SCM = Source Control Management
        
        // Optional: Show git information
        sh 'git log --oneline -1'  // Show last commit
        sh 'git branch -v'         // Show current branch
        sh 'git status'            // Show working directory status
    }
}
```

**What Jenkins does**:
1. Creates workspace directory: `/var/lib/jenkins/workspace/MyJob/`
2. Clones repository: `git clone https://github.com/user/repo.git`
3. Switches to configured branch (main, develop, etc.)
4. Code is now available for next stages

---

#### **Stage 2: Build (Compilation)**

**Purpose**: Compile/prepare your source code from source form to executable form

**What happens**: Build tool translates code to bytecode/binaries

**Tools**: 
- Java/Kotlin: Maven, Gradle
- JavaScript/Node: npm, yarn
- Python: pip, setuptools
- Go: go build
- C/C++: gcc, cmake

**Why it matters**: Catches syntax errors and compilation issues early before testing

**Detailed Example for Java (Maven)**:
```groovy
stage('Build Project') {
    steps {
        echo 'Building Java application with Maven...'
        
        // Clean previous build
        sh 'mvn clean'
        
        // Compile source code
        sh 'mvn compile'
        
        // Optional: Display build information
        sh 'mvn --version'  // Show Maven version
        sh 'mvn dependency:tree'  // Show dependencies
    }
}
```

**What Maven does**:
1. `clean`: Removes `target/` directory from previous builds
2. `compile`: 
   - Reads Java source files from `src/main/java/`
   - Compiles to bytecode in `target/classes/`
   - Downloads dependencies from Maven repository
3. If compilation fails → Pipeline stops immediately

**Detailed Example for Node.js (npm)**:
```groovy
stage('Build Project') {
    steps {
        echo 'Building Node.js application...'
        
        // Install dependencies
        sh 'npm ci'  // Clean install (recommended for CI/CD)
        
        // Run build script
        sh 'npm run build'
        
        // Optional: Check build output
        sh 'ls -la dist/'  // List built files
    }
}
```

**Detailed Example for Python**:
```groovy
stage('Build Project') {
    steps {
        echo 'Building Python application...'
        
        // Create virtual environment
        sh 'python -m venv venv'
        sh '. venv/bin/activate'
        
        // Install dependencies
        sh 'pip install -r requirements.txt'
        
        // Run build script (if applicable)
        sh 'python setup.py build'
    }
}
```

**Common Build Failures**:
- Missing dependencies: Solution → Install build tools
- Java version mismatch: Solution → Use `JAVA_HOME` environment variable
- Out of memory: Solution → Add `MAVEN_OPTS="-Xmx1024m"`

---

#### **Stage 3: Test (Quality Assurance)**

**Purpose**: Run automated tests to verify code quality and functionality

**What happens**: 
- Unit tests: Test individual functions
- Integration tests: Test modules working together
- Code coverage: Measure how much code is tested

**Tools**: 
- Java: JUnit, TestNG, Mockito
- JavaScript: Jest, Mocha, Jasmine
- Python: pytest, unittest
- Ruby: RSpec, Minitest

**Why it matters**: Catch bugs before they reach production. Failed tests block deployment.

**Detailed Example for Java (JUnit)**:
```groovy
stage('Run Tests') {
    steps {
        echo 'Running unit tests with JUnit...'
        
        // Run tests
        sh 'mvn test'
        
        // Optional: Generate coverage report
        sh 'mvn jacoco:report'
        
        // Publish test results to Jenkins
        junit testResults: 'target/surefire-reports/*.xml'
    }
}
```

**What happens during `mvn test`**:
1. Maven finds all files matching `*Test.java` pattern
2. Runs each test method (methods annotated with @Test)
3. Generates XML report in `target/surefire-reports/`
4. If ANY test fails → Pipeline fails and stops
5. Jenkins parses XML and displays test results

**Example Test File Structure**:
```
src/test/java/
├── CalculatorTest.java
├── UserServiceTest.java
└── AuthenticationTest.java

Test methods inside:
  - testAddition()
  - testSubtraction()
  - testUserCreation()
  - testLoginSuccess()
  - testLoginFailure()
```

**Detailed Example for Node.js (Jest)**:
```groovy
stage('Run Tests') {
    steps {
        echo 'Running tests with Jest...'
        
        // Run tests with coverage
        sh 'npm test -- --coverage'
        
        // Publish test results
        junit 'test-results.xml'
        
        // Publish coverage report
        publishHTML([
            reportDir: 'coverage',
            reportFiles: 'index.html',
            reportName: 'Code Coverage Report'
        ])
    }
}
```

**Detailed Example for Python (pytest)**:
```groovy
stage('Run Tests') {
    steps {
        echo 'Running tests with pytest...'
        
        // Run tests with coverage and XML output
        sh 'pytest --cov=src --junit-xml=test-results.xml'
        
        // Publish results
        junit 'test-results.xml'
    }
}
```

**Test Results Interpretation**:
```
Test Results: 45 passed, 3 failed, 2 skipped

❌ FAILED: testUserDeletion
   Expected user deleted, but found in database
   Location: UserServiceTest.java:127

❌ FAILED: testEmailValidation  
   Expected valid email, but validation failed
   Location: ValidationTest.java:89

❌ FAILED: testConcurrentRequests
   Race condition detected with multiple users
   Location: ConcurrencyTest.java:234

Action: Pipeline stops, developer fixes failures
```

---

#### **Stage 4: Package (Artifact Creation)**

**Purpose**: Create deployable artifacts (JAR, WAR, Docker image, executable)

**What happens**: Bundle compiled code with dependencies into a single file

**Tools**: 
- Java: Maven, Gradle (creates JAR, WAR)
- Node.js: npm (creates package)
- Docker: docker build (creates image)
- Python: setuptools (creates wheel/egg)

**Why it matters**: Package code for deployment to servers

**Detailed Example for Java (Maven)**:
```groovy
stage('Package Application') {
    steps {
        echo 'Creating JAR package...'
        
        // Package application
        sh 'mvn package'
        
        // Optional: Show created JAR
        sh 'ls -lh target/*.jar'
        
        // Optional: Verify JAR contents
        sh 'jar tf target/myapp-1.0.0.jar | head -20'
    }
}
```

**What `mvn package` does**:
1. Runs all previous phases (clean, compile, test)
2. Creates JAR/WAR file in `target/` directory
3. Copies dependencies into JAR
4. Output example: `target/myapp-1.0.0.jar` (5.2 MB)

**Package file structure**:
```
myapp-1.0.0.jar
├── com/
│   └── example/
│       ├── Calculator.class
│       ├── UserService.class
│       └── ...
├── lib/
│   ├── junit-4.13.jar
│   ├── log4j-1.2.17.jar
│   └── ...
└── META-INF/
    └── MANIFEST.MF
```

**Detailed Example for Node.js**:
```groovy
stage('Package Application') {
    steps {
        echo 'Creating production build...'
        
        // Create optimized build
        sh 'npm run build:prod'
        
        // Create tarball for deployment
        sh 'tar -czf myapp-${BUILD_NUMBER}.tar.gz dist/'
        
        // Show what was created
        sh 'ls -lh myapp-*.tar.gz'
    }
}
```

**Detailed Example with Docker**:
```groovy
stage('Package Application') {
    steps {
        echo 'Building Docker image...'
        
        // Build Docker image
        sh 'docker build -t myapp:${BUILD_NUMBER} .'
        
        // Tag for registry
        sh 'docker tag myapp:${BUILD_NUMBER} myregistry.azurecr.io/myapp:${BUILD_NUMBER}'
        
        // Optional: Show image info
        sh 'docker images | grep myapp'
    }
}
```

---

#### **Stage 5: Analysis (Code Quality)**

**Purpose**: Analyze code for quality, security vulnerabilities, and bugs

**What happens**: Run linters, security scanners, code analyzers

**Tools**: 
- SonarQube: Code quality and coverage
- Checkstyle: Java code style
- OWASP: Security vulnerabilities
- PMD: Bug detection
- Eslint: JavaScript linting

**Why it matters**: Maintain code standards and catch security issues

**Detailed Example with SonarQube**:
```groovy
stage('Code Analysis') {
    steps {
        echo 'Running SonarQube code analysis...'
        
        // Run analysis
        sh 'mvn sonar:sonar'
        
        // Wait for quality gate
        sh 'sleep 5'  // Wait for server to process
        
        echo 'Analysis complete - check SonarQube dashboard'
    }
}
```

**Analysis Results Example**:
```
Code Quality Report:
├── Lines of Code: 5,432
├── Code Coverage: 78%
├── Bugs Found: 3 (Critical: 1, Major: 2)
├── Vulnerabilities: 2 (High: 1, Medium: 1)
├── Code Smells: 15
├── Duplicated Lines: 2.3%
└── Technical Debt: 2 days
```

**Detailed Example with Eslint (JavaScript)**:
```groovy
stage('Code Analysis') {
    steps {
        echo 'Running ESLint code linting...'
        
        // Run linter
        sh 'npm run lint'
        
        // Optional: Generate report
        sh 'eslint src/ --format json > eslint-report.json'
        
        // Show summary
        sh 'npm run lint -- --format compact'
    }
}
```

**Detailed Example with OWASP (Security)**:
```groovy
stage('Security Scan') {
    steps {
        echo 'Running OWASP dependency check...'
        
        // Scan for known vulnerabilities
        sh 'dependency-check.sh --scan . --format JSON'
        
        // Parse results
        sh 'npm audit --json > audit-report.json'
        
        echo 'Security scan complete'
    }
}
```

---

#### **Stage 6: Deploy (Delivery)**

**Purpose**: Deploy packaged application to test/staging/production environments

**What happens**: Upload artifacts, configure services, restart applications

**Tools**: 
- Docker/Kubernetes: Container orchestration
- SSH: Copy to servers
- Ansible: Configuration management
- Jenkins Deploy Plugin: Built-in deployment
- CloudFormation: AWS infrastructure

**Why it matters**: Get code to users

**Detailed Example with SSH**:
```groovy
stage('Deploy to Staging') {
    steps {
        echo 'Deploying to staging server...'
        
        // Copy JAR to server
        sh 'scp target/myapp-1.0.0.jar deploy@staging.example.com:/opt/deploy/'
        
        // Connect and restart service
        sh 'ssh deploy@staging.example.com "/opt/scripts/restart-app.sh"'
        
        // Verify deployment
        sh 'ssh deploy@staging.example.com "curl -s http://localhost:8080/health"'
    }
}
```

**Detailed Example with Docker**:
```groovy
stage('Deploy to Production') {
    steps {
        echo 'Deploying Docker container to production...'
        
        // Push image to registry
        sh 'docker push myregistry.azurecr.io/myapp:${BUILD_NUMBER}'
        
        // Update Kubernetes deployment
        sh 'kubectl set image deployment/myapp myapp=myregistry.azurecr.io/myapp:${BUILD_NUMBER}'
        
        // Wait for rollout
        sh 'kubectl rollout status deployment/myapp'
        
        // Verify service health
        sh 'kubectl get pods -l app=myapp'
    }
}
```

**Detailed Example with Ansible**:
```groovy
stage('Deploy to Production') {
    steps {
        echo 'Deploying with Ansible...'
        
        // Run Ansible playbook
        sh '''
            ansible-playbook -i inventory/production.ini \
            -e "app_version=${BUILD_NUMBER}" \
            deploy.yml
        '''
        
        // Verify deployment
        sh 'ansible all -i inventory/production.ini -m ping'
    }
}
```

**Deployment Verification Checklist**:
```
After deployment, verify:
✓ Application started successfully
✓ Health check endpoint responds
✓ Database connections work
✓ All services are running
✓ Load balancer knows about new instance
✓ Logs show no errors
✓ Monitoring/alerts are configured
```

---

#### **Stage 7: Notify (Communication)**

**Purpose**: Send build status notifications to team members

**What happens**: Email, Slack messages, GitHub status updates

**Tools**: 
- Email plugin
- Slack plugin
- GitHub integration
- PagerDuty
- Teams integration

**Why it matters**: Team knows build status immediately

**Detailed Example with Email**:
```groovy
post {
    always {
        emailext(
            subject: "Build ${env.BUILD_NUMBER} - ${currentBuild.result}",
            body: '''
                Build Details:
                ===============
                Job: ${JOB_NAME}
                Build: ${BUILD_NUMBER}
                Status: ${BUILD_STATUS}
                Duration: ${BUILD_DURATION}
                
                View console output at ${BUILD_URL}
            ''',
            to: '${DEFAULT_RECIPIENTS}',
            mimeType: 'text/plain'
        )
    }
}
```

**Detailed Example with Slack**:
```groovy
post {
    success {
        slackSend(
            channel: '#deployments',
            color: 'good',
            message: """
                ✓ Build Successful
                Job: ${env.JOB_NAME}
                Build: ${env.BUILD_NUMBER}
                Branch: ${env.GIT_BRANCH}
                Duration: ${currentBuild.durationString}
                <${env.BUILD_URL}|View Details>
            """
        )
    }
    failure {
        slackSend(
            channel: '#deployments',
            color: 'danger',
            message: """
                ✗ Build Failed
                Job: ${env.JOB_NAME}
                Build: ${env.BUILD_NUMBER}
                Branch: ${env.GIT_BRANCH}
                <${env.BUILD_URL}console|View Logs>
            """
        )
    }
}
```

**Detailed Example with GitHub Status**:
```groovy
stage('Mark GitHub Status') {
    steps {
        script {
            sh '''
                curl -X POST \
                  -H "Authorization: token ${GITHUB_TOKEN}" \
                  https://api.github.com/repos/user/repo/statuses/$(git rev-parse HEAD) \
                  -d '{"state": "success", "description": "Build passed", "context": "Jenkins"}'
            '''
        }
    }
}
```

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
        PROJECT_NAME = 'MyApplication'
        ARTIFACT_NAME = 'myapp-${BUILD_NUMBER}.jar'
    }
    
    // Optional: Set pipeline-level options
    options {
        // Keep last 10 builds
        buildDiscarder(logRotator(numToKeepStr: '10'))
        // Add timestamps to console output
        timestamps()
        // Set build timeout
        timeout(time: 30, unit: 'MINUTES')
    }
    
    // Define build stages
    stages {
        stage('Checkout Code') {
            steps {
                echo '====== Stage: Checkout Code ======'
                echo 'Retrieving code from Git repository...'
                checkout scm
                
                // Show git information (optional but helpful for debugging)
                sh 'echo "Git repository checked out"'
                sh 'git log --oneline -1'
            }
        }
        
        stage('Build Project') {
            steps {
                echo '====== Stage: Build Project ======'
                echo 'Compiling and building the project...'
                
                sh 'echo "Building project: ${PROJECT_NAME}"'
                sh 'mvn clean compile'
                
                sh 'echo "Build step completed successfully"'
            }
        }
        
        stage('Run Tests') {
            steps {
                echo '====== Stage: Run Tests ======'
                echo 'Executing unit tests...'
                
                sh 'mvn test'
                
                // Publish test results to Jenkins
                junit testResults: 'target/surefire-reports/*.xml'
                
                sh 'echo "All tests passed!"'
            }
        }
        
        stage('Package Application') {
            steps {
                echo '====== Stage: Package Application ======'
                echo 'Creating JAR file...'
                
                sh 'mvn package -DskipTests'
                
                // Verify JAR was created
                sh 'ls -lh target/*.jar'
                
                echo "Package created: ${ARTIFACT_NAME}"
            }
        }
        
        stage('Archive Artifacts') {
            steps {
                echo '====== Stage: Archive Artifacts ======'
                
                // Save the JAR file for download
                archiveArtifacts artifacts: 'target/*.jar', 
                                 allowEmptyArchive: false
                
                echo 'Artifacts archived successfully'
            }
        }
    }
    
    // Actions after pipeline completes
    post {
        always {
            echo '====== Pipeline Execution Finished ======'
            echo "Build duration: ${currentBuild.durationString}"
            cleanWs()  // Clean workspace after build
        }
        success {
            echo '✓ Build succeeded! Application is ready.'
            echo "Artifact: ${ARTIFACT_NAME}"
        }
        failure {
            echo '✗ Build failed! Check the logs above.'
            echo "Failed stage details available in build logs"
        }
    }
}
```

#### **Breaking Down the Components**

| Component | Purpose | Example | When to Use |
|-----------|---------|---------|------------|
| `pipeline { }` | Wrapper for entire pipeline | Required | Always needed |
| `agent any` | Run on any available Jenkins agent | `agent { label 'linux' }` | Specify specific agents if needed |
| `environment { }` | Global variables available everywhere | `PROJECT_NAME = 'MyApp'` | Store configuration values |
| `options { }` | Pipeline settings | `timeout(time: 30, unit: 'MINUTES')` | Set limits and behaviors |
| `stages { }` | Container for all stages | Required | Always needed |
| `stage('Name') { }` | Single named stage | `stage('Build')` | Required for each stage |
| `steps { }` | Steps within a stage | Contains commands | Required in declarative |
| `echo` | Print message to logs | `echo 'Starting build'` | Logging and progress tracking |
| `sh` | Execute shell command | `sh 'mvn clean test'` | Run commands |
| `post { }` | Actions after pipeline | Notifications, cleanup | Optional but recommended |

#### **Real-World Example: Web API Project**

```groovy
pipeline {
    agent any
    
    environment {
        APP_NAME = 'user-api'
        APP_VERSION = '${BUILD_NUMBER}'
        DOCKER_REGISTRY = 'myregistry.azurecr.io'
        DOCKER_IMAGE = "${DOCKER_REGISTRY}/${APP_NAME}:${APP_VERSION}"
    }
    
    stages {
        stage('Checkout') {
            steps {
                echo "Cloning ${APP_NAME} repository..."
                checkout scm
            }
        }
        
        stage('Build') {
            steps {
                echo "Building ${APP_NAME} version ${APP_VERSION}..."
                sh '''
                    java -version
                    mvn clean package -DskipTests
                '''
            }
        }
        
        stage('Test') {
            steps {
                echo "Running tests for ${APP_NAME}..."
                sh 'mvn test'
            }
        }
        
        stage('Package as Docker') {
            steps {
                echo "Building Docker image: ${DOCKER_IMAGE}"
                sh '''
                    docker build -t ${DOCKER_IMAGE} .
                    docker push ${DOCKER_IMAGE}
                '''
            }
        }
        
        stage('Deploy to Staging') {
            steps {
                echo "Deploying to staging environment..."
                sh '''
                    kubectl set image deployment/user-api \
                    user-api=${DOCKER_IMAGE} \
                    --namespace=staging
                    kubectl rollout status deployment/user-api --namespace=staging
                '''
            }
        }
        
        stage('Health Check') {
            steps {
                echo "Checking application health..."
                sh '''
                    sleep 5
                    curl -f http://staging-api.example.com/health || exit 1
                '''
            }
        }
    }
    
    post {
        success {
            echo "✓ ${APP_NAME} v${APP_VERSION} deployed successfully!"
        }
        failure {
            echo "✗ Deployment of ${APP_NAME} failed!"
            sh 'kubectl rollout undo deployment/user-api --namespace=staging'
        }
    }
}
```

---

### Phase 3: Basic Pipeline Steps Explained

This section breaks down each common pipeline step so you understand exactly what happens at each stage.

#### **Step 1: Checkout (Getting Code)**

```groovy
stage('Checkout') {
    steps {
        echo 'Cloning repository from GitHub...'
        checkout scm
        sh 'git log --oneline -5'  // Show last 5 commits
    }
}
```

**What it does**: 
- Clones your Git repository to Jenkins workspace
- Switches to configured branch
- Verifies all code files are present

**Step-by-step execution**:
1. Jenkins creates workspace directory: `/var/lib/jenkins/workspace/MyJob/`
2. Runs: `git clone https://github.com/user/repo.git .`
3. Runs: `git checkout main` (or configured branch)
4. Code is now in the workspace, ready for next stages

**What you see in logs**:
```
Cloning repository from GitHub...
Cloning into '.'...
remote: Counting objects: 1234, done.
remote: Compressing objects: 100% (567/567), done.
Receiving objects: 100% (1234/1234), 2.3 MB, done.
Resolving deltas: 100% (456/456), done.
Switched to a new branch 'main'
Branch 'main' set up to track remote branch 'main'

[Latest commits]
a1b2c3d Fix login bug
d4e5f6g Add user validation
h7i8j9k Update dependencies
```

**Required**: Yes - always need code first

**Why**: Can't build code you don't have

**Common Issues**:
- Authentication fails: Check Git credentials in Jenkins
- Branch doesn't exist: Verify branch name is correct
- Repository not found: Check URL is correct

---

#### **Step 2: Build (Compiling)**

```groovy
stage('Build') {
    steps {
        echo 'Compiling Java source code using Maven...'
        sh 'mvn clean compile'
        sh 'echo "Build completed successfully"'
    }
}
```

**What it does**: 
- Reads all source code files
- Translates Java code to bytecode
- Downloads dependencies
- Stores compiled code in `target/` directory

**Command breakdown**:

| Command | What it does | Time |
|---------|------------|------|
| `mvn clean` | Removes previous `target/` directory | 1-2 seconds |
| `mvn compile` | Compiles all Java files in `src/main/java/` | 10-30 seconds |

**Step-by-step execution**:
1. Maven scans `src/main/java/` for Java files
2. For each file, runs Java compiler (javac)
3. Checks for syntax errors
4. If errors found → Pipeline STOPS (compilation failed)
5. If successful → Creates `.class` files in `target/classes/`
6. Downloads any missing dependencies from Maven Central

**What you see in logs**:
```
Compiling Java source code using Maven...
[INFO] Scanning for projects...
[INFO] ----
[INFO] Building MyApp 1.0.0
[INFO] ----
[INFO]
[INFO] --- maven-clean-plugin:2.6.1:clean (default-clean) @ MyApp ---
[INFO] Deleting target
[INFO]
[INFO] --- maven-compiler-plugin:3.8.1:compile (default-compile) @ MyApp ---
[INFO] Changes detected - recompiling module
[INFO] Compiling 23 source files to target/classes
[INFO] 
[INFO] BUILD SUCCESS
[INFO] Total time: 15.234 s
```

**Example Source Files**:
```
src/main/java/
├── com/example/Calculator.java       (150 lines)
├── com/example/UserService.java      (200 lines)
├── com/example/DatabaseConnection.java (100 lines)
└── com/example/utils/StringHelper.java (80 lines)

Becomes: target/classes/
├── com/example/Calculator.class
├── com/example/UserService.class
├── com/example/DatabaseConnection.class
└── com/example/utils/StringHelper.class
```

**If it fails**:
```
[ERROR] COMPILATION ERROR
[ERROR] 
[ERROR] /workspace/src/main/java/Calculator.java:[42,5] error: 
        ';' expected
    public void calculate(int a, int b)
        ^
[ERROR] 
[ERROR] 1 error
[BUILD FAILURE]
```

Action: Developer must fix the syntax error

**Why it matters**: 
- Catch syntax errors early (before testing)
- Identify typos and mistakes
- Verify project structure is correct

---

#### **Step 3: Test (Verification)**

```groovy
stage('Test') {
    steps {
        echo 'Running unit tests...'
        sh 'mvn test'
        junit testResults: 'target/surefire-reports/*.xml'
    }
}
```

**What it does**: 
- Finds all test files (names ending in `Test.java`)
- Runs each test method
- Generates report showing which tests passed/failed
- Fails pipeline if ANY test fails

**Step-by-step execution**:
1. Maven scans `src/test/java/` for test files
2. Starts a fresh instance of application (no state from previous)
3. For each test method:
   - Sets up test data
   - Runs test code
   - Verifies assertions (expected vs actual)
   - Records result (PASS or FAIL)
   - Cleans up test data
4. Generates XML report in `target/surefire-reports/`
5. Jenkins reads XML and displays results

**Example Test File**:
```java
// src/test/java/com/example/CalculatorTest.java
public class CalculatorTest {
    private Calculator calc;
    
    @Before
    public void setup() {
        calc = new Calculator();  // Create fresh instance
    }
    
    @Test
    public void testAddition() {
        assertEquals(5, calc.add(2, 3));  // 2+3 should equal 5
    }
    
    @Test
    public void testSubtraction() {
        assertEquals(1, calc.subtract(3, 2));  // 3-2 should equal 1
    }
    
    @Test
    public void testMultiplication() {
        assertEquals(6, calc.multiply(2, 3));  // 2*3 should equal 6
    }
    
    @Test
    public void testDivisionByZero() {
        assertThrows(ArithmeticException.class, () -> {
            calc.divide(5, 0);  // Should throw exception
        });
    }
}
```

**What you see in logs - Success**:
```
Running unit tests...
[INFO] Scanning for projects...
[INFO]
[INFO] --- maven-surefire-plugin:2.22.2:test (default-test) @ MyApp ---
[INFO] Running com.example.CalculatorTest
[INFO] Tests run: 4, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.234 s
[INFO] Running com.example.UserServiceTest
[INFO] Tests run: 12, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 1.456 s
[INFO] 
[INFO] Total tests: 16
[INFO] PASSED: 16
[INFO] 
[INFO] BUILD SUCCESS
```

**What you see in logs - Failure**:
```
[ERROR] Tests run: 16, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 1.890 s

[ERROR] FAILURE!
[ERROR] --- Test Failure ---
[ERROR] testUserDeletion(com.example.UserServiceTest) Time elapsed: 0.150 s
[ERROR] Expected user deleted but user still found in database

[BUILD FAILURE]
```

**Test Report in Jenkins**:
```
Test Results
├── Total: 45 tests
├── Passed: 44 ✓
├── Failed: 1 ✗
│   └── testUserDeletion: Expected true but got false
└── Skipped: 0

Failed Test Details:
testUserDeletion failed at: UserServiceTest.java:127
java.lang.AssertionError: User not deleted
    at UserServiceTest.testUserDeletion(UserServiceTest.java:127)
    at java.base/java.lang.reflect.Method.invoke(Method.java:566)
```

**If it fails**:
- Pipeline STOPS (no deployment)
- Jenkins marks build as FAILED
- Logs are available for developer to debug

**Why it matters**:
- Verify code works correctly before deployment
- Catch bugs in development, not production
- Prevent broken code from reaching users
- Failed test blocks deployment (safety measure)

---

#### **Step 4: Package (Create Artifact)**

```groovy
stage('Package') {
    steps {
        echo 'Creating JAR file...'
        sh 'mvn package'
        sh 'ls -lh target/*.jar'  // Show created file
    }
}
```

**What it does**: 
- Runs build and test (if not skipped)
- Creates JAR/WAR file with all code and dependencies
- Saves to `target/` directory

**Step-by-step execution**:
1. Runs previous phases (clean, compile, test)
2. Reads build configuration (pom.xml)
3. Bundles compiled code (`.class` files)
4. Includes dependencies (external libraries)
5. Creates executable JAR file
6. Places in `target/` directory

**What gets created**:
```
Before packaging:
target/classes/
├── com/example/Calculator.class (5 KB)
├── com/example/UserService.class (8 KB)
└── ... (20 more class files)

After packaging:
target/myapp-1.0.0.jar (2.5 MB total)
├── com/example/*.class files
├── lib/ (all dependencies)
│   ├── junit-4.13.jar (100 KB)
│   ├── log4j-core-2.11.jar (200 KB)
│   └── ... (30 more JARs)
└── META-INF/MANIFEST.MF (contains Main-Class info)
```

**What you see in logs**:
```
Creating JAR file...
[INFO] Scanning for projects...
[INFO]
[INFO] --- maven-jar-plugin:2.4:jar (default-jar) @ myapp ---
[INFO] Building jar: target/myapp-1.0.0.jar
[INFO]
[INFO] BUILD SUCCESS
[INFO] Total time: 8.234 s

-rw-r--r-- 1 jenkins jenkins 2546789 Jan 15 10:30 target/myapp-1.0.0.jar
```

**The JAR file is ready to**:
- Archive (save in Jenkins)
- Deploy (copy to servers)
- Distribute (send to users)
- Run anywhere Java is installed: `java -jar myapp-1.0.0.jar`

**If it fails**:
- Usually due to test failures (if running `mvn package` without skip)
- Or dependency resolution issues
- Or corrupted source code

---

#### **Step 5: Archive Artifacts**

```groovy
stage('Archive') {
    steps {
        echo 'Saving JAR file in Jenkins...'
        archiveArtifacts artifacts: 'target/*.jar', 
                         allowEmptyArchive: false
    }
}
```

**What it does**: 
- Copies JAR file from workspace to Jenkins storage
- Makes available for download
- Keeps for build history

**Step-by-step execution**:
1. Finds all JAR files matching `target/*.jar`
2. Copies to Jenkins artifact storage
3. Associates with specific build number
4. Makes available in Jenkins UI for download

**Where files are stored**:
```
Jenkins Server:
/var/lib/jenkins/jobs/MyJob/builds/
├── 1/
│   ├── log (build log)
│   └── archive/
│       └── target/myapp-1.0.0.jar
├── 2/
│   ├── log
│   └── archive/
│       └── target/myapp-1.0.0.jar
├── 3/
│   ├── log
│   └── archive/
│       └── target/myapp-1.0.0.jar
└── ... (history of builds)
```

**Jenkins UI Shows**:
```
Build #42
├── Status: SUCCESS
├── Duration: 2 minutes 34 seconds
├── Artifacts
│   └── myapp-1.0.0.jar (2.5 MB) [Download]
└── Console Output
```

**Why it matters**:
- Artifacts are automatically deleted when job is deleted
- Can download JAR from Jenkins without rebuilding
- Useful for testing, distribution, deployment
- Keeps build history organized

**Example use cases**:
- Operations team downloads JAR to deploy
- QA team downloads to test
- DevOps pipeline retrieves for docker image
- Rollback: Get previous version from build history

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

An **agent** is the machine or server where your pipeline runs. It's the computer that executes all your build commands.

**Types of Agents**:
- **Master node**: Jenkins server itself (not recommended for builds)
- **Worker nodes**: Separate machines dedicated to running builds
- **Docker containers**: Temporary containers created for builds
- **Kubernetes pods**: Containers in a Kubernetes cluster

**Examples**:

```groovy
// Run on any available agent
agent any

// Run on agent with specific label
agent {
    label 'linux'
}

// Run in Docker container
agent {
    docker {
        image 'openjdk:17-jdk'
        args '-v /var/run/docker.sock:/var/run/docker.sock'
    }
}

// Run on Kubernetes
agent {
    kubernetes {
        yaml '''
            apiVersion: v1
            kind: Pod
            spec:
              containers:
              - name: maven
                image: maven:3.6.3
'''
    }
}
```

**How it works**:
1. Jenkins controller receives build request
2. Looks for available agent matching criteria
3. Sends build to that agent
4. Agent executes all pipeline steps
5. Returns results to controller

**Real-world example**:
```groovy
pipeline {
    agent {
        label 'docker-enabled'  // Only agents with Docker installed
    }
    
    stages {
        stage('Build') {
            steps {
                sh 'docker --version'  // Will work because agent has Docker
            }
        }
    }
}
```

---

### **2. Stage**

A **stage** is a named section that groups related build steps together.

**Why stages matter**:
- **Visual tracking**: See which stage is running in UI
- **Time tracking**: Know how long each stage takes
- **Error location**: Know exactly where build failed
- **Organization**: Logical grouping of work

**Example**:
```groovy
pipeline {
    stages {
        stage('Build') {           // Stage 1
            steps { ... }
        }
        stage('Test') {            // Stage 2
            steps { ... }
        }
        stage('Deploy') {          // Stage 3
            steps { ... }
        }
    }
}
```

**Jenkins UI shows**:
```
Stage View:
  ✓ Build        2 min 15 sec
  ✓ Test         4 min 30 sec  
  ✗ Deploy       FAILED (0 min 5 sec)
```

**Parallel stages** (advanced):
```groovy
stages {
    stage('Parallel Testing') {
        parallel {
            stage('Unit Tests') {
                steps {
                    sh 'mvn test -P unit'
                }
            }
            stage('Integration Tests') {
                steps {
                    sh 'mvn test -P integration'
                }
            }
            stage('Performance Tests') {
                steps {
                    sh 'mvn test -P performance'
                }
            }
        }
    }
}
```

All three stages run simultaneously, saving time.

---

### **3. Step**

A **step** is a single command or action within a stage.

**Common steps**:
```groovy
stage('Example') {
    steps {
        // Print message
        echo 'Building application'
        
        // Run shell command
        sh 'mvn clean package'
        
        // Run Windows command
        bat 'mvn clean package'
        
        // Get code from Git
        checkout scm
        
        // Define variable
        script {
            def version = '2.0.0'
            echo "Version: ${version}"
        }
        
        // Archive artifacts
        archiveArtifacts artifacts: 'target/*.jar'
        
        // Publish test results
        junit testResults: 'test-results.xml'
    }
}
```

**Step execution**:
- Steps execute sequentially (one after another)
- If a step fails, pipeline stops
- Next step runs only if previous succeeded
- You can wrap steps in try-catch for error handling

**Example of step failure**:
```groovy
steps {
    sh 'mvn compile'      // Step 1: If this fails...
    sh 'mvn test'         // Step 2: This never runs
    sh 'mvn package'      // Step 3: This never runs
}
```

---

### **4. Environment Variables**

**Environment variables** are values that are available throughout your entire pipeline.

**Built-in Jenkins Variables**:
```groovy
echo "Job Name: ${env.JOB_NAME}"              // MyJob
echo "Build Number: ${env.BUILD_NUMBER}"      // 42
echo "Build ID: ${env.BUILD_ID}"              // 42
echo "Build URL: ${env.BUILD_URL}"            // http://jenkins/job/MyJob/42/
echo "Workspace: ${env.WORKSPACE}"            // /var/lib/jenkins/workspace/MyJob
echo "Git Branch: ${env.GIT_BRANCH}"          // origin/main
echo "Git Commit: ${env.GIT_COMMIT}"          // a1b2c3d...
echo "Build Result: ${currentBuild.result}"   // SUCCESS, FAILURE, UNSTABLE
echo "Build Duration: ${currentBuild.duration}" // 154000 (milliseconds)
```

**Define Custom Variables**:
```groovy
pipeline {
    environment {
        // Simple variables
        APP_NAME = 'MyApp'
        VERSION = '2.0.0'
        
        // Using other variables
        BUILD_ID = "${APP_NAME}-${env.BUILD_NUMBER}"
        
        // Path variables
        ARTIFACT_DIR = "${env.WORKSPACE}/target"
        
        // Credentials (secure)
        DATABASE_PASSWORD = credentials('db-password-credentials')
    }
    
    stages {
        stage('Display') {
            steps {
                echo "App: ${APP_NAME}"
                echo "Version: ${VERSION}"
                echo "Build ID: ${BUILD_ID}"
                echo "Workspace: ${env.WORKSPACE}"
                sh 'echo "Artifact directory: ${ARTIFACT_DIR}"'
            }
        }
    }
}
```

**Using environment variables in scripts**:
```groovy
stages {
    stage('Deploy') {
        steps {
            sh '''
                # In shell script, use $ prefix
                echo "Deploying ${APP_NAME} version ${VERSION}"
                mkdir -p ${ARTIFACT_DIR}
                cp target/*.jar ${ARTIFACT_DIR}/
            '''
        }
    }
}
```

**Real-world example**:
```groovy
pipeline {
    environment {
        DOCKER_REGISTRY = 'myregistry.azurecr.io'
        APP_NAME = 'webapi'
        IMAGE_TAG = "${DOCKER_REGISTRY}/${APP_NAME}:${env.BUILD_NUMBER}"
    }
    
    stages {
        stage('Build Image') {
            steps {
                sh 'docker build -t ${IMAGE_TAG} .'
                sh 'docker push ${IMAGE_TAG}'
            }
        }
        stage('Deploy') {
            steps {
                sh 'kubectl set image deployment/webapi webapi=${IMAGE_TAG}'
            }
        }
    }
}
```

---

### **5. Artifacts**

**Artifacts** are files generated during the build that you want to keep.

**Common artifacts**:
- JAR/WAR files (compiled code)
- Docker images
- Executables
- Reports (test, coverage, analysis)
- Documentation
- Logs

**Archiving artifacts**:
```groovy
stage('Archive') {
    steps {
        // Archive JAR files
        archiveArtifacts artifacts: 'target/*.jar'
        
        // Archive multiple patterns
        archiveArtifacts artifacts: 'target/**/*.jar, reports/**/*.pdf'
        
        // Archive with settings
        archiveArtifacts(
            artifacts: 'target/*.jar',
            allowEmptyArchive: false,  // Fail if no files match
            fingerprint: true           // Create fingerprint for tracking
        )
    }
}
```

**Where artifacts are stored**:
```
Jenkins Data Directory:
/var/lib/jenkins/jobs/MyJob/builds/
├── 1/
│   └── archive/
│       └── myapp-1.0.0.jar (2.5 MB)
├── 2/
│   └── archive/
│       └── myapp-1.0.1.jar (2.6 MB)
├── 3/
│   └── archive/
│       └── myapp-1.0.2.jar (2.7 MB)
```

**Accessing artifacts**:
- Download from Jenkins UI: "Build #42" → "Artifacts"
- Via API: `http://jenkins/job/MyJob/42/artifact/target/myapp.jar`
- In pipeline: `archiveArtifacts` step makes them available

**Real-world example**:
```groovy
stages {
    stage('Build') {
        steps {
            sh 'mvn package'
        }
    }
    stage('Archive') {
        steps {
            // Save the JAR
            archiveArtifacts artifacts: 'target/*.jar'
            
            // Save test reports
            archiveArtifacts artifacts: 'target/surefire-reports/**/*.xml'
            
            // Save build logs
            archiveArtifacts artifacts: 'build.log'
        }
    }
}
```

---

### **6. Build Triggers**

A **trigger** is what causes a pipeline to start running.

**Manual Trigger**:
```
Click "Build Now" button in Jenkins UI
- Developer initiates build
- Good for testing
```

**Webhook Trigger (Automatic)**:
```groovy
// In Pipeline configuration:
triggers {
    githubPush()  // Trigger on every GitHub push
}
```

How it works:
1. Developer pushes code to GitHub
2. GitHub sends webhook to Jenkins
3. Jenkins receives notification
4. Pipeline automatically starts
5. Developer sees build results

**Scheduled Trigger (Cron)**:
```groovy
triggers {
    cron('H H * * *')        // Daily at midnight
    cron('H/15 * * * *')     // Every 15 minutes
    cron('0 2 * * 0')        // Weekly on Sunday at 2 AM
}
```

**Poll SCM Trigger**:
```groovy
triggers {
    pollSCM('H/5 * * * *')   // Check for changes every 5 minutes
}
```

---

### **7. Credentials**

**Credentials** are secrets used for authentication (passwords, tokens, keys).

**Never put credentials in Jenkinsfile!**
```groovy
// ❌ WRONG - Never do this!
sh 'git clone https://user:password123@github.com/repo.git'

// ✓ RIGHT - Use Jenkins credentials
credentials('github-ssh-key')
```

**Using credentials**:
```groovy
pipeline {
    environment {
        // Reference credential by ID
        GIT_CREDENTIALS = credentials('github-ssh-key')
        DB_PASSWORD = credentials('database-password')
    }
    
    stages {
        stage('Deploy') {
            steps {
                // Jenkins automatically masks passwords in logs
                sh 'mysql -u root -p${DB_PASSWORD} < schema.sql'
            }
        }
    }
}
```

**Creating credentials in Jenkins**:
1. Go to Manage Jenkins → Manage Credentials
2. Click "Add Credentials"
3. Choose type: Username/password, SSH key, API token, etc.
4. Enter secret values
5. Give it an ID (e.g., 'github-ssh-key')
6. Use the ID in pipeline

**Log masking**:
```
[Normal output shown]
mysql -u root -p**** < schema.sql
[Password automatically hidden]
```

---

### **8. Success/Failure**

The **result** of a pipeline execution.

**Possible Results**:
- **SUCCESS**: All stages passed
- **FAILURE**: Any stage failed
- **UNSTABLE**: Tests failed but build succeeded
- **ABORTED**: Manually stopped

**Checking result in pipeline**:
```groovy
post {
    always {
        echo "Build result: ${currentBuild.result}"
    }
    success {
        echo "✓ Pipeline succeeded!"
    }
    failure {
        echo "✗ Pipeline failed!"
        sh 'send-alert.sh'
    }
    unstable {
        echo "⚠ Pipeline unstable (tests failed)"
    }
    aborted {
        echo "⊘ Pipeline was aborted"
    }
}
```

**Example**:
```groovy
post {
    always {
        // Always run (cleanup)
        cleanWs()
        junit testResults: 'test-results.xml'
    }
    success {
        // Only if all stages passed
        sh 'curl -X POST https://slack.com/success'
    }
    failure {
        // Only if any stage failed
        sh 'curl -X POST https://slack.com/failure'
        emailext(
            subject: 'Build Failed!',
            body: 'Check logs: ${BUILD_URL}',
            to: 'team@example.com'
        )
    }
}
```

---

### **9. Pipeline Workspace**

The **workspace** is a temporary directory where Jenkins clones code and runs builds.

**Workspace location**:
```
Master node:
/var/lib/jenkins/workspace/JobName/

Docker container:
/workspace/

Custom agent:
Can be configured per agent
```

**What's in workspace during build**:
```
/var/lib/jenkins/workspace/MyJob/
├── src/               (Your source code)
│   ├── main/
│   │   └── java/
│   └── test/
│       └── java/
├── target/            (Build output)
│   ├── classes/
│   ├── test-classes/
│   ├── surefire-reports/
│   └── myapp-1.0.0.jar
├── pom.xml
├── Jenkinsfile
├── build.log
└── ... (any other files in repo)
```

**Workspace cleanup**:
```groovy
post {
    always {
        // Clean entire workspace after build
        cleanWs()
        
        // Or clean specific directories
        sh 'rm -rf target/ *.log'
    }
}
```

**Why cleanup?**
- Save disk space
- Isolate builds (no state carryover)
- Security (remove sensitive files)
- Fresh start for next build

---

### **10. SCM (Source Control Management)**

**SCM** is integration with version control systems (Git, SVN, Mercurial).

**Git integration**:
```groovy
stage('Checkout') {
    steps {
        // Clone from configured repository
        checkout scm
        
        // Or specify explicitly
        checkout([
            $class: 'GitSCM',
            branches: [[name: '*/main']],
            userRemoteConfigs: [[
                url: 'https://github.com/user/repo.git'
            ]]
        ])
    }
}
```

**Getting Git information**:
```groovy
steps {
    sh 'git log --oneline -1'      // Show last commit
    sh 'git branch -v'              // Show branches
    sh 'git diff HEAD~1'            // Show changes
    sh 'git status'                 // Show status
}
```

**Webhook setup** (auto-trigger on push):
1. GitHub → Settings → Webhooks
2. Add webhook: `http://jenkins.example.com/github-webhook/`
3. Event: Push events
4. Jenkins automatically triggers build on push

**Environment variables from Git**:
```groovy
echo "Branch: ${env.GIT_BRANCH}"
echo "Commit: ${env.GIT_COMMIT}"
echo "Commit (short): ${env.GIT_COMMIT.take(7)}"
echo "Previous commit: ${env.GIT_PREVIOUS_COMMIT}"
```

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
