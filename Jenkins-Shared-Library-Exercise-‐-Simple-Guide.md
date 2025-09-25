## Overview
This simple exercise will help you create your first Jenkins shared library. A shared library lets you reuse code across different Jenkins pipelines.

**What is a Jenkins Shared Library?**
A Jenkins shared library is a collection of simple Groovy functions that can be used in multiple Jenkins pipelines. Instead of copying the same code everywhere, you write it once and use it everywhere.

**Why use Shared Libraries?**
- **Avoid copying code**: Write once, use many times
- **Easy updates**: Change code in one place
- **Team sharing**: Everyone can use the same functions

## Prerequisites
- Jenkins with Pipeline plugin
- Access to create jobs in Jenkins  
- GitHub or GitLab account
- Basic knowledge of Jenkins pipelines

## Exercise Steps

### Step 1: Create a GitHub Repository

1. **Go to GitHub:**
   - Visit [GitHub.com](https://github.com) and log in
   - Click the **"+"** button → **"New repository"**

2. **Create Repository:**
   - **Name**: `my-jenkins-library`
   - **Description**: `My first Jenkins shared library`  
   - Make it **Public**
   - Check **"Add a README file"**
   - Click **"Create repository"**

### Step 2: Create the Basic Structure

1. **Clone your repository:**
   ```bash
   git clone https://github.com/YOUR_USERNAME/my-jenkins-library.git
   cd my-jenkins-library
   ```

2. **Create a simple folder:**
   ```bash
   mkdir vars
   ```

3. **Your structure should look like:**
   ```
   my-jenkins-library/
   ├── vars/              # Put your functions here
   └── README.md         # Description file
   ```

**Important:** The `vars/` folder contains functions that Jenkins can use directly in pipelines.

### Step 3: Create Your First Function

1. **Go to the `vars/` folder**
2. **Create a file called `sayHello.groovy`** with this simple content:

```groovy
def call(String name = 'World') {
    echo "Hello, ${name}!"
    echo "This message is from our shared library."
}
```

3. **Create another file called `buildInfo.groovy`:**

```groovy
def call(String projectName) {
    echo "=== Build Info ==="
    echo "Project: ${projectName}"
    echo "Build Number: ${env.BUILD_NUMBER}"
    echo "=================="
}
```

**Understanding the Code:**
- `def call()` - This is required for Jenkins to use your function
- The file name becomes the function name (`sayHello.groovy` → `sayHello()`)
- `${name}` - This puts the parameter value into the text
- `env.BUILD_NUMBER` - Gets Jenkins build information

### Step 4: Save Your Files to Git

1. **Add your files:**
   ```bash
   git add .
   git commit -m "Added simple Jenkins library functions"
   git push origin main
   ```

2. **Your repository now has:**
   ```
   my-jenkins-library/
   ├── vars/
   │   ├── sayHello.groovy
   │   └── buildInfo.groovy  
   └── README.md
   ```

### Step 5: Configure Jenkins to Use Your Library

1. **In Jenkins, click "Manage Jenkins"**
2. **Click "Configure System"**  
3. **Scroll down to "Global Pipeline Libraries"**
4. **Click "Add" and fill in:**
   - **Name**: `my-jenkins-library`
   - **Default version**: `main`
   - **Retrieval method**: Modern SCM
   - **Source Code Management**: Git
   - **Repository URL**: `https://github.com/YOUR_USERNAME/my-jenkins-library.git`
   - **Check "Load implicitly"** (this lets you use the library without @Library)

5. **Click "Save"**

### Step 6: Test Your Library

1. **In Jenkins, click "New Item"**
2. **Enter name**: `test-my-library`
3. **Select "Pipeline"** and click "OK"
4. **In the Pipeline section, add this simple script:**

7. **Choose "Pipeline script" and add the following comprehensive test script:**

```groovy
pipeline {
    agent any
    
    parameters {
        string(name: 'PROJECT_NAME', defaultValue: 'My Awesome Project', description: 'Name of the project')
        choice(name: 'ENVIRONMENT', choices: ['dev', 'staging', 'production'], description: 'Target environment')
        string(name: 'VERSION', defaultValue: '1.0.0', description: 'Version to deploy')
    }
    
    environment {
        // Set some environment variables for testing
        BUILD_USER = 'jenkins-tester'
        NOTIFICATION_CHANNEL = '#devops'
    }
    
    stages {
        stage('Initialize Build') {
            steps {
                script {
                    echo "Starting pipeline execution..."
                    
                    // Test basic greeting function
                    sayHello('Jenkins Developer')
                    
                    // Test build information display
                    buildInfo(params.PROJECT_NAME)
                }
            }
        }
        
        stage('Welcome and Setup') {
            steps {
                script {
                    // Test advanced welcome message with parameters
                    welcomeMessage(
                        params.PROJECT_NAME, 
                        params.VERSION, 
                        params.ENVIRONMENT
                    )
                }
            }
        }
        
        stage('Simulate Build Process') {
            steps {
                script {
                    echo "Simulating build process..."
                    
                    // Simulate some build work
                    sleep(2)
                    
                    echo "✓ Code compilation completed"
                    echo "✓ Unit tests passed"
                    echo "✓ Code quality checks passed"
                }
            }
        }
        
        stage('Deploy Application') {
            when {
                // Only deploy if not on main branch (for safety in real scenarios)
                not { 
                    anyOf {
                        branch 'main'
                        branch 'master'
                    }
                }
            }
            steps {
                script {
                    // Test deployment function
                    deployApp(
                        params.PROJECT_NAME,
                        params.ENVIRONMENT,
                        params.VERSION
                    )
                }
            }
        }
        
        stage('Additional Function Tests') {
            steps {
                script {
                    echo "Testing additional library functions..."
                    
                    // Test default parameters
                    sayHello() // Should use default 'World'
                    
                    // Test with different environments
                    if (params.ENVIRONMENT == 'production') {
                        echo "Production deployment detected!"
                        // In real scenario, might have additional checks
                    }
                }
            }
        }
    }
    
    post {
        success {
            script {
                notifyTeam('SUCCESS', params.PROJECT_NAME, "All tests passed successfully!")
            }
        }
        failure {
            script {
                notifyTeam('FAILURE', params.PROJECT_NAME, "Pipeline failed. Check logs for details.")
            }
        }
        unstable {
            script {
                notifyTeam('UNSTABLE', params.PROJECT_NAME, "Build completed with warnings.")
            }
        }
        always {
            script {
                echo "Pipeline execution completed."
                echo "Thanks for testing the Jenkins shared library!"
            }
        }
    }
}
```

```groovy
pipeline {
    agent any
    
    stages {
        stage('Test Library') {
            steps {
                script {
                    // Test our simple functions
                    sayHello('Jenkins User')
                    buildInfo('My Test Project')
                    
                    // Test with default parameter
                    sayHello()
                }
            }
        }
    }
}
```

5. **Click "Save"**

### Step 7: Run Your Test

1. **Click "Build Now"**
2. **Check the Console Output**

You should see:
```
Hello, Jenkins User! This message is from our shared library.
=== BUILD INFORMATION ===
Project: My Test Project
Build Number: 1
Hello, World! This message is from our shared library.
```

## Troubleshooting

**If you get an error like "Library not found":**
- Check that your library name in Jenkins matches exactly
- Make sure your GitHub repository is accessible
- Verify the files are in the correct folders

**If functions don't work:**
- Check that files are in the `vars/` folder
- Make sure filenames match the function names exactly
- Verify each file has a `call()` method

## Congratulations!

You've successfully created your first Jenkins shared library! This basic library can now be used in any pipeline in your Jenkins instance.

## Next Steps

- Add more functions to your library
- Try using parameters in your functions
- Create utility classes in the `src/` folder
- Share your library with your team!

