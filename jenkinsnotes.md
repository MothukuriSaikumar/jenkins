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
<img width="786" height="438" alt="image" src="https://github.com/user-attachments/assets/6d96bd19-db40-495a-a87a-409ac06547ab" />
