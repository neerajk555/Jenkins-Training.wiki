### Overview
This exercise will guide you through creating a basic "Hello World" Jenkins pipeline using the **Scripted Pipeline** syntax. Scripted pipelines are written in Groovy and provide maximum flexibility for complex CI/CD workflows.

## Prerequisites
- Jenkins server installed and running
- Basic understanding of Groovy syntax (helpful but not required)
- Access to Jenkins web interface with pipeline creation permissions

---

## Step-by-Step Exercise: Creating a Basic Hello World Scripted Pipeline

### Step 1: Access Jenkins Dashboard
1. Open your web browser and navigate to your Jenkins server URL (typically `http://localhost:8080` for local installations)
2. Log in with your Jenkins credentials

**What this step does:**
This establishes your connection to the Jenkins server where you'll create and manage your pipelines. The Jenkins dashboard is your central hub for all CI/CD operations.

---

### Step 2: Create a New Pipeline Job
1. Click on **"New Item"** from the Jenkins dashboard
2. Enter a job name: `hello-world-scripted-pipeline`
3. Select **"Pipeline"** from the list of job types
4. Click **"OK"** to create the job

**What this step does:**
- Creates a new Jenkins job specifically configured for pipeline execution
- The "Pipeline" job type tells Jenkins to expect pipeline code (either scripted or declarative)
- The job name serves as a unique identifier and will appear in your Jenkins dashboard

---

### Step 3: Configure Pipeline Settings
1. In the job configuration page, scroll down to the **"Pipeline"** section
2. Under **"Definition"**, select **"Pipeline script"**
3. This will display a text area where you can write your pipeline code directly

**What this step does:**
- **"Pipeline script"** option allows you to write the pipeline code directly in Jenkins UI
- Alternative options include:
  - **"Pipeline script from SCM"**: Reads pipeline code from version control (Git, SVN, etc.)
  - This direct approach is perfect for learning and simple pipelines

---

### Step 4: Write the Basic Scripted Pipeline Code

Copy and paste the following scripted pipeline code into the text area:

```groovy
node {
    // Stage 1: Checkout/Preparation
    stage('Preparation') {
        echo 'Starting Hello World Pipeline'
        echo 'Pipeline executed on: ' + env.NODE_NAME
        echo 'Build number: ' + env.BUILD_NUMBER
        echo 'Job name: ' + env.JOB_NAME
    }
    
    // Stage 2: Build
    stage('Build') {
        echo 'Building Hello World application...'
        // Simulate build time
        sleep(2)
        echo 'Build completed successfully!'
    }
    
    // Stage 3: Test
    stage('Test') {
        echo 'Running tests for Hello World application...'
        // Simulate test execution
        sleep(3)
        echo 'All tests passed!'
    }
    
    // Stage 4: Deploy
    stage('Deploy') {
        echo 'Deploying Hello World application...'
        // Simulate deployment
        sleep(2)
        echo 'Hello World application deployed successfully!'
    }
    
    // Stage 5: Notification
    stage('Notification') {
        echo 'Pipeline completed successfully!'
        echo 'Hello World from Jenkins Scripted Pipeline!'
    }
}
```

**Detailed explanation of each component:**

#### `node` Block
```groovy
node {
    // All pipeline steps go here
}
```
- **Purpose**: Allocates an executor (worker) node to run the pipeline
- **Function**: Without specifying a label, Jenkins will use any available node
- **Alternative**: You can specify `node('label')` to run on specific nodes with particular labels

#### `stage` Blocks
```groovy
stage('Stage Name') {
    // Stage-specific steps
}
```
- **Purpose**: Logical grouping of related pipeline steps
- **Visualization**: Each stage appears as a separate column in Jenkins Blue Ocean UI
- **Benefits**: 
  - Better organization and readability
  - Individual stage timing and status tracking
  - Easier debugging when failures occur

#### Environment Variables
```groovy
env.NODE_NAME    // Name of the node executing the pipeline
env.BUILD_NUMBER // Sequential build number for this job
env.JOB_NAME     // Name of the Jenkins job
```
- **Purpose**: Access to Jenkins built-in environment variables
- **Usage**: Provides context about the current build environment
- **Benefits**: Useful for logging, conditional logic, and debugging

#### `echo` Command
```groovy
echo 'Your message here'
```
- **Purpose**: Prints messages to the Jenkins console log
- **Function**: Essential for debugging and providing build status information
- **Output**: Visible in the build console output

#### `sleep` Command
```groovy
sleep(seconds)
```
- **Purpose**: Pauses pipeline execution for specified seconds
- **Use Case**: Simulating long-running processes (builds, tests, deployments)
- **Note**: In real pipelines, replace with actual build/test/deploy commands

---

### Step 5: Save and Build the Pipeline
1. Click **"Save"** to save your pipeline configuration
2. You'll be redirected to the job's main page
3. Click **"Build Now"** to execute your pipeline for the first time

**What this step does:**
- Saves your pipeline configuration in Jenkins
- Triggers the first execution of your pipeline
- Jenkins will allocate a node and begin executing each stage sequentially

---

### Step 6: Monitor Pipeline Execution
1. Watch the **"Build History"** panel on the left side
2. Click on the build number (e.g., `#1`) to view build details
3. Click **"Console Output"** to see real-time logs
4. Observe each stage's execution and output

