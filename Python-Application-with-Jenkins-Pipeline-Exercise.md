## Overview
This exercise will guide you through creating a simple Python application, hosting it on GitHub, and setting up a Jenkins pipeline using declarative syntax to build and test the application automatically.

## Prerequisites
- Python 3.8 or higher installed
- pip package manager
- Git installed
- Jenkins server (local or remote)
- GitHub account
- Basic knowledge of Python, Git, and command line

## Learning Objectives
By the end of this exercise, you will:
- Create a Python application with proper structure
- Set up virtual environments and dependencies
- Write unit tests using pytest
- Set up a GitHub repository
- Write a Jenkins pipeline using declarative syntax
- Configure Jenkins to build and test your Python application automatically

---

## Part 1: Create a Simple Python Application

### Step 1: Create Project Directory Structure
Create a new directory for your project and set up a standard Python project layout:

```bash
mkdir simple-python-app
cd simple-python-app
mkdir -p src/myapp
mkdir -p tests
mkdir -p docs
```

### Step 2: Create Python Application Files

**Create `src/myapp/__init__.py`:**
```python
"""Simple Python Application Package"""
__version__ = "1.0.0"
```

**Create `src/myapp/app.py`:**
```python
"""
Simple Python Application for Jenkins Pipeline Demo
"""
import datetime
from typing import List, Union


class Calculator:
    """A simple calculator class with basic operations."""
    
    def add(self, a: Union[int, float], b: Union[int, float]) -> Union[int, float]:
        """Add two numbers."""
        return a + b
    
    def subtract(self, a: Union[int, float], b: Union[int, float]) -> Union[int, float]:
        """Subtract two numbers."""
        return a - b
    
    def multiply(self, a: Union[int, float], b: Union[int, float]) -> Union[int, float]:
        """Multiply two numbers."""
        return a * b
    
    def divide(self, a: Union[int, float], b: Union[int, float]) -> Union[int, float]:
        """Divide two numbers."""
        if b == 0:
            raise ValueError("Cannot divide by zero")
        return a / b


class GreetingService:
    """A service for generating greetings."""
    
    def __init__(self, name: str = "World"):
        self.name = name
    
    def get_greeting(self) -> str:
        """Get a greeting message."""
        return f"Hello {self.name} from Jenkins Pipeline!"
    
    def get_current_time(self) -> str:
        """Get current timestamp."""
        return datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    
    def is_weekend(self, date: datetime.date = None) -> bool:
        """Check if the given date (or today) is a weekend."""
        if date is None:
            date = datetime.date.today()
        return date.weekday() >= 5  # Saturday=5, Sunday=6


class ListUtils:
    """Utility functions for list operations."""
    
    @staticmethod
    def filter_even_numbers(numbers: List[int]) -> List[int]:
        """Filter even numbers from a list."""
        return [num for num in numbers if num % 2 == 0]
    
    @staticmethod
    def find_max(numbers: List[Union[int, float]]) -> Union[int, float]:
        """Find maximum number in a list."""
        if not numbers:
            raise ValueError("List cannot be empty")
        return max(numbers)
    
    @staticmethod
    def calculate_average(numbers: List[Union[int, float]]) -> float:
        """Calculate average of numbers in a list."""
        if not numbers:
            raise ValueError("List cannot be empty")
        return sum(numbers) / len(numbers)


def main():
    """Main function to demonstrate the application."""
    # Calculator demo
    calc = Calculator()
    print("=== Calculator Demo ===")
    print(f"5 + 3 = {calc.add(5, 3)}")
    print(f"10 - 4 = {calc.subtract(10, 4)}")
    print(f"6 * 7 = {calc.multiply(6, 7)}")
    print(f"15 / 3 = {calc.divide(15, 3)}")
    
    # Greeting service demo
    greeting_service = GreetingService("Jenkins")
    print("\n=== Greeting Service Demo ===")
    print(greeting_service.get_greeting())
    print(f"Current time: {greeting_service.get_current_time()}")
    print(f"Is today weekend? {greeting_service.is_weekend()}")
    
    # List utilities demo
    numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
    print("\n=== List Utilities Demo ===")
    print(f"Original numbers: {numbers}")
    print(f"Even numbers: {ListUtils.filter_even_numbers(numbers)}")
    print(f"Maximum: {ListUtils.find_max(numbers)}")
    print(f"Average: {ListUtils.calculate_average(numbers):.2f}")


if __name__ == "__main__":
    main()
```

