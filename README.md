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

I bring approximately five years of professional Software QA experience into DevOps, with a focus on automated quality gates, release integrity and reliable software delivery.

My broader professional background includes over seven years of experience in enterprise systems, Oracle ERP Cloud implementation, software quality and technical troubleshooting.

Currently completing professional DevOps training at **John Bryce — December 2026**, with hands-on projects in cloud infrastructure, Terraform, Kubernetes, CI/CD and GitOps.

---

## 🚀 Featured Engineering Projects

### 01 — CI/CD & GitOps Capstone

**GitHub Actions · Jenkins · Docker · Kubernetes · Helm · Argo CD**

Designed and implemented two alternative CI pipelines and a declarative GitOps delivery architecture across DEV, QA and PRD training environments.

- Parallel application testing, linting and security analysis.
- Versioned Docker images and artifact management.
- Trivy scanning with blocking criteria for matching critical vulnerabilities.
- Automated environment promotion with QA image-tag verification.
- Dynamic Kubernetes build agents in Jenkins.
- PRD PostSync smoke testing and manually triggered E2E validation.

| Repository | Implementation |
|---|---|
| [GitHub Actions](https://github.com/hatif007/devops-final-exam-actions) | CI/CD, automated testing and release promotion |
| [Jenkins](https://github.com/hatif007/devops-final-exam/tree/dev) | Dynamic Kubernetes agents and DEV delivery |
| [GitOps](https://github.com/hatif007/devops-final-exam-gitops) | Helm, ApplicationSet and Argo CD |

**Explore the implementation:**

[CI Pipeline](https://github.com/hatif007/devops-final-exam-actions/blob/dev/.github/workflows/flask-ci.yaml) · [Promotion Workflow](https://github.com/hatif007/devops-final-exam-actions/blob/main/.github/workflows/cd-promotion.yaml) · [QA Validation](https://github.com/hatif007/devops-final-exam-actions/blob/main/.github/workflows/qa-tests.yaml) · [Jenkinsfile](https://github.com/hatif007/devops-final-exam/blob/dev/Jenkinsfile)

**Verified Workflow Execution — December 13, 2026**

![Workflow](https://img.shields.io/badge/Promotion_Workflow-Passed-2E7D32?style=flat-square)
![Jobs](https://img.shields.io/badge/Jobs-5%2F5_Passed-2E7D32?style=flat-square)

All five promotion jobs completed successfully, including QA promotion, Helm validation, PRD promotion and Slack reporting.

[**View verified workflow run →**](https://github.com/hatif007/devops-final-exam-actions/actions/runs/49108894343)

<details>
<summary><b>View CI/CD & GitOps Architecture</b></summary>

<br>

```mermaid
flowchart TD
    A["Application Code"]

    A --> B["GitHub Actions CI"]
    A --> C["Jenkins CI - Kubernetes Agents"]

    B --> D["Tests / Docker Build / Security Scan"]
    C --> E["Tests / Docker Build / Security Scan"]

    D --> F{"Push to DEV?"}
    F -->|No| G["PR Validation Only"]
    F -->|Yes| H["Publish Image and Update DEV"]

    E --> I["Publish Image and Update DEV Only"]

    H --> J["Update QA Image Tag"]
    J --> K["Helm Lint / Template / Kubeconform"]

    K --> L{"Validation and Tag Checks Passed?"}

    L -->|Yes| M["Recheck QA Tag and Update PRD"]
    L -->|No| N["Stop PRD Promotion"]

    H --> O["GitOps Repository"]
    I --> O
    J --> O
    M --> O

    O --> P["Helm / ApplicationSet / Argo CD"]

    P --> Q["DEV"]
    P --> R["QA"]
    P --> S["PRD"]

    S --> T["PostSync Smoke Test"]
    U["Manual E2E Workflow"] -.-> S

    classDef ci fill:#2088FF,color:#fff
    classDef jenkins fill:#D24939,color:#fff
    classDef quality fill:#2E7D32,color:#fff
    classDef gitops fill:#C75B32,color:#fff
    classDef env fill:#326CE5,color:#fff

    class B,D,F,H ci
    class C,E,I jenkins
    class K,L,N,T,U quality
    class J,M,O,P gitops
    class Q,R,S env
```

</details>

> Training architecture: GitHub Actions implements QA and PRD promotion, while Jenkins updates DEV configuration. QA validation checks manifests and image tags, not live application health. Jenkins uses non-blocking handling for selected quality and security checks.

---

### 02 — AWS Infrastructure Automation

**Terraform · AWS · Linux · Docker · K3s**

Automated AWS EC2 provisioning and environment configuration using Infrastructure as Code.

- EC2 provisioning within an existing VPC.
- Restricted Security Groups and SSH authentication.
- Automated Docker and Docker Compose installation using Terraform `remote-exec`.
- K3s Kubernetes and Argo CD installation.

**Documented validation:** Successful Terraform provisioning, SSH connectivity, Docker runtime verification and running Argo CD pods in a historical laboratory environment.

[**Explore Terraform implementation →**](https://github.com/hatif007/Terraform-Task)

---

### 03 — GitOps Deployment & Recovery

**Kubernetes · Helm · Argo CD · Git · GHCR**

Declarative application deployment, automated reconciliation, self-healing, health checks and version-controlled recovery.

**Engineering case:** Used Git Revert to restore the desired application image tag from `jenkins-17` to `jenkins-25`.

The configuration change is verified through a merged Pull Request, demonstrating traceable recovery through Git.

[**View merged rollback PR #6 →**](https://github.com/hatif007/devops-training-gitops/pull/6) · [Project Repository](https://github.com/hatif007/devops-training-gitops)

*Configuration rollback verified. Successful live reconciliation requires separate evidence.*

---

### 04 — Shalom La Malka | Independent AI Automation

**AI Agents · MCP · REST APIs · GitHub Actions**

Independent business automation project combining specialized AI agents, analytics, structured reporting and human approval boundaries.

- Multi-agent architecture for Data, SEO, Website and Growth Manager roles.
- Version-controlled agent registry and governance.
- MCP integrations, read-only access policies and synthetic validation.

**Validation:** Registry CI and synthetic guard tests passed. Live integrations are partially validated; full autonomous orchestration remains subject to validation.

[**Explore AI Agent Registry →**](https://github.com/hatif007/shalom-lamalka-agent-registry)

---

## 🔍 Engineering Highlights

| Engineering Challenge | Implementation & Evidence |
|---|---|
| **Release Integrity** | Validate the QA candidate and recheck the tested image tag before PRD promotion. [View code](https://github.com/hatif007/devops-final-exam-actions/blob/main/.github/workflows/cd-promotion.yaml) |
| **GitOps Recovery** | Restore a previous desired application configuration through Git Revert. [View merged PR](https://github.com/hatif007/devops-training-gitops/pull/6) |
| **Infrastructure Automation** | Provision AWS infrastructure and automate environment bootstrap. [View Terraform project](https://github.com/hatif007/Terraform-Task) |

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

<details>
<summary><b>Additional hands-on engineering skills</b></summary>

<br>

| Domain | Skills |
|---|---|
| Test Automation | Pytest, CI/CD Test Integration, Automated Smoke Tests |
| DevSecOps | Bandit, Security Scanning, Credential Management |
| Release Validation | Flake8, Helm Lint, Kubeconform, Image Tag Verification |
| Observability | Prometheus, Loki, Metrics, Log Analysis, Health Checks |
| Containers | K3s, Minikube, Docker Compose, Docker Hub, GHCR |
| Systems & Networking | SSH, HTTP/HTTPS, Ingress, Load Balancing |
| Automation | PowerShell, SQL, YAML, REST APIs, JSON, MCP |
| AI Integration | AI Agents, Multi-Agent Workflows, Prompt Engineering, Approval Gates |

</details>

---

## 🎓 Professional Background

### Software Quality Assurance

Approximately five years of professional QA experience.

- Functional, Regression, Integration, E2E and Smoke Testing.
- Acceptance Testing, UAT and Release Validation.
- Test Planning, Test Execution and Defect Management.
- STP, STD, STR, Jira and HP Quality Center.

### Enterprise Systems

Oracle ERP Cloud implementation, business process analysis, SQL, OTBI, Smart View, system integration and technical troubleshooting.

### DevOps Engineering

John Bryce professional training — 2026.

Hands-on engineering projects covering cloud infrastructure, automated CI/CD, Kubernetes, GitOps and deployment validation.

---

## 🤝 Let's Connect

Open to **Junior DevOps, Cloud Operations, Deployment Engineering and Build & Release** opportunities in Israel.

I bring an established software quality background and hands-on DevOps project experience to engineering teams focused on reliable software delivery.

[**Explore My GitHub Repositories →**](https://github.com/hatif007?tab=repositories)
