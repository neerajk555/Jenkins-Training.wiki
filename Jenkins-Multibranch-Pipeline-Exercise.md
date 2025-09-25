## Overview
This exercise will guide you through creating a Jenkins multibranch pipeline that automatically builds and deploys different branches of your application with branch-specific configurations. You'll learn how to handle feature branches, development, and main branches differently.

## Prerequisites
- Completed the basic Java Jenkins pipeline exercise (or similar knowledge)
- Java 17 or higher installed
- Maven 3.6+ installed
- Git installed
- Jenkins server with Pipeline plugins
- GitHub account
- Basic understanding of Git branching

## Learning Objectives
By the end of this exercise, you will:
- Understand multibranch pipeline concepts
- Create branch-specific build configurations
- Set up automatic branch discovery
- Implement different deployment strategies per branch
- Configure branch-based build triggers

---

## Part 1: Prepare the Repository Structure

### Step 1: Clone Your Existing Java Application
If you completed the previous exercise, clone your existing repository:

```bash
git clone https://github.com/YOUR_USERNAME/simple-java-app.git
cd simple-java-app
```

Or create a new one following the basic Java pipeline exercise first.

### Step 2: Create Branch-Specific Configuration
Create a `config` directory with environment-specific properties:

```bash
mkdir config
```

Create `config/application-dev.properties`:
```properties
app.environment=development
app.debug=true
app.port=8080
app.database.url=jdbc:h2:mem:devdb
deployment.target=dev-server
```

Create `config/application-staging.properties`:
```properties
app.environment=staging
app.debug=false
app.port=8090
app.database.url=jdbc:postgresql://staging-db:5432/appdb
deployment.target=staging-server
```

Create `config/application-prod.properties`:
```properties
app.environment=production
app.debug=false
app.port=8080
app.database.url=jdbc:postgresql://prod-db:5432/appdb
deployment.target=production-server
```

---

## Part 2: Create Enhanced Jenkinsfile for Multibranch

### Step 1: Replace Existing Jenkinsfile
Create a new `Jenkinsfile` that handles different branches:

```groovy
pipeline {
    agent any
    
    tools {
        maven 'Maven-3.8.6'
        jdk 'JDK-17'
    }
    
    environment {
        MAVEN_OPTS = '-Dmaven.test.failure.ignore=true'
        APP_NAME = 'simple-java-app'
        BUILD_NUMBER_FORMATTED = String.format("%03d", BUILD_NUMBER as Integer)
    }
    
    stages {
        stage('Checkout & Info') {
            steps {
                echo "Building branch: ${env.BRANCH_NAME}"
                echo "Build number: ${BUILD_NUMBER_FORMATTED}"
                echo "Workspace: ${env.WORKSPACE}"
                
                script {
                    // Determine environment based on branch
                    if (env.BRANCH_NAME == 'main') {
                        env.ENVIRONMENT = 'prod'
                        env.DEPLOY_ENABLED = 'true'
                    } else if (env.BRANCH_NAME == 'develop') {
                        env.ENVIRONMENT = 'staging'
                        env.DEPLOY_ENABLED = 'true'
                    } else if (env.BRANCH_NAME.startsWith('feature/')) {
                        env.ENVIRONMENT = 'dev'
                        env.DEPLOY_ENABLED = 'false'
                    } else {
                        env.ENVIRONMENT = 'dev'
                        env.DEPLOY_ENABLED = 'false'
                    }
                    
                    echo "Environment: ${env.ENVIRONMENT}"
                    echo "Deploy enabled: ${env.DEPLOY_ENABLED}"
                }
            }
        }
        
        stage('Build') {
            steps {
                echo "Building application for ${env.ENVIRONMENT} environment..."
                script {
                    if (isUnix()) {
                        sh 'mvn clean compile'
                    } else {
                        bat 'mvn clean compile'
                    }
                }
            }
        }
        
        stage('Test') {
            parallel {
                stage('Unit Tests') {
                    steps {
                        echo 'Running unit tests...'
                        script {
                            if (isUnix()) {
                                sh 'mvn test'
                            } else {
                                bat 'mvn test'
                            }
                        }
                    }
                    post {
                        always {
                            junit 'target/surefire-reports/*.xml'
                            publishTestResults testResultsPattern: 'target/surefire-reports/*.xml'
                        }
                    }
                }
                
                stage('Code Quality') {
                    when {
                        anyOf {
                            branch 'main'
                            branch 'develop'
                        }
                    }
                    steps {
                        echo 'Running code quality checks...'
                        // Placeholder for SonarQube or other quality gates
                        script {
                            if (isUnix()) {
                                sh 'echo "Code quality checks would run here"'
                            } else {
                                bat 'echo "Code quality checks would run here"'
                            }
                        }
                    }
                }
            }
        }
        
        stage('Package') {
            steps {
                echo "Packaging application with ${env.ENVIRONMENT} configuration..."
                script {
                    // Copy environment-specific configuration
                    if (isUnix()) {
                        sh "cp config/application-${env.ENVIRONMENT}.properties src/main/resources/application.properties || true"
                        sh 'mvn package -DskipTests'
                    } else {
                        bat "copy config\\application-${env.ENVIRONMENT}.properties src\\main\\resources\\application.properties 2>nul || echo \"Config file not found, using defaults\""
                        bat 'mvn package -DskipTests'
                    }
                }
            }
        }
        
        stage('Archive Artifacts') {
            steps {
                echo 'Archiving build artifacts...'
                script {
                    def artifactName = "${APP_NAME}-${env.ENVIRONMENT}-${BUILD_NUMBER_FORMATTED}.jar"
                    if (isUnix()) {
                        sh "cp target/*.jar target/${artifactName}"
                    } else {
                        bat "copy target\\*.jar target\\${artifactName}"
                    }
                }
                
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
                
                // Archive environment-specific artifacts
                script {
                    if (fileExists("config/application-${env.ENVIRONMENT}.properties")) {
                        archiveArtifacts artifacts: "config/application-${env.ENVIRONMENT}.properties", fingerprint: true
                    }
                }
            }
        }
        
        stage('Deploy') {
            when {
                expression { env.DEPLOY_ENABLED == 'true' }
            }
            steps {
                script {
                    echo "Deploying to ${env.ENVIRONMENT} environment..."
                    
                    switch(env.ENVIRONMENT) {
                        case 'prod':
                            echo 'Deploying to PRODUCTION...'
                            echo 'Would deploy to production server here'
                            // Add production deployment steps
                            break
                            
                        case 'staging':
                            echo 'Deploying to STAGING...'
                            echo 'Would deploy to staging server here'
                            // Add staging deployment steps
                            break
                            
                        case 'dev':
                            echo 'Deploying to DEVELOPMENT...'
                            echo 'Would deploy to development server here'
                            // Add development deployment steps
                            break
                    }
                }
            }
        }
    }
    
    post {
        always {
            echo "Pipeline completed for branch: ${env.BRANCH_NAME}"
            cleanWs()
        }
        success {
            echo "✅ Build successful for ${env.BRANCH_NAME} (${env.ENVIRONMENT})"
            script {
                if (env.BRANCH_NAME == 'main') {
                    echo "🚀 Production deployment completed successfully!"
                }
            }
        }
        failure {
            echo "❌ Build failed for ${env.BRANCH_NAME}"
        }
        unstable {
            echo "⚠️  Build unstable for ${env.BRANCH_NAME}"
        }
    }
}
```

---

## Part 3: Create Branch Structure

### Step 1: Create Development Branch
```bash
# Create and switch to develop branch
git checkout -b develop

# Make a small change to indicate this is develop branch
echo "# Development Branch" >> README-dev.md
git add README-dev.md
git commit -m "Add development branch indicator"
git push -u origin develop
```