**Create `src/myapp/cli.py`:**
```python
"""
Command Line Interface for the Simple Python App
"""
import argparse
import sys
from .app import Calculator, GreetingService, ListUtils


def create_parser():
    """Create command line argument parser."""
    parser = argparse.ArgumentParser(description="Simple Python App CLI")
    subparsers = parser.add_subparsers(dest='command', help='Available commands')
    
    # Calculator commands
    calc_parser = subparsers.add_parser('calc', help='Calculator operations')
    calc_parser.add_argument('operation', choices=['add', 'subtract', 'multiply', 'divide'])
    calc_parser.add_argument('a', type=float, help='First number')
    calc_parser.add_argument('b', type=float, help='Second number')
    
    # Greeting commands
    greet_parser = subparsers.add_parser('greet', help='Greeting operations')
    greet_parser.add_argument('--name', default='World', help='Name to greet')
    greet_parser.add_argument('--time', action='store_true', help='Show current time')
    
    return parser


def main():
    """Main CLI entry point."""
    parser = create_parser()
    args = parser.parse_args()
    
    if args.command == 'calc':
        calc = Calculator()
        if args.operation == 'add':
            result = calc.add(args.a, args.b)
        elif args.operation == 'subtract':
            result = calc.subtract(args.a, args.b)
        elif args.operation == 'multiply':
            result = calc.multiply(args.a, args.b)
        elif args.operation == 'divide':
            try:
                result = calc.divide(args.a, args.b)
            except ValueError as e:
                print(f"Error: {e}")
                sys.exit(1)
        
        print(f"Result: {result}")
    
    elif args.command == 'greet':
        service = GreetingService(args.name)
        print(service.get_greeting())
        if args.time:
            print(f"Current time: {service.get_current_time()}")
    
    else:
        parser.print_help()


if __name__ == "__main__":
    main()
```

### Step 3: Create Requirements and Setup Files

**Create `requirements.txt`:**
```
pytest>=7.0.0
pytest-cov>=4.0.0
flake8>=5.0.0
black>=22.0.0
```

**Create `requirements-dev.txt`:**
```
-r requirements.txt
pytest-html>=3.1.0
pytest-xdist>=2.5.0
coverage>=6.0.0
mypy>=0.991
```

**Create `setup.py`:**
```python
"""Setup configuration for simple-python-app."""
from setuptools import setup, find_packages

with open("README.md", "r", encoding="utf-8") as fh:
    long_description = fh.read()

setup(
    name="simple-python-app",
    version="1.0.0",
    author="Your Name",
    author_email="your.email@example.com",
    description="A simple Python application for Jenkins pipeline demo",
    long_description=long_description,
    long_description_content_type="text/markdown",
    url="https://github.com/YOUR_USERNAME/simple-python-app",
    package_dir={"": "src"},
    packages=find_packages(where="src"),
    classifiers=[
        "Development Status :: 4 - Beta",
        "Intended Audience :: Developers",
        "License :: OSI Approved :: MIT License",
        "Operating System :: OS Independent",
        "Programming Language :: Python :: 3",
        "Programming Language :: Python :: 3.8",
        "Programming Language :: Python :: 3.9",
        "Programming Language :: Python :: 3.10",
        "Programming Language :: Python :: 3.11",
    ],
    python_requires=">=3.8",
    install_requires=[],
    extras_require={
        "dev": [
            "pytest>=7.0.0",
            "pytest-cov>=4.0.0",
            "flake8>=5.0.0",
            "black>=22.0.0",
        ],
    },
    entry_points={
        "console_scripts": [
            "simple-python-app=myapp.cli:main",
        ],
    },
)
```

### Step 4: Create Unit Tests

**Create `tests/__init__.py`:**
```python
"""Test package for simple-python-app."""
```

