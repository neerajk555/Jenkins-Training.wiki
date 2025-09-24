# Jenkins Scripted Pipeline Lab Exercise - Your First Pipeline with GitHub

## Table of Contents
1. [Introduction to Jenkins Scripted Pipelines](#introduction)
2. [Prerequisites](#prerequisites)
3. [Project Structure](#project-structure)
4. [Step-by-Step Lab Exercise](#step-by-step-lab)
5. [Understanding the Pipeline Script](#understanding-pipeline)
6. [Troubleshooting](#troubleshooting)

## Introduction to Jenkins Scripted Pipelines {#introduction}

### What is a Jenkins Scripted Pipeline?

A **Jenkins Scripted Pipeline** is a domain-specific language (DSL) built on top of Groovy that allows you to define your entire build process as code. Unlike traditional Jenkins jobs configured through the UI, pipelines are:

- **Version Controlled**: Your build logic lives in your repository
- **Repeatable**: Same pipeline can be used across environments
- **Maintainable**: Changes are tracked and can be rolled back
- **Flexible**: Full programming capabilities with Groovy

### Scripted vs Declarative Pipelines

- **Scripted Pipeline**: Uses Groovy syntax with `node` blocks, more flexible but requires more Groovy knowledge
- **Declarative Pipeline**: Uses a more structured approach with `pipeline` blocks, easier for beginners

This lab focuses on **Scripted Pipelines** to give you foundational understanding.

### Key Concepts:
- **Pipeline**: The entire build process defined as code
- **Node**: A Jenkins agent (machine) where work is executed
- **Stage**: A distinct phase of the pipeline (build, test, deploy)
- **Step**: Individual tasks within a stage

## Prerequisites {#prerequisites}

Before starting this lab, ensure you have:

✅ **System Requirements:**
- Ubuntu Linux (any recent version)
- Java 17 installed and configured
- Internet connection for downloading dependencies

✅ **Accounts:**
- GitHub account
- Basic familiarity with Git commands

✅ **Tools to Install:**
- Jenkins
- Git
- Maven

## Project Structure {#project-structure}

Our sample Java Maven project will have this structure:

```
my-first-jenkins-pipeline/
│
├── src/
│   └── main/
│       └── java/
│           └── com/
│               └── example/
│                   └── App.java
│
├── src/
│   └── test/
│       └── java/
│           └── com/
│               └── example/
│                   └── AppTest.java
│
├── pom.xml
├── Jenkinsfile
└── README.md
```

**File Purposes:**
- `App.java`: Main application class
- `AppTest.java`: Unit test class
- `pom.xml`: Maven project configuration
- `Jenkinsfile`: Jenkins pipeline script
- `README.md`: Project documentation

## Step-by-Step Lab Exercise {#step-by-step-lab}

### Step 1: Install Required Software

#### 1.1 Update System Packages
```bash
sudo apt update && sudo apt upgrade -y
```
**Explanation**: Updates package lists and upgrades existing packages to ensure you have the latest versions.

#### 1.2 Verify Java 17 Installation
```bash
java -version
javac -version
```
**Expected Output**: Should show Java version 17.x.x
**Explanation**: Confirms Java 17 is properly installed and accessible.

#### 1.3 Install Git (if not already installed)
```bash
sudo apt install git -y
```
**Explanation**: Git is required for version control and Jenkins to fetch code from GitHub.

#### 1.4 Install Maven
```bash
sudo apt install maven -y
```
**Verification**:
```bash
mvn -version
```
**Expected Output**: Should show Maven version and Java version
**Explanation**: Maven handles project dependencies, compilation, and testing for Java projects.

### Step 2: Install Jenkins

#### 2.1 Add Jenkins Repository Key
```bash
curl -fsSL https://pkg.jenkins.io/debian/jenkins.io.key | sudo tee /usr/share/keyrings/jenkins-keyring.asc > /dev/null
```
**Explanation**: Downloads and adds the Jenkins repository signing key for package verification.

#### 2.2 Add Jenkins Repository
```bash
echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian binary/ | sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null
```
**Explanation**: Adds the Jenkins package repository to your system's package sources.

#### 2.3 Install Jenkins
```bash
sudo apt update
sudo apt install jenkins -y
```
**Explanation**: Downloads and installs Jenkins from the official repository.

#### 2.4 Start Jenkins Service
```bash
sudo systemctl start jenkins
sudo systemctl enable jenkins
```
**Explanation**: 
- `start jenkins`: Starts the Jenkins service
- `enable jenkins`: Configures Jenkins to start automatically on system boot

#### 2.5 Check Jenkins Status
```bash
sudo systemctl status jenkins
```
**Expected Output**: Should show "active (running)" status
**Explanation**: Confirms Jenkins is running properly.

### Step 3: Initial Jenkins Setup

#### 3.1 Access Jenkins Web Interface
Open your web browser and navigate to:
```
http://localhost:8080
```
**Explanation**: Jenkins runs on port 8080 by default. This opens the Jenkins web interface.

#### 3.2 Get Initial Admin Password
```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```
**Explanation**: Jenkins generates a random password during installation for security. Copy this password.

#### 3.3 Complete Jenkins Setup Wizard
1. **Paste the admin password** from Step 3.2
2. **Select "Install suggested plugins"**
   - **Explanation**: This installs commonly used plugins including Git, Pipeline, and Maven integration
3. **Create your admin user**
   - Fill in username, password, full name, and email
   - **Explanation**: Creates your Jenkins administrator account
4. **Configure Jenkins URL** (usually keep default: http://localhost:8080)
5. **Click "Start using Jenkins"**

### Step 4: Create GitHub Repository

#### 4.1 Create New Repository on GitHub
1. Go to [GitHub.com](https://github.com)
2. Click **"New repository"**
3. **Repository name**: `my-first-jenkins-pipeline`
4. **Description**: `Learning Jenkins Scripted Pipeline with Maven`
5. **Visibility**: Public (for easier access)
6. **Initialize**: Check "Add a README file"
7. Click **"Create repository"**

**Explanation**: This creates a remote repository where your code and Jenkins pipeline will be stored.

#### 4.2 Clone Repository Locally
```bash
cd ~/
git clone https://github.com/YOUR_USERNAME/my-first-jenkins-pipeline.git
cd my-first-jenkins-pipeline
```
**Replace `YOUR_USERNAME`** with your actual GitHub username
**Explanation**: Downloads the repository to your local machine for development.

### Step 5: Create Maven Project Structure

#### 5.1 Create Directory Structure
```bash
mkdir -p src/main/java/com/example
mkdir -p src/test/java/com/example
```
**Explanation**: 
- `-p`: Creates parent directories as needed
- This follows Maven's standard directory layout

#### 5.2 Create Main Application Class
Create `src/main/java/com/example/App.java`:
```bash
cat > src/main/java/com/example/App.java << 'EOF'
package com.example;

/**
 * Simple Java application for Jenkins Pipeline demo
 */
public class App {
    
    public static void main(String[] args) {
        App app = new App();
        String message = app.getGreeting();
        System.out.println(message);
    }
    
    /**
     * Returns a greeting message
     * @return greeting string
     */
    public String getGreeting() {
        return "Hello World from Jenkins Pipeline!";
    }
    
    /**
     * Adds two numbers
     * @param a first number
     * @param b second number
     * @return sum of a and b
     */
    public int add(int a, int b) {
        return a + b;
    }
}
EOF
```

**Explanation of the Code:**
- **Package declaration**: Groups related classes
- **main method**: Entry point of the application
- **getGreeting()**: Simple method that returns a message
- **add()**: Method for demonstration and testing purposes

#### 5.3 Create Test Class
Create `src/test/java/com/example/AppTest.java`:
```bash
cat > src/test/java/com/example/AppTest.java << 'EOF'
package com.example;

import org.junit.Test;
import static org.junit.Assert.*;

/**
 * Unit tests for the App class
 */
public class AppTest {
    
    @Test
    public void testGetGreeting() {
        App app = new App();
        String result = app.getGreeting();
        assertEquals("Hello World from Jenkins Pipeline!", result);
    }
    
    @Test
    public void testAdd() {
        App app = new App();
        int result = app.add(5, 3);
        assertEquals(8, result);
    }
    
    @Test
    public void testAddWithZero() {
        App app = new App();
        int result = app.add(0, 5);
        assertEquals(5, result);
    }
    
    @Test
    public void testAddNegativeNumbers() {
        App app = new App();
        int result = app.add(-2, 3);
        assertEquals(1, result);
    }
}
EOF
```

**Explanation of Tests:**
- **@Test**: JUnit annotation marking test methods
- **assertEquals()**: Verifies expected vs actual results
- **Multiple test cases**: Cover different scenarios (normal, edge cases)

#### 5.4 Create Maven POM File
Create `pom.xml`:
```bash
cat > pom.xml << 'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 
         http://maven.apache.org/xsd/maven-4.0.0.xsd">
    
    <modelVersion>4.0.0</modelVersion>
    
    <!-- Project Information -->
    <groupId>com.example</groupId>
    <artifactId>my-first-jenkins-pipeline</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>jar</packaging>
    
    <name>My First Jenkins Pipeline</name>
    <description>A simple Maven project for Jenkins Pipeline learning</description>
    
    <!-- Properties -->
    <properties>
        <maven.compiler.source>17</maven.compiler.source>
        <maven.compiler.target>17</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <junit.version>4.13.2</junit.version>
    </properties>
    
    <!-- Dependencies -->
    <dependencies>
        <!-- JUnit for testing -->
        <dependency>
            <groupId>junit</groupId>
            <artifactId>junit</artifactId>
            <version>${junit.version}</version>
            <scope>test</scope>
        </dependency>
    </dependencies>
    
    <!-- Build Configuration -->
    <build>
        <plugins>
            <!-- Maven Compiler Plugin -->
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.11.0</version>
                <configuration>
                    <source>17</source>
                    <target>17</target>
                </configuration>
            </plugin>
            
            <!-- Maven Surefire Plugin for running tests -->
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-surefire-plugin</artifactId>
                <version>3.0.0</version>
            </plugin>
            
            <!-- Maven JAR Plugin -->
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-jar-plugin</artifactId>
                <version>3.3.0</version>
                <configuration>
                    <archive>
                        <manifest>
                            <mainClass>com.example.App</mainClass>
                        </manifest>
                    </archive>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>
EOF
```

**POM File Explanation:**
- **groupId**: Unique identifier for your organization/project
- **artifactId**: Project name
- **version**: Project version (SNAPSHOT = development version)
- **properties**: Configuration variables (Java version, encoding)
- **dependencies**: External libraries (JUnit for testing)
- **plugins**: Tools for compilation, testing, and packaging

#### 5.5 Test Local Build
```bash
mvn clean compile test
```
**Expected Output**: BUILD SUCCESS
**Explanation of Maven Commands:**
- **clean**: Removes previous build artifacts
- **compile**: Compiles source code
- **test**: Runs unit tests

### Step 6: Create Jenkins Pipeline Script (Jenkinsfile)

#### 6.1 Create Jenkinsfile
Create `Jenkinsfile` in the root directory:
```bash
cat > Jenkinsfile << 'EOF'
// Jenkins Scripted Pipeline
// This is a Groovy script that defines our build process

node {
    // Define variables
    def mvnHome = tool 'Maven'
    def gitRepo = 'https://github.com/YOUR_USERNAME/my-first-jenkins-pipeline.git'
    
    // Stage 1: Checkout Source Code
    stage('Checkout') {
        echo '🔄 Starting checkout process...'
        echo "📥 Cloning repository: ${gitRepo}"
        
        // Clean workspace and checkout code
        deleteDir()
        checkout scm
        
        echo '✅ Checkout completed successfully'
    }
    
    // Stage 2: Build
    stage('Build') {
        echo '🔨 Starting build process...'
        echo '📦 Compiling Java source code with Maven...'
        
        // Set Maven environment and compile
        withEnv(["MVN_HOME=${mvnHome}"]) {
            sh 'mvn clean compile'
        }
        
        echo '✅ Build completed successfully'
    }
    
    // Stage 3: Test
    stage('Test') {
        echo '🧪 Starting test execution...'
        echo '🔍 Running unit tests with Maven...'
        
        try {
            // Run tests and generate reports
            withEnv(["MVN_HOME=${mvnHome}"]) {
                sh 'mvn test'
            }
            
            // Publish test results
            publishTestResults testResultsPattern: 'target/surefire-reports/*.xml'
            echo '✅ All tests passed successfully'
            
        } catch (Exception e) {
            echo '❌ Tests failed!'
            currentBuild.result = 'UNSTABLE'
            throw e
        }
    }
    
    // Stage 4: Package
    stage('Package') {
        echo '📦 Starting packaging process...'
        echo '🏗️ Creating JAR file with Maven...'
        
        withEnv(["MVN_HOME=${mvnHome}"]) {
            sh 'mvn package -DskipTests'
        }
        
        // Archive the built artifacts
        archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
        echo '✅ Packaging completed successfully'
    }
    
    // Stage 5: Deploy (Simulation)
    stage('Deploy') {
        echo '🚀 Starting deployment simulation...'
        echo '📋 In a real scenario, this would deploy to:'
        echo '   - Development server'
        echo '   - Staging environment' 
        echo '   - Production environment'
        
        // Simulate deployment
        sh 'echo "Simulating deployment..." && sleep 2'
        
        echo '✅ Deployment simulation completed'
    }
    
    // Final notification
    stage('Notification') {
        echo '📢 Pipeline completed successfully!'
        echo "🎉 Build #${env.BUILD_NUMBER} finished"
        echo "⏰ Total duration: ${currentBuild.durationString}"
        
        // In real scenarios, you might send notifications via:
        // - Email
        // - Slack
        // - Teams
        // - SMS
    }
}
EOF
```

**Important**: Replace `YOUR_USERNAME` with your actual GitHub username in the `gitRepo` variable.

### Step 7: Commit and Push to GitHub

#### 7.1 Add Files to Git
```bash
git add .
```
**Explanation**: Stages all new files for commit.

#### 7.2 Commit Changes
```bash
git commit -m "Initial commit: Add Maven project with Jenkins pipeline

- Added Java application with greeting functionality
- Added comprehensive unit tests
- Added Maven POM configuration for Java 17
- Added Jenkins scripted pipeline with 6 stages
- Pipeline includes build, test, package, and deploy stages"
```
**Explanation**: Creates a commit with a descriptive message explaining what was added.

#### 7.3 Push to GitHub
```bash
git push origin main
```
**Explanation**: Uploads your local commits to the GitHub repository.

### Step 8: Configure Jenkins Pipeline Job

#### 8.1 Install Required Jenkins Plugins
1. Go to Jenkins → **"Manage Jenkins"** → **"Manage Plugins"**
2. Click **"Available"** tab
3. Search and install these plugins:
   - **Pipeline Plugin** (if not already installed)
   - **Git Plugin** (if not already installed)
   - **Maven Integration Plugin**
4. Restart Jenkins when prompted

**Explanation**: These plugins provide the functionality needed for pipeline execution, Git integration, and Maven support.

#### 8.2 Configure Maven Tool
1. Go to **"Manage Jenkins"** → **"Global Tool Configuration"**
2. Scroll to **"Maven"** section
3. Click **"Add Maven"**
4. **Name**: `Maven`
5. **Install automatically**: Check this
6. **Version**: Choose latest Maven 3.x
7. Click **"Save"**

**Explanation**: This configures Maven as a tool that Jenkins can use in pipelines.

#### 8.3 Create New Pipeline Job
1. From Jenkins dashboard, click **"New Item"**
2. **Item name**: `my-first-pipeline`
3. **Type**: Select **"Pipeline"**
4. Click **"OK"**

**Explanation**: Creates a new pipeline job that will execute your Jenkinsfile.

#### 8.4 Configure Pipeline Job
In the job configuration:

1. **Description**: 
   ```
   My first Jenkins scripted pipeline using Maven and GitHub.
   This pipeline demonstrates basic CI/CD concepts including:
   - Source code checkout from GitHub
   - Maven build and compilation
   - Unit test execution
   - Artifact packaging
   - Deployment simulation
   ```

2. **Pipeline Configuration**:
   - **Definition**: Pipeline script from SCM
   - **SCM**: Git
   - **Repository URL**: `https://github.com/YOUR_USERNAME/my-first-jenkins-pipeline.git`
   - **Credentials**: None (for public repo)
   - **Branch**: `*/main`
   - **Script Path**: `Jenkinsfile`

3. Click **"Save"**

**Explanation**: 
- **SCM (Source Control Management)**: Tells Jenkins to get the pipeline script from your Git repository
- **Repository URL**: Points to your GitHub repository
- **Script Path**: Specifies which file contains the pipeline script

### Step 9: Run Your First Pipeline

#### 9.1 Trigger Pipeline Build
1. From your pipeline job page, click **"Build Now"**
2. Watch the **"Build History"** section for a new build

**Explanation**: This starts the pipeline execution. Jenkins will clone your repository and execute the Jenkinsfile.

#### 9.2 Monitor Pipeline Execution
1. Click on the build number (e.g., **#1**)
2. Click **"Console Output"** to see real-time logs
3. Watch each stage execute:
   - ✅ Checkout
   - ✅ Build  
   - ✅ Test
   - ✅ Package
   - ✅ Deploy
   - ✅ Notification

**Explanation**: Console output shows detailed logs of what Jenkins is doing at each step.

#### 9.3 View Pipeline Visualization
1. From the build page, click **"Pipeline Steps"** or **"Stage View"**
2. See visual representation of pipeline stages
3. Click on individual stages to see their logs

**Explanation**: Jenkins provides visual feedback on pipeline progress and results.

### Step 10: Verify Results

#### 10.1 Check Test Results
1. From build page, click **"Test Result"**
2. Verify all 4 test cases passed
3. Review test execution details

**Expected Results**: 4 tests run, 0 failures, 0 errors

#### 10.2 Check Build Artifacts
1. From build page, scroll to **"Build Artifacts"**
2. See the generated JAR file: `my-first-jenkins-pipeline-1.0-SNAPSHOT.jar`
3. Download and verify the artifact

**Explanation**: Jenkins archived the compiled JAR file as specified in the pipeline.

#### 10.3 Verify Build Success
**Expected Console Output** (key sections):
```
Started by user admin
Cloning the remote Git repository
✅ Checkout completed successfully
✅ Build completed successfully  
✅ All tests passed successfully
✅ Packaging completed successfully
✅ Deployment simulation completed
📢 Pipeline completed successfully!
Finished: SUCCESS
```

## Understanding the Pipeline Script {#understanding-pipeline}

### Pipeline Structure Breakdown

#### 1. Node Block
```groovy
node {
    // All pipeline logic goes here
}
```
**Purpose**: Defines that this pipeline should run on a Jenkins agent (worker node).

#### 2. Variable Definition
```groovy
def mvnHome = tool 'Maven'
def gitRepo = 'https://github.com/YOUR_USERNAME/my-first-jenkins-pipeline.git'
```
**Purpose**: 
- `mvnHome`: Gets the Maven installation path configured in Jenkins
- `gitRepo`: Stores repository URL for reference

#### 3. Stage Structure
```groovy
stage('Stage Name') {
    echo 'Description of what this stage does'
    // Stage logic here
}
```
**Purpose**: 
- Organizes pipeline into logical phases
- Provides visual feedback in Jenkins UI
- Enables stage-level reporting and control

#### 4. Key Pipeline Commands

**Checkout Code:**
```groovy
deleteDir()        // Clean workspace
checkout scm       // Checkout from source control
```

**Maven Commands:**
```groovy
withEnv(["MVN_HOME=${mvnHome}"]) {
    sh 'mvn clean compile'
}
```

**Archive Artifacts:**
```groovy
archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
```

**Error Handling:**
```groovy
try {
    // Code that might fail
} catch (Exception e) {
    currentBuild.result = 'UNSTABLE'
    throw e
}
```

### Environment Variables Used

- `${env.BUILD_NUMBER}`: Current build number
- `${currentBuild.durationString}`: How long the build took
- `${mvnHome}`: Maven installation directory

### Pipeline Benefits Demonstrated

1. **Automation**: No manual steps required
2. **Consistency**: Same process every time
3. **Visibility**: Clear status and progress
4. **Traceability**: All changes tracked in Git
5. **Scalability**: Can run on multiple agents
6. **Integration**: Connects Git, Maven, and Jenkins

## Troubleshooting {#troubleshooting}

### Common Issues and Solutions

#### Issue 1: "Maven not found" Error
**Symptoms**: Pipeline fails with Maven command not found
**Solution**:
1. Verify Maven is installed: `mvn -version`
2. Check Jenkins Maven configuration in Global Tool Configuration
3. Ensure Maven name in Jenkinsfile matches configuration

#### Issue 2: Git Authentication Issues
**Symptoms**: Cannot clone repository
**Solutions**:
- For public repos: Ensure URL is correct
- For private repos: Add GitHub credentials in Jenkins
- Check GitHub repository exists and is accessible

#### Issue 3: Java Version Mismatch
**Symptoms**: Compilation errors about Java version
**Solutions**:
1. Verify Java 17 is installed: `java -version`
2. Check JAVA_HOME environment variable
3. Update Maven compiler plugin version in pom.xml

#### Issue 4: Test Failures
**Symptoms**: Pipeline fails at test stage
**Solutions**:
1. Run tests locally first: `mvn test`
2. Check test code for syntax errors
3. Verify test assertions are correct

#### Issue 5: Permission Denied
**Symptoms**: Jenkins cannot execute shell commands
**Solutions**:
1. Check Jenkins user permissions
2. Verify file system permissions
3. Run Jenkins with appropriate user account

### Debugging Tips

#### 1. Enable Verbose Logging
Add to Jenkinsfile:
```groovy
sh 'mvn -X clean compile'  // -X for debug output
```

#### 2. Add Debug Prints
```groovy
echo "Current directory: ${pwd()}"
echo "Build number: ${env.BUILD_NUMBER}"
sh 'ls -la'  // List current directory contents
```

#### 3. Check Jenkins Logs
```bash
sudo tail -f /var/log/jenkins/jenkins.log
```

#### 4. Validate Jenkinsfile Syntax
Use Jenkins → Pipeline Syntax → "Pipeline Syntax" to validate Groovy code.

### Next Steps for Learning

#### 1. Enhanced Pipeline Features
- Add email notifications
- Implement parallel stages
- Add approval steps for deployment
- Integrate with SonarQube for code quality

#### 2. Advanced Git Integration
- Trigger builds on Git push (webhooks)
- Build multiple branches
- Merge request/pull request builds

#### 3. Deployment Improvements
- Deploy to actual servers
- Use Docker containers
- Implement blue-green deployments
- Add rollback capabilities

#### 4. Security Enhancements
- Use Jenkins credentials for sensitive data
- Implement RBAC (Role-Based Access Control)
- Secure agent communications

#### 5. Monitoring and Metrics
- Add build metrics collection
- Implement performance monitoring
- Create dashboards for build trends

---

## Conclusion

Congratulations! You have successfully:

✅ **Installed and configured Jenkins on Ubuntu**
✅ **Created a Maven-based Java project**
✅ **Written your first Jenkins scripted pipeline**
✅ **Integrated Jenkins with GitHub**
✅ **Implemented a complete CI/CD workflow**

### Key Concepts Mastered:

1. **Jenkins Pipeline as Code**: Your build process is now version-controlled
2. **Maven Integration**: Automated Java build and test process
3. **Git Integration**: Source code management with Jenkins
4. **Stage Organization**: Logical separation of build phases
5. **Artifact Management**: Automated packaging and archival
6. **Error Handling**: Graceful failure management

### This Foundation Enables:

- **Continuous Integration**: Automatic builds on code changes
- **Automated Testing**: Instant feedback on code quality
- **Consistent Builds**: Same process across all environments
- **Deployment Automation**: Streamlined release processes
- **Team Collaboration**: Shared, visible build processes

