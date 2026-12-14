<h1 align="center">Yoav Barel</h1>

<h3 align="center">Junior DevOps Engineer</h3>

<p align="center">
  <b>Cloud Infrastructure · CI/CD · GitOps · Test Automation</b>
</p>

<p align="center">
  7+ Years of Enterprise Systems & Software QA Experience
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Open_to_Work-Available-2E7D32?style=flat-square" alt="Open to Work" />
  <img src="https://img.shields.io/badge/Location-Israel-2563EB?style=flat-square" alt="Israel" />
</p>

---

## 👨‍💻 About Me

Junior DevOps candidate with over seven years of professional experience in enterprise systems, Oracle ERP Cloud implementation and Software Quality Assurance, including approximately five years in QA.

Completing professional DevOps training at **John Bryce — December 2026**.

My focus is infrastructure automation, reliable CI/CD pipelines, declarative deployments and software quality throughout the delivery lifecycle.

---

## 🚀 Featured Engineering Projects

### 01 — CI/CD & GitOps Capstone

**GitHub Actions · Jenkins · Docker · Kubernetes · Helm · Argo CD**

Designed and implemented two alternative CI pipelines and a multi-environment GitOps delivery architecture for DEV, QA and PRD.

**Engineering capabilities:**

- Parallel application testing, linting and static security analysis.
- Versioned Docker images and artifact management.
- Trivy security scanning with blocking critical vulnerability criteria in GitHub Actions.
- Automated environment promotion with QA image-tag verification.
- Dynamic Kubernetes build agents in Jenkins.
- PRD PostSync smoke testing and manually triggered E2E validation.

```mermaid
flowchart TD
    A["Application Code"] --> B["GitHub Actions"]
    A --> C["Jenkins Kubernetes Agents"]

    B --> D["Tests / Build / Security Scan"]
    C --> E["Tests / Build / Security Scan"]

    D --> F["Publish Image / Update DEV"]
    E --> G["Publish Image / Update DEV Only"]

    F --> H["QA Manifest Validation"]
    H --> I{"QA and Tag Checks Passed?"}

    I -->|Yes| J["Update PRD Tag"]
    I -->|No| K["Stop Promotion"]

    F --> L["GitOps Repository"]
    G --> L
    H --> L
    J --> L

    L --> M["Helm / ApplicationSet / Argo CD"]

    M --> N["DEV"]
    M --> O["QA"]
    M --> P["PRD"]

    classDef ci fill:#2088FF,color:#fff
    classDef jenkins fill:#D24939,color:#fff
    classDef quality fill:#2E7D32,color:#fff
    classDef gitops fill:#C75B32,color:#fff
    classDef env fill:#326CE5,color:#fff

    class B,D,F ci
    class C,E,G jenkins
    class H,I,J,K quality
    class L,M gitops
    class N,O,P env
```

| Repository | Implementation |
|---|---|
| [GitHub Actions](https://github.com/hatif007/devops-final-exam-actions) | CI/CD, automated testing and release promotion |
| [Jenkins](https://github.com/hatif007/devops-final-exam) | Kubernetes build agents and DEV delivery |
| [GitOps](https://github.com/hatif007/devops-final-exam-gitops) | Helm, ApplicationSet and Argo CD |

**Explore the code:**

[CI Pipeline](https://github.com/hatif007/devops-final-exam-actions/blob/dev/.github/workflows/flask-ci.yaml) · [Promotion Workflow](https://github.com/hatif007/devops-final-exam-actions/blob/main/.github/workflows/cd-promotion.yaml) · [QA Validation](https://github.com/hatif007/devops-final-exam-actions/blob/main/.github/workflows/qa-tests.yaml) · [Jenkinsfile](https://github.com/hatif007/devops-final-exam/blob/dev/Jenkinsfile)

> Training environment. QA promotion validates manifests and image tags; live QA health validation remains an improvement area. Jenkins uses non-blocking handling for selected quality and security checks.

---

### 02 — AWS Infrastructure Automation

**Terraform · AWS · Linux · Docker · K3s**

Automated AWS EC2 provisioning and environment configuration using Infrastructure as Code.

- EC2 provisioning within an existing VPC.
- Restricted Security Groups and SSH authentication.
- Automated Docker and Docker Compose installation using Terraform `remote-exec`.
- K3s Kubernetes and Argo CD installation.

**Documented validation:** Successful Terraform provisioning, SSH connectivity, Docker runtime verification and running Argo CD pods.

[**Explore Terraform Project →**](https://github.com/hatif007/Terraform-Task)

---

### 03 — GitOps Deployment & Recovery

**Kubernetes · Helm · Argo CD · Git · GHCR**

Declarative application deployment with automated reconciliation, self-healing, health checks and version-controlled recovery.

**Engineering case:** Used Git Revert to restore the desired application image tag from `jenkins-17` to `jenkins-25`.

This demonstrates configuration-level rollback and traceable recovery through Git. Successful live reconciliation requires separate verification.

[**Explore GitOps Project →**](https://github.com/hatif007/devops-training-gitops)

---

### 04 — Shalom La Malka | Independent AI Automation

**AI Agents · MCP · REST APIs · GitHub Actions**

Independent business automation project integrating specialized AI agents, analytics, structured reporting and human approval boundaries.

- Multi-agent architecture for Data, SEO and Website analysis.
- Version-controlled agent registry and governance.
- Read-only access policies and synthetic validation.

**Validation:** Registry CI and synthetic guard tests passed. Live integrations are partially validated; full autonomous orchestration remains subject to validation.

[**Explore AI Agent Registry →**](https://github.com/hatif007/shalom-lamalka-agent-registry)

---

## 🛠️ Core Technical Skills

### Infrastructure & Containers

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white)

### CI/CD & GitOps

![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo_CD-EF7B4D?style=flat-square&logo=argo&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

### Scripting, Security & Automation

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Trivy](https://img.shields.io/badge/Trivy-1904DA?style=flat-square)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)

### Additional Engineering Skills

| Domain | Skills |
|---|---|
| Automated Testing | Pytest, Smoke Testing, CI/CD Test Integration |
| DevSecOps | Bandit, Trivy, Credential Management |
| Release Validation | Flake8, Helm Lint, Kubeconform, Version Verification |
| Observability | Prometheus, Grafana, Loki, Log Analysis |
| Systems & Networking | SSH, HTTP/HTTPS, Ingress, Load Balancing |
| Automation & Integration | PowerShell, SQL, YAML, REST APIs, JSON, MCP |

---

## 🎓 Professional Background

| Area | Experience |
|---|---|
| **Software QA** | Approximately five years of professional experience in Functional, Regression, Integration, E2E, Smoke, Acceptance Testing and UAT. |
| **Test Management** | Jira, HP Quality Center, STP, STD, STR, Defect Management and Release Validation. |
| **Enterprise Systems** | Oracle ERP Cloud implementation, SQL, OTBI, Smart View, system integration and technical troubleshooting. |
| **DevOps Engineering** | John Bryce professional training, 2026, with hands-on cloud infrastructure, CI/CD and GitOps projects. |

---

## 🤝 Let's Connect

Open to **Junior DevOps, Cloud Operations, Deployment Engineering and Build & Release** opportunities in Israel.

[Explore My GitHub Repositories](https://github.com/hatif007?tab=repositories)