**Create `tests/test_app.py`:**
```python
"""
Unit tests for the main application classes.
"""
import datetime
import pytest
from myapp.app import Calculator, GreetingService, ListUtils


class TestCalculator:
    """Test cases for Calculator class."""
    
    def setup_method(self):
        """Set up test fixtures."""
        self.calc = Calculator()
    
    def test_add(self):
        """Test addition operation."""
        assert self.calc.add(2, 3) == 5
        assert self.calc.add(-1, 1) == 0
        assert self.calc.add(0, 0) == 0
        assert self.calc.add(2.5, 3.5) == 6.0
    
    def test_subtract(self):
        """Test subtraction operation."""
        assert self.calc.subtract(5, 3) == 2
        assert self.calc.subtract(1, 1) == 0
        assert self.calc.subtract(0, 5) == -5
        assert self.calc.subtract(7.5, 2.5) == 5.0
    
    def test_multiply(self):
        """Test multiplication operation."""
        assert self.calc.multiply(2, 3) == 6
        assert self.calc.multiply(-1, 5) == -5
        assert self.calc.multiply(0, 10) == 0
        assert self.calc.multiply(2.5, 4) == 10.0
    
    def test_divide(self):
        """Test division operation."""
        assert self.calc.divide(6, 2) == 3
        assert self.calc.divide(7, 2) == 3.5
        assert self.calc.divide(-10, 2) == -5
    
    def test_divide_by_zero(self):
        """Test division by zero raises ValueError."""
        with pytest.raises(ValueError, match="Cannot divide by zero"):
            self.calc.divide(10, 0)


class TestGreetingService:
    """Test cases for GreetingService class."""
    
    def test_default_greeting(self):
        """Test default greeting."""
        service = GreetingService()
        assert service.get_greeting() == "Hello World from Jenkins Pipeline!"
    
    def test_custom_greeting(self):
        """Test custom name greeting."""
        service = GreetingService("Jenkins")
        assert service.get_greeting() == "Hello Jenkins from Jenkins Pipeline!"
    
    def test_get_current_time_format(self):
        """Test current time format."""
        service = GreetingService()
        time_str = service.get_current_time()
        # Verify format YYYY-MM-DD HH:MM:SS
        datetime.datetime.strptime(time_str, "%Y-%m-%d %H:%M:%S")
    
    def test_is_weekend(self):
        """Test weekend detection."""
        service = GreetingService()
        
        # Test with known dates
        monday = datetime.date(2023, 1, 2)  # Monday
        saturday = datetime.date(2023, 1, 7)  # Saturday
        sunday = datetime.date(2023, 1, 8)  # Sunday
        
        assert not service.is_weekend(monday)
        assert service.is_weekend(saturday)
        assert service.is_weekend(sunday)


class TestListUtils:
    """Test cases for ListUtils class."""
    
    def test_filter_even_numbers(self):
        """Test filtering even numbers."""
        numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
        expected = [2, 4, 6, 8, 10]
        assert ListUtils.filter_even_numbers(numbers) == expected
        
        # Test empty list
        assert ListUtils.filter_even_numbers([]) == []
        
        # Test all odd numbers
        assert ListUtils.filter_even_numbers([1, 3, 5]) == []
        
        # Test all even numbers
        assert ListUtils.filter_even_numbers([2, 4, 6]) == [2, 4, 6]
    
    def test_find_max(self):
        """Test finding maximum number."""
        assert ListUtils.find_max([1, 5, 3, 9, 2]) == 9
        assert ListUtils.find_max([1]) == 1
        assert ListUtils.find_max([-5, -1, -10]) == -1
        assert ListUtils.find_max([1.5, 2.7, 1.2]) == 2.7
    
    def test_find_max_empty_list(self):
        """Test finding max of empty list raises ValueError."""
        with pytest.raises(ValueError, match="List cannot be empty"):
            ListUtils.find_max([])
    
    def test_calculate_average(self):
        """Test calculating average."""
        assert ListUtils.calculate_average([2, 4, 6]) == 4.0
        assert ListUtils.calculate_average([1]) == 1.0
        assert ListUtils.calculate_average([1, 2, 3, 4, 5]) == 3.0
        assert ListUtils.calculate_average([1.5, 2.5]) == 2.0
    
    def test_calculate_average_empty_list(self):
        """Test calculating average of empty list raises ValueError."""
        with pytest.raises(ValueError, match="List cannot be empty"):
            ListUtils.calculate_average([])
```

