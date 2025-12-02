# Jenkins Freestyle Build Job with Java Project - Complete Lab Guide

## Part 1: Use the Provided HelloWorldApp Project

A complete HelloWorldApp project folder is provided with all necessary files. This folder contains:

```
HelloWorldApp/
├── pom.xml                  # Maven configuration
├── README.md                # Project documentation
├── JENKINS_SETUP.md         # Jenkins configuration guide
├── .gitignore              # Git ignore rules
└── src/
    ├── main/
    │   └── java/
    │       └── com/
    │           └── example/
    │               └── HelloWorld.java
    └── test/
        └── java/
            └── com/
                └── example/
                    └── HelloWorldTest.java
```

### Step 1: Clone the Repository from GitHub

Clone the HelloWorldApp repository from GitHub:

```bash
git clone https://github.com/neerajk555/HelloWorldApp.git
cd HelloWorldApp
```

You now have the complete project structure with all files including:
- `pom.xml` - Maven configuration
- `README.md` - Project documentation
- `JENKINS_SETUP.md` - Jenkins setup guide
- `.gitignore` - Git ignore rules
- `src/main/java/com/example/HelloWorld.java` - Main application
- `src/test/java/com/example/HelloWorldTest.java` - Unit tests

### Step 2: Verify the Project Structure

Verify that all files are present:

```bash
ls -la
ls -R src/
```

You should see the complete directory structure with Java source files ready to build.

---

## Part 2: Jenkins Freestyle Build Job Configuration

### Prerequisites

- Jenkins installed and running on Ubuntu
- Git plugin enabled (usually installed by default)
- Maven plugin installed in Jenkins
- OpenJDK 17 installed on Jenkins server

**Ubuntu Setup (if not already installed):**
```bash
sudo apt update
sudo apt install openjdk-17-jdk maven
java -version  # Verify OpenJDK 17 is installed
```

### Step 1: Access Jenkins Dashboard

1. Open Jenkins URL (usually `http://localhost:8080`)
2. Log in with your credentials
3. Click **Create a job** or **New Item**

### Step 2: Create New Freestyle Job

1. Enter job name: `HelloWorldApp-Build`
2. Select **Freestyle job**
3. Click **OK**

### Step 3: Configure General Settings

1. **Description**: Enter `Build and test HelloWorldApp from GitHub`
2. **GitHub Project**: 
   - Check the box: ✓ GitHub project
   - URL: `https://github.com/YOUR_USERNAME/HelloWorldApp/`
3. **Build Triggers** section:
   - Check: ✓ **GitHub hook trigger for GITScm polling**
   - (This enables automatic builds on GitHub push)

### Step 4: Configure Source Code Management

1. Select **Git** from Source Code Management
2. Fill in the details:
   - **Repository URL**: `https://github.com/YOUR_USERNAME/HelloWorldApp.git`
   - **Credentials**: Leave blank (for public repo) or add GitHub credentials
   - **Branch Specifier**: `*/main`
   - **Additional Behaviours**: 
     - Click **Add** and select "Clean before checkout"

### Step 5: Configure Build Environment

1. Check: ✓ **Provide Maven environment**
2. Maven Version: Select the latest available (e.g., `3.8.1`)

### Step 6: Configure Build Steps

1. Click **Add build step**
2. Select **Invoke top-level Maven targets**
3. Configure:
   - **Maven Version**: Select your Maven version
   - **Goals**: `clean install`
   
4. (Optional) Add another Maven step for code quality:
   - **Goals**: `clean test`

### Step 7: Configure Post-Build Actions

1. Click **Add post-build action**
2. Select **Publish JUnit test result report**
3. Configure:
   - **Test report XMLs**: `**/target/surefire-reports/*.xml`

4. (Optional) Add archive artifacts:
   - Click **Add post-build action**
   - Select **Archive the artifacts**
   - **Files to archive**: `target/*.jar`

### Step 8: Save and Test

1. Click **Save**
2. Click **Build Now** to test the job
3. Monitor the build progress in the **Console Output**

---

## Part 3: Verify Build Success

### Check Console Output

1. Click on the build number in the **Build History**
2. Click **Console Output**
3. Look for:
   - `[INFO] BUILD SUCCESS`
   - Test results summary
   - JAR file created

### Expected Output Example

```
[INFO] Scanning for projects...
[INFO] 
[INFO] --------------------< com.example:HelloWorldApp >---------------------
[INFO] Building HelloWorldApp 1.0.0
[INFO] --------------------------------[ jar ]---------------------------------
...
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0
[INFO] 
[INFO] --- maven-jar-plugin:3.2.0:jar (default-jar) @ HelloWorldApp ---
[INFO] Building jar: .../target/HelloWorldApp-1.0.0.jar
[INFO] 
[INFO] BUILD SUCCESS
[INFO] Total time:  XX.XXX s
[INFO] Finished at: 2025-12-02T10:00:00+00:00
```

---

## Part 4: (Optional) Manual Testing Before Jenkins

Test the build locally to ensure everything works:

```bash
cd HelloWorldApp

# Build the project
mvn clean install

# Run the application
java -jar target/HelloWorldApp-1.0.0.jar

# Run tests separately
mvn test
```

Expected output:
```
Hello, World! This is a Jenkins CI/CD Example.
```

---

## Summary

✓ Cloned the complete HelloWorldApp project from GitHub
✓ Configured Jenkins Freestyle Build Job
✓ Set up test reporting and artifact archiving

Your Jenkins CI/CD pipeline is now ready to automatically build and test your Java application!

## For Participants

Participants can follow these simple steps to use your GitHub repo:

1. **Clone the repository**:
   ```bash
   git clone https://github.com/neerajk555/HelloWorldApp.git
   cd HelloWorldApp
   ```

2. **Build locally**:
   ```bash
   mvn clean install
   ```

3. **Run the application**:
   ```bash
   java -jar target/HelloWorldApp-1.0.0.jar
   ```

4. **Set up in Jenkins** using the `JENKINS_SETUP.md` guide included in the project

All project files, configurations, and documentation are ready to use!
