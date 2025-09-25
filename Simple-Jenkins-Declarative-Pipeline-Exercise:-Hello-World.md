This exercise will guide you through creating a basic "Hello World" pipeline in Jenkins using **Declarative Syntax**.

## What is a Declarative Pipeline?

A **Declarative Pipeline** is a simple way to define your build process in Jenkins. It uses a structured format that's easy to read and write.

## Prerequisites

1. Jenkins installed and running
2. Access to Jenkins dashboard

## Step-by-Step Exercise

### Step 1: Create a New Pipeline Job

1. Open Jenkins in your browser (usually `http://localhost:8080`)
2. Click "New Item"
3. Enter job name: `hello-world-pipeline`
4. Select "Pipeline"
5. Click "OK"

**What this does:** Creates a new pipeline job in Jenkins where you'll write your pipeline code.

### Step 2: Write the Pipeline Script

In the Pipeline section, select "Pipeline script" and enter this simple code:

```groovy
pipeline {
    agent any
    
    stages {
        stage('Hello') {
            steps {
                echo 'Hello, World!'
            }
        }
        
        stage('Build Info') {
            steps {
                echo "Job: ${env.JOB_NAME}"
                echo "Build: ${env.BUILD_NUMBER}"
            }
        }
    }
}
```

**What each part does:**

- `pipeline`: Main container for your pipeline
- `agent any`: Run on any available Jenkins node
- `stages`: Contains all your pipeline stages
- `stage('Hello')`: First stage named "Hello"
- `steps`: Commands to execute in each stage
- `echo`: Prints messages to console
- `${env.JOB_NAME}`: Shows the job name
- `${env.BUILD_NUMBER}`: Shows the build number

### Step 3: Save and Run

1. Click "Save"
2. Click "Build Now"
3. Click on the build number in "Build History"
4. Click "Console Output" to see results

**What this does:** Executes your pipeline and shows you the output in real-time.

### Step 4: View Results

You should see output like:
```
Hello, World!
Job: hello-world-pipeline
Build: 1
```

**What this shows:** Your pipeline ran successfully and displayed the messages.

## Understanding the Basic Structure

Every declarative pipeline has this structure:

```groovy
pipeline {
    agent any          // Where to run
    stages {           // What to do
        stage('Name') {
            steps {
                // Commands here
            }
        }
    }
}
```

## Next Steps

Once this works, you can try adding:
- More stages
- Different commands
- Environment variables

This simple example gives you the foundation for building more complex pipelines!