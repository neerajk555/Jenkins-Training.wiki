## Prerequisites
- Ubuntu machine (can be physical or virtual)
- Minimum System Requirements:
  - 256MB RAM (recommended: 2GB+)
  - 10GB of drive space (recommended)
  - Java 11 or Java 17 installed

## Step-by-Step Installation Guide

### 1. Update System Packages
```bash
sudo apt update
sudo apt upgrade -y
```

### 2. Install Java
Jenkins requires Java to run. Install OpenJDK 17:
```bash
sudo apt install openjdk-17-jdk -y
```

Verify Java installation:
```bash
java -version
```

### 3. Add Jenkins Repository
First, add the Jenkins repository key:
```bash
curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key | sudo tee /usr/share/keyrings/jenkins-keyring.asc > /dev/null
```

Add Jenkins repository to the system:
```bash
echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/ | sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null
```

### 4. Install Jenkins
Update package index and install Jenkins:
```bash
sudo apt update
sudo apt install jenkins -y
```

### 5. Start Jenkins Service
```bash
# Start Jenkins service
sudo systemctl start jenkins

# Enable Jenkins to start on system boot
sudo systemctl enable jenkins

# Check Jenkins status
sudo systemctl status jenkins
```

### 6. Configure Firewall (if enabled)
If you have UFW firewall enabled:
```bash
sudo ufw allow 8080
sudo ufw status
```

### 7. Access Jenkins Web Interface
1. Open your web browser
2. Navigate to: `http://your_server_ip:8080`

### 8. Initial Jenkins Setup
1. Get the initial admin password:
```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

2. Copy the password displayed in the terminal

3. In your web browser:
   - Paste the admin password
   - Choose "Install suggested plugins"
   - Create your admin user
   - Configure the instance URL
   - Click "Start using Jenkins"

## Post-Installation Steps

### 1. Basic Security Measures
- Change default ports if needed
- Set up proper user permissions
- Configure secure HTTPS

### 2. Install Essential Plugins
Navigate to Manage Jenkins > Manage Plugins to install:
- Git plugin (if not installed)
- Pipeline plugin
- Docker plugin (if using Docker)
- Backup plugin

### 3. Configure System Settings
- Configure JDK installations
- Configure Maven/Gradle if needed
- Set up email notifications
- Configure backup settings

## Verification
1. Create a test pipeline job
2. Run the job to ensure everything works
3. Check system logs for any errors:
```bash
sudo tail -f /var/log/jenkins/jenkins.log
```

## Troubleshooting Tips
- If Jenkins fails to start, check logs: `journalctl -u jenkins`
- Verify Java installation: `java -version`
- Check port availability: `sudo lsof -i:8080`
- Ensure proper permissions: `ls -l /var/lib/jenkins`

## Regular Maintenance
1. Regular backups of Jenkins home directory
2. Keep Jenkins and plugins updated
3. Monitor system resources
4. Review and clean up old builds
5. Check security advisories regularly

---
Note: Replace `your_server_ip` with your actual server IP address in the instructions above.
