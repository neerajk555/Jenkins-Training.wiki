# Jenkins Scripted Pipeline Lab Exercise - Your First CI/CD Pipeline

## Table of Contents
1. [Introduction to Jenkins Scripted Pipeline](#introduction)
2. [Prerequisites](#prerequisites)
3. [Project Structure](#project-structure)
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
- **Jenkinsfile**: Contains the pipeline script
- **Stages**: Logical groupings of steps (Build, Test, Deploy)
- **Steps**: Individual tasks within stages
- **Agents**: Where the pipeline runs (master, slaves, docker containers)

---

## Prerequisites {#prerequisites}

Before starting this lab, ensure you have:

✅ **Ubuntu System** (18.04 or later recommended)  
✅ **Java 17 installed** (OpenJDK or Oracle JDK)  
✅ **Git installed**  
✅ **GitHub account**  
✅ **Basic command line knowledge**  
✅ **Text editor** (nano, vim, or VS Code)

### Verify Your Setup:

```bash
# Check Java version
java -version

# Check Git version
git --version

# Check if curl is available
curl --version
```

Expected output for Java should show version 17.x.x

---

## Project Structure {#project-structure}

Our basic project will have this structure:

```
jenkins-pipeline-lab/
├── Jenkinsfile                 # Pipeline script (heart of our CI/CD)
├── README.md                   # Project documentation
├── src/
│   └── HelloWorld.java        # Simple Java application
├── test/
│   └── HelloWorldTest.java    # Basic unit test
└── build.gradle               # Build configuration (using Gradle)
```

### File Descriptions:

- **Jenkinsfile**: Contains our scripted pipeline code
- **HelloWorld.java**: Simple Java application that prints "Hello, Jenkins!"
- **HelloWorldTest.java**: Basic JUnit test to verify our application
- **build.gradle**: Gradle build script for compiling and testing
- **README.md**: Project documentation

---

## Step-by-Step Lab Exercise {#lab-exercise}

### Step 1: Install Jenkins on Ubuntu

#### 1.1 Update System Packages
```bash
sudo apt update
sudo apt upgrade -y
```
**Explanation**: Updates package lists and upgrades existing packages to ensure system security and compatibility.

#### 1.2 Install Jenkins
```bash
# Add Jenkins repository key
curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key | sudo tee \
  /usr/share/keyrings/jenkins-keyring.asc > /dev/null

# Add Jenkins repository
echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null

# Update package list and install Jenkins
sudo apt update
sudo apt install jenkins -y
```
**Explanation**: Downloads and installs Jenkins from the official repository. The GPG key ensures package authenticity.

#### 1.3 Start and Enable Jenkins
```bash
# Start Jenkins service
sudo systemctl start jenkins

# Enable Jenkins to start on boot
sudo systemctl enable jenkins

# Check Jenkins status
sudo systemctl status jenkins
```
**Explanation**: Starts Jenkins service and configures it to automatically start when the system boots.

#### 1.4 Configure Firewall (if UFW is enabled)
```bash
# Check if UFW is active
sudo ufw status

# If active, allow Jenkins port
sudo ufw allow 8080
```
**Explanation**: Jenkins runs on port 8080 by default. This opens the firewall to allow access.

### Step 2: Initial Jenkins Setup

#### 2.1 Access Jenkins Web Interface
Open your web browser and navigate to:
```
http://localhost:8080
```
**Or if accessing remotely:**
```
http://YOUR_SERVER_IP:8080
```

#### 2.2 Unlock Jenkins
```bash
# Get the initial admin password
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```
**Explanation**: Jenkins generates a random password during installation for security. Copy this password and paste it in the web interface.

#### 2.3 Install Suggested Plugins
- Click "Install suggested plugins"
- Wait for installation to complete (5-10 minutes)

**Explanation**: Installs essential plugins including Git integration, pipeline support, and build tools.

#### 2.4 Create Admin User
Fill in the form with:
- Username: `admin`
- Password: `your_secure_password`
- Confirm password: `your_secure_password`
- Full name: `Jenkins Administrator`
- Email: `your_email@example.com`

#### 2.5 Jenkins URL Configuration
Accept the default URL: `http://localhost:8080`

### Step 3: Install Required Plugins

#### 3.1 Navigate to Plugin Manager
- Go to "Manage Jenkins" → "Manage Plugins"
- Click "Available" tab

#### 3.2 Install Additional Plugins
Search and install:
- ✅ **Pipeline**: For pipeline support
- ✅ **Git**: For Git integration
- ✅ **GitHub**: For GitHub integration
- ✅ **Gradle**: For Gradle build support

**Explanation**: These plugins extend Jenkins functionality to work with our tech stack.

### Step 4: Create GitHub Repository

#### 4.1 Create New Repository on GitHub
1. Go to [GitHub.com](https://github.com)
2. Click "New repository"
3. Repository name: `jenkins-pipeline-lab`
4. Description: `My first Jenkins scripted pipeline`
5. Set to **Public**
6. Initialize with README: ✅
7. Click "Create repository"

#### 4.2 Clone Repository Locally
```bash
# Navigate to your workspace
cd ~

# Clone the repository
git clone https://github.com/YOUR_USERNAME/jenkins-pipeline-lab.git

# Navigate to project directory
cd jenkins-pipeline-lab
```
**Replace `YOUR_USERNAME` with your actual GitHub username.**

### Step 5: Create Project Files

#### 5.1 Create Directory Structure
```bash
# Create source directories
mkdir -p src test

# Create build file
touch build.gradle
```

#### 5.2 Create HelloWorld.java
```bash
nano src/HelloWorld.java
```

Add the following content:
```java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello, Jenkins! This is my first scripted pipeline.");
        System.out.println("Pipeline executed successfully on: " + java.time.LocalDateTime.now());
    }
    
    public String getMessage() {
        return "Hello, Jenkins!";
    }
}
```

**Explanation**: Simple Java class with a main method for execution and a getMessage method for testing.

#### 5.3 Create HelloWorldTest.java
```bash
nano test/HelloWorldTest.java
```

Add the following content:
```java
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

public class HelloWorldTest {
    
    @Test
    public void testGetMessage() {
        HelloWorld hello = new HelloWorld();
        String expected = "Hello, Jenkins!";
        String actual = hello.getMessage();
        assertEquals(expected, actual, "Message should match expected value");
    }
    
    @Test
    public void testMessageNotNull() {
        HelloWorld hello = new HelloWorld();
        assertNotNull(hello.getMessage(), "Message should not be null");
    }
}
```

**Explanation**: JUnit tests to verify our application works correctly. Tests are crucial for CI/CD pipelines.

#### 5.4 Create build.gradle
```bash
nano build.gradle
```

Add the following content:
```gradle
plugins {
    id 'java'
    id 'application'
}

repositories {
    mavenCentral()
}

dependencies {
    testImplementation 'org.junit.jupiter:junit-jupiter:5.9.2'
    testRuntimeOnly 'org.junit.platform:junit-platform-launcher'
}

application {
    mainClass = 'HelloWorld'
}

test {
    useJUnitPlatform()
}

tasks.named('test') {
    useJUnitPlatform()
}

// Custom task to display build info
task buildInfo {
    doLast {
        println "Building Jenkins Pipeline Lab"
        println "Java Version: ${System.getProperty('java.version')}"
        println "Gradle Version: ${gradle.gradleVersion}"
        println "Build Time: ${new Date()}"
    }
}
```

**Explanation**: Gradle build script that defines dependencies, configures testing, and sets up the application.

#### 5.5 Create Jenkinsfile (Scripted Pipeline)
```bash
nano Jenkinsfile
```

Add the following scripted pipeline:
```groovy
node {
    // Define variables
    def gitRepo = 'https://github.com/YOUR_USERNAME/jenkins-pipeline-lab.git'
    def buildNumber = env.BUILD_NUMBER
    def workspace = env.WORKSPACE
    
    try {
        // Stage 1: Checkout Source Code
        stage('Checkout') {
            echo "🔄 Starting Pipeline Build #${buildNumber}"
            echo "📁 Workspace: ${workspace}"
            echo "🌐 Checking out code from GitHub..."
            
            // Clean workspace before checkout
            deleteDir()
            
            // Checkout code from GitHub
            checkout scm
            
            echo "✅ Code checkout completed successfully"
        }
        
        // Stage 2: Build Information
        stage('Build Info') {
            echo "📋 Gathering build information..."
            
            // Display environment information
            sh '''
                echo "=== Build Environment ==="
                echo "Java Version: $(java -version 2>&1 | head -n 1)"
                echo "Current Directory: $(pwd)"
                echo "Available Files:"
                ls -la
                echo "========================="
            '''
            
            // Run Gradle build info task
            sh './gradlew buildInfo'
            
            echo "✅ Build information gathered"
        }
        
        // Stage 3: Compile Application
        stage('Compile') {
            echo "🔨 Compiling Java application..."
            
            // Make gradlew executable
            sh 'chmod +x gradlew'
            
            // Compile the code
            sh './gradlew compileJava'
            
            echo "✅ Compilation completed successfully"
        }
        
        // Stage 4: Run Tests
        stage('Test') {
            echo "🧪 Running unit tests..."
            
            // Run tests
            sh './gradlew test'
            
            // Publish test results
            publishTestResults testResultsPattern: 'build/test-results/test/*.xml'
            
            echo "✅ All tests passed successfully"
        }
        
        // Stage 5: Build Application
        stage('Build') {
            echo "📦 Building application..."
            
            // Build the application
            sh './gradlew build'
            
            echo "✅ Build completed successfully"
        }
        
        // Stage 6: Run Application
        stage('Run Application') {
            echo "🚀 Running the application..."
            
            // Run the application
            sh './gradlew run'
            
            echo "✅ Application executed successfully"
        }
        
        // Stage 7: Archive Artifacts
        stage('Archive') {
            echo "📚 Archiving build artifacts..."
            
            // Archive the built JAR files
            archiveArtifacts artifacts: 'build/libs/*.jar', fingerprint: true
            
            echo "✅ Artifacts archived successfully"
        }
        
    } catch (Exception e) {
        // Handle any errors
        currentBuild.result = 'FAILURE'
        echo "❌ Pipeline failed with error: ${e.getMessage()}"
        throw e
    } finally {
        // Cleanup stage - always runs
        stage('Cleanup') {
            echo "🧹 Performing cleanup..."
            echo "Pipeline Status: ${currentBuild.result ?: 'SUCCESS'}"
            echo "Build Duration: ${currentBuild.durationString}"
            echo "✅ Cleanup completed"
        }
    }
}
```

**Important**: Replace `YOUR_USERNAME` with your actual GitHub username.

#### 5.6 Update README.md
```bash
nano README.md
```

Replace content with:
```markdown
# Jenkins Pipeline Lab

This is a basic Java application demonstrating Jenkins Scripted Pipeline.

## Project Structure
- `src/HelloWorld.java` - Main application
- `test/HelloWorldTest.java` - Unit tests
- `Jenkinsfile` - Jenkins scripted pipeline
- `build.gradle` - Gradle build configuration

## Running Locally
```bash
./gradlew run
```

## Running Tests
```bash
./gradlew test
```
```

### Step 6: Commit and Push Code

#### 6.1 Add Files to Git
```bash
# Add all files
git add .

# Check status
git status
```

#### 6.2 Commit Changes
```bash
git commit -m "Initial commit: Add Java app with Jenkins scripted pipeline"
```

#### 6.3 Push to GitHub
```bash
git push origin main
```

**Explanation**: Commits your code to version control and pushes it to GitHub, making it available for Jenkins to access.

### Step 7: Create Jenkins Pipeline Job

#### 7.1 Create New Job
1. Go to Jenkins dashboard
2. Click "New Item"
3. Enter name: `jenkins-pipeline-lab`
4. Select "Pipeline"
5. Click "OK"

#### 7.2 Configure Pipeline
1. **Description**: `My first Jenkins scripted pipeline lab`
2. **GitHub project**: Check this box
   - Project url: `https://github.com/YOUR_USERNAME/jenkins-pipeline-lab`

#### 7.3 Pipeline Configuration
1. **Definition**: Pipeline script from SCM
2. **SCM**: Git
3. **Repository URL**: `https://github.com/YOUR_USERNAME/jenkins-pipeline-lab.git`
4. **Branch Specifier**: `*/main`
5. **Script Path**: `Jenkinsfile`
6. Click "Save"

**Explanation**: Configures Jenkins to automatically fetch your pipeline script from GitHub repository.

### Step 8: Setup Gradle for Jenkins

**Important Decision**: You have two options for handling Gradle in Jenkins. Choose the approach that works best for your setup.

#### 8.1 Option A: Use Gradle Wrapper (Recommended ✅)

The Gradle wrapper is the **preferred approach** because:
- ✅ Ensures consistent Gradle version across environments
- ✅ No need to install Gradle on Jenkins server
- ✅ Self-contained and version-controlled
- ✅ Industry best practice

**Steps to add Gradle wrapper:**

```bash
# Method 1: If you have Gradle installed locally
# In your project directory on your local machine
gradle wrapper --gradle-version 8.3

# Method 2: If you don't have Gradle locally, create wrapper manually
# Download gradle-wrapper.jar and create wrapper files
mkdir -p gradle/wrapper
```

**For Method 2 (Manual wrapper creation):**

Create `gradle/wrapper/gradle-wrapper.properties`:
```properties
distributionBase=GRADLE_USER_HOME
distributionPath=wrapper/dists
distributionUrl=https\://services.gradle.org/distributions/gradle-8.3-bin.zip
zipStoreBase=GRADLE_USER_HOME
zipStorePath=wrapper/dists
```

Create `gradlew` (Linux/Mac):
```bash
#!/bin/sh
exec java -jar "$(dirname "$0")/gradle/wrapper/gradle-wrapper.jar" "$@"
```

Create `gradlew.bat` (Windows):
```batch
@echo off
java -jar "%~dp0gradle\wrapper\gradle-wrapper.jar" %*
```

**Make gradlew executable and commit:**
```bash
# Make executable
chmod +x gradlew

# Add wrapper files to git
git add gradle/ gradlew gradlew.bat
git commit -m "Add Gradle wrapper for consistent builds"
git push origin main
```

**Explanation**: The wrapper downloads and uses the specified Gradle version automatically, ensuring consistency across all environments.

#### 8.2 Option B: Install Gradle Globally on Jenkins Server

**When to use this approach:**
- You prefer global installation
- Multiple projects will use the same Gradle version
- You want to avoid wrapper files in your repository

**Installation steps:**
```bash
# Connect to your Jenkins server (Ubuntu)
# Update package lists
sudo apt update

# Install Gradle
sudo apt install gradle -y

# Verify installation
gradle --version

# Check Java compatibility
java -version
```

**Expected output:**
```
Gradle 7.4.2

Build time:   2022-03-31 15:25:29 UTC
Revision:     540473b8118064efcc264694cbcaa4b677f61041

Kotlin:       1.5.31
Groovy:       3.0.9
Ant:          Apache Ant(TM) version 1.10.11 compiled on July 10 2021
JVM:          17.0.2 (Eclipse Adoptium 17.0.2+8)
OS:           Linux 5.4.0-104-generic amd64
```

#### 8.3 Verification and Testing

**Test your chosen approach:**

**For Gradle Wrapper (Option A):**
```bash
# In your project directory
./gradlew --version
./gradlew tasks
```

**For Global Gradle (Option B):**
```bash
# Test global installation
gradle --version
gradle tasks
```

#### 8.4 Update Your Pipeline Based on Choice

**If using Gradle Wrapper (Option A):**
Your Jenkinsfile should use `./gradlew` (which it already does):
```groovy
sh './gradlew buildInfo'
sh './gradlew compileJava'
sh './gradlew test'
sh './gradlew build'
sh './gradlew run'
```

**If using Global Gradle (Option B):**
Update your Jenkinsfile to use `gradle`:
```groovy
sh 'gradle buildInfo'
sh 'gradle compileJava'
sh 'gradle test'
sh 'gradle build'
sh 'gradle run'
```

#### 8.5 Troubleshooting Gradle Setup

**Common Issue 1**: Permission denied on gradlew
```bash
# Solution: Make gradlew executable
chmod +x gradlew
```

**Common Issue 2**: Gradle wrapper not found
```bash
# Check if wrapper files exist
ls -la gradle/wrapper/
ls -la gradlew

# If missing, re-create wrapper or use global installation
```

**Common Issue 3**: Java version mismatch
```bash
# Check Java version Jenkins is using
which java
java -version

# Ensure Jenkins uses Java 17
sudo systemctl edit jenkins
# Add: Environment="JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64"
```

**Recommendation for This Lab**: Start with **Option A (Gradle Wrapper)** as it's more reliable and doesn't require server-level changes.

### Step 9: Run Your First Pipeline

#### 9.1 Trigger Build
1. Go to your pipeline job
2. Click "Build Now"
3. Watch the build in progress

#### 9.2 Monitor Pipeline Execution
- Click on the build number (e.g., #1)
- Click "Console Output" to see real-time logs
- Observe each stage execution

#### 9.3 Expected Output
You should see:
```
Started by user admin
Running in Durability level: MAX_SURVIVABILITY
[Pipeline] Start of Pipeline
[Pipeline] node
Running on Jenkins in /var/lib/jenkins/workspace/jenkins-pipeline-lab
[Pipeline] {
[Pipeline] stage
[Pipeline] { (Checkout)
[Pipeline] echo
🔄 Starting Pipeline Build #1
...
[Pipeline] } //stage
[Pipeline] End of Pipeline
Finished: SUCCESS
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

### Common Issues and Solutions

#### Issue 1: Permission Denied on gradlew
**Error**: `Permission denied: ./gradlew`

**Solution**:
```groovy
stage('Make Executable') {
    sh 'chmod +x gradlew'
}
```

#### Issue 2: Java Version Mismatch
**Error**: `Unsupported class file major version`

**Solution**: Ensure Jenkins uses Java 17
```bash
# Check Jenkins Java version
sudo systemctl edit jenkins

# Add:
[Service]
Environment="JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64"
```

#### Issue 3: Git Checkout Fails - Branch Name Typo
**Error**: 
```
fatal: couldn't find remote ref refs/heads/maiin
GitException: Command "git fetch --tags --force --progress --prune -- origin +refs/heads/maiin:refs/remotes/origin/maiin" returned status code 128
```

**Root Cause**: Typo in branch name configuration (e.g., `maiin` instead of `main`)

**Solution**: 
1. Go to your Jenkins job configuration
2. Scroll down to "Pipeline" section
3. Check "Branch Specifier" field
4. Correct the branch name from `*/maiin` to `*/main`
5. Click "Save"

**Step-by-step fix:**
- Jenkins Dashboard → Your Job → Configure
- Under "Pipeline" section, find "Branch Specifier"
- Change `*/maiin` to `*/main`
- Save and rebuild

#### Issue 4: Git Checkout Fails - General
**Error**: `Couldn't find any revision to build`

**Solution**: Check repository URL and branch name in job configuration.

#### Issue 5: Gradle Wrapper Not Found
**Error**: 
```
./gradlew buildInfo
./gradlew: not found
script returned exit code 127
```

**Root Cause**: The Gradle wrapper (`gradlew` file) is missing from your repository.

**Solution Options:**

**Option A: Add Gradle Wrapper to Repository (Recommended)**
```bash
# On your local machine, in project directory
# If you have Gradle installed:
gradle wrapper --gradle-version 8.3

# Or create manually (if no Gradle installed):
mkdir -p gradle/wrapper

# Create gradle/wrapper/gradle-wrapper.properties
cat > gradle/wrapper/gradle-wrapper.properties << 'EOF'
distributionBase=GRADLE_USER_HOME
distributionPath=wrapper/dists
distributionUrl=https\://services.gradle.org/distributions/gradle-8.3-bin.zip
zipStoreBase=GRADLE_USER_HOME
zipStorePath=wrapper/dists
EOF

# Create gradlew script
cat > gradlew << 'EOF'
#!/bin/sh
exec java -jar "$(dirname "$0")/gradle/wrapper/gradle-wrapper.jar" "$@"
EOF

# Make executable
chmod +x gradlew

# Download gradle-wrapper.jar
curl -o gradle/wrapper/gradle-wrapper.jar https://github.com/gradle/gradle/raw/v8.3.0/gradle/wrapper/gradle-wrapper.jar

# Commit and push
git add gradle/ gradlew
git commit -m "Add Gradle wrapper"
git push origin main
```

**Option B: Use Global Gradle Installation**
Install Gradle on Jenkins server and update Jenkinsfile:
```bash
# On Jenkins server
sudo apt update
sudo apt install gradle -y
```

Then update your Jenkinsfile to use `gradle` instead of `./gradlew`:
```groovy
sh 'gradle buildInfo'
sh 'gradle compileJava'
sh 'gradle test'
sh 'gradle build'
sh 'gradle run'
```

#### Issue 6: Gradle Command Not Found (General)
**Error**: `gradle: command not found`

**Solution**: Install Gradle wrapper or global Gradle installation.

#### Issue 7: Build Fails with Test Errors
**Error**: Tests failing in pipeline but work locally

**Solution**: Check test dependencies in `build.gradle`:
```gradle
dependencies {
    testImplementation 'org.junit.jupiter:junit-jupiter:5.9.2'
}

test {
    useJUnitPlatform()
}
```

### Debugging Pipeline Issues

#### Enable Verbose Logging
```groovy
node {
    stage('Debug') {
        echo "Build Number: ${env.BUILD_NUMBER}"
        echo "Workspace: ${env.WORKSPACE}"
        echo "Node Name: ${env.NODE_NAME}"
        
        sh '''
            echo "Current User: $(whoami)"
            echo "Java Version: $(java -version)"
            echo "Current Directory: $(pwd)"
            ls -la
        '''
    }
}
```

#### Check Jenkins Logs
```bash
# View Jenkins logs
sudo tail -f /var/log/jenkins/jenkins.log

# Check system logs
sudo journalctl -u jenkins -f
```

### Performance Tips

1. **Use Parallel Stages** for independent tasks
2. **Cache Dependencies** when possible
3. **Clean Workspace** selectively
4. **Use Specific Agents** for better resource utilization

---

## Congratulations! 🎉

You've successfully completed your first Jenkins Scripted Pipeline lab! You've learned:

✅ How to install and configure Jenkins on Ubuntu  
✅ How to create a basic Java project structure  
✅ How to write a comprehensive scripted pipeline  
✅ How to integrate Jenkins with GitHub  
✅ How to handle different pipeline stages  
✅ How to debug and troubleshoot pipeline issues  

### Next Steps

1. **Experiment with Pipeline**: Try modifying stages and adding new ones
2. **Add More Tests**: Create additional test cases
3. **Explore Plugins**: Install and use additional Jenkins plugins
4. **Learn Declarative Pipeline**: Compare with scripted approach
5. **Set Up Webhooks**: Trigger builds automatically on code changes
6. **Add Deployment Stages**: Deploy to staging/production environments

### Additional Resources

- [Jenkins Official Documentation](https://www.jenkins.io/doc/)
- [Pipeline Syntax Reference](https://www.jenkins.io/doc/book/pipeline/syntax/)
- [Groovy Language Guide](https://groovy-lang.org/documentation.html)
- [Gradle User Manual](https://docs.gradle.org/current/userguide/userguide.html)

Happy CI/CD automation! 🚀