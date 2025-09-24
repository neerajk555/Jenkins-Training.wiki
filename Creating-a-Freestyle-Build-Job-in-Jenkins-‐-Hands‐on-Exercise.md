# Jenkins Freestyle Build Job with Java - Complete Guide

This guide will walk you through creating your first Jenkins freestyle build job with a Java project on Ubuntu with JDK 17 installed.

## Prerequisites
- Ubuntu system with JDK 17 installed
- Jenkins installed and running
- Git installed on the system
- VS Code installed
- GitHub account
- **Maven installed** (we'll configure this in Jenkins)

## Pre-Flight Checklist ✈️
Before starting, verify your system has the required tools:

```bash
# Check Java version (should be 17)
java -version

# Check if Jenkins is running
sudo systemctl status jenkins

# Check Git installation
git --version

# Check if Maven is available (optional - we can install via Jenkins)
mvn -version  # This might show "command not found" - that's okay!
```

**Expected Output:**
- Java: `openjdk version "17.0.x"`
- Jenkins: `Active: active (running)`
- Git: `git version 2.x.x`
- Maven: Either version info OR "command not found" (we'll fix this!)

## Table of Contents
1. [Create GitHub Repository](#1-create-github-repository)
2. [Set up Git and Create Basic Java Project](#2-set-up-git-and-connect-to-github)
3. [Understanding Git Workflow](#3-create-basic-java-project)
4. [Configure Jenkins Freestyle Job](#4-configure-jenkins-freestyle-job)
5. [Build and Execute the Project](#5-build-and-execute-the-project)
6. [Troubleshooting Common Issues](#6-troubleshooting-common-issues)

---

## 1. Create GitHub Repository

### Step 1.1: Log into GitHub
1. Open your web browser and go to [GitHub.com](https://github.com)
2. Sign in to your GitHub account
3. If you don't have an account, create one by clicking "Sign up"

### Step 1.2: Create a New Repository
1. Click the **"+"** icon in the top-right corner
2. Select **"New repository"**
3. Fill in the repository details:
   - **Repository name**: `my-first-jenkins-java-project`
   - **Description**: `A simple Java project for Jenkins CI/CD learning`
   - **Visibility**: Choose **Public** (easier for learning)
   - **Initialize repository**: Check ✅ **"Add a README file"**
   - **Add .gitignore**: Select **"Java"** from the dropdown
   - **Choose a license**: Select **"MIT License"** (optional)

4. Click **"Create repository"**

### Step 1.3: Copy Repository URL
1. After creating the repository, you'll be redirected to the repository page
2. Click the green **"Code"** button
3. Copy the HTTPS URL (e.g., `https://github.com/yourusername/my-first-jenkins-java-project.git`)

---

## 2. Set up Git and Connect to GitHub

Since we created a GitHub repository with initial files (README.md, .gitignore, LICENSE), we need to clone it first and then add our project files. Here's the correct approach:

### Step 2.1: Clone the GitHub Repository
```bash
# Navigate to your home directory (or where you want to store projects)
cd ~

# Clone the repository you created on GitHub
git clone https://github.com/yourusername/my-first-jenkins-java-project.git

# Navigate into the cloned repository
cd my-first-jenkins-java-project

# List files to see what GitHub created
ls -la
```

You should see:
- `README.md` (if you chose to create it)
- `.gitignore` (Java template)
- `LICENSE` (if you chose MIT license)
- `.git/` (hidden Git directory)

### Step 2.2: Configure Git (One-time Setup)
```bash
# Configure git with your details (replace with your actual information)
git config user.name "Your Full Name"
git config user.email "your.email@example.com"

# Optional: Configure global settings (applies to all repositories)
git config --global user.name "Your Full Name"
git config --global user.email "your.email@example.com"
```

### Step 2.3: Create Project Directory Structure
Now create the Maven project structure in the cloned repository:

```bash
# Create Maven directory structure
mkdir -p src/main/java/com/example/app
mkdir -p src/test/java/com/example/app
mkdir -p src/main/resources

# Open VS Code in the current directory to create the files
code .
```

### Step 2.4: Create pom.xml (Maven Configuration)

Create `pom.xml` with the following content:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 
         http://maven.apache.org/xsd/maven-4.0.0.xsd">
    
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.example</groupId>
    <artifactId>my-first-jenkins-java-project</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>jar</packaging>
    
    <name>My First Jenkins Java Project</name>
    <description>A simple Java application for Jenkins CI/CD</description>
    
    <properties>
        <maven.compiler.source>17</maven.compiler.source>
        <maven.compiler.target>17</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <junit.version>5.9.2</junit.version>
        <maven.surefire.version>3.0.0-M9</maven.surefire.version>
    </properties>
    
    <dependencies>
        <!-- JUnit 5 for testing -->
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <version>${junit.version}</version>
            <scope>test</scope>
        </dependency>
    </dependencies>
    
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
            </plugin>
            
            <!-- Maven JAR Plugin -->
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-jar-plugin</artifactId>
                <version>3.3.0</version>
                <configuration>
                    <archive>
                        <manifest>
                            <mainClass>com.example.app.App</mainClass>
                        </manifest>
                    </archive>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>
```

### Step 2.5: Create Main Java Class
Create `src/main/java/com/example/app/App.java`:

```java
package com.example.app;

/**
 * Simple Java Application for Jenkins CI/CD Demo
 */
public class App {
    
    public static void main(String[] args) {
        System.out.println("🚀 Hello from Jenkins CI/CD!");
        System.out.println("Java Version: " + System.getProperty("java.version"));
        System.out.println("Build successful! ✅");
        
        App app = new App();
        String result = app.getMessage();
        System.out.println("Message: " + result);
    }
    
    /**
     * Returns a greeting message
     * @return greeting message
     */
    public String getMessage() {
        return "Welcome to Jenkins with Java 17!";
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
    
    /**
     * Checks if a number is even
     * @param number the number to check
     * @return true if even, false if odd
     */
    public boolean isEven(int number) {
        return number % 2 == 0;
    }
}
```

### Step 2.6: Create Test Class
Create `src/test/java/com/example/app/AppTest.java`:

```java
package com.example.app;

import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.BeforeEach;
import static org.junit.jupiter.api.Assertions.*;

/**
 * Unit tests for App class
 */
public class AppTest {
    
    private App app;
    
    @BeforeEach
    void setUp() {
        app = new App();
    }
    
    @Test
    void testGetMessage() {
        String expected = "Welcome to Jenkins with Java 17!";
        String actual = app.getMessage();
        assertEquals(expected, actual, "Message should match expected value");
    }
    
    @Test
    void testAddition() {
        assertEquals(5, app.add(2, 3), "2 + 3 should equal 5");
        assertEquals(0, app.add(-1, 1), "-1 + 1 should equal 0");
        assertEquals(-5, app.add(-2, -3), "-2 + (-3) should equal -5");
    }
    
    @Test
    void testIsEven() {
        assertTrue(app.isEven(2), "2 should be even");
        assertTrue(app.isEven(0), "0 should be even");
        assertFalse(app.isEven(3), "3 should be odd");
        assertFalse(app.isEven(-1), "-1 should be odd");
    }
}
```

### Step 2.7: Create Build Script
Create `build.sh` in the project root:

```bash
#!/bin/bash

echo "🔨 Starting build process..."
echo "📁 Current directory: $(pwd)"
echo "☕ Java Version: $(java -version 2>&1 | head -n 1)"

# Clean and compile
echo "🧹 Cleaning previous builds..."
mvn clean

echo "🔧 Compiling source code..."
mvn compile

echo "🧪 Running tests..."
mvn test

echo "📦 Creating JAR package..."
mvn package

echo "✅ Build completed successfully!"
echo "📄 JAR file location: target/my-first-jenkins-java-project-1.0-SNAPSHOT.jar"

# Run the application
echo "🚀 Running the application..."
java -jar target/my-first-jenkins-java-project-1.0-SNAPSHOT.jar
```

Make the build script executable:
```bash
chmod +x build.sh
```

### Step 2.8: Final Project Structure
After completing all the above steps, your project directory should look like this:

```
my-first-jenkins-java-project/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/
│   │   │       └── example/
│   │   │           └── app/
│   │   │               └── App.java
│   │   └── resources/
│   └── test/
│       └── java/
│           └── com/
│               └── example/
│                   └── app/
│                       └── AppTest.java
│
├── target/                          # Created after first Maven build
│   ├── classes/                     # Compiled main classes
│   ├── test-classes/                # Compiled test classes
│   ├── surefire-reports/            # Test reports (XML format)
│   └── my-first-jenkins-java-project-1.0-SNAPSHOT.jar
│
├── pom.xml                          # Maven configuration file
├── build.sh                        # Build automation script
├── .gitignore                       # Git ignore file (auto-generated by GitHub)
├── LICENSE                          # License file (if selected during repo creation)
└── README.md                        # Repository documentation (auto-generated by GitHub)
```

**Folder Explanation:**
- **`src/main/java/`**: Contains your main application source code
- **`src/test/java/`**: Contains your unit test source code  
- **`src/main/resources/`**: Contains application resources (properties files, etc.)
- **`target/`**: Maven build output directory (auto-created during builds)
- **`target/classes/`**: Compiled Java bytecode for main application
- **`target/test-classes/`**: Compiled Java bytecode for tests
- **`target/surefire-reports/`**: JUnit test results in XML format
- **`pom.xml`**: Maven Project Object Model configuration
- **`build.sh`**: Custom build script for automation
- **`.gitignore`**: Files and folders Git should ignore
- **`README.md`**: Project documentation and instructions

**Verify Structure Command:**
```bash
# Run this command to see your project structure
find . -type f -name "*.java" -o -name "*.xml" -o -name "*.sh" -o -name "*.md" | sort
```

Expected output:
```
./README.md
./build.sh
./pom.xml
./src/main/java/com/example/app/App.java
./src/test/java/com/example/app/AppTest.java
```

### Step 2.9: Add and Commit Your Project Files
After creating all the project files (pom.xml, App.java, AppTest.java, build.sh), let's commit them to Git:
```bash
# Check the status of your files
git status

# Add all new files to staging area
git add .

# Check what will be committed
git status

# Make your commit
git commit -m "Add Java project with Maven configuration

- Added pom.xml with Java 17 and JUnit 5 dependencies
- Created App.java with main application logic
- Added AppTest.java with comprehensive unit tests
- Included build.sh script for automated builds
- Set up Maven standard directory structure"
```

### Step 2.10: Push Changes to GitHub
```bash
# Push your changes to the remote repository
git push origin main

# If your default branch is 'master' instead of 'main', use:
# git push origin master
```

### Step 2.11: Verify Repository Upload
1. Go to your GitHub repository in the browser: `https://github.com/yourusername/my-first-jenkins-java-project`
2. Refresh the page
3. You should see all your project files:
   - `src/` directory with Java files
   - `pom.xml`
   - `build.sh`
   - `README.md` (original)
   - `.gitignore` (original)
   - `LICENSE` (if created)

---

## 3. Create Basic Java Project

Now that we have our Git repository set up and cloned, let's add the Java project files:

### Step 3.1: Understanding Git Workflow
Here are the essential Git commands you'll use regularly:

```bash
# Check repository status
git status

# See what changes were made
git diff

# Add specific files to staging
git add filename.java

# Add all changed files to staging
git add .

# Commit staged changes
git commit -m "Your descriptive commit message"

# Push commits to GitHub
git push origin main

# Pull latest changes from GitHub (important for collaboration)
git pull origin main

# See commit history
git log --oneline

# Check which branch you're on
git branch
```

### Step 3.2: Alternative Method (If Repository is Empty)
If you created an empty repository without README/license files, you can use this simpler approach:

```bash
# Create project directory
mkdir ~/my-first-jenkins-java-project
cd ~/my-first-jenkins-java-project

# Initialize git repository
git init

# Configure git
git config user.name "Your Name"
git config user.email "your.email@example.com"

# Create your project files (pom.xml, App.java, etc.)
# ... add all project files here ...

# Add files and commit
git add .
git commit -m "Initial commit: Java project setup"

# Connect to GitHub
git remote add origin https://github.com/yourusername/my-first-jenkins-java-project.git

# Set main branch and push
git branch -M main
git push -u origin main
```

---

## 4. Configure Jenkins Freestyle Job

### Step 4.1: Access Jenkins Dashboard
1. Open web browser and go to Jenkins URL (usually `http://localhost:8080`)
2. Log in with your Jenkins credentials
3. You should see the Jenkins Dashboard

### Step 4.2: Create New Freestyle Project
1. Click **"New Item"** on the left sidebar
2. Enter item name: `my-first-java-build`
3. Select **"Freestyle project"**
4. Click **"OK"**

### Step 4.3: Configure General Settings
In the job configuration page:

1. **Description**: Add description: `My first Jenkins freestyle build job for Java project`
2. **GitHub project**: Check this box and enter your GitHub repository URL: `https://github.com/yourusername/my-first-jenkins-java-project`

### Step 4.4: Configure Source Code Management
1. **Source Code Management**: Select **"Git"**
2. **Repository URL**: Enter your GitHub repository URL: `https://github.com/yourusername/my-first-jenkins-java-project.git`
3. **Credentials**: 
   - If repository is public: Leave as "none"
   - If private: Click "Add" to add your GitHub credentials
4. **Branches to build**: Leave as `*/main` (or `*/master` if that's your default branch)

### Step 4.5: Configure Build Triggers
Choose one or more options:
1. **Poll SCM**: Check this box and enter `H/5 * * * *` (polls every 5 minutes)
2. **GitHub hook trigger for GITScm polling**: Check this for webhook-based builds (requires webhook setup)
3. **Build periodically**: Optional - enter `H 2 * * *` for daily builds at 2 AM

### Step 4.6: Configure Build Environment
1. **Delete workspace before build starts**: Check this for clean builds
2. **Add timestamps to the Console Output**: Check this for better logging

### Step 4.7: Configure Build Steps
1. Click **"Add build step"**
2. Select **"Execute shell"**
3. Enter the following commands:

```bash
#!/bin/bash
set -e  # Exit on any error

echo "🏗️ Jenkins Build Started"
echo "📅 Build Date: $(date)"
echo "🏷️ Build Number: $BUILD_NUMBER"
echo "📁 Workspace: $WORKSPACE"
echo "☕ Java Version:"
java -version

echo "📋 Environment Info:"
echo "User: $(whoami)"
echo "Working Directory: $(pwd)"
echo "Available Memory: $(free -h | grep Mem)"

echo "🔍 Checking Maven installation:"
mvn -version

echo "🧹 Cleaning workspace..."
mvn clean

echo "🔧 Compiling source code..."
mvn compile

echo "🧪 Running unit tests..."
mvn test

echo "📦 Packaging application..."
mvn package -DskipTests

echo "📄 Build artifacts:"
ls -la target/

echo "🚀 Testing the JAR file..."
java -jar target/my-first-jenkins-java-project-1.0-SNAPSHOT.jar

echo "✅ Build completed successfully!"
```

### Step 4.8: Configure Post-Build Actions
1. Click **"Add post-build action"**
2. Select **"Archive the artifacts"**
3. **Files to archive**: Enter `target/*.jar, target/surefire-reports/*.xml`
4. Click **"Add post-build action"** again
5. Select **"Publish JUnit test result report"**
6. **Test report XMLs**: Enter `target/surefire-reports/*.xml`

### Step 4.9: Configure Maven Tool (CRITICAL STEP!)
**⚠️ IMPORTANT**: Before saving, you must configure Maven in Jenkins to avoid the "mvn: command not found" error:

**Method A: Find Maven in Global Tool Configuration**

**Step-by-Step Visual Guide:**

1. **Open Jenkins Dashboard** → Click **"Manage Jenkins"** (left sidebar)

2. **Find Tool Configuration** - Look for one of these options:
   - **"Global Tool Configuration"** 
   - **"Configure System"** 
   - Under **"System Configuration"** → **"Global Tool Configuration"**

3. **Look for Maven Section** - On the tool configuration page, scroll down to find:
   - **"Maven"** 
   - **"Maven installations"**
   - **"Apache Maven"**

4. **If you FIND Maven section:**
   - Click **"Add Maven"**
   - **Name**: Enter `Maven3`
   - **Install automatically**: ✅ **CHECK THIS BOX**
   - **Version**: Select `Maven 3.9.6` (or latest available)
   - Click **"Save"**

5. **If you DON'T FIND Maven section:**
   - Your Jenkins is missing the Maven Integration plugin
   - Follow Method B below to install it

**Method B: If Maven section is missing (older Jenkins versions)**
1. Go to **"Manage Jenkins"** → **"Manage Plugins"**
2. Click **"Available plugins"** tab (or "Available" in older versions)
3. In the search box, type: `Maven Integration`
4. Look for **"Maven Integration plugin"** in results
5. Check the checkbox next to it
6. Click **"Install without restart"** 
7. Wait for installation to complete
8. Go to **"Manage Jenkins"** → **"Restart Jenkins"** (or restart manually)
9. After restart, try Method A above

**Method B-Alternative: Install Maven System-Wide (FASTEST)**
If Jenkins Maven configuration is too complicated, just install Maven directly:

```bash
# SSH to your Jenkins server and run these commands:
sudo apt update
sudo apt install maven -y

# Verify Maven installation
mvn -version

# Restart Jenkins
sudo systemctl restart jenkins
```

After this, your Jenkins build will work with the existing script (no changes needed)!

**Method C: Alternative locations to check**
- **"Manage Jenkins"** → **"Configure System"** (scroll down for Maven)
- **"Manage Jenkins"** → **"Tools"** or **"Tool Configuration"**
- **"Manage Jenkins"** → **"System Configuration"** → **"Global Tool Configuration"**
6. Go back to your job configuration tab
7. Update your build script to use the Jenkins-installed Maven:

Replace your existing build script with:
```bash
#!/bin/bash
set -e  # Exit on any error

echo "🏗️ Jenkins Build Started"
echo "📅 Build Date: $(date)"
echo "🏷️ Build Number: $BUILD_NUMBER"
echo "📁 Workspace: $WORKSPACE"
echo "☕ Java Version:"
java -version

echo "📋 Environment Info:"
echo "User: $(whoami)"
echo "Working Directory: $(pwd)"
echo "Available Memory: $(free -h | grep Mem)"

# Use Maven from Jenkins tool installation
export PATH=$M2_HOME/bin:$PATH
echo "🔍 Checking Maven installation:"
mvn -version

echo "🧹 Cleaning workspace..."
mvn clean

echo "🔧 Compiling source code..."
mvn compile

echo "🧪 Running unit tests..."
mvn test

echo "📦 Packaging application..."
mvn package -DskipTests

echo "📄 Build artifacts:"
ls -la target/

echo "🚀 Testing the JAR file..."
java -jar target/my-first-jenkins-java-project-1.0-SNAPSHOT.jar

echo "✅ Build completed successfully!"
```

### Step 4.10: Save Configuration
1. Click **"Save"** at the bottom of the page
2. You'll be redirected to the project dashboard

---

## 5. Build and Execute the Project

### Step 5.1: Manual Build
1. On the project dashboard, click **"Build Now"** on the left sidebar
2. You'll see a new build appear in the **"Build History"** section
3. Click on the build number (e.g., #1) to see build details

### Step 5.2: Monitor Build Progress
1. Click **"Console Output"** to see real-time build logs
2. Watch the build progress through each step:
   - Git checkout
   - Maven clean
   - Compilation
   - Testing
   - Packaging
   - Execution

### Step 5.3: Interpret Build Results

**Successful Build Indicators:**
- ✅ Blue ball icon next to build number
- "SUCCESS" status in build history
- Console output ends with "Finished: SUCCESS"
- Test results show passed tests
- JAR file is archived in build artifacts

**Failed Build Indicators:**
- ❌ Red ball icon next to build number
- "FAILURE" status in build history
- Console output shows error messages
- Console output ends with "Finished: FAILURE"

### Step 5.4: View Build Artifacts
1. Go to the build details page
2. Click **"Workspace"** to see build files
3. Navigate to `target/` folder to see the generated JAR file
4. Click **"Build Artifacts"** to download the JAR file

### Step 5.5: View Test Results
1. On the build details page, click **"Test Result"**
2. You'll see:
   - Total number of tests run
   - Number of passed/failed tests
   - Detailed test reports
   - Test duration trends

### Step 5.6: Trigger Automatic Builds
1. Make a change to your Java code in VS Code
2. Commit and push the changes:
```bash
# Make some changes to App.java
git add .
git commit -m "Update: Added new feature"
git push origin main
```
3. Wait for Jenkins to detect the change and start a new build
4. Monitor the new build in Jenkins dashboard

---

## 6. Troubleshooting Common Issues

### Issue 1: "mvn: command not found" Error ⚠️ **MOST COMMON**
**Problem**: Maven is not installed on your Jenkins server (exactly your error!)

### 🔍 **Issue 1a: Cannot Find Maven Section in Jenkins**
**Problem**: You don't see the "Maven" section in Global Tool Configuration

**Solution A: Check Multiple Locations**
Look in these places (Jenkins UI varies by version):
1. **"Manage Jenkins"** → **"Global Tool Configuration"** → Look for "Maven" or "Apache Maven"
2. **"Manage Jenkins"** → **"Configure System"** → Scroll down for "Maven"
3. **"Manage Jenkins"** → **"System Configuration"** → **"Global Tool Configuration"**
4. **"Manage Jenkins"** → **"Tools"**

**Solution B: Install Maven Integration Plugin**
1. Go to **"Manage Jenkins"** → **"Manage Plugins"**
2. Click **"Available plugins"** tab
3. Search for **"Maven Integration"**
4. Check the box next to **"Maven Integration plugin"**
5. Click **"Install without restart"** or **"Download now and install after restart"**
6. Wait for installation to complete
7. If prompted, restart Jenkins: **"Manage Jenkins"** → **"Restart Jenkins"**
8. After restart, try Method A again

**Solution C: Check Your Jenkins Version**
```bash
# Check Jenkins version - look at bottom of any Jenkins page
# Or check: Manage Jenkins → System Information
```
- **Jenkins 2.4+**: Maven should be in Global Tool Configuration
- **Older Jenkins**: Might be in Configure System

**Quick Solution - Method 1 (Recommended): Install Maven via Jenkins**
1. Go to **"Manage Jenkins"** → **"Global Tool Configuration"**
2. Scroll to **"Maven"** section (if you found it above)
3. Click **"Add Maven"**
4. Configure as follows:
   - **Name**: `Maven3`
   - **Install automatically**: ✅ Check this box
   - **Version**: Select `Maven 3.9.6` (latest stable version)
5. Click **"Save"**
6. Update your Jenkins build script to use Maven correctly:

```bash
#!/bin/bash
set -e  # Exit on any error

echo "🏗️ Jenkins Build Started"
echo "📅 Build Date: $(date)"
echo "🏷️ Build Number: $BUILD_NUMBER"
echo "📁 Workspace: $WORKSPACE"
echo "☕ Java Version:"
java -version

echo "📋 Environment Info:"
echo "User: $(whoami)"
echo "Working Directory: $(pwd)"
echo "Available Memory: $(free -h | grep Mem)"

# Use Maven from Jenkins tool installation
echo "🔍 Checking Maven installation:"
$M2_HOME/bin/mvn -version

echo "🧹 Cleaning workspace..."
$M2_HOME/bin/mvn clean

echo "🔧 Compiling source code..."
$M2_HOME/bin/mvn compile

echo "🧪 Running unit tests..."
$M2_HOME/bin/mvn test

echo "📦 Packaging application..."
$M2_HOME/bin/mvn package -DskipTests

echo "📄 Build artifacts:"
ls -la target/

echo "🚀 Testing the JAR file..."
java -jar target/my-first-jenkins-java-project-1.0-SNAPSHOT.jar

echo "✅ Build completed successfully!"
```

**Alternative Solution - Method 2: Install Maven on Ubuntu System**
If you prefer to install Maven system-wide:

```bash
# SSH into your Jenkins server and run:
sudo apt update
sudo apt install maven -y

# Verify installation
mvn -version
```

Then restart Jenkins:
```bash
sudo systemctl restart jenkins
```

**Alternative Solution - Method 3: Use Jenkins Build Tools**
Update your job configuration:
1. Go to your job → **"Configure"**
2. In **"Build Environment"** section
3. Check **"Provide Node & npm bin/ folder to PATH"** (if available)
4. In **"Build Steps"** → **"Add build step"** → **"Invoke top-level Maven targets"**
5. **Maven Version**: Select `Maven3` (the one you configured)
6. **Goals**: `clean compile test package`

### Issue 2: "Java version mismatch" Error
**Problem**: Wrong Java version being used

**Solution**:
1. Go to **"Manage Jenkins"** → **"Global Tool Configuration"**
2. Scroll to **"JDK"** section
3. Add JDK 17 installation path: `/usr/lib/jvm/java-17-openjdk-amd64`
4. In your job configuration, select the correct JDK version

### Issue 3: "Permission denied" Error
**Problem**: Build script lacks execute permissions

**Solution**:
Add this to your build script:
```bash
chmod +x build.sh
./build.sh
```

### Issue 4: "Git authentication failed" Error
**Problem**: Cannot access private repository

**Solution**:
1. Go to **"Manage Jenkins"** → **"Manage Credentials"**
2. Add GitHub credentials (username/password or SSH key)
3. Select the credentials in your job's SCM configuration

### Issue 5: Tests are failing
**Problem**: Unit tests fail during build

**Solution**:
1. Check console output for specific test failures
2. Fix the failing tests in your code
3. Run tests locally first: `mvn test`
4. Commit and push the fixes

### Issue 6: "Workspace cleanup failed" Error
**Problem**: Cannot clean workspace before build

**Solution**:
1. Go to job configuration
2. Uncheck **"Delete workspace before build starts"**
3. Or add this to build script:
```bash
# Manual cleanup
rm -rf target/
```

### Issue 7: Build artifacts not archived
**Problem**: JAR file is not saved as build artifact

**Solution**:
1. Verify the JAR file is created: Check `target/` directory
2. Update artifact path: `target/*.jar`
3. Ensure post-build action is properly configured

### Common Build Commands Reference
```bash
# Check Java version
java -version

# Check Maven version
mvn -version

# Clean build
mvn clean

# Compile only
mvn compile

# Run tests only
mvn test

# Package (includes compile and test)
mvn package

# Skip tests during package
mvn package -DskipTests

# Run specific test class
mvn test -Dtest=AppTest

# Run application
java -jar target/my-first-jenkins-java-project-1.0-SNAPSHOT.jar
```

---

## Next Steps

Once you have successfully completed this guide, you can explore:

1. **Pipeline as Code**: Convert to Jenkins Pipeline (Jenkinsfile)
2. **Integration Tests**: Add integration tests with Maven Failsafe plugin
3. **Code Quality**: Add SonarQube integration
4. **Deployment**: Add deployment stages to staging/production
5. **Notifications**: Set up email/Slack notifications for build results
6. **Multi-branch Pipeline**: Handle feature branches automatically
7. **Docker Integration**: Containerize your application
8. **Kubernetes Deployment**: Deploy to Kubernetes cluster

## Conclusion

Congratulations! 🎉 You have successfully:
- ✅ Created a GitHub repository
- ✅ Built a Java project with Maven
- ✅ Set up Git version control
- ✅ Configured Jenkins freestyle build job
- ✅ Automated the build process
- ✅ Implemented testing and artifact archival

Your Jenkins CI/CD pipeline is now ready for continuous integration!

---

*Last updated: September 24, 2025*
*Guide version: 1.0*
