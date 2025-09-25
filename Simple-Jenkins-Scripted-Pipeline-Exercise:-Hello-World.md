This exercise will guide you through creating a basic "Hello World" pipeline in Jenkins using **Scripted Syntax**.

## What is a Scripted Pipeline?

A **Scripted Pipeline** uses Groovy programming language to define your build process. It's more flexible than declarative pipelines but requires basic programming knowledge.

## Prerequisites

1. Jenkins installed and running
2. Access to Jenkins dashboard

## Step-by-Step Exercise

### Step 1: Create a New Pipeline Job

1. Open Jenkins in your browser (usually `http://localhost:8080`)
2. Click "New Item"
3. Enter job name: `hello-world-scripted`
4. Select "Pipeline"
5. Click "OK"

**What this does:** Creates a new pipeline job where you'll write your scripted pipeline code.

### Step 2: Configure Pipeline Settings

1. Scroll down to the "Pipeline" section
2. Select "Pipeline script" from the Definition dropdown
3. Keep "Use Groovy Sandbox" checked

**What this does:** Tells Jenkins you'll write the pipeline code directly in the job configuration.

### Step 3: Write the Simple Scripted Pipeline

In the "Script" text area, enter this code:

```groovy
node {
    stage('Hello World') {
        echo 'Hello, World!'
        echo 'This is my first scripted pipeline!'
    }
    
    stage('Show Info') {
        echo "Job: ${env.JOB_NAME}"
        echo "Build: ${env.BUILD_NUMBER}"
    }
}
```

**What each part does:**

#### `node` Block:
- **`node`**: Tells Jenkins to run this pipeline on any available agent
- **Workspace**: Jenkins creates a workspace directory for your job

#### `stage()` Function:
- **`stage('Name')`**: Creates a named section in your pipeline
- **Visual**: Shows up in Jenkins pipeline view with status indicators

#### Basic Commands:
- **`echo`**: Prints messages to the console output
- **`${env.VARIABLE}`**: Access Jenkins environment variables

### Step 4: Save and Run

1. Click "Save"
2. Click "Build Now"
3. Click on build number in "Build History"
4. Click "Console Output" to see results

**What this does:** Saves your pipeline and runs it immediately.

### Step 5: View Results

You should see output like:
```
[Pipeline] Start of Pipeline
[Pipeline] node
[Pipeline] stage
[Pipeline] { (Hello World)
[Pipeline] echo
Hello, World!
[Pipeline] echo
This is my first scripted pipeline!
[Pipeline] }
[Pipeline] stage
[Pipeline] { (Show Info)
[Pipeline] echo
Job: hello-world-scripted
[Pipeline] echo
Build: 1
[Pipeline] }
[Pipeline] End of Pipeline
Finished: SUCCESS
```

## Understanding Scripted Pipeline Structure

### Basic Structure:
```groovy
node {                    // Run on any agent
    stage('Stage Name') { // Create named stage
        echo 'message'    // Print to console
    }
}
```

### Key Points:
- **`node`**: Allocates an agent to run your pipeline
- **`stage`**: Groups related steps together
- **`echo`**: Outputs messages to build log
- **`${env.VAR}`**: Access environment variables

## Next Steps

Once this works, try adding:
- More stages
- Variables with `def`
- Conditional logic with `if/else`

This simple example gives you the foundation for scripted pipelines!