**Create `tests/test_cli.py`:**
```python
"""
Unit tests for the CLI module.
"""
import pytest
import sys
from io import StringIO
from unittest.mock import patch
from myapp.cli import create_parser, main


class TestCLI:
    """Test cases for CLI functionality."""
    
    def test_create_parser(self):
        """Test parser creation."""
        parser = create_parser()
        assert parser is not None
    
    def test_calc_add_command(self):
        """Test calculator add command."""
        with patch('sys.argv', ['cli.py', 'calc', 'add', '5', '3']):
            with patch('sys.stdout', new_callable=StringIO) as mock_stdout:
                main()
                output = mock_stdout.getvalue().strip()
                assert "Result: 8.0" in output
    
    def test_calc_divide_by_zero(self):
        """Test calculator divide by zero."""
        with patch('sys.argv', ['cli.py', 'calc', 'divide', '5', '0']):
            with patch('sys.stdout', new_callable=StringIO) as mock_stdout:
                with pytest.raises(SystemExit):
                    main()
                output = mock_stdout.getvalue().strip()
                assert "Error: Cannot divide by zero" in output
    
    def test_greet_command(self):
        """Test greet command."""
        with patch('sys.argv', ['cli.py', 'greet', '--name', 'Jenkins']):
            with patch('sys.stdout', new_callable=StringIO) as mock_stdout:
                main()
                output = mock_stdout.getvalue().strip()
                assert "Hello Jenkins from Jenkins Pipeline!" in output
    
    def test_greet_with_time(self):
        """Test greet command with time."""
        with patch('sys.argv', ['cli.py', 'greet', '--name', 'Test', '--time']):
            with patch('sys.stdout', new_callable=StringIO) as mock_stdout:
                main()
                output = mock_stdout.getvalue()
                assert "Hello Test from Jenkins Pipeline!" in output
                assert "Current time:" in output
```

### Step 5: Create Configuration Files

**Create `pytest.ini`:**
```ini
[tool:pytest]
testpaths = tests
python_files = test_*.py
python_classes = Test*
python_functions = test_*
addopts = 
    --verbose
    --tb=short
    --strict-markers
    --cov=myapp
    --cov-report=term-missing
    --cov-report=html:htmlcov
    --cov-report=xml:coverage.xml
markers =
    slow: marks tests as slow (deselect with '-m "not slow"')
    integration: marks tests as integration tests
```

**Create `.flake8`:**
```ini
[flake8]
max-line-length = 88
exclude = 
    .git,
    __pycache__,
    .pytest_cache,
    .coverage,
    htmlcov,
    build,
    dist,
    *.egg-info
ignore = 
    E203,  # whitespace before ':'
    W503,  # line break before binary operator
```

**Create `pyproject.toml`:**
```toml
[build-system]
requires = ["setuptools>=45", "wheel"]
build-backend = "setuptools.build_meta"

[tool.black]
line-length = 88
target-version = ['py38']
include = '\.pyi?$'
exclude = '''
/(
    \.eggs
  | \.git
  | \.hg
  | \.mypy_cache
  | \.tox
  | \.venv
  | _build
  | buck-out
  | build
  | dist
)/
'''

[tool.mypy]
python_version = "3.8"
warn_return_any = true
warn_unused_configs = true
disallow_untyped_defs = true
```

**Create `README.md`:**
```markdown
# Simple Python Application

A simple Python application demonstrating Jenkins pipeline integration with automated testing, code quality checks, and packaging.

## Features

- **Calculator**: Basic mathematical operations
- **Greeting Service**: Generate personalized greetings with timestamps
- **List Utilities**: Common list operations and statistics
- **CLI Interface**: Command-line interface for easy interaction
- **Comprehensive Testing**: Unit tests with pytest
- **Code Quality**: Linting with flake8 and formatting with black

## Installation

### From Source
```bash
git clone https://github.com/YOUR_USERNAME/simple-python-app.git
cd simple-python-app
pip install -e .
```

### Development Setup
```bash
# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\\Scripts\\activate

# Install dependencies
pip install -r requirements-dev.txt
pip install -e .
```

## Usage

### As a Library
```python
from myapp.app import Calculator, GreetingService, ListUtils

# Calculator
calc = Calculator()
result = calc.add(5, 3)

# Greeting Service
service = GreetingService("World")
greeting = service.get_greeting()

# List Utilities
numbers = [1, 2, 3, 4, 5]
even_numbers = ListUtils.filter_even_numbers(numbers)
```

### Command Line Interface
```bash
# Calculator operations
simple-python-app calc add 5 3
simple-python-app calc multiply 4 7

# Greetings
simple-python-app greet --name "Jenkins" --time
```

### Direct Execution
```bash
python -m myapp.app
python -m myapp.cli greet --name "Test"
```

## Development

### Running Tests
```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=myapp --cov-report=html

# Run specific test file
pytest tests/test_app.py

# Run with verbose output
pytest -v
```

### Code Quality
```bash
# Check code style
flake8 src tests

# Format code
black src tests

