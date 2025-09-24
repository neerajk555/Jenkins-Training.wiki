## Exercise Objectives
- Set up Jenkins on Ubuntu
- Configure basic Jenkins settings
- Verify the installation
- Learn basic maintenance tasks

## Lab Requirements
- Ubuntu machine (physical or VM)
- Internet connection
- Sudo privileges
- 2GB RAM minimum
- 10GB free disk space

## Exercise Steps

### Exercise 1: System Preparation
1. Open your terminal
2. Update your system:
   ```bash
   sudo apt update
   sudo apt upgrade -y
   ```
3. Verify system resources:
   ```bash
   free -m
   df -h
   ```

### Exercise 2: Java Installation
1. Install OpenJDK 17:
   ```bash
   sudo apt install openjdk-17-jdk -y
   ```
2. Verify Java installation:
   ```bash
   java -version
   ```
3. Practice Task: Check Java location:
   ```bash
   which java
   echo $JAVA_HOME
   ```

### Exercise 3: Jenkins Repository Setup
1. Add Jenkins key:
   ```bash
   curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key | sudo tee /usr/share/keyrings/jenkins-keyring.asc > /dev/null
   ```
2. Add Jenkins repository:
   ```bash
   echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/ | sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null
   ```

### Exercise 4: Jenkins Installation
1. Update package index:
   ```bash
   sudo apt update
   ```
2. Install Jenkins:
   ```bash
   sudo apt install jenkins -y
   ```

### Exercise 5: Service Management
1. Start Jenkins service:
   ```bash
   sudo systemctl start jenkins
   ```
2. Enable auto-start:
   ```bash
   sudo systemctl enable jenkins
   ```
3. Practice Task: Check service status:
   ```bash
   sudo systemctl status jenkins
   ```

### Exercise 6: Firewall Configuration
1. Allow Jenkins port:
   ```bash
   sudo ufw allow 8080
   ```
2. Check firewall status:
   ```bash
   sudo ufw status
   ```

### Exercise 7: Initial Setup
1. Get admin password:
   ```bash
   sudo cat /var/lib/jenkins/secrets/initialAdminPassword
   ```
2. Access Jenkins UI:
   - Open browser
   - Visit: http://localhost:8080
3. Complete setup wizard:
   - Enter admin password
   - Install suggested plugins
   - Create admin user
   - Configure URL

### Practice Exercises

#### Exercise A: Security Check
1. Review current permissions:
   ```bash
   ls -l /var/lib/jenkins
   ```
2. Check running ports:
   ```bash
   sudo netstat -tuln | grep 8080
   ```

#### Exercise B: Log Analysis
1. View real-time logs:
   ```bash
   sudo tail -f /var/log/jenkins/jenkins.log
   ```
2. Search for errors:
   ```bash
   sudo grep ERROR /var/log/jenkins/jenkins.log
   ```

#### Exercise C: Backup Practice
1. Create backup directory:
   ```bash
   sudo mkdir /backup/jenkins
   ```
2. Copy Jenkins home:
   ```bash
   sudo cp -r /var/lib/jenkins/* /backup/jenkins/
   ```

## Validation Checklist
- [ ] Jenkins service is running
- [ ] Web interface is accessible
- [ ] Admin user is created
- [ ] Plugins are installed
- [ ] Test job runs successfully

## Troubleshooting Tips
- Service won't start: `journalctl -u jenkins`
- Port conflicts: `sudo lsof -i:8080`
- Permission issues: `sudo chown -R jenkins:jenkins /var/lib/jenkins`

## Additional Practice
1. Create a simple pipeline job
2. Install additional plugins
3. Configure email notifications
4. Set up GitHub integration

---
Note: Keep this guide for future reference and practice regularly to maintain familiarity with Jenkins administration.
