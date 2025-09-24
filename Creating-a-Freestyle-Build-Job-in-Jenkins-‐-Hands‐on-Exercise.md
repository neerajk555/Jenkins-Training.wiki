## Objective
- Create a GitHub repository
- Add a Java program to the repository
- Set up a freestyle build job in Jenkins
- Build a Java program using Jenkins

## Prerequisites
- Jenkins installed and running
- Git installed and configured
- GitHub account
- Java Development Kit (JDK) installed
- Maven installed (for building Java projects)

## Required Tools
- Jenkins
- Git
- Java JDK
- Maven
- GitHub account
- Web browser

## Exercise Steps

### Exercise 1: Creating a GitHub Repository
1. Log in to your GitHub account
2. Click "New" to create a repository
3. Configure repository:
   - Name: "jenkins-java-project"
   - Description: "A simple Java project for Jenkins build"
   - Choose "Public"
   - Initialize with README
4. Click "Create repository"

### Exercise 2: Adding a Java Program

#### Step 2.1: Setting Up Project Directory (Ubuntu)
1. Clone the repository locally:
   ```bash
   # Create a workspace directory (if not exists)
   mkdir -p ~/workspace
   cd ~/workspace
   
   # Clone the repository
   git clone https://github.com/yourusername/jenkins-java-project.git
   cd jenkins-java-project
   ```

2. Create a Maven project structure:
   ```bash
   # Create source and test directories
   mkdir -p src/main/java/com/example
   mkdir -p src/test/java/com/example
   
   # Set appropriate permissions
   chmod 755 src
   ```

> Explanation: We first create a workspace directory to keep our projects organized. The `-p` flag in mkdir creates parent directories if they don't exist. The chmod command sets read, write, and execute permissions for the owner, and read and execute for others.

3. Create `pom.xml` in the root directory:
   ```bash
   # Create pom.xml file
   touch pom.xml
   
   # Open with your preferred editor (nano in this example)
   nano pom.xml
   ```

   Add the following content to pom.xml:
   ```xml
   <?xml version="1.0" encoding="UTF-8"?>
   <project xmlns="http://maven.apache.org/POM/4.0.0"
            xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
            xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
       <modelVersion>4.0.0</modelVersion>
       
       <groupId>com.example</groupId>
       <artifactId>jenkins-java-project</artifactId>
       <version>1.0-SNAPSHOT</version>
       
       <properties>
           <maven.compiler.source>11</maven.compiler.source>
           <maven.compiler.target>11</maven.compiler.target>
       </properties>
       
       <dependencies>
           <dependency>
               <groupId>junit</groupId>
               <artifactId>junit</artifactId>
               <version>4.13.2</version>
               <scope>test</scope>
           </dependency>
       </dependencies>
   </project>
   ```

4. Create the Calculator class:
   ```bash
   # Create the file
   touch src/main/java/com/example/Calculator.java
   
   # Open with nano editor
   nano src/main/java/com/example/Calculator.java
   ```

   Add the following Java code:
   ```java
   package com.example;

   public class Calculator {
       public int add(int a, int b) {
           return a + b;
       }
       
       public int subtract(int a, int b) {
           return a - b;
       }
   }
   ```

5. Create a test class:
   ```bash
   # Create the test file
   touch src/test/java/com/example/CalculatorTest.java
   
   # Open with nano editor
   nano src/test/java/com/example/CalculatorTest.java
   ```

   Add the following test code:
   ```java
   package com.example;

   import org.junit.Test;
   import static org.junit.Assert.*;

   public class CalculatorTest {
       Calculator calculator = new Calculator();
       
       @Test
       public void testAdd() {
           assertEquals(4, calculator.add(2, 2));
       }
       
       @Test
       public void testSubtract() {
           assertEquals(2, calculator.subtract(4, 2));
       }
   }
   ```

6. Commit and push the code:
   ```bash
   git add .
   git commit -m "Add Calculator class with tests"
   git push origin main
   ```

### Exercise 3: Creating a Freestyle Build Job

> Before starting this exercise, ensure Jenkins has JDK and Maven properly configured in Global Tool Configuration.

1. Open Jenkins dashboard in your web browser (http://localhost:8080)
2. Click "New Item" on the top-left menu
3. Configure new job:
   - Enter name: "Java-Calculator-Build"
   - Select "Freestyle project"
   - Click "OK"

> Explanation: A Freestyle project is a highly flexible project type that allows you to build, test, and deploy software using various configurations and build steps.

4. Configure project:
   a. Under "Source Code Management":
      - Select "Git"
      - Repository URL: Your GitHub repository URL
      - Branch: */main

   b. Under "Build Environment":
      - Check "Delete workspace before build starts"

   c. Under "Build":
      - Click "Add build step"
      - Select "Invoke top-level Maven targets"
      - Goals: `clean test package`

   d. Under "Post-build Actions":
      - Add "Archive the artifacts"
      - Files to archive: `target/*.jar`
      - Add "Publish JUnit test result report"
      - Test report XMLs: `target/surefire-reports/*.xml`

5. Click "Save"

### Exercise 4: Building the Java Program
1. Click "Build Now" in the project dashboard
2. Monitor the build progress in "Console Output"
3. After build completion:
   - Check "Build History"
   - View test results
   - Examine archived artifacts

## Practice Tasks

### Task 1: Modify the Java Program
1. Add a new method to Calculator.java:
   ```java
   public int multiply(int a, int b) {
       return a * b;
   }
   ```
2. Add corresponding test
3. Commit and push
4. Trigger a new build
5. Verify test results

### Task 2: Configure Build Triggers
1. Go to project configuration
2. Set up "Build Triggers"
3. Configure "Poll SCM" with schedule: `*/5 * * * *`
4. Make a change to the repository
5. Verify automatic build trigger

### Task 3: Add Build Parameters
1. Configure job as parameterized build
2. Add string parameter:
   - Name: VERSION
   - Default Value: 1.0
3. Modify pom.xml to use parameter
4. Run build with different versions

## Validation Checklist
- [ ] Repository created and code pushed successfully
- [ ] Jenkins job configured correctly
- [ ] Build completes successfully
- [ ] Tests pass
- [ ] Artifacts archived properly
- [ ] Build triggers working
- [ ] Parameters functioning as expected

## Troubleshooting Guide
1. Build Failures:
   - Check Maven configuration in Jenkins
   - Verify JDK installation
   - Review console output for errors

2. Git Issues:
   - Verify repository URL
   - Check branch name
   - Confirm credentials

3. Test Failures:
   - Review test reports
   - Check test code
   - Verify Java version compatibilit

---
Note: Replace placeholder values (yourusername) with your actual GitHub username