# Type checking
mypy src
```

### Building Distribution
```bash
python setup.py sdist bdist_wheel
```

## Jenkins Pipeline

This project includes a `Jenkinsfile` with the following stages:

1. **Checkout**: Clone the source code
2. **Setup**: Create virtual environment and install dependencies
3. **Lint**: Code quality checks with flake8
4. **Test**: Run unit tests with pytest
5. **Coverage**: Generate coverage reports
6. **Package**: Build distribution packages
7. **Archive**: Store build artifacts

## Requirements

- Python 3.8 or higher
- pip package manager
- Virtual environment (recommended)

## License

MIT License - see LICENSE file for details.
```

### Step 6: Test Your Application Locally

**Create a virtual environment and test:**
```bash
# Create virtual environment
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On Linux/Mac:
source venv/bin/activate

# Install dependencies
pip install -r requirements-dev.txt

# Install the package in development mode
pip install -e .

# Run tests
pytest

# Run the application
python -m myapp.app

# Test CLI
python -m myapp.cli calc add 5 3
python -m myapp.cli greet --name "Jenkins" --time

# Check code quality
flake8 src tests
black --check src tests
```

---

## Part 2: Set Up GitHub Repository

### Step 1: Initialize Git Repository
In your project directory, run:

```bash
git init
git add .
git commit -m "Initial commit: Simple Python application"
```

