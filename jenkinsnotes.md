# continuous integration

Jenkins is primarily used to automate the process of continuous integration, where it builds and tests code every time a change is committed to a version control system. This helps developers detect issues early in the development cycle, improving code quality and reducing the time needed to validate and release new software updates



# Shift-Left CI

A shift-left CI (Continuous Integration) process moves testing, code quality checks, and security scanning earlier in the software development lifecycle—right into local coding, pull requests, and initial CI builds—rather than waiting for late QA or deployment stages. Catching defects while the code and context are still fresh in the developer's mind makes fixes faster and much cheaper.

## Jenkins Installation on RHEL/CentOS

```bash
sudo curl -o /etc/yum.repos.d/jenkins.repo \
    https://pkg.jenkins.io/redhat-stable/jenkins.repo
sudo rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io-2023.key

# Add required dependencies for the Jenkins package
sudo yum install fontconfig java-21-openjdk -y
sudo yum install jenkins -y
sudo systemctl daemon-reload
```
---

![alt text](image.png)