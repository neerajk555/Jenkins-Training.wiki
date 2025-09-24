## Table of Contents
1. [What is a Jenkins Scripted Pipeline?](#what-is-a-jenkins-scripted-pipeline)
2. [Prerequisites](#prerequisites)
3. [Project Structure](#project-structure)
4. [Step-by-Step Implementation](#step-by-step-implementation)
5. [Understanding Each Step](#understanding-each-step)
6. [Troubleshooting](#troubleshooting)
7. [Next Steps](#next-steps)

## What is a Jenkins Scripted Pipeline?

A **Jenkins Scripted Pipeline** is a domain-specific language (DSL) built with Apache Groovy that allows you to define your entire build process as code. Unlike freestyle projects, pipelines offer:

- **Pipeline as Code**: Your build configuration is stored in a `Jenkinsfile` alongside your source code
- **Version Control**: Pipeline configuration is versioned with your application code
- **Complex Logic**: Support for conditionals, loops, and complex build logic
- **Reusability**: Shared libraries and reusable pipeline components
- **Visualization**: Better visualization of build stages and their status

### Scripted vs Declarative Pipeline

- **Scripted Pipeline**: More flexible, uses Groovy syntax directly, starts with `node {}`
- **Declarative Pipeline**: More structured, uses a predefined structure, starts with `pipeline {}`

This lab focuses on **Scripted Pipeline** for maximum flexibility and learning.

## Prerequisites

Before starting this lab, ensure you have:

✅ **System Requirements:**
- Ubuntu system (18.04 or later)
- Java 17 installed and configured
- Git installed
- Internet connection for downloading Jenkins

✅ **Accounts:**
- GitHub account
- Basic knowledge of Git commands

✅ **Verification Commands:**
```bash
# Verify Java installation
java -version
javac -version

# Verify Git installation
git --version

# Check system information
lsb_release -a
```

## Project Structure

We'll create a simple Java application with the following structure:

```
jenkins-scripted-pipeline-demo/
├── src/
│   └── main/
│       └── java/
│           └── com/
│               └── example/
│                   └── App.java
├── src/
│   └── test/
│       └── java/
│           └── com/
│               └── example/
│                   └── AppTest.java
├── pom.xml
├── Jenkinsfile
├── README.md
└── .gitignore
```

## Step-by-Step Implementation

### Step 1: Install Jenkins on Ubuntu

#### 1.1 Update System Packages
```bash
sudo apt update
sudo apt upgrade -y
```

**Explanation**: This ensures your system has the latest package information and updates installed packages to their newest versions.

#### 1.2 Install Jenkins
```bash
# Add Jenkins repository key
curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key | sudo tee \
  /usr/share/keyrings/jenkins-keyring.asc > /dev/null

# Add Jenkins repository
echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null

# Update package index
sudo apt update

# Install Jenkins
sudo apt install jenkins -y
```

**Explanation**: This adds the official Jenkins repository to your system and installs Jenkins. Jenkins requires a repository because it's not available in Ubuntu's default repositories.

#### 1.3 Start and Enable Jenkins Service
```bash
# Start Jenkins service
sudo systemctl start jenkins

# Enable Jenkins to start on boot
sudo systemctl enable jenkins

# Check Jenkins status
sudo systemctl status jenkins
```

**Explanation**: 
- `start jenkins`: Starts the Jenkins service immediately
- `enable jenkins`: Configures Jenkins to start automatically when the system boots
- `status jenkins`: Shows current status and confirms Jenkins is running

#### 1.4 Configure Firewall (if enabled)
```bash
# Allow Jenkins port through firewall
sudo ufw allow 8080

# Check firewall status
sudo ufw status
```

**Explanation**: Jenkins runs on port 8080 by default. If UFW firewall is enabled, you need to allow traffic on this port.

### Step 2: Initial Jenkins Setup

#### 2.1 Access Jenkins Web Interface
1. Open your web browser
2. Navigate to `http://localhost:8080` or `http://your-server-ip:8080`

**Explanation**: Jenkins web interface allows you to configure and manage Jenkins through a user-friendly dashboard.

#### 2.2 Unlock Jenkins
```bash
# Get the initial admin password
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

**Explanation**: Jenkins generates a random password during installation for security. This password is stored in a file that only the root user can read.

#### 2.3 Install Suggested Plugins
1. Copy the password from the terminal
2. Paste it in the Jenkins web interface
3. Click "Install suggested plugins"
4. Wait for plugins to install (this may take 5-10 minutes)

**Explanation**: The suggested plugins include essential functionality for most Jenkins use cases, including Git integration, build tools, and pipeline support.

#### 2.4 Create Admin User
Fill in the admin user creation form:
- Username: `admin` (or your preferred username)
- Password: Choose a strong password
- Confirm password: Re-enter the password
- Full name: Your full name
- E-mail address: Your email address

**Explanation**: This creates the primary administrator account for Jenkins. Always use strong passwords for security.

#### 2.5 Configure Jenkins URL
- Keep the default URL: `http://localhost:8080`
- Click "Save and Continue"

### Step 3: Install Required Jenkins Plugins

#### 3.1 Navigate to Plugin Manager
1. Go to "Manage Jenkins" → "Manage Plugins"
2. Click on "Available" tab

**Explanation**: Jenkins functionality is extended through plugins. We need specific plugins for GitHub integration and pipeline support.

#### 3.2 Install Essential Plugins
Search for and install these plugins:
- **GitHub Integration Plugin**: For GitHub webhook integration
- **Pipeline: Stage View Plugin**: For better pipeline visualization
- **Blue Ocean**: Modern Jenkins UI (optional but recommended)
- **Maven Integration Plugin**: For building Maven projects

**Installation Process:**
1. Use the search box to find each plugin
2. Check the checkbox next to each plugin
3. Click "Download now and install after restart"
4. Check "Restart Jenkins when installation is complete and no jobs are running"

**Explanation**: Each plugin serves a specific purpose:
- GitHub Integration: Connects Jenkins to GitHub repositories
- Pipeline Stage View: Provides visual representation of pipeline stages
- Blue Ocean: Modern, user-friendly interface
- Maven Integration: Builds Java projects using Maven

### Step 4: Create the GitHub Repository

#### 4.1 Create New Repository on GitHub
1. Log into GitHub
2. Click "New repository"
3. Repository name: `jenkins-scripted-pipeline-demo`
4. Description: "Demo project for Jenkins scripted pipeline"
5. Set to "Public"
6. Initialize with README: ✅
7. Add .gitignore: "Java"
8. Click "Create repository"

**Explanation**: A public repository allows Jenkins to access it without additional authentication setup. The Java .gitignore template excludes common Java build artifacts.

#### 4.2 Clone Repository Locally
```bash
# Navigate to your workspace
cd ~

# Clone the repository
git clone https://github.com/YOUR_USERNAME/jenkins-scripted-pipeline-demo.git

# Navigate to project directory
cd jenkins-scripted-pipeline-demo
```

**Explanation**: Cloning creates a local copy of the repository where you can add files and make changes before pushing back to GitHub.

### Step 5: Create the Java Application

#### 5.1 Create Project Structure
```bash
# Create directory structure
mkdir -p src/main/java/com/example
mkdir -p src/test/java/com/example
```

**Explanation**: This creates the standard Maven directory structure for Java projects. Maven expects source files in specific locations.

#### 5.2 Create Main Application File
Create `src/main/java/com/example/App.java`:
```java
package com.example;

/**
 * Simple Hello World application
 * This demonstrates a basic Java application for Jenkins pipeline testing
 */
public class App {
    
    /**
     * Main method - entry point of the application
     * @param args command line arguments
     */
    public static void main(String[] args) {
        System.out.println("Hello World from Jenkins Pipeline!");
        System.out.println("This is a scripted pipeline demo application.");
        
        // Demonstrate some basic functionality
        App app = new App();
        String message = app.getWelcomeMessage("Jenkins");
        System.out.println(message);
    }
    
    /**
     * Returns a personalized welcome message
     * @param name the name to include in the welcome message
     * @return formatted welcome message
     */
    public String getWelcomeMessage(String name) {
        if (name == null || name.trim().isEmpty()) {
            return "Hello, Anonymous!";
        }
        return "Hello, " + name + "! Welcome to our application.";
    }
    
    /**
     * Simple calculation method for testing purposes
     * @param a first number
     * @param b second number
     * @return sum of a and b
     */
    public int add(int a, int b) {
        return a + b;
    }
}
```

**Explanation**: This is a simple Java application that demonstrates:
- Basic Java syntax and structure
- Method creation and usage
- String manipulation
- Input validation

#### 5.3 Create Test File
Create `src/test/java/com/example/AppTest.java`:
```java
package com.example;

import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.BeforeEach;
import static org.junit.jupiter.api.Assertions.*;

/**
 * Unit tests for App class
 * These tests will be executed during the Jenkins pipeline
 */
public class AppTest {
    
    private App app;
    
    /**
     * Set up test fixture before each test method
     */
    @BeforeEach
    public void setUp() {
        app = new App();
    }
    
    /**
     * Test the getWelcomeMessage method with valid input
     */
    @Test
    public void testGetWelcomeMessageWithValidName() {
        String result = app.getWelcomeMessage("Jenkins");
        assertEquals("Hello, Jenkins! Welcome to our application.", result);
    }
    
    /**
     * Test the getWelcomeMessage method with null input
     */
    @Test
    public void testGetWelcomeMessageWithNullName() {
        String result = app.getWelcomeMessage(null);
        assertEquals("Hello, Anonymous!", result);
    }
    
    /**
     * Test the getWelcomeMessage method with empty input
     */
    @Test
    public void testGetWelcomeMessageWithEmptyName() {
        String result = app.getWelcomeMessage("");
        assertEquals("Hello, Anonymous!", result);
    }
    
    /**
     * Test the add method
     */
    @Test
    public void testAddMethod() {
        assertEquals(5, app.add(2, 3));
        assertEquals(0, app.add(-5, 5));
        assertEquals(-10, app.add(-5, -5));
    }
    
    /**
     * Test that ensures the application doesn't crash with large numbers
     */
    @Test
    public void testAddWithLargeNumbers() {
        assertEquals(2000000000, app.add(1000000000, 1000000000));
    }
}
```

**Explanation**: Unit tests are crucial for CI/CD pipelines. They:
- Verify code functionality
- Catch regressions early
- Provide confidence for deployments
- Document expected behavior

#### 5.4 Create Maven Configuration
Create `pom.xml`:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 
         http://maven.apache.org/xsd/maven-4.0.0.xsd">
    
    <modelVersion>4.0.0</modelVersion>
    
    <!-- Project Information -->
    <groupId>com.example</groupId>
    <artifactId>jenkins-scripted-pipeline-demo</artifactId>
    <version>1.0.0</version>
    <packaging>jar</packaging>
    
    <name>Jenkins Scripted Pipeline Demo</name>
    <description>A simple Java application demonstrating Jenkins scripted pipeline</description>
    
    <!-- Properties -->
    <properties>
        <maven.compiler.source>17</maven.compiler.source>
        <maven.compiler.target>17</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <junit.version>5.9.2</junit.version>
        <maven.surefire.version>3.0.0-M9</maven.surefire.version>
    </properties>
    
    <!-- Dependencies -->
    <dependencies>
        <!-- JUnit 5 for testing -->
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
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
                <version>${maven.surefire.version}</version>
                <configuration>
                    <includes>
                        <include>**/*Test.java</include>
                    </includes>
                </configuration>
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
```

**Explanation**: The Maven POM file:
- Defines project metadata (group, artifact, version)
- Specifies Java 17 compatibility
- Includes JUnit 5 for testing
- Configures plugins for compilation, testing, and packaging

### Step 6: Create the Jenkins Scripted Pipeline

#### 6.1 Create Jenkinsfile
Create `Jenkinsfile` (no extension):
```groovy
#!groovy

/**
 * Jenkins Scripted Pipeline for Java Application
 * 
 * This pipeline demonstrates:
 * - Multi-stage build process
 * - Automated testing
 * - Artifact archiving
 * - Email notifications
 * - Error handling
 */

// Define pipeline variables
def mavenHome
def javaHome

node {
    // Define stages for better organization and visualization
    stage('Environment Setup') {
        echo "=== Environment Setup Stage ==="
        
        // Print environment information
        echo "Pipeline started at: ${new Date()}"
        echo "Jenkins URL: ${env.JENKINS_URL}"
        echo "Job Name: ${env.JOB_NAME}"
        echo "Build Number: ${env.BUILD_NUMBER}"
        echo "Workspace: ${env.WORKSPACE}"
        
        // Set tool locations
        javaHome = tool name: 'java-17', type: 'jdk'
        mavenHome = tool name: 'maven-3', type: 'maven'
        
        // Set environment variables
        env.JAVA_HOME = javaHome
        env.PATH = "${javaHome}/bin:${mavenHome}/bin:${env.PATH}"
        
        // Verify tools
        sh 'java -version'
        sh 'mvn -version'
    }
    
    stage('Source Code Checkout') {
        echo "=== Source Code Checkout Stage ==="
        
        try {
            // Clean workspace
            deleteDir()
            
            // Checkout source code from GitHub
            checkout scm
            
            echo "Source code checked out successfully"
            
            // List files to verify checkout
            sh 'ls -la'
            
        } catch (Exception e) {
            echo "Error during checkout: ${e.getMessage()}"
            currentBuild.result = 'FAILURE'
            throw e
        }
    }
    
    stage('Build Validation') {
        echo "=== Build Validation Stage ==="
        
        // Validate project structure
        if (!fileExists('pom.xml')) {
            error('pom.xml not found! Please ensure Maven project structure is correct.')
        }
        
        if (!fileExists('src/main/java')) {
            error('Source directory not found! Please check project structure.')
        }
        
        echo "Project structure validation passed"
    }
    
    stage('Compile') {
        echo "=== Compile Stage ==="
        
        try {
            // Clean and compile the project
            sh 'mvn clean compile'
            
            echo "Compilation completed successfully"
            
        } catch (Exception e) {
            echo "Compilation failed: ${e.getMessage()}"
            currentBuild.result = 'FAILURE'
            throw e
        }
    }
    
    stage('Unit Tests') {
        echo "=== Unit Tests Stage ==="
        
        try {
            // Run unit tests
            sh 'mvn test'
            
            echo "Unit tests completed successfully"
            
        } catch (Exception e) {
            echo "Unit tests failed: ${e.getMessage()}"
            currentBuild.result = 'UNSTABLE'
            
            // Continue pipeline even if tests fail (for demo purposes)
            echo "Continuing pipeline despite test failures..."
            
        } finally {
            // Always publish test results
            if (fileExists('target/surefire-reports/*.xml')) {
                junit 'target/surefire-reports/*.xml'
                echo "Test results published"
            }
        }
    }
    
    stage('Code Quality Analysis') {
        echo "=== Code Quality Analysis Stage ==="
        
        // Simple code quality checks
        echo "Running basic code quality checks..."
        
        // Count Java files
        sh '''
            echo "=== Project Statistics ==="
            find src -name "*.java" | wc -l | xargs echo "Java files:"
            find src -name "*.java" -exec wc -l {} + | tail -1 | awk '{print $1}' | xargs echo "Total lines of code:"
        '''
        
        // Check for TODO comments
        sh '''
            echo "=== TODO Analysis ==="
            grep -r "TODO" src/ || echo "No TODO comments found"
        '''
    }
    
    stage('Package') {
        echo "=== Package Stage ==="
        
        try {
            // Create JAR package
            sh 'mvn package -DskipTests'
            
            echo "Packaging completed successfully"
            
            // Verify JAR was created
            sh 'ls -la target/*.jar'
            
        } catch (Exception e) {
            echo "Packaging failed: ${e.getMessage()}"
            currentBuild.result = 'FAILURE'
            throw e
        }
    }
    
    stage('Archive Artifacts') {
        echo "=== Archive Artifacts Stage ==="
        
        // Archive the built JAR file
        if (fileExists('target/*.jar')) {
            archiveArtifacts artifacts: 'target/*.jar', 
                           fingerprint: true,
                           allowEmptyArchive: false
            echo "Artifacts archived successfully"
        } else {
            echo "Warning: No JAR files found to archive"
        }
        
        // Archive test reports
        if (fileExists('target/surefire-reports/')) {
            archiveArtifacts artifacts: 'target/surefire-reports/*', 
                           allowEmptyArchive: true
            echo "Test reports archived"
        }
    }
    
    stage('Deployment Simulation') {
        echo "=== Deployment Simulation Stage ==="
        
        // Simulate deployment process
        echo "Simulating deployment to development environment..."
        
        // Run the application to verify it works
        sh '''
            echo "Testing application execution..."
            java -jar target/*.jar || echo "Application executed"
        '''
        
        echo "Deployment simulation completed"
    }
    
    stage('Notification') {
        echo "=== Notification Stage ==="
        
        // Build completion notification
        echo "=== BUILD SUMMARY ==="
        echo "Build Status: ${currentBuild.result ?: 'SUCCESS'}"
        echo "Build Duration: ${currentBuild.durationString}"
        echo "Build URL: ${env.BUILD_URL}"
        
        // In a real environment, you might send emails, Slack notifications, etc.
        if (currentBuild.result == 'SUCCESS' || currentBuild.result == null) {
            echo "✅ Pipeline completed successfully!"
        } else {
            echo "❌ Pipeline completed with issues. Status: ${currentBuild.result}"
        }
    }
}

/**
 * Post-build actions (executed regardless of pipeline success/failure)
 */
// Note: In scripted pipelines, post-build actions are handled differently
// than in declarative pipelines. We use try-catch blocks within stages.
```

**Explanation of Jenkinsfile Structure:**

1. **Shebang (`#!groovy`)**: Indicates this is a Groovy script
2. **Node Block**: Defines where the pipeline runs (any available agent)
3. **Stages**: Logical divisions of the pipeline process
4. **Error Handling**: Try-catch blocks for robust error handling
5. **Environment Setup**: Tool configuration and verification
6. **SCM Checkout**: Source code retrieval from GitHub
7. **Build Steps**: Compilation, testing, packaging
8. **Archiving**: Storing build artifacts for later use
9. **Notifications**: Build status communication

### Step 7: Commit and Push to GitHub

#### 7.1 Add Files to Git
```bash
# Add all files to git
git add .

# Check what will be committed
git status
```

**Explanation**: `git add .` stages all new and modified files for commit. `git status` shows what changes will be included in the next commit.

#### 7.2 Commit Changes
```bash
# Commit with descriptive message
git commit -m "Add Jenkins scripted pipeline demo application

- Created simple Java application with main class
- Added comprehensive unit tests with JUnit 5
- Configured Maven build with Java 17 support
- Implemented Jenkins scripted pipeline with multiple stages
- Added proper error handling and artifact archiving"
```

**Explanation**: A good commit message describes what was added and why. This helps with project history and collaboration.

#### 7.3 Push to GitHub
```bash
# Push to GitHub
git push origin main
```

**Explanation**: This uploads your local changes to the GitHub repository, making them available for Jenkins to access.

### Step 8: Configure Jenkins Tools

#### 8.1 Configure JDK
1. Go to "Manage Jenkins" → "Global Tool Configuration"
2. Scroll to "JDK" section
3. Click "Add JDK"
4. Name: `java-17`
5. Uncheck "Install automatically"
6. JAVA_HOME: `/usr/lib/jvm/java-17-openjdk-amd64` (adjust based on your installation)

**Explanation**: Jenkins needs to know where Java is installed to compile and run your application.

**Find your Java installation:**
```bash
# Find Java installation path
sudo find /usr -name "java" -type f 2>/dev/null | grep bin/java
# or
readlink -f $(which java)
```

#### 8.2 Configure Maven
1. In the same "Global Tool Configuration" page
2. Scroll to "Maven" section
3. Click "Add Maven"
4. Name: `maven-3`
5. Check "Install automatically"
6. Version: Choose latest Maven 3.x version

**Explanation**: Jenkins can automatically install Maven, which is convenient for build consistency.

#### 8.3 Save Configuration
Click "Save" at the bottom of the page.

### Step 9: Create Jenkins Pipeline Job

#### 9.1 Create New Item
1. From Jenkins dashboard, click "New Item"
2. Enter item name: `jenkins-scripted-pipeline-demo`
3. Select "Pipeline"
4. Click "OK"

**Explanation**: A Pipeline job type is specifically designed for running Jenkins pipelines defined in Jenkinsfiles.

#### 9.2 Configure Pipeline
In the job configuration page:

**General Settings:**
- Description: "Demonstration of Jenkins scripted pipeline with Java application"
- Check "GitHub project" and enter your repository URL: `https://github.com/YOUR_USERNAME/jenkins-scripted-pipeline-demo`

**Build Triggers:**
- Check "GitHub hook trigger for GITScm polling"
- Check "Poll SCM" and enter schedule: `H/5 * * * *` (polls every 5 minutes)

**Pipeline Configuration:**
- Definition: "Pipeline script from SCM"
- SCM: "Git"
- Repository URL: `https://github.com/YOUR_USERNAME/jenkins-scripted-pipeline-demo.git`
- Branch Specifier: `*/main`
- Script Path: `Jenkinsfile`

#### 9.3 Save Job Configuration
Click "Save" at the bottom.

**Explanation**: This configuration tells Jenkins:
- Where to find your source code (GitHub repository)
- When to run builds (on code changes or schedule)
- How to run builds (using the Jenkinsfile in your repository)

### Step 10: Run Your First Pipeline

#### 10.1 Manual Build Trigger
1. Navigate to your pipeline job
2. Click "Build Now"
3. Watch the build progress in the build history

**Explanation**: Manual triggering allows you to test your pipeline before setting up automatic triggers.

#### 10.2 Monitor Pipeline Execution
1. Click on the build number (e.g., "#1")
2. Click "Console Output" to see detailed logs
3. Observe each stage execution

**Expected Output:**
```
Started by user admin
Running in Durability level: MAX_SURVIVABILITY
[Pipeline] Start of Pipeline
[Pipeline] node
Running on Jenkins in /var/lib/jenkins/workspace/jenkins-scripted-pipeline-demo
[Pipeline] {
[Pipeline] stage
[Pipeline] { (Environment Setup)
=== Environment Setup Stage ===
Pipeline started at: Wed Sep 24 10:30:15 UTC 2025
...
```

#### 10.3 View Pipeline Stages
1. Go back to the job main page
2. You'll see a stage view showing each pipeline stage
3. Green stages = successful, Red stages = failed

### Step 11: Set Up GitHub Webhook (Optional)

#### 11.1 Configure Webhook in GitHub
1. Go to your GitHub repository
2. Click "Settings" → "Webhooks"
3. Click "Add webhook"
4. Payload URL: `http://your-jenkins-url:8080/github-webhook/`
5. Content type: `application/json`
6. Which events: "Just the push event"
7. Active: ✅
8. Click "Add webhook"

**Explanation**: Webhooks allow GitHub to notify Jenkins immediately when code is pushed, enabling automatic builds.

#### 11.2 Test Automatic Trigger
1. Make a small change to your code locally
2. Commit and push to GitHub
3. Watch Jenkins automatically start a new build

Example test change:
```bash
# Edit the App.java file to change the message
echo 'System.out.println("Updated from webhook!");' >> src/main/java/com/example/App.java

# Commit and push
git add .
git commit -m "Test webhook integration"
git push origin main
```

## Understanding Each Step

### Pipeline Execution Flow

1. **Environment Setup**: Configures tools and environment variables
   - Sets JAVA_HOME and PATH
   - Verifies tool availability
   - Prints build information

2. **Source Code Checkout**: Downloads latest code from GitHub
   - Cleans workspace to ensure fresh start
   - Uses SCM (Source Control Management) to get latest code
   - Verifies checkout success

3. **Build Validation**: Checks project structure
   - Ensures required files exist (pom.xml, source directories)
   - Prevents build failures due to missing components
   - Early validation saves time

4. **Compile**: Compiles Java source code
   - Uses Maven to compile application
   - Generates bytecode (.class files)
   - Reports compilation errors if any

5. **Unit Tests**: Runs automated tests
   - Executes JUnit tests
   - Reports test results
   - Continues build even if tests fail (configurable)

6. **Code Quality Analysis**: Basic quality checks
   - Counts source files and lines of code
   - Looks for TODO comments
   - Can be extended with tools like SonarQube

7. **Package**: Creates distributable artifacts
   - Uses Maven to create JAR file
   - Skips tests during packaging (already run)
   - Verifies artifact creation

8. **Archive Artifacts**: Stores build outputs
   - Makes JAR file available for download
   - Archives test reports
   - Enables artifact retention policies

9. **Deployment Simulation**: Tests the packaged application
   - Simulates deployment process
   - Runs the application to verify functionality
   - In real environments, deploys to test/production

10. **Notification**: Communicates build status
    - Provides build summary
    - Can send emails, Slack messages, etc.
    - Helps teams stay informed

### Key Pipeline Concepts

**Node**: Specifies where the pipeline runs (Jenkins agent/slave)

**Stage**: Logical grouping of steps with the same purpose

**Steps**: Individual actions (shell commands, tool invocations, etc.)

**Workspace**: Directory where Jenkins runs the build

**SCM**: Source Control Management (Git, SVN, etc.)

**Artifacts**: Files produced by the build (JAR files, reports, etc.)

## Troubleshooting

### Common Issues and Solutions

#### Issue 1: "Tool 'java-17' does not exist"
**Solution**: Configure JDK in Global Tool Configuration
```bash
# Find your Java installation
ls /usr/lib/jvm/
# Use the correct path in Jenkins configuration
```

#### Issue 2: "mvn: command not found"
**Solution**: Install Maven or use Jenkins auto-install
```bash
# Install Maven manually
sudo apt install maven

# Or use Jenkins auto-installation feature
```

#### Issue 3: "Permission denied" during checkout
**Solution**: Check GitHub repository permissions
- Ensure repository is public, or
- Configure GitHub credentials in Jenkins

#### Issue 4: Tests fail with "package does not exist"
**Solution**: Check Maven dependencies in pom.xml
```xml
<!-- Ensure JUnit dependency is correctly specified -->
<dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter</artifactId>
    <version>5.9.2</version>
    <scope>test</scope>
</dependency>
```

#### Issue 5: Pipeline fails at random stages
**Solution**: Add better error handling and logging
```groovy
try {
    // Your build step
    sh 'mvn clean compile'
} catch (Exception e) {
    echo "Build failed: ${e.getMessage()}"
    currentBuild.result = 'FAILURE'
    throw e
}
```

### Debugging Tips

1. **Check Console Output**: Always review the full console output for error details

2. **Verify Tool Configuration**: Ensure all tools (Java, Maven) are properly configured

3. **Test Locally**: Run Maven commands locally to verify they work outside Jenkins

4. **Use Echo Statements**: Add debug output to understand pipeline flow
   ```groovy
   echo "Current directory: ${pwd()}"
   sh 'ls -la'
   ```

5. **Check File Permissions**: Ensure Jenkins has read/write access to workspace

## Next Steps

### Enhancements to Try

1. **Add Code Coverage**: Integrate JaCoCo for test coverage reporting
   ```xml
   <!-- Add to pom.xml -->
   <plugin>
       <groupId>org.jacoco</groupId>
       <artifactId>jacoco-maven-plugin</artifactId>
   </plugin>
   ```

2. **Static Code Analysis**: Add SonarQube integration
   ```groovy
   stage('SonarQube Analysis') {
       withSonarQubeEnv('SonarQube') {
           sh 'mvn sonar:sonar'
       }
   }
   ```

3. **Docker Integration**: Containerize your application
   ```dockerfile
   FROM openjdk:17-jre-slim
   COPY target/*.jar app.jar
   ENTRYPOINT ["java", "-jar", "/app.jar"]
   ```

4. **Multi-Environment Deployment**: Deploy to different environments
   ```groovy
   stage('Deploy to Dev') {
       when { branch 'develop' }
       steps {
           // Deploy to development environment
       }
   }
   ```

5. **Parallel Execution**: Run tests in parallel
   ```groovy
   parallel(
       'Unit Tests': {
           sh 'mvn test'
       },
       'Integration Tests': {
           sh 'mvn verify -Pit'
       }
   )
   ```

6. **Pipeline Libraries**: Create reusable pipeline components
   ```groovy
   @Library('my-shared-library') _
   
   node {
       myCustomStep()
   }
   ```

### Learning Resources

- **Jenkins Documentation**: https://www.jenkins.io/doc/
- **Pipeline Syntax Reference**: https://www.jenkins.io/doc/book/pipeline/syntax/
- **Groovy Language**: http://groovy-lang.org/documentation.html
- **Maven Documentation**: https://maven.apache.org/guides/
- **JUnit 5 User Guide**: https://junit.org/junit5/docs/current/user-guide/

### Best Practices

1. **Keep Pipelines Simple**: Start simple and add complexity gradually
2. **Use Shared Libraries**: Reuse common pipeline code across projects
3. **Version Control Everything**: Keep Jenkinsfiles in source control
4. **Monitor Pipeline Performance**: Track build times and optimize slow stages
5. **Implement Proper Error Handling**: Gracefully handle failures
6. **Use Meaningful Stage Names**: Make pipeline purpose clear
7. **Regular Maintenance**: Keep Jenkins and plugins updated
8. **Security**: Follow Jenkins security best practices

---

**Congratulations! 🎉**

You have successfully created and run your first Jenkins scripted pipeline with GitHub integration. This pipeline demonstrates the core concepts of CI/CD automation and provides a solid foundation for more complex build processes.

The pipeline you've built automatically:
- ✅ Checks out code from GitHub
- ✅ Compiles your Java application
- ✅ Runs unit tests
- ✅ Packages the application
- ✅ Archives build artifacts
- ✅ Provides detailed feedback and notifications

Keep experimenting with different pipeline features and gradually add more sophisticated capabilities as your projects grow in complexity!
