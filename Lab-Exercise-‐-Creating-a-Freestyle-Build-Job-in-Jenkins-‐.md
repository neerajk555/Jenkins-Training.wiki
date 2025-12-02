# Creating a Freestyle Build Job in Jenkins - Lab Exercise

## Objective
Learn how to create and configure a simple Freestyle job in Jenkins that can build a project, run tests, and display build results.

---

## Prerequisites
- Jenkins server installed and running (accessible at http://localhost:8080 or your Jenkins URL)
- Administrator access to Jenkins
- Basic understanding of Jenkins interface

---

## Part 1: Access Jenkins Dashboard

### Step 1.1: Open Jenkins
1. Open your web browser
2. Navigate to your Jenkins URL: `http://localhost:8080` (or your configured Jenkins address)
3. Log in with your Jenkins credentials if prompted

### Step 1.2: Verify Dashboard Access
- You should see the Jenkins home page
- Look for "New Item" button in the left sidebar
- Note the current job count (should be empty or show existing jobs)

---

## Part 2: Create a New Freestyle Job

### Step 2.1: Click "New Item"
1. Click the **"New Item"** link in the left sidebar
2. You will be redirected to the job creation page

### Step 2.2: Enter Job Name
1. In the **"Enter an item name"** field, type: `HelloWorld-Freestyle`
2. Select **"Freestyle job"** from the list of job types
3. Click the **"OK"** button at the bottom

---

## Part 3: Configure Job General Settings

### Step 3.1: Add Job Description
1. In the **Description** field, enter:
   ```
   This is a simple Freestyle job for learning Jenkins basics.
   It demonstrates a basic build pipeline with checkout, build, and test stages.
   ```

### Step 3.2: Configure Build Parameters (Optional)
1. Check the **"This project is parameterized"** checkbox
2. Click **"Add Parameter"** and select **"String Parameter"**
3. Set the following:
   - **Name**: `BUILD_NAME`
   - **Default value**: `v1.0`
   - **Description**: `Version name for this build`

### Step 3.3: Set Build Timeout
1. Check **"Set build timeout"** checkbox
2. Select **"Absolute"** from the dropdown
3. Set timeout to **15 minutes**

---

## Part 4: Configure Source Code Management (Skip)

### Step 4.1: Source Code Management
For this simple exercise, we will **not configure any source code management**.

1. Scroll down to **"Source Code Management"** section
2. Leave it set to **"None"** (default)
3. This allows us to create a standalone job without external dependencies

---

## Part 5: Configure Build Triggers

### Step 5.1: Trigger Configuration
1. Scroll to **"Build Triggers"** section
2. For this simple exercise, leave all triggers **unchecked**
3. This means the job will only run when manually triggered from the dashboard

### Step 5.2: Manual Trigger
- The job can be triggered manually by clicking **"Build Now"** button
- This is the simplest approach for learning and testing

---

## Part 6: Configure Build Steps

### Step 6.1: Add Build Step
1. Scroll to **"Build"** section
2. Click **"Add build step"** button
3. Select **"Execute shell"** (Linux/Mac) or **"Execute Windows batch command"** (Windows)

### Step 6.2: Add Echo Command (for demonstration)
Enter the following command:

**For Windows (Batch):**
```batch
@echo off
echo ========================================
echo Starting Build: %BUILD_NAME%
echo ========================================
echo Build Number: %BUILD_NUMBER%
echo Build URL: %BUILD_URL%
echo Workspace: %WORKSPACE%
echo ========================================
```

**For Linux/Mac (Shell):**
```bash
#!/bin/bash
echo "========================================"
echo "Starting Build: $BUILD_NAME"
echo "========================================"
echo "Build Number: $BUILD_NUMBER"
echo "Build URL: $BUILD_URL"
echo "Workspace: $WORKSPACE"
echo "========================================"
```

### Step 6.3: Add Second Build Step (Optional)
1. Click **"Add build step"** again
2. Select your build tool (Maven, Gradle, etc.) or **"Execute shell/batch command"**
3. Add a simple command:
   ```
   echo Build completed successfully!
   ```

---

## Part 7: Configure Post-Build Actions

### Step 7.1: Add Archive Artifacts (Optional)
1. Scroll to **"Post-build Actions"** section
2. Click **"Add post-build action"** dropdown
3. Select **"Archive the artifacts"**
4. In **"Files to archive"** field, enter: `**/*.log` (or your artifact pattern)

### Step 7.2: Add Email Notification (Optional)
1. Click **"Add post-build action"** again
2. Select **"Email notification"**
3. Enter your email address in **"Recipients"** field
4. Check **"Send e-mail for every unstable build"**

---

## Part 8: Save and Review Configuration

### Step 8.1: Review Job Configuration
1. Scroll through the entire configuration one more time
2. Verify all settings are correct:
   - Job name: `HelloWorld-Freestyle`
   - Source code management: **None**
   - Build triggers: **None** (manual only)
   - Build steps: Echo commands configured
   - Post-build actions: Optional email notification

### Step 8.2: Save the Job
1. Click the **"Save"** button at the bottom of the page
2. Jenkins will create the job and redirect to the job dashboard

---

## Part 9: Run Your First Build

### Step 9.1: Trigger a Manual Build
1. On the job dashboard, click **"Build Now"** button in the left sidebar
2. Watch the build queue - your job will appear
3. Once the build starts, the build number will appear under **"Build History"**

### Step 9.2: Monitor Build Progress
1. Click on the build number (e.g., `#1`) to view build details
2. Click **"Console Output"** to see real-time build logs
3. Wait for the build to complete

### Step 9.3: Verify Build Success
1. Check the build status indicator:
   - **Blue ball** = Success
   - **Red ball** = Failure
   - **Yellow ball** = Unstable
   - **Gray ball** = Not run

---

## Part 10: Analyze Build Results

### Step 10.1: Review Console Output
1. Open the build's **"Console Output"**
2. Verify your echo statements are displayed
3. Check for any error messages

### Step 10.2: Check Artifacts (if configured)
1. Click on **"Build Artifacts"** section
2. Download and verify archived files

### Step 10.3: Review Build Parameters
1. Check the **"Parameters"** section
2. Verify the `BUILD_NAME` parameter was used correctly

---

## Part 11: Modify and Re-run

### Step 11.1: Update Job Configuration
1. Click **"Configure"** on the job page
2. Modify one setting (e.g., change build description or add a new parameter)
3. Click **"Save"**

### Step 11.2: Build Again
1. Click **"Build Now"** to trigger build #2
2. Compare results with the previous build
3. Note the build history shows both builds

---

## Part 12: Cleanup and Best Practices

### Step 12.1: Configure Build Retention
1. Click **"Configure"** on the job
2. Scroll to **"Build Environment"** section
3. Configure **"Log Rotation"**:
   - **Days to keep builds**: 30
   - **Max # of builds to keep**: 50

### Step 12.2: Add Job Labels
1. In the job configuration, add **"Labels"**: `tutorial`, `freestyle`
2. This helps organize jobs by category

### Step 12.3: Save Final Configuration
1. Click **"Save"** to apply all changes

---

## Verification Checklist

Before completing this exercise, verify:

- [ ] Job successfully created with name `HelloWorld-Freestyle`
- [ ] At least 2 successful builds completed
- [ ] Console output shows custom echo messages
- [ ] Build history displays multiple builds
- [ ] Job can be triggered manually
- [ ] Build parameters (if added) are passed correctly
- [ ] Build time is recorded
- [ ] No error messages in console output
- [ ] Post-build actions executed (if configured)

---

## Common Issues and Troubleshooting

### Issue: Build Fails Immediately
**Solution**: Check the Console Output for error messages. Ensure all commands are valid for your OS.

### Issue: Build Timeout
**Solution**: Increase the timeout value or optimize your build steps to run faster.

### Issue: Post-Build Actions Not Running
**Solution**: Ensure build succeeded first. Some post-build actions only run on successful builds.

---

## Next Steps

After completing this exercise:

1. **Explore Pipeline Jobs**: Learn about Jenkins Pipeline (Groovy-based jobs)
2. **Add Source Code Management**: Configure Git or other SCM systems
3. **Add Unit Tests**: Configure test result publishing
4. **Setup Notifications**: Configure email, Slack, or Teams notifications
5. **Create Parameterized Builds**: Expand on the BUILD_NAME parameter concept
6. **Build Artifacts**: Archive and manage build outputs
7. **Setup Build Triggers**: Configure automatic builds based on schedules or webhooks

---


