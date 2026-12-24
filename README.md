<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=130&section=header" width="100%" alt=""/>

# 🚗 Rent-A-Ride

### ☁️ Cloud & DevOps Platform on AWS

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1200&color=36BCF7&center=true&vCenter=true&width=760&lines=From+git+push+to+production%2C+fully+automated;Docker+%E2%80%A2+Jenkins+%E2%80%A2+GitHub+Actions+%E2%80%A2+Kubernetes;Helm+%E2%80%A2+ArgoCD+GitOps+%E2%80%A2+Terraform+%E2%80%A2+AWS;Private+VPC+%E2%80%A2+Bastion+%E2%80%A2+NAT+%E2%80%A2+Load+Balancer;Prometheus+%E2%80%A2+Grafana+%E2%80%A2+Monitoring)](https://git.io/typing-svg)

![Phase 1](https://img.shields.io/badge/Phase%201-Complete-brightgreen?style=for-the-badge)
![Phase 2](https://img.shields.io/badge/Phase%202-EKS%20%26%20Secrets-orange?style=for-the-badge)
[![Last Commit](https://img.shields.io/github/last-commit/804ahmedkhan07-oss/Rent-A-Ride-Cloud-DevOps/dev?style=for-the-badge&color=blue)](https://github.com/804ahmedkhan07-oss/Rent-A-Ride-Cloud-DevOps/commits/dev)
![Docs](https://img.shields.io/badge/docs-10%2B%20guides-informational?style=for-the-badge)

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white)
![ArgoCD](https://img.shields.io/badge/ArgoCD-EF7B4D?style=flat-square&logo=argo&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)

**[Overview](#-overview) · [Architecture](#-architecture) · [Highlights](#-highlights) · [Pipeline](#-cicd--gitops-flow) · [Quick Start](#-quick-start) · [Roadmap](#-roadmap) · [Docs](#-documentation)**

</div>

> [!NOTE]
> 📖 **This README is only a summary.** This Enterprise Project contains much more than what is shown here: step-by-step builds, configurations, verification steps and the real errors I hit along the way.
> To understand the full work, **read the docs in [`/docs`](./docs)** (start with the [Documentation](#-documentation) section below).

---

## 💡 Overview

A full-stack **MERN car-rental application** wrapped in a production-style **cloud and DevOps platform**.

The app is containerized, built and shipped by CI/CD pipelines, packaged with Helm, deployed through GitOps, and runs on **AWS infrastructure provisioned with Terraform** inside a private network, reachable only through a load balancer.

> 🎯 **Goal:** everything from `git push` to a running deployment is automated, repeatable and documented.

> 🙏 **Credit:** the application code (React + Express + MongoDB) is by [jeevan-aj/Rent-a-Ride](https://github.com/jeevan-aj/Rent-a-Ride).
> All DevOps work in this repository (Docker, CI/CD, Kubernetes, Helm, ArgoCD, Terraform, AWS networking) is my own.

---

## 🏗️ Architecture

![Project Diagram](https://github.com/804ahmedkhan07-oss/Rent-A-Ride-Cloud-DevOps/blob/dev/AWS%20Multi-Tenant%20SaaS%20Architecture%20Diagram.png)

### ☁️ AWS: private Kubernetes behind a Load Balancer

```mermaid
flowchart TB
    U([🌍 Internet Users]) --> ALB[⚖️ Application Load Balancer<br/>Public subnets · 2 AZs]
    ALB --> EC2

    subgraph VPC [AWS VPC 10.0.0.0/16 · us-east-1]
      direction TB
      subgraph PUB [Public Subnets]
        BAS[🛡️ Bastion EC2]
        NAT[NAT Gateway]
      end
      subgraph PRIV [Private Subnet · no public IP]
        EC2[🖥️ Private EC2]
        subgraph KIND [Kind Kubernetes · ingress-nginx]
          FE[Frontend · Nginx] --> BE[Backend · Node.js] --> DB[(MongoDB)]
        end
        EC2 --- KIND
      end
    end

    DEV([👨‍💻 Developer]) -- SSH --> BAS -- SSH --> EC2
    EC2 -. outbound only .-> NAT
```

### ☸️ Kubernetes layout

```mermaid
flowchart LR
    B([🌐 Browser]) --> IN[NGINX Ingress<br/>rent-a-ride-ingress]
    IN --> FS[Frontend Service] --> FP[Frontend Pods · NGINX]
    IN --> BS[Backend Service] --> BP[Backend Pods · Node.js]
    BP --> MS[MongoDB Service] --> MP[(MongoDB StatefulSet + PVC)]
    CM[ConfigMap] -.-> BP
    SE[Secret] -.-> BP
    HPA[HPA · 1 to 5 pods · 50% CPU] -.-> BP
    MET[Metrics Server] --> HPA
    PR[Prometheus] --> GR[Grafana]
    PR -. scrapes .-> BP
```

### 🖼️ Diagrams

<table>
<tr>
<td width="50%" align="center"><b>🐳 AWS + Docker + Nginx</b><br/><br/><img src="architecture%20aws%20%2B%20docker_nginx_reverse_proxy.png" alt="AWS Docker Nginx architecture"/></td>
<td width="50%" align="center"><b>⚙️ GitHub Actions CI/CD</b><br/><br/><img src="githubactions-cicd-diagram.jpeg" alt="GitHub Actions CI/CD diagram"/></td>
</tr>
</table>

---

## 🔥 Highlights

| | Area | What I built |
|---|------|--------------|
| 🐳 | **Containers** | Dockerized frontend (Nginx, non-root) and backend (Node.js, non-root), MongoDB with a persistent volume, Docker Compose for the full stack |
| 🔁 | **CI/CD** | Jenkins pipeline (GitHub webhook → build → push to Docker Hub / GHCR → deploy) plus GitHub Actions workflows |
| ☸️ | **Kubernetes** | Kind cluster (control plane + 2 workers), ingress-nginx, ConfigMaps, Secrets, MongoDB StatefulSet with PVC |
| 📈 | **Resilience** | Liveness and readiness probes, `/health` endpoint, CPU and memory requests/limits, **HPA** (1 to 5 pods at 50% CPU) with Metrics Server |
| ⛵ | **Helm** | A single chart for backend, frontend and MongoDB, validated with `helm lint` |
| 🔄 | **GitOps** | ArgoCD application with Image Updater: a new image tag triggers an automatic rollout |
| 🏗️ | **Infrastructure as Code** | Terraform for VPC, 2 Availability Zones, public/private subnets, IGW, NAT, route tables, security groups, Bastion and private EC2 |
| 🔐 | **Network security** | App server has **no public IP**, SSH only through the Bastion, only the ALB can reach the app on port 80 |
| ⚖️ | **Load balancing** | Internet-facing ALB with target-group health checks, verified end to end |
| 📊 | **Monitoring** | Metrics and dashboards with Prometheus and Grafana |
| 🔵🟢 | **Blue/Green** | Blue/green deployment strategy <!-- VERIFY: delete this row if blue/green is not in the repo --> |
| 📝 | **Engineering notes** | Real problems and their fixes documented in [`FIXES.md`](./docs/FIXES.md) and [`ERROR_JOURNAL.md`](./ERROR_JOURNAL.md) |

---

## 🧠 Design Decisions

- **Private by default:** the EC2 running Kubernetes has no public IP. Admin access goes `Laptop → Bastion → Private EC2`.
- **Least-privilege security groups:** Bastion accepts SSH from the internet, the private EC2 accepts SSH only from the Bastion and HTTP only from the ALB.
- **NAT for outbound only:** the private instance can pull packages and images without being reachable from the internet.
- **Two Availability Zones:** the load balancer spans both public subnets.
- **Clean Terraform repo:** state files and `.terraform/` are excluded from Git.
- **Everything is documented:** each stage has its own write-up with verification steps.

---

## 🔄 CI/CD & GitOps Flow

```mermaid
flowchart LR
    A[👨‍💻 git push] --> B[Jenkins / GitHub Actions]
    B --> C[🐳 Build images]
    C --> D[(Docker Hub · GHCR)]
    D --> E[ArgoCD Image Updater]
    E --> F[ArgoCD sync]
    F --> G[☸️ Kubernetes]
    T[Terraform] --> I[☁️ AWS infrastructure] --> G
```

**Verified traffic path:**

```
Internet → AWS ALB :80 → Private EC2 :80 → ingress-nginx → Frontend → Backend :3000 → MongoDB :27017
```

---

## 🚘 The Application

| Role | Capabilities |
|------|--------------|
| 👤 **User** | Browse, search, filter and book vehicles · profile and order history · email confirmation |
| 🛠️ **Admin** | Manage bookings, vehicles and users · approve or reject vendors |
| 🚚 **Vendor** | Separate sign-up · list vehicles for admin approval · order notifications |

**Stack:** React (Vite) · Redux Toolkit · Tailwind · Express · MongoDB · JWT (access + refresh) · Role-based access · Google OAuth · Razorpay · Cloudinary · Multer · Nodemailer

---

## 📁 Project Structure

```
Rent-A-Ride-Cloud-DevOps/
├── backend/                  # Express + MongoDB API (with /health endpoint)
├── client/                   # React (Vite) frontend + Nginx config
├── k8s/                      # Kubernetes manifests
├── rent-a-ride-chart/        # Helm chart (backend, frontend, MongoDB)
├── task16-terraform/         # Terraform: AWS VPC, Bastion, private EC2
├── .github/workflows/        # GitHub Actions pipelines
├── docs/                     # Step-by-step documentation for every stage
├── Jenkinsfile               # Jenkins CI/CD pipeline
├── docker-compose.yaml       # Full stack with Docker Compose
├── argocd-application.yaml   # ArgoCD GitOps application
├── rent-a-ride-imageupdater.yaml  # ArgoCD Image Updater config
└── ERROR_JOURNAL.md          # Real errors and how they were solved
```

---

## 🚀 Quick Start

**Docker Compose (easiest)**

```bash
git clone -b dev https://github.com/804ahmedkhan07-oss/Rent-A-Ride-Cloud-DevOps.git
cd Rent-A-Ride-Cloud-DevOps
docker compose up --build
```

Frontend runs on **http://localhost:5173** (check `docker-compose.yaml` for the exact ports).

> Set the required environment variables (MongoDB, JWT, Cloudinary, email) before running. Never commit real secrets.

<details>
<summary><b>☸️ Kubernetes with Helm</b></summary>

```bash
helm lint ./rent-a-ride-chart
helm install rent-a-ride ./rent-a-ride-chart -n rent-a-ride --create-namespace
kubectl get pods -n rent-a-ride
```
</details>

<details>
<summary><b>☁️ AWS infrastructure with Terraform</b></summary>

```bash
cd task16-terraform
terraform init
terraform plan
terraform apply
```

> Use your own AWS credentials. This creates billable resources (NAT Gateway, EC2). Run `terraform destroy` when you are done.
</details>

<details>
<summary><b>💻 Run without Docker</b></summary>

```bash
cd backend && npm install && npm run dev
# in a second terminal
cd client && npm install && npm run dev
```
</details>

---

## 🗺️ Roadmap

```mermaid
flowchart LR
    P1["✅ Phase 1<br/>Docker · CI/CD · K8s · Helm<br/>ArgoCD · Terraform · ALB · Monitoring"] --> P2["🚧 Phase 2<br/>Managed AWS + Security"] --> P3["🔭 Phase 3<br/>Logging + Hardening"]
```

**✅ Phase 1: complete**
- [x] Dockerized app, Docker Compose, Nginx reverse proxy
- [x] Jenkins and GitHub Actions pipelines
- [x] Kubernetes with probes, resource limits, HPA, ConfigMap/Secret, StatefulSet
- [x] Helm chart and ArgoCD GitOps with Image Updater
- [x] Terraform-managed AWS network, Bastion, private EC2
- [x] Application Load Balancer with healthy targets
- [x] Monitoring with Prometheus and Grafana

**🚧 Phase 2: next**
- [ ] Migrate from Kind to **Amazon EKS**
- [ ] **AWS Secrets Manager** instead of plain Kubernetes Secrets
- [ ] Load balancer provisioned through Terraform / Ingress Controller
- [ ] HTTPS with ACM or cert-manager, DNS with Route 53

**🔭 Phase 3: later**
- [ ] Centralized logging with the ELK stack
- [ ] Image scanning (Trivy) and automated tests in CI
- [ ] Public live demo

---

## 📚 Documentation

Every stage has its own write-up in [`/docs`](./docs):

| Stage | Doc |
|-------|-----|
| Foundations | [Task 3](./docs/TASK3_DOCUMENTATION.md) · [Task 4](./docs/TASK4_DOCUMENTATION.md) · [Task 5](./docs/TASK5_DOCUMENTATION.md) · [Task 6](./docs/TASK6_DOCUMENTATION.md) |
| Architecture | [Task 7-8](./docs/TASK7_8_DOCUMENTATION.md) |
| Kubernetes | [Task 9](./docs/TASK09_DOCUMENTATION.md) · [Task 10: advanced configuration](./docs/TASK10_DOCUMENTATION.md) |
| Helm | [Task 13: Helm chart](./docs/TASK13_DOCUMENTATION.md) |
| GitOps | [Task 14: ArgoCD + Image Updater](./docs/TASK14_DOCUMENTATION.md) |
| AWS | [Task 16: Terraform, private Kubernetes, ALB](./docs/TASK16_DOCUMENTATION.md) |
| Troubleshooting | [FIXES.md](./docs/FIXES.md) · [ERROR_JOURNAL.md](./ERROR_JOURNAL.md) |

---

<div align="center">

### Built by [Ahmed Khan](https://github.com/804ahmedkhan07-oss)

⭐ If this project helped you, consider giving it a star

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,100:0f2027&height=100&section=footer" width="100%" alt=""/>


</div>
