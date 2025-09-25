# Java Application with Jenkins Pipeline Exercise

## Overview
This exercise will guide you through creating a simple Java application, hosting it on GitHub, and setting up a Jenkins pipeline using declarative syntax to build the application automatically.

## Prerequisites
- Java 17 or higher installed
- Maven 3.6+ installed
- Git installed
- Jenkins server (local or remote)
- GitHub account
- Basic knowledge of Java, Git, and command line

## Learning Objectives
By the end of this exercise, you will:
- Create a Maven-based Java application
- Set up a GitHub repository
- Write a Jenkins pipeline using declarative syntax
- Configure Jenkins to build your application automatically

---

## Part 1: Create a Simple Java Application

### Step 1: Create Project Directory Structure
Create a new directory for your project and set up the Maven standard directory layout:

```bash
mkdir simple-java-app
cd simple-java-app
mkdir -p src/main/java/com/example/app
mkdir -p src/test/java/com/example/app
```

### Step 2: Create the Maven POM File
Create a `pom.xml` file in the root directory:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 
         http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    
    <groupId>com.example</groupId>
    <artifactId>simple-java-app</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>jar</packaging>
    
    <name>Simple Java Application</name>
    <description>A simple Java application for Jenkins pipeline demonstration</description>
    
    <properties>
        <maven.compiler.source>17</maven.compiler.source>
        <maven.compiler.target>17</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <junit.version>5.8.2</junit.version>
    </properties>
    
    <dependencies>
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter-engine</artifactId>
            <version>${junit.version}</version>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter-api</artifactId>
            <version>${junit.version}</version>
            <scope>test</scope>
        </dependency>
    </dependencies>
    
    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.10.1</version>
                <configuration>
                    <source>17</source>
                    <target>17</target>
                </configuration>
            </plugin>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-surefire-plugin</artifactId>
                <version>3.0.0-M7</version>
            </plugin>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-jar-plugin</artifactId>
                <version>3.2.2</version>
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

### Step 3: Create the Main Java Class
Create `src/main/java/com/example/app/App.java`:

```java
package com.example.app;

import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;

/**
 * Simple Java Application for Jenkins Pipeline Demo
 */
public class App {
    
    public static void main(String[] args) {
        App app = new App();
        System.out.println(app.getGreeting());
        System.out.println("Build completed at: " + app.getCurrentTimestamp());
    }
    
    public String getGreeting() {
        return "Hello World from Jenkins Pipeline!";
    }
    
    public String getCurrentTimestamp() {
        LocalDateTime now = LocalDateTime.now();
        DateTimeFormatter formatter = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm:ss");
        return now.format(formatter);
    }
    
    public int add(int a, int b) {
        return a + b;
    }
    
    public boolean isEven(int number) {
        return number % 2 == 0;
    }
}
```

### Step 4: Create Unit Tests
Create `src/test/java/com/example/app/AppTest.java`:

```java
package com.example.app;

import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.BeforeEach;
import static org.junit.jupiter.api.Assertions.*;

class AppTest {
    
    private App app;
    
    @BeforeEach
    void setUp() {
        app = new App();
    }
    
    @Test
    void testGetGreeting() {
        String greeting = app.getGreeting();
        assertNotNull(greeting);
        assertEquals("Hello World from Jenkins Pipeline!", greeting);
    }
    
    @Test
    void testAdd() {
        assertEquals(5, app.add(2, 3));
        assertEquals(0, app.add(-1, 1));
        assertEquals(-5, app.add(-2, -3));
    }
    
    @Test
    void testIsEven() {
        assertTrue(app.isEven(2));
        assertTrue(app.isEven(0));
        assertTrue(app.isEven(-4));
        assertFalse(app.isEven(1));
        assertFalse(app.isEven(3));
        assertFalse(app.isEven(-3));
    }
    
    @Test
    void testGetCurrentTimestamp() {
        String timestamp = app.getCurrentTimestamp();
        assertNotNull(timestamp);
        assertTrue(timestamp.matches("\\d{4}-\\d{2}-\\d{2} \\d{2}:\\d{2}:\\d{2}"));
    }
}
```

### Step 5: Test Your Application Locally
Run these commands to verify everything works:

