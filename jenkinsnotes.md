# Jenkins Notes

## Continuous Integration

Jenkins automates **Continuous Integration (CI)** by building and testing code whenever a change is committed to a version control system.

Benefits include:

- Faster detection of defects
- Improved code quality
- Reduced validation time
- Faster and more reliable software releases

---

## Shift-Left CI

**Shift-Left CI** moves testing, code quality checks, and security scanning earlier in the development lifecycle.

These checks can occur during:

- Local development
- Pull requests
- Initial CI builds

Catching defects early makes fixes faster, cheaper, and easier because the code and context are fresh in the developer's mind.

---

## Jenkins Installation on RHEL/CentOS

### 1. Add the Jenkins Repository

```bash
sudo curl -o /etc/yum.repos.d/jenkins.repo \
    https://pkg.jenkins.io/redhat-stable/jenkins.repo
sudo rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io-2023.key
```

### 2. Install Java 21 OpenJDK

```bash
sudo rpm --import https://corretto.aws
sudo curl -L -o /etc/yum.repos.d/corretto.repo https://yum.corretto.aws/corretto.repo
sudo yum install -y java-21-amazon-corretto-devel
```

### 3. Install Jenkins

```bash
# Add required dependencies for the Jenkins package
sudo yum install fontconfig java-21-openjdk -y
sudo yum install jenkins -y
sudo systemctl daemon-reload
```

---
# Master Node Architecture

![alt text](image.png)


