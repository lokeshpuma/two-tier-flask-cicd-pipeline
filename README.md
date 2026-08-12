# 🚀 Automated CI/CD Pipeline for a 2-Tier Flask Application on AWS

[![Python](https://img.shields.io/badge/Python-3.9-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-2.x-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Docker](https://img.shields.io/badge/Docker-Containerization-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![Docker Compose](https://img.shields.io/badge/Docker_Compose-Orchestration-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://docs.docker.com/compose/)
[![Jenkins](https://img.shields.io/badge/Jenkins-Automation-D24939?style=for-the-badge&logo=jenkins&logoColor=white)](https://www.jenkins.io/)
[![AWS EC2](https://img.shields.io/badge/AWS_EC2-Cloud_Compute-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)](https://aws.amazon.com/ec2/)
[![Ubuntu](https://img.shields.io/badge/Ubuntu-22.04_LTS-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)](https://ubuntu.com/)

---

## 📑 Table of Contents

- [📌 Project Overview](#-project-overview)
- [🏗️ System Architecture](#️-system-architecture)
- [⚙️ Tech Stack & Prerequisites](#️-tech-stack--prerequisites)
- [📂 Project Directory Structure](#-project-directory-structure)
- [☁️ Step 1: AWS EC2 Instance Preparation](#️-step-1-aws-ec2-instance-preparation)
- [🔧 Step 2: Install Dependencies on EC2](#-step-2-install-dependencies-on-ec2)
- [🤖 Step 3: Jenkins Installation and Setup](#-step-3-jenkins-installation-and-setup)
- [📦 Step 4: GitHub Repository Configuration](#-step-4-github-repository-configuration)
  - [Dockerfile](#dockerfile)
  - [docker-compose.yml](#docker-composeyml)
  - [Jenkinsfile](#jenkinsfile)
- [🧪 Step 5: Jenkins Pipeline Creation & Execution](#-step-5-jenkins-pipeline-creation--execution)
- [📐 Visual Showcase & Architecture Diagrams](#-visual-showcase--architecture-diagrams)
- [🎉 Conclusion](#-conclusion)
- [👨‍💻 Author Info](#-author-info)

---

## 📌 Project Overview

This project outlines an end-to-end deployment of a production-ready **2-tier web application** combining a **Flask (Python)** backend and a **MySQL** database on an **AWS EC2** instance. 

The application is containerized using **Docker** and multi-container orchestration is managed using **Docker Compose**. An automated **Jenkins CI/CD Pipeline** automatically builds, tests, and redeploys the containerized application upon pushing new commits to the GitHub `main` branch.

> [!NOTE]
> **Key Highlights:**
> - Zero-friction automated build & deployment via Jenkins SCM.
> - Multi-container environment isolation with custom Docker bridge networks.
> - Database health checks and automatic service restart policies.
> - Automated cleanup and environment management on release.

---

## 🏗️ System Architecture

```text
[ Developer ] ── (git push main) ──> [ GitHub Repository ]
                                            │
                                 (Jenkins SCM Polling / Trigger)
                                            ▼
                                  [ Jenkins CI/CD Pipeline ]
                                            │
            ┌───────────────────────────────┼───────────────────────────────┐
            │                               │                               │
   1. Fetch SCM Code               2. Build Flask Image            3. Docker Compose Deploy
            │                               │                               │
            └───────────────────────────────┴───────────────────────────────┘
                                            │
                                            ▼
                                [ AWS EC2 Instance (Ubuntu) ]
                               ┌─────────────────────────────┐
                               │     Custom Docker Network   │
                               │  ┌───────────┐ ┌──────────┐ │
                               │  │ Flask App │ │  MySQL   │ │
                               │  │ (Port 5000│─│(Port 3306│ │
                               │  └───────────┘ └──────────┘ │
                               └─────────────────────────────┘
                                            │
                                            ▼
                                     [ End Users ]
```

---

## ⚙️ Tech Stack & Prerequisites

| Category | Tool / Technology | Version / Spec | Role & Purpose |
| :--- | :--- | :--- | :--- |
| **Cloud Hosting** | AWS EC2 | `t2.micro` (Ubuntu 22.04) | Cloud infrastructure compute node |
| **Backend API** | Flask (Python) | `Python 3.9` / `Flask 2.x` | 2-Tier web application backend |
| **Database** | MySQL | `MySQL 8.0` | Relational database persistent store |
| **Containerization** | Docker | `v20+` | Application container packaging |
| **Orchestration** | Docker Compose | `v2` plugin | Multi-container setup and networking |
| **Automation / CI/CD** | Jenkins | `v2.x` | Continuous Integration & Deployment engine |
| **Source Control** | Git & GitHub | SCM repository | Source code management & pipeline trigger source |

---

## 📂 Project Directory Structure

```bash
.
├── Dockerfile          # Container configuration for Flask backend
├── Jenkinsfile         # Jenkins Declarative Pipeline definition
├── README.md           # Project documentation and setup guide
├── app.py              # Flask backend API application entrypoint
├── docker-compose.yml  # Multi-container service definition (Flask + MySQL)
├── message.sql         # Initial database schema & sample data insertion script
├── requirement.txt     # Python dependencies list
├── diagrams/           # Architecture diagrams & process screenshots
│   ├── 01.png          # EC2 Instance Launch Screenshot
│   ├── 02.png          # Security Group Configuration Screenshot
│   ├── 03.png          # Jenkins Installation & User setup
│   ├── 04.png          # Jenkins Pipeline Job Configuration
│   ├── 05.png          # Pipeline Build Execution Stage View
│   ├── 06.png          # Pipeline Console Output Verification
│   ├── Infrastructure.png   # AWS & Infrastructure Flow Diagram
│   └── project_workflow.png # Detailed Pipeline Workflow Diagram
└── templates/          # Frontend HTML view templates
```

---

## ☁️ Step 1: AWS EC2 Instance Preparation

1. **Launch EC2 Instance:**
   - Go to the **AWS EC2 Console**.
   - Launch a new instance with **Ubuntu 22.04 LTS**.
   - Select **t2.micro** instance type (Free Tier eligible).
   - Create or assign a `.pem` Key Pair for SSH access.

   <p align="center">
     <img src="diagrams/01.png" alt="EC2 Launch Screenshot" width="85%">
   </p>

2. **Configure Security Group Inbound Rules:**
   - Configure your security group with the following open ports:

   | Protocol | Port Range | Source | Purpose |
   | :--- | :--- | :--- | :--- |
   | **SSH** | `22` | My IP | Secure Shell Remote Access |
   | **HTTP** | `80` | `0.0.0.0/0` | Web Traffic |
   | **Custom TCP** | `5000` | `0.0.0.0/0` | Flask Web Application |
   | **Custom TCP** | `8080` | `0.0.0.0/0` | Jenkins Web Dashboard |

   <p align="center">
     <img src="diagrams/02.png" alt="Security Group Configuration" width="85%">
   </p>

3. **Connect to EC2 via SSH:**
   ```bash
   ssh -i /path/to/your-key.pem ubuntu@<ec2-public-ip>
   ```

---

## 🔧 Step 2: Install Dependencies on EC2

1. **Update System Packages:**
   ```bash
   sudo apt update && sudo apt upgrade -y
   ```

2. **Install Git, Docker & Docker Compose Plugin:**
   ```bash
   sudo apt install git docker.io docker-compose-v2 -y
   ```

3. **Start & Enable Docker Service:**
   ```bash
   sudo systemctl start docker
   sudo systemctl enable docker
   ```

4. **Grant Non-Root Docker Access to Current User:**
   ```bash
   sudo usermod -aG docker $USER
   newgrp docker
   ```

---

## 🤖 Step 3: Jenkins Installation and Setup

1. **Install Java OpenJDK 17:**
   ```bash
   sudo apt install openjdk-17-jdk -y
   ```

2. **Add Jenkins GPG Key & Package Repository:**
   ```bash
   curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key | sudo tee /usr/share/keyrings/jenkins-keyring.asc > /dev/null
   echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/ | sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null
   sudo apt update
   sudo apt install jenkins -y
   ```

3. **Start & Enable Jenkins Daemon:**
   ```bash
   sudo systemctl start jenkins
   sudo systemctl enable jenkins
   ```

4. **Unlock & Perform Initial Setup:**
   - Retrieve the initial admin password:
     ```bash
     sudo cat /var/lib/jenkins/secrets/initialAdminPassword
     ```
   - Open your browser and navigate to `http://<ec2-public-ip>:8080`.
   - Complete plugin installations and create your admin account.

5. **Grant Docker Privileges to Jenkins User:**
   > [!IMPORTANT]
   > Jenkins must have privileges to communicate with the Docker daemon to build and deploy containers.

   ```bash
   sudo usermod -aG docker jenkins
   sudo systemctl restart jenkins
   ```

   <p align="center">
     <img src="diagrams/03.png" alt="Jenkins Service Setup" width="85%">
   </p>

---

## 📦 Step 4: GitHub Repository Configuration

Ensure the repository contains the core configuration files:

### **Dockerfile**
```dockerfile
# Use an official Python runtime as a parent image
FROM python:3.9-slim

# Set the working directory in the container
WORKDIR /app

# Install system dependencies required for mysqlclient
RUN apt-get update && apt-get install -y gcc default-libmysqlclient-dev pkg-config && \
    rm -rf /var/lib/apt/lists/*

# Copy the requirements file to leverage Docker cache
COPY requirements.txt .

# Install Python dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Copy application source code
COPY . .

# Expose port 5000 for Flask
EXPOSE 5000

# Entrypoint command
CMD ["python", "app.py"]
```

### **docker-compose.yml**
```yaml
version: "3.8"

services:
  mysql:
    container_name: mysql
    image: mysql:8.0
    environment:
      MYSQL_DATABASE: "devops"
      MYSQL_ROOT_PASSWORD: "root"
    ports:
      - "3306:3306"
    volumes:
      - mysql-data:/var/lib/mysql
    networks:
      - two-tier
    restart: always
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost", "-uroot", "-proot"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 60s

  flask:
    build:
      context: .
    container_name: two-tier-app
    ports:
      - "5000:5000"
    environment:
      - MYSQL_HOST=mysql
      - MYSQL_USER=root
      - MYSQL_PASSWORD=root
      - MYSQL_DB=devops
    networks:
      - two-tier
    depends_on:
      mysql:
        condition: service_healthy
    restart: always
    healthcheck:
      test: ["CMD-SHELL", "curl -f http://localhost:5000/health || exit 1"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 60s

volumes:
  mysql-data:

networks:
  two-tier:
    driver: bridge
```

### **Jenkinsfile**
```groovy
pipeline {
    agent any
    stages {
        stage('Clone Code') {
            steps {
                git branch: 'main', url: 'https://github.com/your-username/your-repo.git'
            }
        }
        stage('Build Docker Image') {
            steps {
                sh 'docker build -t flask-app:latest .'
            }
        }
        stage('Deploy with Docker Compose') {
            steps {
                sh 'docker compose down || true'
                sh 'docker compose up -d --build'
            }
        }
    }
    post {
        always {
            echo 'Pipeline execution completed.'
        }
    }
}
```

---

## 🧪 Step 5: Jenkins Pipeline Creation & Execution

1. **Create Pipeline Job:**
   - In Jenkins Dashboard, click **New Item**.
   - Enter a name (e.g. `2-Tier-Flask-Pipeline`), select **Pipeline**, and click **OK**.

2. **Configure SCM:**
   - In job settings, navigate to **Pipeline**.
   - Set **Definition** to **Pipeline script from SCM**.
   - Select **Git** and enter your repository URL.
   - Set **Script Path** to `Jenkinsfile`.

   <p align="center">
     <img src="diagrams/04.png" alt="Jenkins Pipeline Job Setup" width="85%">
   </p>

3. **Trigger Build:**
   - Click **Build Now** to execute the pipeline manually.
   - Review stage executions in **Stage View** and check logs under **Console Output**.

   <p align="center">
     <img src="diagrams/05.png" alt="Jenkins Build Stage View" width="85%">
   </p>

   <p align="center">
     <img src="diagrams/06.png" alt="Jenkins Build Console Output" width="85%">
   </p>

4. **Verify Application Deployment:**
   - Access the live application at `http://<ec2-public-ip>:5000`.
   - Verify running containers using `docker ps` on the EC2 server.

---

## 📐 Visual Showcase & Architecture Diagrams

<p align="center">
  <b>System Infrastructure Diagram</b><br>
  <img src="diagrams/Infrastructure.png" alt="Infrastructure Diagram" width="85%">
</p>

<br>

<p align="center">
  <b>Project CI/CD Workflow Diagram</b><br>
  <img src="diagrams/project_workflow.png" alt="Project Workflow Diagram" width="85%">
</p>

---

## 🎉 Conclusion

This setup establishes an automated, production-style CI/CD deployment pipeline. Any changes pushed to the repository are automatically picked up by Jenkins, built into fresh Docker containers, and seamlessly orchestrated via Docker Compose.

---

## 👨‍💻 Author Info

* **Author:** Prashant Gohel
* **Date:** August 23, 2025
* **Project:** DevOps 2-Tier Flask + MySQL Application Deployment on AWS