```bash
# Compile and run tests
mvn clean test

# Package the application
mvn clean package

# Run the application
java -jar target/simple-java-app-1.0-SNAPSHOT.jar
```

---

## Part 2: Set Up GitHub Repository

### Step 1: Initialize Git Repository
In your project directory, run:

```bash
git init
git add .
git commit -m "Initial commit: Simple Java application"
```

### Step 2: Create GitHub Repository
1. Go to [GitHub](https://github.com) and sign in
2. Click the "+" icon in the top right corner
3. Select "New repository"
4. Repository name: `simple-java-app`
5. Description: "Simple Java application for Jenkins pipeline demo"
6. Keep it public (or private if you prefer)
7. Don't initialize with README (we already have files)
8. Click "Create repository"

### Step 3: Push to GitHub
Replace `YOUR_USERNAME` with your GitHub username:

```bash
git remote add origin https://github.com/YOUR_USERNAME/simple-java-app.git
git branch -M main
git push -u origin main
```

---

## Part 3: Create Jenkins Pipeline

### Step 1: Create Jenkinsfile
Create a `Jenkinsfile` in your project root directory. Choose the version based on your Jenkins server OS:

**For Linux/Mac Jenkins Server:**
```groovy
pipeline {
    agent any
    
    tools {
        maven 'Maven-3.8.6'  // Make sure this matches your Jenkins Maven installation name
        jdk 'JDK-17'         // Make sure this matches your Jenkins JDK installation name
    }
    
    environment {
        MAVEN_OPTS = '-Dmaven.test.failure.ignore=true'
    }
    
    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out source code...'
                checkout scm
            }
        }
        
        stage('Build') {
            steps {
                echo 'Building the application...'
                sh 'mvn clean compile'
            }
        }
        
        stage('Test') {
            steps {
                echo 'Running unit tests...'
                sh 'mvn test'
            }
            post {
                always {
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }
        
        stage('Package') {
            steps {
                echo 'Packaging the application...'
                sh 'mvn package -DskipTests'
            }
        }
        
        stage('Archive Artifacts') {
            steps {
                echo 'Archiving artifacts...'
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
            }
        }
    }
    
    post {
        always {
            echo 'Pipeline execution completed.'
        }
        success {
            echo 'Pipeline executed successfully!'
        }
        failure {
            echo 'Pipeline execution failed!'
        }
        unstable {
            echo 'Pipeline is unstable.'
        }
    }
}
```

**For Windows Jenkins Server:**
```groovy
pipeline {
    agent any
    
    tools {
        maven 'Maven-3.8.6'  // Make sure this matches your Jenkins Maven installation name
        jdk 'JDK-17'         // Make sure this matches your Jenkins JDK installation name
    }
    
    environment {
        MAVEN_OPTS = '-Dmaven.test.failure.ignore=true'
    }
    
    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out source code...'
                checkout scm
            }
        }
        
        stage('Build') {
            steps {
                echo 'Building the application...'
                bat 'mvn clean compile'
            }
        }
        
        stage('Test') {
            steps {
                echo 'Running unit tests...'
                bat 'mvn test'
            }
            post {
                always {
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }
        
        stage('Package') {
            steps {
                echo 'Packaging the application...'
                bat 'mvn package -DskipTests'
            }
        }
        
        stage('Archive Artifacts') {
            steps {
                echo 'Archiving artifacts...'
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
            }
        }
    }
    
    post {
        always {
            echo 'Pipeline execution completed.'
        }
        success {
            echo 'Pipeline executed successfully!'
        }
        failure {
            echo 'Pipeline execution failed!'
        }
        unstable {
            echo 'Pipeline is unstable.'
        }
    }
}
```

### Step 2: Commit and Push Jenkinsfile
```bash
git add Jenkinsfile
git commit -m "Add Jenkins pipeline configuration"
git push origin main
```

---

## Part 4: Configure Jenkins

### Step 1: Install Required Jenkins Plugins
1. Go to Jenkins Dashboard → Manage Jenkins → Manage Plugins
2. Install these plugins if not already installed:
   - **Git Plugin**
   - **GitHub Plugin** 
   - **Pipeline Plugin**
   - **Maven Integration Plugin**
   - **JUnit Plugin**

### Step 2: Configure Global Tools
1. Go to Manage Jenkins → Global Tool Configuration

**Configure Maven:**
- Name: `Maven-3.8.6` (must match the name in Jenkinsfile)
- Install automatically: Check this box
- Version: Choose the latest Maven version

**Configure JDK:**
- Name: `JDK-17` (must match the name in Jenkinsfile)
- Install automatically: Check this box
- Version: Choose Java 17

### Step 3: Create Pipeline Job
1. From Jenkins Dashboard, click "New Item"
2. Enter item name: `simple-java-app-pipeline`
3. Select "Pipeline" and click OK
4. In the configuration page:

**General Section:**
- Description: "Pipeline for Simple Java Application"
- Check "GitHub project" and enter your repository URL

**Build Triggers:**
- Check "GitHub hook trigger for GITScm polling" (for automatic builds)

**Pipeline Section:**
- Definition: "Pipeline script from SCM"
- SCM: Git
- Repository URL: `https://github.com/YOUR_USERNAME/simple-java-app.git`
- Branch Specifier: `*/main`
- Script Path: `Jenkinsfile`

5. Click "Save"

### Step 4: Run Your First Build
1. Click "Build Now" on your pipeline job
2. Watch the build progress in the console output
3. Verify all stages complete successfully

---

## Part 5: Set Up Automatic Builds (Optional)

### Step 1: Configure GitHub Webhook
1. In your GitHub repository, go to Settings → Webhooks
2. Click "Add webhook"
3. Payload URL: `http://YOUR_JENKINS_URL/github-webhook/`
4. Content type: `application/json`
5. Select "Just the push event"
6. Click "Add webhook"

### Step 2: Test Automatic Build
1. Make a small change to your Java code
2. Commit and push the change
3. Verify that Jenkins automatically starts a new build

---

## Expected Output

When your pipeline runs successfully, you should see:

1. **Build Stage**: Compilation completes without errors
2. **Test Stage**: All unit tests pass (4 tests)
3. **Package Stage**: JAR file created in `target/` directory
4. **Archive Stage**: Artifacts available for download

**Console Output Example:**
```
Building the application...
[INFO] Building Simple Java Application 1.0-SNAPSHOT
[INFO] BUILD SUCCESS

Running unit tests...
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0

Packaging the application...
Building jar: target/simple-java-app-1.0-SNAPSHOT.jar
```

---

## Troubleshooting

### Common Issues and Solutions

**Issue 1: Maven/JDK not found**
- Verify tool names in Jenkinsfile match Global Tool Configuration
- Ensure tools are properly installed and configured

**Issue 2: Tests failing**
- Check Java version compatibility
- Verify test dependencies in pom.xml

**Issue 3: Git checkout fails**
- Verify repository URL is correct
- Check Jenkins has access to the repository

**Issue 4: "Batch scripts can only be run on Windows nodes" Error**
- This occurs when using `bat` commands on a Linux/Mac Jenkins server
- **Solution**: Change all `bat` commands to `sh` in your Jenkinsfile
- **Example**: Change `bat 'mvn clean compile'` to `sh 'mvn clean compile'`

**Issue 5: Build fails on Windows**
- Jenkinsfile uses `sh` commands for Linux/Mac
- For Windows, change `sh` to `bat`

### Verification Steps
1. ✅ Local Maven build works: `mvn clean test package`
2. ✅ Repository accessible: Can clone from GitHub
3. ✅ Jenkins tools configured: Maven and JDK installed
4. ✅ Pipeline syntax valid: No parsing errors
5. ✅ All stages complete: Green build status

---

## Next Steps and Enhancements

Once you have the basic pipeline working, consider these improvements:

1. **Add Code Quality Checks**:
   - Integrate SonarQube for code analysis
   - Add Checkstyle for code style validation

2. **Enhanced Testing**:
   - Add integration tests
   - Include code coverage reporting with JaCoCo

3. **Deployment Automation**:
   - Add deployment stages for different environments
   - Implement blue-green deployment strategy

4. **Notifications**:
   - Email notifications on build failure
   - Slack integration for team updates

5. **Security**:
   - Scan dependencies for vulnerabilities
   - Add security testing stage

This exercise provides a solid foundation for understanding Jenkins pipelines with Java applications and can be extended based on your specific needs and requirements.