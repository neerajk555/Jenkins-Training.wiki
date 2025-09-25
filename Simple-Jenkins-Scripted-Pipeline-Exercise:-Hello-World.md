This exercise will guide you through creating a basic "Hello World" pipeline in Jenkins using **Scripted Syntax**.

## What is a Scripted Pipeline?

A **Scripted Pipeline** is a flexible way to define your build process in Jenkins using Groovy programming language. Unlike declarative pipelines, scripted pipelines give you full programmatic control and flexibility, allowing you to write complex logic and conditional statements directly in your pipeline code.

### Scripted vs Declarative:
- **Scripted**: More flexible, uses pure Groovy, no predefined structure
- **Declarative**: More structured, easier for beginners, limited flexibility

## Prerequisites

1. Jenkins installed and running
2. Access to Jenkins dashboard
3. Basic understanding of Groovy syntax (helpful but not required)

## Step-by-Step Exercise

### Step 1: Create a New Pipeline Job

1. Open Jenkins in your browser (usually `http://localhost:8080`)
2. Click "New Item" in the left sidebar
3. Enter job name: `hello-world-scripted-pipeline`
4. Select "Pipeline" as the project type
5. Click "OK"

**What this step does:**
This creates a new pipeline job in Jenkins. The pipeline job type allows you to define your entire build process as code, which can be version controlled, reviewed, and reused. Jenkins creates a dedicated workspace and configuration area for this pipeline where it will:
- Store build history and logs
- Manage workspace files and artifacts  
- Handle job permissions and settings
- Provide execution environment for your pipeline script

### Step 2: Configure Pipeline Settings

1. In the job configuration page, scroll down to the "Pipeline" section
2. In the "Definition" dropdown, select "Pipeline script"
3. Leave "Use Groovy Sandbox" checked for security

**What this step does:**
- **Pipeline script selection**: This tells Jenkins you'll write the pipeline code directly in the job configuration rather than loading it from a source code repository like Git
- **Groovy Sandbox**: This is a security mechanism that restricts certain Groovy operations to prevent malicious code execution. It allows most common pipeline operations while blocking potentially dangerous system calls, file operations, and network access that could compromise the Jenkins server

### Step 3: Write the Scripted Pipeline Code

In the "Script" text area, enter this scripted pipeline code:

```groovy
node {
    try {
        // Stage 1: Hello World
        stage('Hello World') {
            echo 'Hello, World! This is my first Jenkins Scripted Pipeline!'
            echo 'Pipeline started at: ' + new Date()
        }
        
        // Stage 2: Environment Information
        stage('Environment Info') {
            echo "Job Name: ${env.JOB_NAME}"
            echo "Build Number: ${env.BUILD_NUMBER}"
            echo "Jenkins URL: ${env.JENKINS_URL}"
            echo "Workspace Path: ${env.WORKSPACE}"
            echo "Node Name: ${env.NODE_NAME}"
        }
        
        // Stage 3: Simple Calculations
        stage('Simple Operations') {
            def buildNum = env.BUILD_NUMBER as Integer
            def nextBuild = buildNum + 1
            echo "Current build: ${buildNum}"
            echo "Next build will be: ${nextBuild}"
            
            // Simple loop demonstration
            for (int i = 1; i <= 3; i++) {
                echo "Loop iteration: ${i}"
            }
        }
        
        // Stage 4: Conditional Logic
        stage('Conditional Logic') {
            def currentHour = new Date().getHours()
            if (currentHour < 12) {
                echo "Good morning! It's ${currentHour} o'clock"
            } else if (currentHour < 18) {
                echo "Good afternoon! It's ${currentHour} o'clock"
            } else {
                echo "Good evening! It's ${currentHour} o'clock"
            }
        }
        
        // Success message
        echo 'Pipeline completed successfully!'
        
    } catch (Exception e) {
        echo "Pipeline failed with error: ${e.getMessage()}"
        throw e
    } finally {
        echo 'This always runs - pipeline finished'
    }
}
```

**What each part does in detail:**