### Step 2: Create Feature Branch
```bash
# Create feature branch from develop
git checkout develop
git checkout -b feature/add-calculator

# Add a simple calculator class
mkdir -p src/main/java/com/example/app/utils
```

Create `src/main/java/com/example/app/utils/Calculator.java`:
```java
package com.example.app.utils;

public class Calculator {
    
    public double add(double a, double b) {
        return a + b;
    }
    
    public double subtract(double a, double b) {
        return a - b;
    }
    
    public double multiply(double a, double b) {
        return a * b;
    }
    
    public double divide(double a, double b) {
        if (b == 0) {
            throw new IllegalArgumentException("Division by zero is not allowed");
        }
        return a / b;
    }
}
```

Create test for the calculator `src/test/java/com/example/app/utils/CalculatorTest.java`:
```java
package com.example.app.utils;

import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.BeforeEach;
import static org.junit.jupiter.api.Assertions.*;

class CalculatorTest {
    
    private Calculator calculator;
    
    @BeforeEach
    void setUp() {
        calculator = new Calculator();
    }
    
    @Test
    void testAdd() {
        assertEquals(5.0, calculator.add(2.0, 3.0));
        assertEquals(0.0, calculator.add(-1.0, 1.0));
    }
    
    @Test
    void testSubtract() {
        assertEquals(1.0, calculator.subtract(3.0, 2.0));
        assertEquals(-2.0, calculator.subtract(-1.0, 1.0));
    }
    
    @Test
    void testMultiply() {
        assertEquals(6.0, calculator.multiply(2.0, 3.0));
        assertEquals(0.0, calculator.multiply(0.0, 5.0));
    }
    
    @Test
    void testDivide() {
        assertEquals(2.0, calculator.divide(6.0, 3.0));
        assertEquals(0.5, calculator.divide(1.0, 2.0));
        
        assertThrows(IllegalArgumentException.class, () -> {
            calculator.divide(5.0, 0.0);
        });
    }
}
```

Commit and push the feature:
```bash
git add .
git commit -m "Add calculator utility class with tests"
git push -u origin feature/add-calculator
```

### Step 3: Update Main Branch
```bash
git checkout main

# Update main branch Jenkinsfile
git add Jenkinsfile config/
git commit -m "Add multibranch pipeline configuration"
git push origin main
```

---

## Part 4: Configure Multibranch Pipeline in Jenkins

### Step 1: Create Multibranch Pipeline Job
1. From Jenkins Dashboard, click "New Item"
2. Enter name: `simple-java-app-multibranch`
3. Select "Multibranch Pipeline" and click OK

### Step 2: Configure Branch Sources
In the configuration page:

**Branch Sources:**
- Click "Add source" → Git
- Project Repository: `https://github.com/YOUR_USERNAME/simple-java-app.git`

**Build Configuration:**
- Mode: by Jenkinsfile
- Script Path: `Jenkinsfile`

**Scan Multibranch Pipeline Triggers:**
- Check "Periodically if not otherwise run"
- Interval: 1 minute (for testing)

**Branch Discovery:**
- Discover branches: All branches
- Discover pull requests from origin: Merging the pull request with current target branch revision
- Discover pull requests from forks: Trust contributors

### Step 3: Advanced Configuration (Optional)
**Property Strategy:**
- All branches get the same properties

**Orphaned Item Strategy:**
- Discard old items: Check
- Days to keep old items: 7
- Max # of old items to keep: 10

Click "Save"

---

## Part 5: Test the Multibranch Pipeline

### Step 1: Initial Scan
1. Jenkins will automatically scan your repository
2. You should see builds triggered for:
   - `main` branch (production deployment)
   - `develop` branch (staging deployment)  
   - `feature/add-calculator` branch (development, no deployment)

### Step 2: Verify Branch-Specific Behavior
Check each branch build and verify:

**Main Branch:**
- Environment: prod
- Deploy enabled: true
- Runs code quality checks
- Creates production artifacts

