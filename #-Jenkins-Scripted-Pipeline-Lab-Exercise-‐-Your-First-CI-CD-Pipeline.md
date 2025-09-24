# Jenkins Scripted Pipeline Lab Exercise - Your First CI/CD Pipeline

## Table of Contents
1. [Introduction to Jenkins Scripted Pipeline](#introduction)
2. [Prerequisites](#prerequisites)
3. [Project Overview](#project-overview)
4. [Step-by-Step Lab Exercise](#lab-exercise)
5. [Understanding Scripted Pipeline](#understanding-scripted-pipeline)
6. [Troubleshooting](#troubleshooting)

---

## Introduction to Jenkins Scripted Pipeline {#introduction}

### What is Jenkins Scripted Pipeline?

Jenkins Scripted Pipeline is a powerful feature that allows you to define your entire CI/CD process as code using Groovy scripting language. Unlike freestyle jobs, scripted pipelines offer:

- **Infrastructure as Code**: Your pipeline configuration is stored in version control
- **Flexibility**: Full programmatic control with conditions, loops, and functions
- **Reusability**: Share pipeline code across multiple projects  
- **Version Control**: Track changes to your pipeline just like application code

### Key Components:
- **Jenkinsfile**: Contains the pipeline script (written in Groovy)
- **Stages**: Logical groupings of steps (Checkout, Compile, Test, Build, Deploy)
- **Steps**: Individual tasks within stages (sh commands, echo statements)
- **Agents**: Where the pipeline runs (Jenkins master or slave nodes)

### Why Use Scripted Pipeline?
- **Complete Control**: Full Groovy programming capabilities
- **Complex Logic**: Conditionals, loops, and functions
- **Dynamic Behavior**: Runtime decisions based on environment
- **Error Handling**: Try-catch blocks for robust pipelines

---

## Prerequisites {#prerequisites}

Before starting this lab, ensure you have:

✅ **Ubuntu System** (18.04 or later recommended)  
✅ **Java 17 installed** (OpenJDK or Oracle JDK)  
✅ **Git installed**  
✅ **GitHub account with personal access token**  
✅ **Basic command line knowledge**  
✅ **Text editor** (nano, vim, or VS Code)

### Verify Your Setup:

```bash
# Check Java version (must be 17.x.x)
java -version

# Check Git version
git --version

# Check curl availability
curl --version

# Verify you can access GitHub
ssh -T git@github.com
```

Expected Java output: `openjdk version "17.x.x"`

---

## Project Overview {#project-overview}

We'll build a complete CI/CD pipeline for a simple Java application that:

### Application Architecture:
```
jenkins-pipeline-lab/
├── Jenkinsfile                 # Jenkins pipeline definition
├── README.md                   # Project documentation  
├── src/
│   └── HelloWorld.java        # Main Java application
├── test/  
│   └── HelloWorldTest.java    # JUnit test cases
├── build.gradle               # Gradle build configuration
├── gradle/                     # Gradle wrapper files
│   └── wrapper/
│       ├── gradle-wrapper.jar
│       └── gradle-wrapper.properties
├── gradlew                     # Gradle wrapper script (Linux/Mac)
└── gradlew.bat                # Gradle wrapper script (Windows)
```

### Pipeline Stages:
1. **Checkout**: Get source code from GitHub
2. **Environment**: Display build environment information  
3. **Compile**: Compile Java source code
4. **Test**: Run unit tests with JUnit
5. **Build**: Create application JAR file
6. **Run**: Execute the application
7. **Archive**: Save build artifacts

### Build Tool Strategy:
We'll use **Gradle Wrapper** - a self-contained build system that:
- ✅ Downloads correct Gradle version automatically
- ✅ Works without installing Gradle on Jenkins server
- ✅ Ensures consistent builds across all environments
- ✅ Industry standard best practice

---

## Step-by-Step Lab Exercise {#lab-exercise}

### Step 1: Install and Configure Jenkins on Ubuntu

#### 1.1 Update System Packages
```bash
sudo apt update && sudo apt upgrade -y
```
**Why**: Ensures system security and compatibility with latest packages.

#### 1.2 Install Jenkins
```bash
# Add Jenkins repository key for package verification
curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key | sudo tee \
  /usr/share/keyrings/jenkins-keyring.asc > /dev/null

# Add Jenkins repository to package sources
echo "deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \
  https://pkg.jenkins.io/debian-stable binary/" | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null

# Install Jenkins
sudo apt update
sudo apt install jenkins -y
```
**Why**: Installs Jenkins from official repository with GPG verification for security.

#### 1.3 Start Jenkins Service
```bash
# Start Jenkins and enable auto-start on boot
sudo systemctl start jenkins
sudo systemctl enable jenkins

# Verify Jenkins is running
sudo systemctl status jenkins
```
**Expected Output**: `Active: active (running)`

#### 1.4 Configure Firewall
```bash
# Allow Jenkins port 8080
sudo ufw allow 8080
sudo ufw status
```
**Why**: Opens port 8080 for Jenkins web interface access.

### Step 2: Complete Jenkins Initial Setup

#### 2.1 Access Jenkins Web Interface
Open browser and navigate to:
```
http://localhost:8080
```
**For remote access**: `http://YOUR_SERVER_IP:8080`

#### 2.2 Unlock Jenkins
```bash
# Get the unlock password
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```
**Action**: Copy this password and paste it in the web interface.

#### 2.3 Install Plugins
- Select **"Install suggested plugins"**
- Wait for installation (5-10 minutes)

**Plugins Included**: Git, Pipeline, Build tools, Security plugins

#### 2.4 Create First Admin User
**Required Information**:
- Username: `admin` 
- Password: `Jenkins123!` (use your secure password)
- Full name: `Jenkins Administrator`
- Email: `admin@yourcompany.com`

#### 2.5 Configure Jenkins URL
Accept default: `http://localhost:8080`

### Step 3: Install Additional Plugins

#### 3.1 Navigate to Plugin Manager
**Path**: Dashboard → Manage Jenkins → Manage Plugins → Available

#### 3.2 Search and Install These Plugins
**Required Plugins**:
- ✅ **Pipeline** (if not already installed)
- ✅ **Git** (if not already installed)  
- ✅ **GitHub Integration**
- ✅ **JUnit**
- ✅ **Workspace Cleanup**

**Installation**: Check each plugin → Install without restart

**Why**: These plugins provide pipeline functionality, Git integration, and test reporting.

### Step 4: Create GitHub Repository and Project Structure

#### 4.1 Create New GitHub Repository
1. **Go to**: [GitHub.com](https://github.com) → Sign in
2. **Click**: "New repository" (green button)
3. **Repository name**: `jenkins-pipeline-lab`
4. **Description**: `My first Jenkins scripted pipeline with Java`
5. **Visibility**: Public ✅
6. **Initialize**: ✅ Add a README file
7. **Click**: "Create repository"

#### 4.2 Clone Repository to Your Local Machine
```bash
# Navigate to home directory
cd ~

# Clone your repository (replace YOUR_USERNAME)
git clone https://github.com/YOUR_USERNAME/jenkins-pipeline-lab.git

# Enter project directory
cd jenkins-pipeline-lab

# Verify files
ls -la
```
**Expected Output**: Should show `.git/` and `README.md`

**⚠️ Important**: Replace `YOUR_USERNAME` with your actual GitHub username!

### Step 5: Create Complete Project Structure

#### 5.1 Create Directories and Initialize Gradle Wrapper
```bash
# Create project directories
mkdir -p src test gradle/wrapper

# Create Gradle wrapper files first (this ensures build works)
# Create gradle-wrapper.properties
cat > gradle/wrapper/gradle-wrapper.properties << 'EOF'
distributionBase=GRADLE_USER_HOME
distributionPath=wrapper/dists  
distributionUrl=https\://services.gradle.org/distributions/gradle-8.3-bin.zip
zipStoreBase=GRADLE_USER_HOME
zipStorePath=wrapper/dists
EOF

# Create gradlew script (Linux/Mac)
cat > gradlew << 'EOF'
#!/bin/sh
exec java -jar "$(dirname "$0")/gradle/wrapper/gradle-wrapper.jar" "$@"
EOF

# Create gradlew.bat script (Windows)  
cat > gradlew.bat << 'EOF'
@echo off
java -jar "%~dp0gradle\wrapper\gradle-wrapper.jar" %*
EOF

# Make gradlew executable
chmod +x gradlew

# Download gradle-wrapper.jar
curl -o gradle/wrapper/gradle-wrapper.jar \
  https://github.com/gradle/gradle/raw/v8.3.0/gradle/wrapper/gradle-wrapper.jar
```
**Why**: Creates Gradle wrapper first to ensure build system is available.

#### 5.2 Create Main Java Application
```bash
# Create HelloWorld.java
cat > src/HelloWorld.java << 'EOF'
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("🚀 Hello, Jenkins! This is my first scripted pipeline.");
        System.out.println("📅 Pipeline executed on: " + java.time.LocalDateTime.now());
        System.out.println("☕ Java Version: " + System.getProperty("java.version"));
        System.out.println("✅ Application completed successfully!");
    }
    
    public String getMessage() {
        return "Hello, Jenkins!";
    }
    
    public String getVersion() {
        return "1.0.0";
    }
}
EOF
```
**Purpose**: Simple Java application with main method and testable methods.

#### 5.3 Create JUnit Test Class
```bash
# Create HelloWorldTest.java
cat > test/HelloWorldTest.java << 'EOF'
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.DisplayName;
import static org.junit.jupiter.api.Assertions.*;

public class HelloWorldTest {
    
    @Test
    @DisplayName("Test getMessage returns correct message")
    public void testGetMessage() {
        HelloWorld app = new HelloWorld();
        String expected = "Hello, Jenkins!";
        String actual = app.getMessage();
        assertEquals(expected, actual, "Message should match expected value");
    }
    
    @Test
    @DisplayName("Test getMessage is not null")
    public void testMessageNotNull() {
        HelloWorld app = new HelloWorld();
        assertNotNull(app.getMessage(), "Message should not be null");
    }
    
    @Test
    @DisplayName("Test getVersion returns valid version")
    public void testGetVersion() {
        HelloWorld app = new HelloWorld();
        String version = app.getVersion();
        assertNotNull(version, "Version should not be null");
        assertTrue(version.matches("\\d+\\.\\d+\\.\\d+"), "Version should follow semantic versioning");
    }
}
EOF
```
**Purpose**: Comprehensive unit tests for our Java application.

#### 5.4 Create Gradle Build Configuration
```bash
# Create build.gradle
cat > build.gradle << 'EOF'
plugins {
    id 'java'
    id 'application'
}

repositories {
    mavenCentral()
}

dependencies {
    // JUnit 5 for testing
    testImplementation 'org.junit.jupiter:junit-jupiter:5.9.2'
    testRuntimeOnly 'org.junit.platform:junit-platform-launcher'
}

application {
    mainClass = 'HelloWorld'
}

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(17)
    }
}

test {
    useJUnitPlatform()
    testLogging {
        events "passed", "skipped", "failed"
        exceptionFormat "full"
    }
}

// Custom task for pipeline build information
task buildInfo {
    doLast {
        println "=" * 50
        println "Jenkins Pipeline Lab Build Information"  
        println "=" * 50
        println "Java Version: ${System.getProperty('java.version')}"
        println "Gradle Version: ${gradle.gradleVersion}"
        println "Project Version: 1.0.0"
        println "Build Time: ${new Date()}"
        println "Build User: ${System.getProperty('user.name')}"
        println "=" * 50
    }
}

// Task to verify build environment
task checkEnvironment {
    doLast {
        println "Checking build environment..."
        println "JAVA_HOME: ${System.getenv('JAVA_HOME') ?: 'Not set'}"
        println "PATH contains java: ${System.getenv('PATH').contains('java')}"
        println "Working Directory: ${System.getProperty('user.dir')}"
    }
}
EOF
```
**Purpose**: Complete Gradle configuration with Java 17, JUnit 5, and custom tasks.

#### 5.5 Create Jenkins Pipeline Script
```bash
# Create Jenkinsfile (replace YOUR_USERNAME with your GitHub username)
cat > Jenkinsfile << 'EOF'
node {
    // Pipeline variables
    def appName = 'Jenkins Pipeline Lab'
    def appVersion = '1.0.0'
    def buildNumber = env.BUILD_NUMBER
    def workspace = env.WORKSPACE
    
    try {
        // Stage 1: Checkout Source Code
        stage('🔄 Checkout') {
            echo "Starting ${appName} v${appVersion} - Build #${buildNumber}"
            echo "Workspace: ${workspace}"
            echo "Checking out source code from GitHub..."
            
            // Clean workspace for fresh start
            deleteDir()
            
            // Get source code from SCM (GitHub)
            checkout scm
            
            // Verify checkout
            sh 'ls -la'
            echo "✅ Source code checkout completed"
        }
        
        // Stage 2: Environment Check
        stage('🔍 Environment') {
            echo "Checking build environment..."
            
            // Check Java and environment
            sh '''
                echo "=== Build Environment Information ==="
                echo "Java Version: $(java -version 2>&1 | head -n 1)"
                echo "Current User: $(whoami)"
                echo "Current Directory: $(pwd)"
                echo "Available Memory: $(free -h | grep Mem)"
                echo "Disk Space: $(df -h . | tail -1)"
                
                echo ""
                echo "=== Project Files ==="
                ls -la
                
                echo ""
                echo "=== Gradle Wrapper Check ==="
                ls -la gradlew gradle/wrapper/
            '''
            
            // Run environment check task
            sh 'chmod +x gradlew'
            sh './gradlew checkEnvironment'
            
            echo "✅ Environment check completed"
        }
        
        // Stage 3: Build Information  
        stage('📋 Build Info') {
            echo "Gathering detailed build information..."
            
            // Run custom build info task
            sh './gradlew buildInfo'
            
            echo "✅ Build information gathered"
        }
        
        // Stage 4: Compile Source Code
        stage('🔨 Compile') {
            echo "Compiling Java source code..."
            
            // Compile main source code
            sh './gradlew compileJava'
            
            // Compile test source code  
            sh './gradlew compileTestJava'
            
            echo "✅ Source code compilation completed"
        }
        
        // Stage 5: Run Unit Tests
        stage('🧪 Test') {
            echo "Running unit tests with JUnit..."
            
            // Execute all tests
            sh './gradlew test'
            
            // Publish test results to Jenkins
            publishTestResults testResultsPattern: 'build/test-results/test/*.xml'
            
            // Display test summary
            sh '''
                echo "=== Test Results Summary ==="
                if [ -f build/test-results/test/TEST-*.xml ]; then
                    echo "Test results found:"
                    ls -la build/test-results/test/
                else
                    echo "No test results found"
                fi
            '''
            
            echo "✅ Unit tests completed successfully"
        }
        
        // Stage 6: Build Application
        stage('📦 Build') {
            echo "Building complete application..."
            
            // Build everything including JAR
            sh './gradlew build'
            
            // Show build outputs
            sh '''
                echo "=== Build Outputs ==="
                find build -name "*.jar" -o -name "*.class" | head -10
                
                if [ -d "build/libs" ]; then
                    echo "JAR files created:"
                    ls -la build/libs/
                fi
            '''
            
            echo "✅ Application build completed"
        }
        
        // Stage 7: Run Application
        stage('🚀 Run') {
            echo "Executing the Java application..."
            
            // Run the main application
            sh './gradlew run'
            
            echo "✅ Application execution completed"
        }
        
        // Stage 8: Archive Build Artifacts  
        stage('📚 Archive') {
            echo "Archiving build artifacts..."
            
            // Archive JAR files and reports
            archiveArtifacts artifacts: 'build/libs/*.jar', 
                            fingerprint: true,
                            allowEmptyArchive: true
            
            // Archive test reports
            publishHTML([
                allowMissing: false,
                alwaysLinkToLastBuild: true,
                keepAll: true,
                reportDir: 'build/reports/tests/test',
                reportFiles: 'index.html',
                reportName: 'Test Report'
            ])
            
            echo "✅ Artifacts archived successfully"
        }
        
    } catch (Exception e) {
        // Error handling
        currentBuild.result = 'FAILURE'
        echo "❌ Pipeline failed with error: ${e.getMessage()}"
        
        // Print stack trace for debugging
        e.printStackTrace()
        
        // Re-throw to mark build as failed
        throw e
        
    } finally {
        // Cleanup - always executed
        stage('🧹 Cleanup') {
            echo "Performing pipeline cleanup..."
            
            // Display final pipeline status
            def status = currentBuild.result ?: 'SUCCESS'
            def duration = currentBuild.durationString ?: 'Unknown'
            
            echo """
            =================================
            Pipeline Execution Summary
            =================================
            Application: ${appName}
            Version: ${appVersion} 
            Build Number: ${buildNumber}
            Final Status: ${status}
            Duration: ${duration}
            Workspace: ${workspace}
            =================================
            """
            
            // Clean up temporary files (optional)
            sh 'find . -name "*.tmp" -delete || true'
            
            echo "✅ Pipeline cleanup completed"
        }
    }
}
EOF
```
**Purpose**: Complete Jenkins scripted pipeline with error handling, comprehensive logging, and artifact management.

#### 5.6 Update Project Documentation
```bash
# Update README.md with comprehensive project information
cat > README.md << 'EOF'
# 🚀 Jenkins Pipeline Lab

A complete Java application demonstrating Jenkins Scripted Pipeline CI/CD automation.

## 📁 Project Structure
```
jenkins-pipeline-lab/
├── Jenkinsfile                 # Jenkins scripted pipeline
├── README.md                   # This file
├── src/
│   └── HelloWorld.java        # Main Java application  
├── test/
│   └── HelloWorldTest.java    # JUnit test cases
├── build.gradle               # Gradle build configuration
├── gradle/wrapper/             # Gradle wrapper files
├── gradlew                     # Gradle wrapper (Unix)
└── gradlew.bat                # Gradle wrapper (Windows)
```

## 🛠️ Technologies Used
- **Java 17**: Main programming language
- **Gradle**: Build automation tool
- **JUnit 5**: Testing framework
- **Jenkins**: CI/CD pipeline automation
- **Git/GitHub**: Version control

## 🏃‍♂️ Running Locally

### Prerequisites
- Java 17 or higher
- Git

### Commands
```bash
# Clone repository
git clone https://github.com/YOUR_USERNAME/jenkins-pipeline-lab.git
cd jenkins-pipeline-lab

# Make gradlew executable (Linux/Mac)
chmod +x gradlew

# Run application
./gradlew run

# Run tests
./gradlew test

# Build JAR file
./gradlew build

# Check build info
./gradlew buildInfo
```

## 🔄 CI/CD Pipeline Stages

1. **Checkout**: Get source code from GitHub
2. **Environment**: Check build environment 
3. **Build Info**: Display build information
4. **Compile**: Compile Java source and test code
5. **Test**: Run JUnit unit tests
6. **Build**: Create JAR artifacts
7. **Run**: Execute application
8. **Archive**: Save build artifacts

## 📊 Pipeline Features
- ✅ Automated testing with JUnit
- ✅ Build artifact archiving  
- ✅ Test result reporting
- ✅ Error handling and cleanup
- ✅ Environment validation
- ✅ Comprehensive logging

## 🐛 Troubleshooting

### Common Issues
- **Permission denied**: Run `chmod +x gradlew`
- **Java version**: Ensure Java 17+ is installed
- **Gradle not found**: Use wrapper (`./gradlew`) not global gradle

### Verify Setup
```bash
java -version          # Should show 17.x.x
./gradlew --version   # Should work without errors
./gradlew tasks       # List available tasks
```

## 📚 Learning Objectives
- Understanding Jenkins Scripted Pipeline syntax
- Implementing CI/CD best practices
- Java application build automation
- Automated testing integration
- Build artifact management

## 🤝 Contributing
1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch  
5. Create a Pull Request

## 📄 License
This project is for educational purposes.
EOF
```
**Purpose**: Comprehensive documentation with usage instructions and troubleshooting.

### Step 6: Test Local Build and Commit to GitHub

#### 6.1 Verify Local Build Works
```bash
# Test Gradle wrapper works
./gradlew --version

# Test Java compilation
./gradlew compileJava

# Test unit tests
./gradlew test

# Test full build
./gradlew build

# Test application execution
./gradlew run
```
**Expected Output**: Should see "Hello, Jenkins!" message and build success.

#### 6.2 Commit All Files to Git
```bash
# Check current status
git status

# Add all project files
git add .

# Verify what will be committed
git status

# Create commit with descriptive message
git commit -m "feat: Complete Java application with Jenkins scripted pipeline

- Add HelloWorld.java main application
- Add JUnit test cases with comprehensive coverage  
- Add Gradle build configuration with Java 17
- Add complete Gradle wrapper for consistent builds
- Add comprehensive Jenkins scripted pipeline with 8 stages
- Add detailed README with usage instructions

Pipeline includes: checkout, environment check, compile, test, build, run, archive, cleanup"
```

#### 6.3 Push to GitHub Repository
```bash
# Push to main branch
git push origin main

# Verify push succeeded
git log --oneline -3
```
**Expected Output**: Should show your commit has been pushed successfully.

#### 6.4 Verify GitHub Repository
1. **Open browser** → Go to `https://github.com/YOUR_USERNAME/jenkins-pipeline-lab`
2. **Check files**: Should see all project files
3. **Verify Jenkinsfile**: Click on Jenkinsfile to review pipeline code
4. **Check README**: Should display formatted project documentation

**Why This Step**: Ensures all code is properly version controlled and available for Jenkins to access.

### Step 7: Create and Configure Jenkins Pipeline Job

#### 7.1 Create New Pipeline Job
1. **Navigate**: Jenkins Dashboard → "New Item"
2. **Job Name**: `jenkins-pipeline-lab`
3. **Job Type**: Select "Pipeline" 
4. **Click**: "OK"

#### 7.2 Configure General Settings
**In the job configuration page**:

1. **Description**: 
   ```
   Jenkins Scripted Pipeline Lab - Java application with automated CI/CD
   Demonstrates: checkout, compile, test, build, run, and archive stages
   ```

2. **GitHub Project**: ✅ Check this box
   - **Project url**: `https://github.com/YOUR_USERNAME/jenkins-pipeline-lab/`
   
3. **Build Triggers**: (Leave unchecked for now - we'll trigger manually)

#### 7.3 Configure Pipeline Source
**In Pipeline section**:

1. **Definition**: Select "Pipeline script from SCM"
2. **SCM**: Select "Git"
3. **Repository Configuration**:
   - **Repository URL**: `https://github.com/YOUR_USERNAME/jenkins-pipeline-lab.git`
   - **Credentials**: (None - public repository)
   - **Branches to build**: `*/main`
4. **Script Path**: `Jenkinsfile`
5. **Lightweight checkout**: ✅ Check this (faster checkouts)

#### 7.4 Save Configuration  
1. **Click**: "Save" button
2. **Verify**: Should return to project dashboard

**Why This Configuration**:
- **Pipeline from SCM**: Jenkins fetches pipeline code from your repository
- **Automatic Updates**: Pipeline changes when you update Jenkinsfile
- **Version Control**: Pipeline configuration is stored with your code

### Step 8: Run Your First Jenkins Pipeline

#### 8.1 Trigger Initial Build
1. **Navigate**: Go to your `jenkins-pipeline-lab` job
2. **Click**: "Build Now" (left sidebar)
3. **Observe**: Build appears in "Build History"
4. **Monitor**: Click on build number (e.g., #1) to see progress

#### 8.2 Monitor Pipeline Execution
1. **Click**: Build number → "Console Output"
2. **Watch**: Real-time execution logs
3. **Observe**: Each pipeline stage executing:
   ```
   [Pipeline] Start of Pipeline
   [Pipeline] node
   [Pipeline] stage (🔄 Checkout)
   [Pipeline] stage (🔍 Environment)  
   [Pipeline] stage (📋 Build Info)
   [Pipeline] stage (🔨 Compile)
   [Pipeline] stage (🧪 Test)
   [Pipeline] stage (📦 Build)
   [Pipeline] stage (🚀 Run)
   [Pipeline] stage (📚 Archive)
   [Pipeline] stage (🧹 Cleanup)
   ```

#### 8.3 Expected Successful Output
**Console should show**:
```
Started by user admin
Running on Jenkins in /var/lib/jenkins/workspace/jenkins-pipeline-lab
[Pipeline] { (🔄 Checkout)
✅ Source code checkout completed

[Pipeline] { (🔍 Environment)  
=== Build Environment Information ===
Java Version: openjdk version "17.0.x"
✅ Environment check completed

[Pipeline] { (🔨 Compile)
BUILD SUCCESSFUL in Xs
✅ Source code compilation completed

[Pipeline] { (🧪 Test)
BUILD SUCCESSFUL in Xs  
✅ Unit tests completed successfully

[Pipeline] { (🚀 Run)
🚀 Hello, Jenkins! This is my first scripted pipeline.
📅 Pipeline executed on: 2025-09-24T...
✅ Application execution completed

[Pipeline] End of Pipeline
Finished: SUCCESS
```

#### 8.4 Verify Build Artifacts
1. **Go to**: Job dashboard → Latest build
2. **Check**: "Build Artifacts" section (should show JAR file)
3. **View**: "Test Result" (should show test summary)
4. **Review**: "Console Output" for detailed logs

#### 8.5 Troubleshoot Common Issues

**If build fails with "gradlew not found"**:
```bash
# On your local machine, fix and recommit:
chmod +x gradlew
git add gradlew
git commit -m "fix: Make gradlew executable"
git push origin main
```

**If Java version issues**:
```bash  
# On Jenkins server:
sudo systemctl edit jenkins
# Add: Environment="JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64"
sudo systemctl restart jenkins
```

**If Git checkout fails**:
1. Verify repository URL in job configuration
2. Check branch name is `main` not `master`
3. Ensure repository is public or add credentials

#### 8.6 Understanding the Build Process
**What just happened**:
1. ✅ Jenkins fetched your code from GitHub
2. ✅ Gradle wrapper downloaded Gradle automatically  
3. ✅ Java code was compiled successfully
4. ✅ Unit tests ran and passed
5. ✅ JAR file was created and archived
6. ✅ Application executed and printed output
7. ✅ Pipeline completed successfully

**This proves your CI/CD pipeline works end-to-end!** 🎉

### Step 9: Enhance and Experiment with Your Pipeline

#### 9.1 Make Changes and Test CI/CD Flow
```bash
# On your local machine, make a simple change
cd ~/jenkins-pipeline-lab

# Update the Java application
cat > src/HelloWorld.java << 'EOF'
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("🚀 Hello, Jenkins! Pipeline v2.0 is running!");
        System.out.println("📅 Build executed on: " + java.time.LocalDateTime.now());
        System.out.println("🔥 This is an updated version with new features!");
        System.out.println("✅ CI/CD pipeline is working perfectly!");
    }
    
    public String getMessage() {
        return "Hello, Jenkins v2.0!";
    }
    
    public String getVersion() {
        return "2.0.0";
    }
}
EOF

# Update test to match
sed -i 's/Hello, Jenkins!/Hello, Jenkins v2.0!/g' test/HelloWorldTest.java
sed -i 's/1\.0\.0/2.0.0/g' test/HelloWorldTest.java
```

#### 9.2 Test Changes Locally
```bash
# Verify changes work locally
./gradlew clean build run

# Commit and push changes
git add .
git commit -m "feat: Update application to v2.0 with enhanced messaging"
git push origin main
```

#### 9.3 Trigger Automated Build
1. **Go to Jenkins** → Your job dashboard
2. **Click**: "Build Now"  
3. **Watch**: New build automatically picks up your changes
4. **Verify**: Application now shows "v2.0" in output

#### 9.4 Add Build Badge to README
```bash
# Update README with build status (replace YOUR_JENKINS_URL and YOUR_USERNAME)
cat >> README.md << 'EOF'

## 🏗️ Build Status
[![Build Status](http://YOUR_JENKINS_URL:8080/buildStatus/icon?job=jenkins-pipeline-lab)](http://YOUR_JENKINS_URL:8080/job/jenkins-pipeline-lab/)

EOF

git add README.md
git commit -m "docs: Add Jenkins build status badge"
git push origin main
```

---

## Understanding Scripted Pipeline {#understanding-scripted-pipeline}

### Scripted Pipeline Syntax

#### Basic Structure
```groovy
node {
    // Pipeline code goes here
    stage('Stage Name') {
        // Stage steps
    }
}
```

#### Key Elements Explained:

1. **node**: Specifies where the pipeline runs
   ```groovy
   node {
       // Runs on any available agent
   }
   
   node('linux') {
       // Runs specifically on Linux agents
   }
   ```

2. **stage**: Logical grouping of steps
   ```groovy
   stage('Build') {
       echo "Building application..."
       sh 'gradle build'
   }
   ```

3. **echo**: Print messages to console
   ```groovy
   echo "This message appears in console output"
   ```

4. **sh**: Execute shell commands
   ```groovy
   sh 'ls -la'
   sh '''
       echo "Multi-line"
       echo "shell commands"
   '''
   ```

5. **checkout scm**: Get code from source control
   ```groovy
   checkout scm  // Uses job's configured SCM
   ```

### Advanced Pipeline Features

#### Variables and Parameters
```groovy
node {
    def appName = 'MyApp'
    def version = '1.0.0'
    
    stage('Build') {
        echo "Building ${appName} version ${version}"
    }
}
```

#### Conditional Execution
```groovy
node {
    stage('Deploy') {
        if (env.BRANCH_NAME == 'main') {
            echo "Deploying to production"
        } else {
            echo "Deploying to staging"
        }
    }
}
```

#### Error Handling
```groovy
node {
    try {
        stage('Test') {
            sh 'gradle test'
        }
    } catch (Exception e) {
        currentBuild.result = 'FAILURE'
        echo "Test failed: ${e.getMessage()}"
    }
}
```

### Pipeline Best Practices

1. **Use Stages for Organization**: Break pipeline into logical stages
2. **Handle Errors Gracefully**: Use try-catch blocks
3. **Make Pipelines Idempotent**: Can be run multiple times safely
4. **Use Workspace Cleanup**: Keep workspace clean between builds
5. **Archive Important Artifacts**: Save build outputs
6. **Provide Clear Feedback**: Use descriptive echo statements

### Scripted vs Declarative Pipeline

| Aspect | Scripted Pipeline | Declarative Pipeline |
|--------|------------------|---------------------|
| Syntax | Groovy scripting | Structured YAML-like |
| Flexibility | Full programmatic control | Predefined structure |
| Learning Curve | Steeper | Gentler |
| Use Case | Complex workflows | Standard CI/CD |

---

## Troubleshooting {#troubleshooting}

### Common Issues and Quick Solutions

#### Issue 1: Gradle Wrapper Permission Denied
**Error**: `./gradlew: Permission denied`
**Solution**:
```bash
# On local machine:
chmod +x gradlew
git add gradlew
git commit -m "fix: Make gradlew executable"
git push origin main
```

#### Issue 2: Gradle Wrapper Not Found  
**Error**: `./gradlew: not found` or `script returned exit code 127`
**Root Cause**: Gradle wrapper files missing from repository
**Solution**: Re-add wrapper files:
```bash
# Create wrapper files (follow Step 5.1 instructions)
curl -o gradle/wrapper/gradle-wrapper.jar \
  https://github.com/gradle/gradle/raw/v8.3.0/gradle/wrapper/gradle-wrapper.jar
chmod +x gradlew
git add gradle/ gradlew gradlew.bat
git commit -m "fix: Add Gradle wrapper files"
git push origin main
```

#### Issue 3: Java Version Mismatch
**Error**: `Unsupported class file major version`
**Solution**: Configure Jenkins to use Java 17:
```bash
# On Jenkins server:
sudo systemctl edit jenkins
# Add these lines:
[Service]
Environment="JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64"

# Restart Jenkins
sudo systemctl restart jenkins
```

#### Issue 4: Git Branch Name Error
**Error**: `fatal: couldn't find remote ref refs/heads/maiin`
**Root Cause**: Typo in branch name (maiin vs main)
**Solution**:
1. Jenkins Dashboard → Your Job → Configure
2. Find "Branch Specifier" field
3. Change `*/maiin` to `*/main`
4. Save and rebuild

#### Issue 5: Repository Access Denied
**Error**: `Couldn't find any revision to build`
**Solutions**:
- Verify repository URL is correct
- Check repository is public or add credentials
- Ensure branch name is `main` not `master`

#### Issue 6: Test Compilation Failures
**Error**: Tests fail to compile or run
**Solution**: Verify JUnit dependency in build.gradle:
```gradle
dependencies {
    testImplementation 'org.junit.jupiter:junit-jupiter:5.9.2'
    testRuntimeOnly 'org.junit.platform:junit-platform-launcher'
}

test {
    useJUnitPlatform()
}
```

### Debugging Techniques

#### Enable Detailed Logging
Add this debug stage to your Jenkinsfile:
```groovy
stage('🐛 Debug') {
    echo "=== Debug Information ==="
    echo "Build Number: ${env.BUILD_NUMBER}"
    echo "Workspace: ${env.WORKSPACE}"
    echo "Node Name: ${env.NODE_NAME}"
    echo "Java Home: ${env.JAVA_HOME ?: 'Not set'}"
    
    sh '''
        echo "Current User: $(whoami)"
        echo "Java Version: $(java -version 2>&1 | head -n 1)"
        echo "Working Directory: $(pwd)"
        echo "Available Files:"
        ls -la
        echo "Gradle Wrapper Check:"
        ls -la gradlew gradle/wrapper/ 2>/dev/null || echo "Wrapper files missing"
    '''
}
```

#### Check Jenkins System Logs
```bash
# View Jenkins service logs
sudo journalctl -u jenkins -f

# View Jenkins application logs  
sudo tail -f /var/log/jenkins/jenkins.log

# Check Jenkins system information
# Go to: Jenkins → Manage Jenkins → System Information
```

### Performance Optimization

#### Pipeline Best Practices
1. **Clean Workspace Selectively**: Don't always use `deleteDir()`
2. **Use Parallel Stages**: Run independent tasks concurrently
3. **Cache Dependencies**: Reuse downloaded dependencies
4. **Limit Archive Size**: Only archive necessary artifacts

#### Parallel Execution Example
```groovy
stage('🔄 Parallel Tasks') {
    parallel {
        'Compile Main': {
            sh './gradlew compileJava'
        },
        'Compile Tests': {
            sh './gradlew compileTestJava'  
        },
        'Code Quality': {
            sh './gradlew checkstyleMain' // if using checkstyle
        }
    }
}
```

### Validation Checklist

Before running pipeline, verify:
- ✅ Java 17+ installed on Jenkins server
- ✅ Git repository is accessible 
- ✅ Gradle wrapper files exist and are executable
- ✅ Jenkinsfile syntax is valid Groovy
- ✅ Branch name matches in job configuration
- ✅ Required Jenkins plugins are installed

### Getting Help

#### Jenkins Resources
- **Official Documentation**: https://www.jenkins.io/doc/
- **Pipeline Syntax**: https://www.jenkins.io/doc/book/pipeline/syntax/
- **Plugin Directory**: https://plugins.jenkins.io/

#### Gradle Resources  
- **User Manual**: https://docs.gradle.org/current/userguide/userguide.html
- **Java Plugin**: https://docs.gradle.org/current/userguide/java_plugin.html

#### Community Support
- **Jenkins Community**: https://www.jenkins.io/chat/
- **Stack Overflow**: Tag questions with `jenkins` and `jenkins-pipeline`

---

## Congratulations! 🎉 You've Built a Complete CI/CD Pipeline!

### What You've Accomplished

✅ **Jenkins Installation**: Installed and configured Jenkins on Ubuntu with proper security  
✅ **Java Application**: Created a complete Java application with unit tests  
✅ **Build Automation**: Set up Gradle with wrapper for consistent builds  
✅ **Version Control**: Integrated Git/GitHub for source code management  
✅ **CI/CD Pipeline**: Wrote a comprehensive 8-stage scripted pipeline  
✅ **Automated Testing**: Implemented JUnit testing with result reporting  
✅ **Artifact Management**: Configured build artifact archiving and deployment  
✅ **Error Handling**: Added robust error handling and cleanup procedures  
✅ **Troubleshooting**: Learned to debug and resolve common pipeline issues  

### Pipeline Stages You Mastered
1. **🔄 Checkout**: Source code retrieval from GitHub
2. **🔍 Environment**: Build environment validation  
3. **📋 Build Info**: System information gathering
4. **🔨 Compile**: Java source code compilation
5. **🧪 Test**: Automated unit testing with JUnit
6. **📦 Build**: JAR file creation and packaging
7. **🚀 Run**: Application execution and validation
8. **📚 Archive**: Build artifact storage and cleanup

### Skills Developed
- **Jenkins Scripted Pipeline**: Groovy-based pipeline development
- **Build Automation**: Gradle build tool configuration and usage
- **Testing Strategy**: Unit testing integration in CI/CD pipelines  
- **Git Workflow**: Version control and collaborative development
- **Error Handling**: Pipeline debugging and troubleshooting
- **DevOps Practices**: Infrastructure as Code principles

---

## Next Steps: Expand Your CI/CD Knowledge 🚀

### Immediate Improvements
1. **Add Code Quality Checks**:
   ```groovy
   stage('📊 Code Quality') {
       sh './gradlew checkstyleMain'  // Code style checking
       sh './gradlew pmdMain'         // Static analysis
       sh './gradlew spotbugsMain'    // Bug detection
   }
   ```

2. **Implement Multi-Branch Pipeline**:
   - Create feature branches
   - Set up automatic PR builds
   - Configure branch-specific deployments

3. **Add Integration Tests**:
   ```groovy
   stage('🔗 Integration Tests') {
       sh './gradlew integrationTest'
       publishTestResults testResultsPattern: 'build/test-results/integrationTest/*.xml'
   }
   ```

### Advanced Pipeline Features
4. **Parallel Execution**:
   ```groovy
   stage('⚡ Parallel Tasks') {
       parallel {
           'Unit Tests': { sh './gradlew test' },
           'Code Quality': { sh './gradlew check' },
           'Security Scan': { sh './gradlew dependencyCheckAnalyze' }
       }
   }
   ```

5. **Conditional Deployment**:
   ```groovy
   stage('🚀 Deploy') {
       when { branch 'main' }
       steps {
           sh './gradlew deploy'
       }
   }
   ```

6. **Webhook Integration**: Set up automatic builds on Git push events

### Technology Expansions
7. **Container Integration**: Add Docker support for consistent environments
8. **Cloud Deployment**: Deploy to AWS, Azure, or GCP
9. **Monitoring Integration**: Add application performance monitoring
10. **Security Scanning**: Implement vulnerability scanning in pipeline

### Learning Path Recommendations

#### Beginner to Intermediate
- **Jenkins Declarative Pipeline**: Learn YAML-based pipeline syntax
- **Docker Integration**: Containerize your Java application  
- **Database Integration**: Add database connectivity and migration
- **API Development**: Convert to REST API with Spring Boot

#### Intermediate to Advanced  
- **Kubernetes Deployment**: Deploy to Kubernetes clusters
- **Infrastructure as Code**: Use Terraform or CloudFormation
- **Monitoring Stack**: Implement ELK stack or Prometheus/Grafana
- **GitOps**: Implement ArgoCD or Flux for deployment automation

---

## Additional Learning Resources 📚

### Official Documentation
- **[Jenkins Pipeline Handbook](https://www.jenkins.io/doc/book/pipeline/)**: Comprehensive pipeline guide
- **[Gradle User Guide](https://docs.gradle.org/current/userguide/userguide.html)**: Build automation mastery
- **[JUnit 5 Documentation](https://junit.org/junit5/docs/current/user-guide/)**: Testing framework details

### Hands-On Tutorials
- **[Jenkins Tutorial for Beginners](https://www.jenkins.io/doc/tutorials/)**: Step-by-step learning
- **[Gradle Build Scans](https://gradle.com/build-scans/)**: Advanced build optimization
- **[Spring Boot with Jenkins](https://spring.io/guides/gs/spring-boot/)**: Enterprise Java development

### Community and Support
- **[Jenkins Community Chat](https://www.jenkins.io/chat/)**: Real-time help and discussion  
- **[Stack Overflow - Jenkins](https://stackoverflow.com/questions/tagged/jenkins)**: Q&A community
- **[GitHub Jenkins Examples](https://github.com/jenkinsci/pipeline-examples)**: Real-world pipeline examples

---

## Certificate of Completion 🏆

**You have successfully completed the Jenkins Scripted Pipeline Lab Exercise!**

**Skills Demonstrated**:
- Jenkins installation and configuration
- Java application development with testing
- CI/CD pipeline creation and management  
- Build automation with Gradle
- Git/GitHub integration
- Error handling and troubleshooting

**Ready for**: Intermediate DevOps engineering roles, CI/CD pipeline development, and advanced Jenkins administration.

---

**Keep building, keep learning, and happy automating!** 🚀✨

*Remember: The best way to master DevOps is through hands-on practice. Continue experimenting with your pipeline, try new features, and don't be afraid to break things – that's how you learn!*