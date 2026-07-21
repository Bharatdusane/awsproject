# 🚀 CI/CD Pipeline using Git, GitHub, Jenkins, Maven, Docker & Docker Hub on AWS EC2

## 📌 Project Overview

This project demonstrates a complete CI/CD (Continuous Integration & Continuous Deployment) pipeline using Git, GitHub, Jenkins, Maven, Docker, Docker Hub, and AWS EC2.

The pipeline automatically builds, packages, creates a Docker image, pushes it to Docker Hub, and deploys the application to a Docker Server whenever the source code is updated.

___________________________________________________________________________________________________________________________________________________________________

# 🛠️ Technologies Used

- AWS EC2
- Amazon Linux 2023
- Git
- GitHub
- Jenkins
- Maven
- Java 21
- Docker
- Docker Hub
- SSH
- Apache Tomcat
- Linux

___________________________________________________________________________________________________________________________________________________________________

# 🏗️ Infrastructure

The project uses four AWS EC2 instances.

| Server | Purpose |
|---------|----------|
| Developer System | Source Code Development |
| Jenkins Server | CI/CD Automation |
| Docker Build Server | Build Docker Image & Push to Docker Hub |
| Deployment Server | Pull Docker Image & Run Container |

___________________________________________________________________________________________________________________________________________________________________


# 🔄 CI/CD Workflow


Developer
      │
      ▼
Git
      │
      ▼
GitHub Repository
      │
      ▼
Jenkins Poll SCM
      │
      ▼
Pull Source Code
      │
      ▼
Maven Build
      │
      ▼
WAR File Generated
      │
      ▼
Transfer to Docker Server
      │
      ▼
Docker Image Build
      │
      ▼
Push Image to Docker Hub
      │
      ▼
Deployment Server
      │
      ▼
Docker Pull
      │
      ▼
Docker Container
      │
      ▼
Application Running

___________________________________________________________________________________________________________________________________________________________________


# 📁 Jenkins Jobs

### 1. Pull Source Code

- Pull code from GitHub
- Poll SCM enabled
- Automatic build trigger

___________________________________________________________________________________________________________________________________________________________________


### 2. Build Project

- Maven Build

- Goal:clean install package

- clean install package

- Output: WAR File

___________________________________________________________________________________________________________________________________________________________________


### 3. Transfer Build

Transfers

- WAR File
- Dockerfile

to Docker Build Server using Publish Over SSH Plugin.

___________________________________________________________________________________________________________________________________________________________________


### 4. Build Docker Image

Commands executed

bash
docker build -t bharat2007/awsproject2026:latest .
docker push bharat2007/awsproject2026:latest


___________________________________________________________________________________________________________________________________________________________________


### 5. Deploy Application

Deployment Server executes

bash
docker  kill  pro1
docker  rm pro1
docker rmi bharat2007/awsproject2026
docker run -dt  --name=pro1  -t -p  80:8080  bharat2007/awsproject2026

___________________________________________________________________________________________________________________________________________________________________


# 📂 Project Structure


Project
│
├── webapp
│      ├── src
│      ├── pom.xml
│      └── target
│
├── Dockerfile
│
├── Jenkins Jobs
│
└── README.md

___________________________________________________________________________________________________________________________________________________________________


# ⚙️ Jenkins Plugins Used

- Git Plugin
- Maven Integration
- Publish Over SSH
- Build Pipeline
- Pipeline
- SSH

___________________________________________________________________________________________________________________________________________________________________


# 🖥️ AWS Services Used

- EC2
- Security Groups
- Public IP
- SSH

___________________________________________________________________________________________________________________________________________________________________


# 🔐 Tools Configuration

### Git

- Repository Configuration

### Jenkins

- Git Tool
- Maven Tool
- SSH Server Configuration

### Docker

- Docker Engine
- Docker Hub Login

___________________________________________________________________________________________________________________________________________________________________


# 🚀 Build Process

Developer updates code

↓

Git Push

↓

GitHub Repository Updated

↓

Jenkins detects changes

↓

Source Code Pulled

↓

Maven Build

↓

WAR File Generated

↓

Transfer to Docker Server

↓

Docker Image Created

↓

Push to Docker Hub

↓

Deployment Server Pulls Latest Image

↓

Docker Container Starts

↓

Application Available on Browser

