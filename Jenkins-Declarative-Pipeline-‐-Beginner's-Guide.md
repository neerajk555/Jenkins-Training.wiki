This is a simple step-by-step guide. Don't worry if you're new to Jenkins!

## What You'll Do

1. Install Jenkins
2. Create a pipeline job
3. Run it and watch it build your Java project
4. That's it! 🎉

---

## Step 1: Install Required Tools (15 minutes)

Open your Ubuntu terminal and run:

```bash
# Update system
sudo apt update

# Install Java 17
sudo apt install openjdk-17-jdk openjdk-17-jre

# Install Maven
sudo apt install maven

# Install Git
sudo apt install git

# Verify installations
java -version
mvn -version
git --version
```

All commands should show versions without errors.

---

## Step 2: Get the Code (5 minutes)

```bash
# Clone the project
git clone https://github.com/neerajk555/Declarative-Pipeline-Lab.git

# Go into the folder
cd Declarative-Pipeline-Lab

# List files
ls -la
```

You should see:
- `src/` folder (contains Java code)
- `pom.xml` (Maven config)
- `Jenkinsfile` (pipeline definition)
- `README.md` (project info)

---

## Step 3: Test Locally First (5 minutes)

Before using Jenkins, build locally to make sure everything works:

```bash
# Build the project
mvn clean package

# Run the tests
mvn test
```

You should see: `BUILD SUCCESS`

If this fails, Jenkins will also fail. So fix it here first!

---

## Step 4: Install Jenkins (10 minutes)

```bash
# Install Jenkins
sudo apt install jenkins

# Start it
sudo systemctl start jenkins

# Enable it to start on boot (optional)
sudo systemctl enable jenkins
```

Jenkins will be available at: `http://localhost:8080`

---

## Step 5: Configure Jenkins (10 minutes)

1. **Open Jenkins**: Go to `http://localhost:8080` in your browser
2. **Unlock Jenkins**: 
   - Run this in terminal:
   ```bash
   sudo cat /var/lib/jenkins/secrets/initialAdminPassword
   ```
   - Copy the password and paste it in the browser
   - Click "Continue"

3. **Install Plugins**:
   - Click "Install suggested plugins"
   - Wait for it to finish (2-3 minutes)

4. **Create Admin User**:
   - Fill in the form with your name and password
   - Click "Save and Continue"

5. **Jenkins URL**:
   - Keep default: `http://localhost:8080`
   - Click "Save and Finish"

You should now see the Jenkins Dashboard! ✓

---

## Step 6: Create a Pipeline Job (5 minutes)

1. Click **"New Item"** (top-left)
2. Enter name: `SimplePipeline`
3. Select **"Pipeline"** type
4. Click **"OK"**

---

## Step 7: Add the Jenkinsfile (3 minutes)

You'll now see the job configuration page.

Scroll down to the **"Pipeline"** section:

1. In the **"Definition"** dropdown, select: **"Pipeline script"**
2. You'll see a text area. **Delete any existing text**.
3. Copy the entire Jenkinsfile content from the `DeclarativePipelineLab` folder:
   - Open `Jenkinsfile` in a text editor
   - Copy all the content
   - Paste it in the Jenkins text area

4. Click **"Save"**

---

## Step 8: Run Your First Pipeline (2 minutes)

1. You're back on the job page
2. Click **"Build Now"** (on the left sidebar)
3. Under "Build History", a new build appears (usually as `#1`)
4. Click on it → Click **"Console Output"**

You'll see:

```
Building the project...
[INFO] BUILD SUCCESS

Running tests...
Tests run: 3, Failures: 0, Errors: 0

✓ Build and tests completed successfully!
```

**Congratulations! Your pipeline ran successfully!** 🎉

---

## Understanding What Happened

Your `Jenkinsfile` has 3 stages:

1. **Build** - Runs `mvn clean package` (compiles your Java code)
2. **Test** - Runs `mvn test` (runs your 3 tests)
3. **Success** - Prints success message

That's it! Super simple.

---

## What's the Code Doing?

**Sample.java** - Has one method: `add(a, b)` that adds two numbers

```java
public int add(int a, int b) {
    return a + b;
}
```

**SampleTest.java** - Tests it with 3 tests:
- Test 1: add(5, 3) should equal 8
- Test 2: add(5, 0) should equal 5
- Test 3: add(-2, 3) should equal 1

**Jenkinsfile** - Says:
- Stage 1: Build it with Maven
- Stage 2: Test it with Maven
- Stage 3: Print success message

---

## Try Changing the Code

Let's make a small change to test the pipeline:

1. Open `src/main/java/com/example/Sample.java` in a text editor
2. Change the `add` method:
   ```java
   public int add(int a, int b) {
       return a + b + 1;  // Add 1 to the result
   }
   ```
3. Save the file
4. In Jenkins, click "Build Now" again
5. The build should **FAIL** because the test expects 8, but now gets 9

This shows you how the pipeline catches bugs! ✓

5. Fix it back:
   ```java
   public int add(int a, int b) {
       return a + b;  // Back to normal
   }
   ```
6. Build again - it should succeed

---

## What's Next?

After this works perfectly:

1. **Add to GitHub**:
   ```bash
   # Initialize as git repo
   cd DeclarativePipelineLab
   git add .
   git commit -m "First pipeline"
   git remote add origin https://github.com/neerajk555/Declarative-Pipeline-Lab.git
   git branch -M main
   git push -u origin main
   ```

2. **Add More Features**:
   - Add another method to `Sample.java`
   - Add a test for it in `SampleTest.java`
   - Build and test with Jenkins

3. **Learn More** (if interested):
   - Read about "when" condition in Jenkinsfile
   - Learn about "parallel" stages
   - Add email notifications on failure

---

## Troubleshooting

### "mvn: command not found"
```bash
sudo apt install maven
```

### "java: command not found"
```bash
sudo apt install openjdk-17-jdk
```

### Jenkins not opening
- Make sure it's running: `sudo systemctl status jenkins`
- Try: `http://localhost:8080` (not https)

### Tests don't run in Jenkins
- File must be named `*Test.java`
- Must have `@Test` annotation before test methods
- Check file location: `src/test/java/com/example/SampleTest.java`

### Build fails in Jenkins but works locally
- Check console output for error message
- Usually missing dependency or wrong Maven version
- Try `mvn clean package` locally first

---

## Quick Reference

**Start Jenkins**:
```bash
sudo systemctl start jenkins
```

**Stop Jenkins**:
```bash
sudo systemctl stop jenkins
```

**View Jenkins logs**:
```bash
sudo tail -f /var/log/jenkins/jenkins.log
```

**Rebuild locally**:
```bash
mvn clean package
mvn test
```

---

## Key Concepts Learned

- **Pipeline**: A series of steps Jenkins runs automatically
- **Stage**: One step in the pipeline (Build, Test, etc.)
- **Maven**: Tool to build Java projects
- **Jenkinsfile**: File that defines the pipeline
- **Agent**: Where the pipeline runs (agent any = any machine)

---

## That's All!

You now know:
- ✓ How to set up Jenkins
- ✓ How to create a pipeline job
- ✓ How to define pipeline stages
- ✓ How to run a build and see results
- ✓ How to write tests and see them run

You're ready to use Jenkins in real projects! 🚀

---

**Questions?** Check Jenkins docs: https://www.jenkins.io/doc/