### Step 2: Create GitHub Repository
1. Go to [GitHub](https://github.com) and sign in
2. Click the "+" icon in the top right corner
3. Select "New repository"
4. Repository name: `simple-python-app`
5. Description: "Simple Python application for Jenkins pipeline demo"
6. Keep it public (or private if you prefer)
7. Don't initialize with README (we already have files)
8. Click "Create repository"

### Step 3: Push to GitHub
Replace `YOUR_USERNAME` with your GitHub username:

```bash
git remote add origin https://github.com/YOUR_USERNAME/simple-python-app.git
git branch -M main
git push -u origin main
```

---

## Part 3: Create Jenkins Pipeline

### Step 1: Create Jenkinsfile
Create a `Jenkinsfile` in your project root directory. Choose the version based on your Jenkins server OS:

**For Linux/Mac Jenkins Server:**
```groovy
pipeline {
    agent any
    
    environment {
        PYTHON_VERSION = '3.9'
        VENV_NAME = 'jenkins_venv'
    }
    
    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out source code...'
                checkout scm
                sh 'ls -la'
            }
        }
        
        stage('Setup Environment') {
            steps {
                echo 'Setting up Python virtual environment...'
                sh '''
                    python3 --version
                    python3 -m pip --version
                    python3 -m venv ${VENV_NAME}
                    . ${VENV_NAME}/bin/activate
                    pip install --upgrade pip setuptools wheel
                    pip install -r requirements-dev.txt
                    pip install -e .
                '''
            }
        }
        
        stage('Code Quality - Lint') {
            steps {
                echo 'Running code quality checks...'
                sh '''
                    . ${VENV_NAME}/bin/activate
                    flake8 src tests --format=junit-xml --output-file=flake8-report.xml || true
                    flake8 src tests
                '''
            }
            post {
                always {
                    // Archive lint results if available
                    archiveArtifacts artifacts: 'flake8-report.xml', allowEmptyArchive: true
                }
            }
        }
        
        stage('Code Quality - Format Check') {
            steps {
                echo 'Checking code formatting...'
                sh '''
                    . ${VENV_NAME}/bin/activate
                    black --check --diff src tests
                '''
            }
        }
        
        stage('Test') {
            steps {
                echo 'Running unit tests...'
                sh '''
                    . ${VENV_NAME}/bin/activate
                    pytest --junitxml=pytest-report.xml --cov=myapp --cov-report=xml --cov-report=html --cov-report=term-missing
                '''
            }
            post {
                always {
                    // Publish test results
                    junit 'pytest-report.xml'
                    
                    // Publish coverage reports
                    publishHTML([
                        allowMissing: false,
                        alwaysLinkToLastBuild: true,
                        keepAll: true,
                        reportDir: 'htmlcov',
                        reportFiles: 'index.html',
                        reportName: 'Coverage Report'
                    ])
                    
                    // Archive coverage XML for other tools
                    archiveArtifacts artifacts: 'coverage.xml', allowEmptyArchive: true
                }
            }
        }
        
        stage('Integration Test') {
            steps {
                echo 'Running integration tests...'
                sh '''
                    . ${VENV_NAME}/bin/activate
                    
                    # Test CLI commands
                    echo "Testing CLI calculator..."
                    python -m myapp.cli calc add 5 3
                    python -m myapp.cli calc multiply 4 7
                    
                    echo "Testing CLI greetings..."
                    python -m myapp.cli greet --name "Jenkins"
                    python -m myapp.cli greet --name "Pipeline" --time
                    
                    # Test main application
                    echo "Testing main application..."
                    python -m myapp.app
                    
                    echo "All integration tests passed!"
                '''
            }
        }
        
        stage('Package') {
            steps {
                echo 'Building distribution packages...'
                sh '''
                    . ${VENV_NAME}/bin/activate
                    python setup.py sdist bdist_wheel
                    ls -la dist/
                '''
            }
        }
        
        stage('Archive Artifacts') {
            steps {
                echo 'Archiving build artifacts...'
                archiveArtifacts artifacts: 'dist/*', fingerprint: true
                archiveArtifacts artifacts: 'pytest-report.xml', fingerprint: true
                archiveArtifacts artifacts: 'coverage.xml', fingerprint: true
            }
        }
    }
    
    post {
        always {
            echo 'Pipeline execution completed.'
            
            // Clean up virtual environment
            sh '''
                if [ -d "${VENV_NAME}" ]; then
                    rm -rf ${VENV_NAME}
                    echo "Cleaned up virtual environment"
                fi
            '''
        }
        success {
            echo 'Pipeline executed successfully!'
        }
        failure {
            echo 'Pipeline execution failed!'
        }
        unstable {
            echo 'Pipeline is unstable - tests may have failed.'
        }
    }
}
```

**For Windows Jenkins Server:**
```groovy
pipeline {
    agent any
    
    environment {
        PYTHON_VERSION = '3.9'
        VENV_NAME = 'jenkins_venv'
    }
    
    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out source code...'
                checkout scm
                bat 'dir'
            }
        }
        
        stage('Setup Environment') {
            steps {
                echo 'Setting up Python virtual environment...'
                bat '''
                    python --version
                    python -m pip --version
                    python -m venv %VENV_NAME%
                    %VENV_NAME%\\Scripts\\activate.bat && pip install --upgrade pip setuptools wheel
                    %VENV_NAME%\\Scripts\\activate.bat && pip install -r requirements-dev.txt
                    %VENV_NAME%\\Scripts\\activate.bat && pip install -e .
                '''
            }
        }
        
        stage('Code Quality - Lint') {
            steps {
                echo 'Running code quality checks...'
                bat '''
                    %VENV_NAME%\\Scripts\\activate.bat && flake8 src tests --format=junit-xml --output-file=flake8-report.xml || echo "Linting completed with issues"
                    %VENV_NAME%\\Scripts\\activate.bat && flake8 src tests
                '''
            }
            post {
                always {
                    archiveArtifacts artifacts: 'flake8-report.xml', allowEmptyArchive: true
                }
            }
        }
        
        stage('Code Quality - Format Check') {
            steps {
                echo 'Checking code formatting...'
                bat '''
                    %VENV_NAME%\\Scripts\\activate.bat && black --check --diff src tests
                '''
            }
        }
        
        stage('Test') {
            steps {
                echo 'Running unit tests...'
                bat '''
                    %VENV_NAME%\\Scripts\\activate.bat && pytest --junitxml=pytest-report.xml --cov=myapp --cov-report=xml --cov-report=html --cov-report=term-missing
                '''
            }
            post {
                always {
                    junit 'pytest-report.xml'
                    publishHTML([
                        allowMissing: false,
                        alwaysLinkToLastBuild: true,
                        keepAll: true,
                        reportDir: 'htmlcov',
                        reportFiles: 'index.html',
                        reportName: 'Coverage Report'
                    ])
                    archiveArtifacts artifacts: 'coverage.xml', allowEmptyArchive: true
                }
            }
        }
        
        stage('Integration Test') {
            steps {
                echo 'Running integration tests...'
                bat '''
                    %VENV_NAME%\\Scripts\\activate.bat && python -m myapp.cli calc add 5 3
                    %VENV_NAME%\\Scripts\\activate.bat && python -m myapp.cli calc multiply 4 7
                    %VENV_NAME%\\Scripts\\activate.bat && python -m myapp.cli greet --name "Jenkins"
                    %VENV_NAME%\\Scripts\\activate.bat && python -m myapp.cli greet --name "Pipeline" --time
                    %VENV_NAME%\\Scripts\\activate.bat && python -m myapp.app
                    echo "All integration tests passed!"
                '''
            }
        }
        
        stage('Package') {
            steps {
                echo 'Building distribution packages...'
                bat '''
                    %VENV_NAME%\\Scripts\\activate.bat && python setup.py sdist bdist_wheel
                    dir dist\\
                '''
            }
        }
        
        stage('Archive Artifacts') {
            steps {
                echo 'Archiving build artifacts...'
                archiveArtifacts artifacts: 'dist/*', fingerprint: true
                archiveArtifacts artifacts: 'pytest-report.xml', fingerprint: true
                archiveArtifacts artifacts: 'coverage.xml', fingerprint: true
            }
        }
    }
    
    post {
        always {
            echo 'Pipeline execution completed.'
            bat '''
                if exist "%VENV_NAME%" (
                    rmdir /s /q "%VENV_NAME%"
                    echo "Cleaned up virtual environment"
                )
            '''
        }
        success {
            echo 'Pipeline executed successfully!'
        }
        failure {
            echo 'Pipeline execution failed!'
        }
        unstable {
            echo 'Pipeline is unstable - tests may have failed.'
        }
    }
}
```

### Step 2: Commit and Push Jenkinsfile
```bash
git add Jenkinsfile
git commit -m "Add Jenkins pipeline configuration for Python"
git push origin main
```

---

## Part 4: Configure Jenkins

### Step 1: Install Required Jenkins Plugins
1. Go to Jenkins Dashboard → Manage Jenkins → Manage Plugins
2. Install these plugins if not already installed:
   - **Git Plugin**
   - **GitHub Plugin** 
   - **Pipeline Plugin**
   - **HTML Publisher Plugin** (for coverage reports)
   - **JUnit Plugin**
   - **Cobertura Plugin** (optional, for coverage)

### Step 2: Ensure Python is Available
Make sure Python 3.8+ is installed on your Jenkins server:

**For Linux Jenkins Server:**
```bash
# Check if Python is available
python3 --version
pip3 --version

# If not installed, install Python (Ubuntu/Debian example)
sudo apt update
sudo apt install python3 python3-pip python3-venv
```

**For Windows Jenkins Server:**
- Download and install Python from [python.org](https://www.python.org/downloads/)
- Ensure Python and pip are in the system PATH

### Step 3: Create Pipeline Job
1. From Jenkins Dashboard, click "New Item"
2. Enter item name: `simple-python-app-pipeline`
3. Select "Pipeline" and click OK
4. In the configuration page:

**General Section:**
- Description: "Pipeline for Simple Python Application"
- Check "GitHub project" and enter your repository URL

**Build Triggers:**
- Check "GitHub hook trigger for GITScm polling" (for automatic builds)

**Pipeline Section:**
- Definition: "Pipeline script from SCM"
- SCM: Git
- Repository URL: `https://github.com/YOUR_USERNAME/simple-python-app.git`
- Branch Specifier: `*/main`
- Script Path: `Jenkinsfile`

5. Click "Save"

### Step 4: Run Your First Build
1. Click "Build Now" on your pipeline job
2. Watch the build progress in the console output
3. Verify all stages complete successfully

---

## Part 5: Set Up Automatic Builds (Optional)

### Step 1: Configure GitHub Webhook
1. In your GitHub repository, go to Settings → Webhooks
2. Click "Add webhook"
3. Payload URL: `http://YOUR_JENKINS_URL/github-webhook/`
4. Content type: `application/json`
5. Select "Just the push event"
6. Click "Add webhook"

### Step 2: Test Automatic Build
1. Make a small change to your Python code
2. Commit and push the change
3. Verify that Jenkins automatically starts a new build

---

## Expected Output

When your pipeline runs successfully, you should see:

1. **Setup Stage**: Virtual environment created and dependencies installed
2. **Lint Stage**: Code quality checks pass
3. **Format Check Stage**: Code formatting verification
4. **Test Stage**: All unit tests pass with coverage report
5. **Integration Test Stage**: CLI and application tests pass
6. **Package Stage**: Distribution packages created
7. **Archive Stage**: Artifacts available for download

**Console Output Example:**
```
Setup Environment...
Creating virtual environment: jenkins_venv
Installing dependencies...
Successfully installed pytest-7.2.0 flake8-5.0.4 black-22.10.0 ...

Code Quality - Lint...
Running flake8 checks...
All checks passed!

Test...
Running pytest...
========================= test session starts =========================
collected 15 items

tests/test_app.py::TestCalculator::test_add PASSED              [  6%]
tests/test_app.py::TestCalculator::test_subtract PASSED        [ 13%]
tests/test_app.py::TestCalculator::test_multiply PASSED        [ 20%]
tests/test_app.py::TestCalculator::test_divide PASSED          [ 26%]
tests/test_app.py::TestCalculator::test_divide_by_zero PASSED  [ 33%]
tests/test_app.py::TestGreetingService::test_default_greeting PASSED [ 40%]
tests/test_app.py::TestGreetingService::test_custom_greeting PASSED [ 46%]
tests/test_app.py::TestGreetingService::test_get_current_time_format PASSED [ 53%]
tests/test_app.py::TestGreetingService::test_is_weekend PASSED [ 60%]
tests/test_app.py::TestListUtils::test_filter_even_numbers PASSED [ 66%]
tests/test_app.py::TestListUtils::test_find_max PASSED         [ 73%]
tests/test_app.py::TestListUtils::test_find_max_empty_list PASSED [ 80%]
tests/test_app.py::TestListUtils::test_calculate_average PASSED [ 86%]
tests/test_app.py::TestListUtils::test_calculate_average_empty_list PASSED [ 93%]
tests/test_cli.py::TestCLI::test_create_parser PASSED          [100%]

========================= 15 passed in 0.85s =========================

Coverage Report:
Name                     Stmts   Miss  Cover   Missing
------------------------------------------------------
src/myapp/__init__.py        1      0   100%
src/myapp/app.py            65      0   100%
src/myapp/cli.py            35      2    94%   45-46
------------------------------------------------------
TOTAL                      101      2    98%

Integration Test...
Testing CLI calculator...
Result: 8.0
Result: 28.0
Testing CLI greetings...
Hello Jenkins from Jenkins Pipeline!
Hello Pipeline from Jenkins Pipeline!
Current time: 2023-12-07 10:30:45

Package...
Building distribution packages...
running sdist
running bdist_wheel
Successfully built simple-python-app-1.0.0.tar.gz
Successfully built simple_python_app-1.0.0-py3-none-any.whl
```

---

## Troubleshooting

### Common Issues and Solutions

**Issue 1: Python not found**
- Verify Python 3.8+ is installed on Jenkins server
- Check Python is in the system PATH
- For Linux: Use `python3` instead of `python` in commands

**Issue 2: Virtual environment creation fails**
- Ensure `python3-venv` package is installed (Linux)
- Check Jenkins user has write permissions to workspace
- Verify sufficient disk space

**Issue 3: "sh/bat scripts can only be run on Linux/Windows nodes" Error**
- Use the correct Jenkinsfile version for your Jenkins server OS
- Linux/Mac: Use `sh` commands
- Windows: Use `bat` commands

**Issue 4: Import errors during tests**
- Ensure package is installed with `pip install -e .`
- Check virtual environment is activated correctly
- Verify PYTHONPATH includes src directory

**Issue 5: Coverage reports not generated**
- Install HTML Publisher Plugin in Jenkins
- Verify pytest-cov is installed
- Check htmlcov directory is created during test stage

### Verification Steps
1. ✅ Local Python environment works: `python -m myapp.app`
2. ✅ Tests pass locally: `pytest`
3. ✅ Repository accessible: Can clone from GitHub
4. ✅ Jenkins has Python: `python3 --version` succeeds
5. ✅ Pipeline syntax valid: No parsing errors
6. ✅ All stages complete: Green build status

---

## Next Steps and Enhancements

Once you have the basic pipeline working, consider these improvements:

1. **Enhanced Code Quality**:
   - Add mypy for static type checking
   - Integrate security scanning with bandit
   - Add complexity analysis with radon

2. **Advanced Testing**:
   - Add property-based testing with hypothesis
   - Include mutation testing with mutmut
   - Add performance benchmarking

3. **Deployment Automation**:
   - Deploy to PyPI or private repository
   - Create Docker images
   - Deploy to cloud platforms (AWS Lambda, Google Cloud Functions)

4. **Documentation**:
   - Generate API documentation with Sphinx
   - Add docstring coverage checks
   - Create user guides and tutorials

5. **Monitoring and Logging**:
   - Add structured logging
   - Integrate with monitoring services
   - Set up alerting for production issues

6. **Multi-Platform Testing**:
   - Test on multiple Python versions
   - Test on different operating systems
   - Add matrix builds for comprehensive coverage

This exercise provides a solid foundation for understanding Jenkins pipelines with Python applications and can be extended based on your specific needs and requirements.