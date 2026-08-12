# 👋 Hi, I'm Sukeshani Dupare

### 🚀 Aspiring DevOps Engineer | AWS | Linux | Docker | Terraform | Jenkins | CI/CD

I'm a Chemical Engineering graduate transitioning into **DevOps and Cloud Engineering**, with a focus on building practical experience through real-world projects.

I'm interested in **cloud infrastructure, containerization, automation, CI/CD, Linux administration, and Infrastructure as Code**. I enjoy learning by building, deploying, troubleshooting, and improving real applications.

---

## 🧑‍💻 About Me

* ☁️ Building and deploying applications on **AWS**
* 🐳 Containerizing applications with **Docker**
* 🏗️ Managing infrastructure using **Terraform**
* 🐧 Working with **Linux and Bash**
* 🌐 Configuring **Nginx, HTTPS, DNS and Cloudflare**
* 🔧 Using **Git and GitHub** for version control
* 🔄 Learning **Jenkins and CI/CD automation**
* ☸️ Currently learning **Kubernetes**
* 🚀 Interested in **DevOps, Cloud Infrastructure and Automation**

---

# 🛠️ Tech Stack

### ☁️ Cloud & Infrastructure

<p>
  <img src="https://skillicons.dev/icons?i=aws,terraform" />
</p>

**AWS EC2 • EBS • VPC • Terraform**

### 🐳 Containers & DevOps

<p>
  <img src="https://skillicons.dev/icons?i=docker,jenkins,git,github" />
</p>

**Docker • Jenkins • Git • GitHub • CI/CD**

### 🐧 Systems & Web Infrastructure

<p>
  <img src="https://skillicons.dev/icons?i=linux,bash,nginx" />
</p>

**Linux • Bash • Nginx • Cloudflare**

### 🗄️ Databases & Caching

<p>
  <img src="https://skillicons.dev/icons?i=mysql" />
</p>

**MySQL • Memcached**

### ☸️ Currently Learning

<p>
  <img src="https://skillicons.dev/icons?i=kubernetes" />
</p>

**Kubernetes • Container Orchestration**

---

# 🌟 Featured Project

## 🍎 MicroCalorieTracker

### AI-powered nutrition tracking platform

**MicroCalorieTracker** is an AI-powered nutrition tracking application that analyzes meals and provides personalized calorie and nutrient recommendations.

### 📊 Project Highlights

|                                |                  |
| ------------------------------ | ---------------- |
| 👥 **Users**                   | 300+ real users  |
| ☁️ **Cloud**                   | AWS EC2          |
| 🐳 **Containerization**        | Docker           |
| 🏗️ **Infrastructure as Code** | Terraform        |
| 🗄️ **Database**               | MySQL            |
| ⚡ **Caching**                  | Memcached        |
| 🌐 **Reverse Proxy**           | Nginx            |
| 🔐 **Security**                | HTTPS / SSL      |
| 🌍 **DNS & Security**          | Cloudflare       |
| 📊 **Analytics**               | Google Analytics |

### 🔗 Live Application

**[🌐 microcalorietracker.online](https://microcalorietracker.online)**

---

## 🏗️ Architecture

```text
                         ┌─────────────────────┐
                         │       Users         │
                         └──────────┬──────────┘
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │     Cloudflare      │
                         │    DNS / Security   │
                         └──────────┬──────────┘
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │       Nginx         │
                         │   Reverse Proxy     │
                         │    HTTPS / SSL      │
                         └──────────┬──────────┘
                                    │
                                    ▼
                    ┌──────────────────────────────┐
                    │          AWS EC2             │
                    │                              │
                    │   ┌──────────────────────┐   │
                    │   │   Docker Containers  │   │
                    │   │                      │   │
                    │   │   Application        │   │
                    │   │   MySQL              │   │
                    │   │   Memcached          │   │
                    │   └──────────────────────┘   │
                    └──────────────────────────────┘
                                    ▲
                                    │
                           ┌────────┴────────┐
                           │    Terraform    │
                           │ Infrastructure  │
                           └─────────────────┘
```

### 🏗️ Infrastructure

Terraform was used to provision and manage the AWS infrastructure, including:

* EC2 instance
* Security groups
* EBS storage
* Networking configuration
* Persistent storage for application data

### 🐳 Containerization

The application and supporting services were containerized using Docker.

The deployment included:

* Application container
* MySQL database container
* Memcached container

### 🌐 Web & Security

* Configured **Nginx as a reverse proxy**
* Configured **HTTPS using Let's Encrypt / Certbot**
* Connected the domain through **Cloudflare**
* Managed DNS and application connectivity
* Troubleshot **502 Bad Gateway**, DNS, SSL and connectivity issues

### 📊 Analytics

Integrated **Google Analytics** to monitor application traffic and user activity.

The application has reached **300+ real users**, with visitors from multiple countries.

### 🔧 Challenges & Troubleshooting

Working on the project provided hands-on experience troubleshooting real deployment issues, including:

* Docker container failures caused by limited EC2 memory
* EC2 disk-space limitations
* Docker build failures
* Nginx **502 Bad Gateway** errors
* DNS and Cloudflare configuration issues
* HTTPS and SSL configuration
* Database container issues
* Linux system and permission problems
* Git and GitHub repository issues

This project gave me practical experience taking an application from development to a **publicly accessible cloud deployment** and troubleshooting issues in a real environment.

---

# 🔄 DevOps & CI/CD Learning

I'm currently building hands-on experience with **Jenkins and CI/CD**.

My learning focus includes:

```text
GitHub
   │
   ▼
Jenkins
   │
   ├── Build
   ├── Test
   ├── Docker Build
   └── Deployment
```

I'm working on understanding how automated pipelines can be used to build, test, containerize, and deploy applications reliably.

---

# 📌 Currently Learning

### ☸️ Kubernetes

* Pods
* Deployments
* Services
* ConfigMaps
* Secrets
* Container orchestration

### 🔄 CI/CD

* Jenkins pipelines
* Automated builds
* Docker integration
* Deployment automation

### ☁️ Cloud & Infrastructure

* AWS architecture
* Infrastructure as Code
* Containerized deployments
* Scalable cloud infrastructure

---

# 📈 GitHub Stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=sukeshanii&show_icons=true&theme=transparent&hide_border=true" height="170"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=sukeshanii&layout=compact&theme=transparent&hide_border=true" height="170"/>
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=sukeshanii&theme=transparent&hide_border=true" />
</p>

---

# 🎯 Career Goal

I'm looking for opportunities as an **entry-level DevOps / Cloud Engineer**, where I can contribute to real-world infrastructure and automation while continuing to grow my technical skills.

I'm particularly interested in working with:

**Cloud Infrastructure • DevOps • CI/CD • Docker • Kubernetes • Terraform • AWS • Linux**

---

# 📫 Let's Connect

<p>
  <a href="https://github.com/sukeshanii">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/>
  </a>

  <a href="https://www.linkedin.com/in/sukeshanii-dupare-9718573b0/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>

  <a href="mailto:sukeshaniidupare@gmail.com">
    <img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/>
  </a>
</p>

---

⭐ **Thanks for visiting my profile! Feel free to explore my repositories and projects.**