**Develop Branch:**
- Environment: staging
- Deploy enabled: true
- Runs code quality checks
- Creates staging artifacts

**Feature Branch:**
- Environment: dev
- Deploy enabled: false
- Skips code quality checks
- Creates development artifacts

### Step 3: Test Pull Request Workflow
1. Create a pull request from `feature/add-calculator` to `develop`
2. Jenkins should automatically build the PR
3. Merge the PR and verify `develop` branch rebuilds
4. Create PR from `develop` to `main` for production release

---

## Part 6: Enhanced Features (Optional)

### Step 1: Add Branch Protection
Create `.jenkins/branch-protection.groovy`:
```groovy
if (env.BRANCH_NAME == 'main') {
    properties([
        buildDiscarder(logRotator(numToKeepStr: '10')),
        parameters([
            booleanParam(name: 'FORCE_DEPLOY', defaultValue: false, description: 'Force deployment even if tests fail'),
            choice(name: 'DEPLOYMENT_TYPE', choices: ['rolling', 'blue-green', 'canary'], description: 'Deployment strategy')
        ])
    ])
}
```

### Step 2: Add Conditional Stages
Add to your Jenkinsfile:
```groovy
stage('Security Scan') {
    when {
        anyOf {
            branch 'main'
            branch 'develop'
            changeRequest()
        }
    }
    steps {
        echo 'Running security scan...'
        // Add security scanning tools here
    }
}

stage('Performance Tests') {
    when {
        branch 'main'
    }
    steps {
        echo 'Running performance tests...'
        // Add performance testing here
    }
}
```

---

## Expected Results

When your multibranch pipeline is working correctly:

### Branch Discovery
- Jenkins automatically discovers new branches
- Each branch gets its own pipeline instance
- Old/deleted branches are cleaned up automatically

### Build Differentiation
- **Main**: Full pipeline with production deployment
- **Develop**: Full pipeline with staging deployment
- **Feature branches**: Build and test only, no deployment
- **Pull requests**: Validation builds

### Console Output Examples
```
[main] Building branch: main
[main] Environment: prod
[main] Deploy enabled: true
[main] ✅ Build successful for main (prod)
[main] 🚀 Production deployment completed successfully!

[develop] Building branch: develop  
[develop] Environment: staging
[develop] Deploy enabled: true
[develop] ✅ Build successful for develop (staging)

[feature/add-calculator] Building branch: feature/add-calculator
[feature/add-calculator] Environment: dev
[feature/add-calculator] Deploy enabled: false
[feature/add-calculator] ✅ Build successful for feature/add-calculator (dev)
```

---

## Troubleshooting

### Common Issues

**Issue 1: No branches discovered**
- Check repository URL and credentials
- Verify branch discovery settings
- Manually trigger "Scan Multibranch Pipeline Now"

**Issue 2: Builds not triggered automatically**
- Verify webhook configuration in GitHub
- Check scan trigger settings
- Ensure branch patterns match your branches

**Issue 3: Environment variables not set correctly**
- Check script syntax in Jenkinsfile
- Verify branch name matching logic
- Add debug echo statements

**Issue 4: Configuration files not found**
- Ensure config files are committed to all branches
- Add existence checks in pipeline script
- Use fallback configurations

### Verification Checklist
1. ✅ All branches appear in Jenkins UI
2. ✅ Each branch builds with correct environment
3. ✅ Deployment logic works per branch type
4. ✅ Pull requests trigger builds
5. ✅ Artifacts are branch-specific
6. ✅ Old branches are cleaned up

---

## Next Steps

Once your multibranch pipeline is working:

1. **GitFlow Integration**: Implement full GitFlow branching model
2. **Environment Promotion**: Add manual promotion between environments
3. **Approval Gates**: Add manual approval for production deployments
4. **Monitoring**: Integrate with monitoring and alerting systems
5. **Advanced Deployments**: Implement blue-green or canary deployments

This exercise demonstrates the power of multibranch pipelines for managing complex deployment workflows across different environments and development stages.