#### `node` Block:
```groovy
node {
    // All pipeline code goes here
}
```
- **Purpose**: The `node` block allocates an executor (build agent) to run your pipeline
- **Functionality**: Jenkins will find an available agent and create a workspace directory on that agent
- **Resource Management**: Automatically manages workspace cleanup and agent allocation
- **Without parameters**: `node` without parameters means "run on any available agent"
- **Alternative**: You could specify `node('label')` to run on agents with specific labels

#### `try-catch-finally` Structure:
```groovy
try {
    // Main pipeline logic
} catch (Exception e) {
    // Error handling
} finally {
    // Cleanup code
}
```
- **try block**: Contains the main pipeline logic that might fail
- **catch block**: Handles any exceptions that occur during pipeline execution
- **finally block**: Always executes regardless of success or failure, perfect for cleanup tasks
- **Error handling**: Provides proper error reporting and prevents pipeline crashes from leaving resources in bad states

#### Stage Breakdown:

**Stage 1 - Hello World:**
```groovy
stage('Hello World') {
    echo 'Hello, World! This is my first Jenkins Scripted Pipeline!'
    echo 'Pipeline started at: ' + new Date()
}
```
- **`stage()` function**: Creates a named stage that appears in Jenkins UI and build logs
- **Visual representation**: Stages show up in the Jenkins pipeline visualization
- **`echo` command**: Outputs text to the console log
- **`new Date()`**: Creates a timestamp showing when the pipeline started
- **String concatenation**: Uses `+` operator to combine strings

**Stage 2 - Environment Info:**
```groovy
stage('Environment Info') {
    echo "Job Name: ${env.JOB_NAME}"
    // ... more environment variables
}
```
- **Environment variables**: `env.VARIABLE_NAME` accesses Jenkins built-in environment variables
- **String interpolation**: `${variable}` syntax embeds variable values in strings
- **Key variables explained**:
  - `JOB_NAME`: The name you gave your Jenkins job
  - `BUILD_NUMBER`: Auto-incrementing number for each build execution
  - `JENKINS_URL`: Base URL of your Jenkins instance
  - `WORKSPACE`: File system path where Jenkins runs this job
  - `NODE_NAME`: Name of the Jenkins agent executing this build

**Stage 3 - Simple Operations:**
```groovy
stage('Simple Operations') {
    def buildNum = env.BUILD_NUMBER as Integer
    def nextBuild = buildNum + 1
    // ... loop logic
}
```
- **Variable declaration**: `def` keyword creates local variables
- **Type casting**: `as Integer` converts string to number
- **Arithmetic**: Standard mathematical operations
- **For loop**: Demonstrates basic programming constructs in Groovy
- **Variable scope**: Variables defined with `def` are local to the stage

**Stage 4 - Conditional Logic:**
```groovy
stage('Conditional Logic') {
    def currentHour = new Date().getHours()
    if (currentHour < 12) {
        // Morning logic
    } else if (currentHour < 18) {
        // Afternoon logic
    } else {
        // Evening logic
    }
}
```
- **Date operations**: `new Date().getHours()` gets current hour (0-23)
- **Conditional statements**: Standard if/else if/else logic
- **Time-based logic**: Demonstrates how pipelines can behave differently based on execution time
- **Dynamic behavior**: Shows how scripted pipelines can adapt based on runtime conditions

### Step 4: Save and Execute

1. Click "Save" to save your pipeline configuration
2. You'll be redirected to the job's main page
3. Click "Build Now" in the left sidebar
4. Watch the "Build History" section for your build to appear

**What this step does:**
- **Save operation**: Persists your pipeline script in Jenkins' configuration database
- **Build trigger**: "Build Now" immediately queues your pipeline for execution
- **Resource allocation**: Jenkins finds an available agent and allocates workspace
- **Execution start**: Your scripted pipeline begins running on the allocated agent

### Step 5: Monitor Execution

1. Click on the build number (e.g., "#1") in the Build History
2. Click "Console Output" to see real-time logs
3. Observe each stage executing in sequence

