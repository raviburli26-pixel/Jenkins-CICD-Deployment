# 🚀 Jenkins CI/CD Pipeline – Automated Website Deployment on AWS EC2

<p align="center">
  <img src="https://img.shields.io/badge/AWS-EC2-orange?logo=amazon-aws" />
  <img src="https://img.shields.io/badge/CI%2FCD-Jenkins-red?logo=jenkins" />
  <img src="https://img.shields.io/badge/Web_Server-Nginx-green?logo=nginx" />
  <img src="https://img.shields.io/badge/OS-Amazon_Linux_2023-orange?logo=linux" />
  <img src="https://img.shields.io/badge/Version_Control-GitHub-black?logo=github" />
</p>

## 📌 Project Overview

This project demonstrates an end-to-end CI/CD pipeline using **Jenkins, GitHub, AWS EC2, and Nginx**.

The objective is to automate website deployment by fetching source code from GitHub, validating the HTML file, performing basic build verification, and deploying the website to an Nginx web server running on an AWS EC2 instance.

## 🏗️ Project Architecture

### CI/CD Deployment Flow

```mermaid
flowchart TD
    A["👨‍💻 Developer"] --> B["📦 GitHub Repository"]
    B --> C["⚙️ Jenkins Pipeline"]
    C --> D["📥 Checkout"]
    D --> E["🔧 Compile"]
    E --> F["🧪 Test"]
    F --> G["🏗️ Build"]
    G --> H["🚀 Deploy"]
    H --> I["☁️ AWS EC2"]
    I --> J["🌐 Nginx Web Server"]
    J --> K["💻 Live Website"]

    style A fill:#dbeafe,stroke:#2563eb
    style B fill:#f3f4f6,stroke:#333
    style C fill:#fee2e2,stroke:#dc2626
    style J fill:#dcfce7,stroke:#16a34a
    style K fill:#d1fae5,stroke:#059669
```

### 🔄 How the Pipeline Works

1. Developer maintains website source code in GitHub.
2. Jenkins checks out the source code from the `main` branch.
3. Compile stage confirms successful source retrieval.
4. Test stage checks whether `index.html` exists.
5. Build stage performs basic file verification.
6. Deploy stage copies `index.html` to the Nginx document root.
7. Nginx serves the deployed website to users over HTTP.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| AWS EC2 | Cloud infrastructure |
| Amazon Linux 2023 | Operating system |
| Jenkins | CI/CD automation |
| Git & GitHub | Source code management |
| Nginx | Web server |
| Bash | Shell scripting |
| Declarative Pipeline | Pipeline definition |

## 📂 Project Structure

```text
Jenkins-CICD-Deployment/
│
├── index.html
├── Jenkinsfile
└── README.md
```

## ⚙️ Jenkins Pipeline Stages

```mermaid
flowchart TD
    A["Start Pipeline"] --> B["Checkout"]
    B --> C["Compile"]
    C --> D["Test: index.html"]
    D --> E["Build Verification"]
    E --> F["Deploy to Nginx"]
    F --> G["Deployment Successful"]

    D -.->|Validation failure| X["Pipeline Failed"]
    F -.->|Deployment error| X

    style G fill:#dcfce7,stroke:#16a34a
    style X fill:#fee2e2,stroke:#dc2626
```

| Stage | Description |
|---|---|
| Checkout | Downloads code from GitHub |
| Compile | Confirms source retrieval |
| Test | Validates the HTML file |
| Build | Checks the website file |
| Deploy | Copies the website into Nginx |

## ☁️ AWS EC2 Configuration

Install the required packages on Amazon Linux 2023:

```bash
# Update the system
sudo dnf update -y

# Install Java
sudo dnf install java-21-amazon-corretto -y

# Install Git
sudo dnf install git -y

# Install Nginx
sudo dnf install nginx -y

# Enable and start Nginx
sudo systemctl enable --now nginx
```

Jenkins should also be installed and running on the EC2 instance.

## 📁 Nginx Deployment Directory

Default Nginx web root:

```text
/usr/share/nginx/html
```

Deployment commands:

```bash
# Copy HTML file to Nginx directory
sudo cp index.html /usr/share/nginx/html/index.html

# Set website file permissions
sudo chmod 644 /usr/share/nginx/html/index.html
```

## 🔐 Jenkins Deployment Permissions

Configure Jenkins to copy files into the Nginx directory:

```bash
sudo visudo -f /etc/sudoers.d/jenkins-deploy
```

Add:

```text
jenkins ALL=(root) NOPASSWD: /usr/bin/cp, /usr/bin/chmod
```

Validate:

```bash
sudo visudo -c
```

## 🌐 Application Access

After successful deployment:

**Website:**
```text
http://YOUR-EC2-PUBLIC-IP
```

**Jenkins Dashboard:**
```text
http://YOUR-EC2-PUBLIC-IP:8080
```

Ensure the EC2 Security Group permits HTTP port 80 and restricts Jenkins port 8080 to trusted IP addresses.

## 📸 Project Screenshots

Add your actual project screenshots here:

- Jenkins dashboard
- Successful pipeline stage view
- Console output
- Live website in browser

## 🎯 Key Learning Outcomes

- Jenkins installation and configuration on AWS EC2.
- Declarative Jenkins Pipeline implementation.
- GitHub source code integration.
- Automated website deployment.
- Nginx configuration and web hosting.
- Linux file permissions and service management.
- Jenkins executor and disk-space troubleshooting.

## 🚀 Future Enhancements

- Configure GitHub webhooks for automatic pipeline triggers.
- Add HTML validation and quality checks.
- Implement deployment rollback.
- Configure separate Jenkins build agents.
- Integrate monitoring and deployment notifications.

## 🔗 GitHub Repository

[View Project on GitHub](https://github.com/jaisaikumar002-debug/Jenkins-CICD-Deployment.git)

---

**Built with hands-on learning and practical Cloud DevOps implementation.**
