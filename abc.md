<div align="center">

# 🚗 Rent-A-Ride · Cloud & DevOps

### A MERN car-rental platform, shipped with Docker, CI/CD, Kubernetes, GitOps and Terraform on AWS.

![Status](https://img.shields.io/badge/status-active%20development-brightgreen?style=for-the-badge)
![Progress](https://img.shields.io/badge/progress-80%25-blue?style=for-the-badge)
[![Last Commit](https://img.shields.io/github/last-commit/804ahmedkhan07-oss/Rent-A-Ride-Cloud-DevOps?style=for-the-badge)](https://github.com/804ahmedkhan07-oss/Rent-A-Ride-Cloud-DevOps/commits)

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)
![ArgoCD](https://img.shields.io/badge/ArgoCD-EF7B4D?style=flat-square&logo=argo&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)

[Architecture](#-architecture) · [What's Done](#-whats-done) · [Pipeline](#-devops-pipeline) · [Quick Start](#-quick-start) · [Roadmap](#-roadmap)

</div>

---

## 💡 Overview

I took an existing full-stack **MERN car-rental app** and built a production-style **DevOps platform around it**: containerization, CI/CD pipelines, Kubernetes packaging with Helm, GitOps deployment with ArgoCD, and AWS infrastructure provisioned with Terraform.

**Goal:** everything from `git push` to a running deployment is automated.

> 🙏 **Credit:** the application code (React frontend + Express/MongoDB backend) is by
> [jeevan-aj/Rent-a-Ride](https://github.com/jeevan-aj/Rent-a-Ride).
> The DevOps work in this repo (Docker, CI/CD, Kubernetes, Helm, ArgoCD, Terraform) is my own.

---

## 🏗️ Architecture

<p align="center">
  <img src="architecture%20aws%20%2B%20docker_nginx_reverse_proxy.png" alt="AWS + Docker + Nginx architecture" width="850"/>
</p>

<p align="center">
  <img src="githubactions-cicd-diagram.jpeg" alt="GitHub Actions CI/CD diagram" width="850"/>
</p>

---

## ✅ What's Done

| Area | What I built | Where |
|------|--------------|-------|
| 🐳 Containers | Dockerized backend and frontend, Nginx reverse proxy | [`backend`](./backend) · [`client`](./client) |
| 🧩 Orchestration | Docker Compose for the full stack | [`docker-compose.yaml`](./docker-compose.yaml) |
| 🔁 CI/CD | Jenkins pipeline and GitHub Actions workflows | [`Jenkinsfile`](./Jenkinsfile) · [`.github/workflows`](./.github/workflows) |
| ☸️ Kubernetes | Deployment manifests | [`k8s`](./k8s) |
| ⛵ Helm | Chart for backend, frontend and MongoDB | [`rent-a-ride-chart`](./rent-a-ride-chart) |
| 🔄 GitOps | ArgoCD application with Image Updater | [`argocd-application.yaml`](./argocd-application.yaml) · [`rent-a-ride-imageupdater.yaml`](./rent-a-ride-imageupdater.yaml) |
| ☁️ IaC | AWS infrastructure with Terraform | [`task16-terraform`](./task16-terraform) |
| ❤️ Reliability | Health endpoint and resource management | [`backend`](./backend) |
| 📝 Docs | Real errors and fixes documented | [`ERROR_JOURNAL.md`](./ERROR_JOURNAL.md) · [`docs`](./docs) |

---

## ⚙️ DevOps Pipeline

```mermaid
flowchart LR
    A[👨‍💻 Git Push] --> B[GitHub Actions / Jenkins]
    B --> C[🐳 Build Docker Images]
    C --> D[(Registry)]
    D --> E[ArgoCD Image Updater]
    E --> F[ArgoCD Sync]
    F --> G[☸️ Kubernetes]
    H[Terraform] --> I[☁️ AWS Infrastructure]
    I --> G
```

---

## 🚘 The Application

| Role | Capabilities |
|------|--------------|
| 👤 **User** | Browse, search, filter and book vehicles · manage profile and orders · email confirmations |
| 🛠️ **Admin** | Manage bookings, vehicles and users · approve or reject vendors |
| 🚚 **Vendor** | Separate sign-up · list vehicles for admin approval · order notifications |

**App stack:** React (Vite) · Redux Toolkit · Tailwind · Express · MongoDB · JWT (access + refresh) · Role-based access · Google OAuth · Razorpay · Cloudinary · Nodemailer

---

## 🚀 Quick Start

```bash
git clone https://github.com/804ahmedkhan07-oss/Rent-A-Ride-Cloud-DevOps.git
cd Rent-A-Ride-Cloud-DevOps
docker compose up --build
```

> Requires [Docker](https://docs.docker.com/get-docker/). Environment variables (MongoDB, JWT, Cloudinary, email) must be set before running.

<details>
<summary><b>Run without Docker</b></summary>

```bash
cd backend && npm install && npm run dev
# new terminal
cd client && npm install && npm run dev
```
</details>

---

## 🗺️ Roadmap

- [x] **v0.8:** Docker, CI/CD, Helm, ArgoCD, Terraform
- [ ] **v0.9:** Monitoring (Prometheus + Grafana) and logging
- [ ] **v1.0:** Automated tests, security scanning, HTTPS, live demo

---

<div align="center">

Built by [Ahmed Khan](https://github.com/804ahmedkhan07-oss) · ⭐ Star the repo if you like it!

</div>