**What this step does:**
**Console Output shows:**
- Real-time streaming of pipeline execution
- Each stage's start and completion
- All `echo` statement outputs
- Timing information for each stage
- Any error messages or stack traces
- Final success or failure status

**Build visualization:**
- Jenkins provides a visual representation of your pipeline stages
- You can see which stage is currently executing
- Failed stages are clearly marked
- Stage duration timing helps identify performance bottlenecks

### Step 6: Analyze Results

You should see output similar to:
```
Started by user [your username]
Running in Durability level: MAX_SURVIVABILITY
[Pipeline] Start of Pipeline
[Pipeline] node
Running on Jenkins in /var/jenkins_home/workspace/hello-world-scripted-pipeline
[Pipeline] {
[Pipeline] stage
[Pipeline] { (Hello World)
[Pipeline] echo
Hello, World! This is my first Jenkins Scripted Pipeline!
[Pipeline] echo
Pipeline started at: Wed Sep 25 14:30:15 UTC 2025
[Pipeline] }
[Pipeline] stage
[Pipeline] { (Environment Info)
[Pipeline] echo
Job Name: hello-world-scripted-pipeline
[Pipeline] echo
Build Number: 1
... (additional output)
[Pipeline] echo
This always runs - pipeline finished
[Pipeline] }
[Pipeline] End of Pipeline
Finished: SUCCESS
```

**What this output tells you:**
- **Pipeline structure**: Clear indication of stage boundaries and nesting
- **Execution flow**: Sequential execution of stages
- **Variable resolution**: Environment variables properly displayed
- **Success indicators**: "Finished: SUCCESS" confirms everything worked
- **Timing**: You can see how long each stage took to execute

## Understanding Scripted Pipeline Structure

### Basic Structure:
```groovy
node {                    // Allocate agent
    stage('Stage Name') { // Create named stage
        // Your code here
    }
}
```

### Key Differences from Declarative:
1. **Flexibility**: Can write any Groovy code
2. **Control flow**: Full if/else, loops, functions
3. **Error handling**: try/catch/finally blocks
4. **Variable scope**: Standard programming variable rules
5. **No validation**: Jenkins doesn't validate structure beforehand

### Groovy Language Features Used:
- **Variables**: `def variableName = value`
- **String interpolation**: `"Text ${variable} more text"`
- **Conditionals**: `if/else if/else`
- **Loops**: `for`, `while`
- **Exception handling**: `try/catch/finally`
- **Method calls**: `echo()`, `stage()`, `new Date()`

## Best Practices Demonstrated:

1. **Use stages**: Break pipeline into logical phases
2. **Error handling**: Always use try/catch for robust pipelines
3. **Informative output**: Use echo statements to track progress
4. **Variable naming**: Use clear, descriptive variable names
5. **Comments**: Document complex logic sections

## Common Scripted Pipeline Commands:

- `echo "message"`: Print to console
- `sh "command"`: Run shell command (Linux/Mac)
- `bat "command"`: Run batch command (Windows)
- `checkout scm`: Check out source code
- `archiveArtifacts`: Save build artifacts
- `publishTestResults`: Publish test results
- `mail`: Send email notifications

## Next Steps:

After mastering this basic example, you can explore:
1. **Source control integration**: Check out code from Git
2. **Build tools**: Integrate Maven, Gradle, npm
3. **Testing**: Run unit tests and publish results
4. **Deployment**: Deploy applications to servers
5. **Notifications**: Send emails or Slack messages
6. **Parallel execution**: Run multiple tasks simultaneously
7. **Input handling**: Wait for user approval
8. **File operations**: Read/write files in workspace

## Troubleshooting Tips:

1. **Syntax errors**: Check Groovy syntax, especially brackets and quotes
2. **Agent issues**: Ensure Jenkins has available agents
3. **Permissions**: Check script approval settings if using restricted methods
4. **Workspace problems**: Verify agent has sufficient disk space
5. **Environment variables**: Use `env` object to access Jenkins variables

This exercise provides a solid foundation for understanding Jenkins scripted pipelines and demonstrates the flexibility and power of the scripted approach for complex build automation scenarios.