**What this step does:**
- Provides real-time visibility into pipeline execution
- Console output shows all `echo` statements and system messages
- Build history maintains a record of all pipeline executions
- Stage view (if using Blue Ocean) shows visual pipeline progress

---

### Step 7: Analyze the Results

After the pipeline completes, you should see:

#### Console Output Example:
```
Started by user [your-username]
Running in Durability level: MAX_SURVIVABILITY
[Pipeline] Start of Pipeline
[Pipeline] node
Running on Jenkins in /var/jenkins_home/workspace/hello-world-scripted-pipeline
[Pipeline] {
[Pipeline] stage
[Pipeline] { (Preparation)
[Pipeline] echo
Starting Hello World Pipeline
[Pipeline] echo
Pipeline executed on: built-in
[Pipeline] echo
Build number: 1
[Pipeline] echo
Job name: hello-world-scripted-pipeline
[Pipeline] }
[Pipeline] stage
[Pipeline] { (Build)
[Pipeline] echo
Building Hello World application...
[Pipeline] sleep
Sleeping for 2 sec
[Pipeline] echo
Build completed successfully!
[Pipeline] }
[Pipeline] stage
[Pipeline] { (Test)
[Pipeline] echo
Running tests for Hello World application...
[Pipeline] sleep
Sleeping for 3 sec
[Pipeline] echo
All tests passed!
[Pipeline] }
[Pipeline] stage
[Pipeline] { (Deploy)
[Pipeline] echo
Deploying Hello World application...
[Pipeline] sleep
Sleeping for 2 sec
[Pipeline] echo
Hello World application deployed successfully!
[Pipeline] }
[Pipeline] stage
[Pipeline] { (Notification)
[Pipeline] echo
Pipeline completed successfully!
[Pipeline] echo
Hello World from Jenkins Scripted Pipeline!
[Pipeline] }
[Pipeline] }
[Pipeline] End of Pipeline
Finished: SUCCESS
```

**What each section means:**

1. **Pipeline Start**: Jenkins initializes the pipeline execution
2. **Node Allocation**: Jenkins assigns a worker node to execute the pipeline
3. **Stage Execution**: Each stage runs sequentially, displaying its echo messages
4. **Sleep Simulation**: Shows actual waiting time during sleep commands
5. **Pipeline Completion**: Indicates successful pipeline execution

---

## Understanding Scripted vs Declarative Pipelines

### Scripted Pipeline Characteristics:
- **Syntax**: Pure Groovy code with Jenkins-specific DSL
- **Structure**: Imperative programming style (you tell Jenkins exactly what to do)
- **Flexibility**: Maximum flexibility for complex logic and conditions
- **Learning Curve**: Requires Groovy knowledge for advanced features
- **Error Handling**: Manual try-catch blocks for error handling

### When to Use Scripted Pipelines:
- Complex conditional logic
- Dynamic pipeline generation
- Advanced Groovy programming features needed
- Legacy pipeline migrations
- Maximum control over execution flow

---

## Next Steps and Enhancements

### 1. Add Error Handling
```groovy
node {
    try {
        stage('Build') {
            echo 'Building...'
            // Your build steps here
        }
    } catch (Exception e) {
        echo "Build failed: ${e.getMessage()}"
        currentBuild.result = 'FAILURE'
        throw e
    }
}
```

### 2. Add Conditional Stages
```groovy
node {
    stage('Deploy to Production') {
        if (env.BRANCH_NAME == 'main') {
            echo 'Deploying to production...'
        } else {
            echo 'Skipping production deployment for feature branch'
        }
    }
}
```

### 3. Use Parameters
```groovy
properties([
    parameters([
        string(name: 'ENVIRONMENT', defaultValue: 'dev', description: 'Target environment')
    ])
])

node {
    stage('Deploy') {
        echo "Deploying to environment: ${params.ENVIRONMENT}"
    }
}
```

### 4. Integrate with Version Control
- Move your pipeline code to a `Jenkinsfile` in your repository
- Change pipeline definition to "Pipeline script from SCM"
- Configure repository URL and credentials

---

## Troubleshooting Common Issues

### Issue 1: "No nodes available"
**Solution**: Ensure at least one executor is available on the master node or configure additional nodes.

### Issue 2: Permission denied
**Solution**: Verify your user account has "Build" permissions for the job.

### Issue 3: Syntax errors
**Solution**: Use Jenkins "Replay" feature to test script changes without creating new builds.

### Issue 4: Pipeline hangs
**Solution**: Check for infinite loops, missing node blocks, or unconsumed input prompts.

---

## Key Takeaways

1. **Scripted pipelines** provide maximum flexibility but require Groovy knowledge
2. **Stages** organize your pipeline into logical sections for better visualization
3. **Environment variables** provide context about the build environment
4. **Console output** is essential for debugging and monitoring pipeline execution
5. **Error handling** should be implemented for production pipelines
6. **Version control integration** is recommended for real-world scenarios

This basic Hello World pipeline serves as a foundation for more complex CI/CD workflows. As you become comfortable with this structure, you can add real build tools, testing frameworks, deployment scripts, and notification systems to create robust automated pipelines.