___________________________________________________________________________________________________________________________________________________________________


# 📸 Project Screenshots

## 1️⃣ Source Code (Part 1)

![Source Code Part 1](Screenshots/01-source-code-part1.png)

## 2️⃣ Source Code (Part 2)

![Source Code Part 2](Screenshots/01-source-code-part2.png)

## 3️⃣ Source Code (Part 3)

![Source Code Part 3](Screenshots/01-source-code-part3.png)

## 4️⃣ Source Code (Part 4)

![Source Code Part 4](Screenshots/01-source-code-part4.png)

---

## 5️⃣ Git Push

![Git Push](Screenshots/02-git-push.png)

---

## 6️⃣ GitHub Repository

![GitHub Repository](Screenshots/03-github-repository.png)

---

## 7️⃣ Jenkins Dashboard

![Jenkins Dashboard](Screenshots/04-jenkins-dashboard.png)

---

## 8️⃣ Pull Job Success

![Pull Job Success](Screenshots/05-pull-job-success.png)

---

## 9️⃣ Build Job Success

![Build Job Success](Screenshots/06-build-job-success.png)

---

## 🔟 Transfer Code to Docker Server

![Transfer Code to Docker Server](Screenshots/07-transfercodedockersystem-success.png)

---

## 1️⃣1️⃣ Build & Push Docker Image to Docker Hub

![Build and Push Docker Image](Screenshots/08-buildandpushcontainerimageintodockerhub-success.png)

---

## 1️⃣2️⃣ Docker Images

![Docker Images](Screenshots/09-docker-images.png)

---

## 1️⃣3️⃣ Docker Hub Repository

![Docker Hub Repository](Screenshots/10-dockerhub-repository.png)

---

## 1️⃣4️⃣ Docker Push Success

![Docker Push Success](Screenshots/11-push-success.png)

---

## 1️⃣5️⃣ Deploy Project Success

![Deploy Project Success](Screenshots/12-depolymyproject-success.png)

---

## 1️⃣6️⃣ Running Docker Containers

![Docker PS](Screenshots/13-docker-ps.png)

---

## 1️⃣7️⃣ Application Output

![Browser Output](Screenshots/14-browser-output.png)

---

## 1️⃣8️⃣ Jenkins Build Pipeline

![Build Pipeline](Screenshots/15-build-pipeline.png)

---

## 1️⃣9️⃣ Architecture Diagram

![Architecture Diagram](Screenshots/16-architecture-diagram.png)

___________________________________________________________________________________________________________________________________________________________________


# ▶️ Commands Used

## Git

bash
git init
git add .
git commit -m "Initial Commit"
git push origin main

___________________________________________________________________________________________________________________________________________________________________


## Maven

bash
mvn clean install package

___________________________________________________________________________________________________________________________________________________________________


## Docker

bash
docker build -t bharat2007/awsproject2026 .
docker images
docker push bharat2007/awsproject2026
docker pull bharat2007/awsproject2026
docker run -t -p 80:8080 bharat2007/awsproject2026
docker ps

___________________________________________________________________________________________________________________________________________________________________


# 📊 Architecture Diagram


+----------------+
| Developer PC   |
+----------------+
        |
        | Git Push
        ▼
+----------------+
| GitHub         |
+----------------+
        |
        | Poll SCM
        ▼
+----------------+
| Jenkins Server |
+----------------+
        |
        | Maven Build
        ▼
+----------------------+
| Docker Build Server  |
+----------------------+
        |
        | Docker Push
        ▼
+----------------+
| Docker Hub     |
+----------------+
        |
        | Docker Pull
        ▼
+----------------------+
| Deployment Server    |
+----------------------+
        |
        ▼
Application Running

___________________________________________________________________________________________________________________________________________________________________


# ✅ Features

- Automated Build
- Automated Testing Ready
- Continuous Integration
- Continuous Deployment
- Docker Containerization
- Docker Hub Integration
- SSH Deployment
- Jenkins Build Pipeline
- AWS Cloud Deployment

___________________________________________________________________________________________________________________________________________________________________


# 👨‍💻 Author

**Bharat Dusane**

B.Sc. Computer Science

Aspiring DevOps Engineer

AWS | Linux | Git | GitHub | Jenkins | Maven | Docker | Docker Hub | CI/CD
