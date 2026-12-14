<h1 align="center">Hi, I'm Yoav Barel 👋</h1>

<h3 align="center">Junior DevOps Engineer</h3>

<p align="center">
  <b>Cloud Infrastructure · CI/CD · GitOps · Test Automation</b>
</p>

<p align="center">
  7+ Years of Enterprise Systems & Software QA Experience
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Open_to_Work-Available-2E7D32?style=for-the-badge" alt="Open to Work" />
  <img src="https://img.shields.io/badge/Location-Israel-2563EB?style=for-the-badge" alt="Location" />
</p>

<p align="center">
  <a href="#-featured-projects">Projects</a> ·
  <a href="#-engineering-case-studies">Case Studies</a> ·
  <a href="#-technical-stack">Skills</a> ·
  <a href="#-engineering-architecture">Architecture</a> ·
  <a href="#-professional-background">Experience</a>
</p>

---

## 👨‍💻 About Me

Transitioning into DevOps Engineering with over seven years of professional experience in enterprise systems, Oracle ERP Cloud implementation, and Software Quality Assurance, including approximately five years in QA.

Completing professional DevOps training at **John Bryce — December 2026**, with hands-on projects in AWS, Terraform, Kubernetes, CI/CD, GitOps, and automated validation.

My focus is on building reliable software delivery workflows by combining infrastructure automation, software quality, technical troubleshooting, and systems integration.

---

## 📊 Engineering Evidence

<table>
  <tr>
    <td align="center" width="25%">
      <h2>2</h2>
      <b>CI Implementations</b><br />
      GitHub Actions & Jenkins
    </td>
    <td align="center" width="25%">
      <h2>3</h2>
      <b>Environments</b><br />
      DEV · QA · PRD
    </td>
    <td align="center" width="25%">
      <h2>6</h2>
      <b>Terraform Resources</b><br />
      Documented provisioning
    </td>
    <td align="center" width="25%">
      <h2>7/7</h2>
      <b>Argo CD Pods</b><br />
      Observed running in AWS lab
    </td>
  </tr>
</table>

<p align="center">
  <a href="https://github.com/hatif007/devops-final-exam-actions/blob/dev/.github/workflows/flask-ci.yaml"><b>CI Pipeline</b></a> ·
  <a href="https://github.com/hatif007/devops-final-exam/blob/dev/Jenkinsfile"><b>Jenkinsfile</b></a> ·
  <a href="https://github.com/hatif007/devops-final-exam-actions/blob/main/.github/workflows/qa-tests.yaml"><b>QA Workflow</b></a> ·
  <a href="https://github.com/hatif007/Terraform-Task"><b>Infrastructure Evidence</b></a>
</p>

*Documented training and laboratory evidence, not production performance metrics.*

---

## 🚀 Featured Projects

### 01 — DevOps Capstone | CI/CD, GitOps & Test Automation

An automated software delivery architecture with two alternative CI implementations and declarative Kubernetes deployment across DEV, QA and PRD.

| Repository | Engineering Focus |
|---|---|
| [GitHub Actions Capstone](https://github.com/hatif007/devops-final-exam-actions) | CI/CD, parallel quality checks, Docker artifacts, security scanning and automated release promotion |
| [GitOps Capstone](https://github.com/hatif007/devops-final-exam-gitops) | Kubernetes, Helm, ApplicationSet, environment configuration and Argo CD |
| [Jenkins Capstone](https://github.com/hatif007/devops-final-exam/tree/dev) | Dynamic Kubernetes build agents, automated testing, Docker builds and DEV configuration updates |

**Testing and release validation**

- Pytest application tests, Flake8 linting and Bandit security analysis.
- Trivy container vulnerability scanning.
- Helm linting, template rendering and Kubeconform validation.
- QA image-tag verification before PRD promotion.
- PRD PostSync HTTP smoke testing and separate manually triggered E2E validation.

**Explore:** [CI Workflow](https://github.com/hatif007/devops-final-exam-actions/blob/dev/.github/workflows/flask-ci.yaml) · [Promotion Workflow](https://github.com/hatif007/devops-final-exam-actions/blob/main/.github/workflows/cd-promotion.yaml) · [QA Workflow](https://github.com/hatif007/devops-final-exam-actions/blob/main/.github/workflows/qa-tests.yaml)

### 02 — Terraform | AWS Infrastructure Automation

Automated provisioning of an AWS EC2 engineering environment using Terraform, restricted Security Groups, SSH authentication and automated software installation.

**Documented results:** Six resources provisioned, Docker and Docker Compose verified, K3s installed, and seven Argo CD pods observed running.

**Stack:** AWS · Terraform · Linux · Docker · K3s · Argo CD

[**Explore project →**](https://github.com/hatif007/Terraform-Task)

### 03 — GitOps | Deployment & Rollback

Practical deployment and recovery project demonstrating Helm, Argo CD, environment configuration, health checks and Git-based rollback.

**Stack:** Kubernetes · Helm · Argo CD · Git · GHCR

[**Explore project →**](https://github.com/hatif007/devops-training-gitops)

### 04 — Shalom La Malka | AI Agent Automation

Independent business automation project designed around specialized AI agents, MCP integrations, analytics and human approval boundaries.

- Data, SEO, Website and Growth Manager agent architecture.
- Version-controlled agent registry, structured reports and audit evidence.
- Read-only access policies, CI validation and synthetic guard tests.

**Validation:** Registry CI and synthetic guard tests passed. Live integrations are partially validated; full autonomous orchestration remains subject to validation.

**Stack:** AI Agents · MCP · REST APIs · GitHub Actions · Wix · GA4 · Search Console · Slack

[**Explore project →**](https://github.com/hatif007/shalom-lamalka-agent-registry)

---

## 🔍 Engineering Case Studies

### 01 — Release Integrity

**Challenge:** Prevent incorrect application image promotion to PRD.

**Implementation:** Validate QA manifests, record the tested image tag, compare it with the promotion candidate, and recheck the QA tag before updating PRD configuration.

**Engineering value:** Version-aware release controls and traceable promotion decisions.

[View promotion implementation →](https://github.com/hatif007/devops-final-exam-actions/blob/main/.github/workflows/cd-promotion.yaml)

### 02 — GitOps Recovery

**Challenge:** Restore a previously selected application version through Git.

**Implementation:** Revert the configuration change to restore the image tag from `jenkins-17` to `jenkins-25`, allowing Argo CD to reconcile the desired state.

**Engineering value:** Auditable, version-controlled recovery instead of undocumented manual configuration changes.

[View rollback project →](https://github.com/hatif007/devops-training-gitops)

*The configuration rollback is documented; successful live reconciliation requires separate verification.*

### 03 — Automated Cloud Provisioning

**Challenge:** Provision and configure an AWS engineering environment without manually installing every component.

**Implementation:** Terraform-based EC2 provisioning, restricted network access and automated SSH bootstrap using `remote-exec`.

**Recorded outcome:** Six resources provisioned, Docker runtime verified, and seven Argo CD pods observed running.

[View infrastructure implementation →](https://github.com/hatif007/Terraform-Task)

---

## 🛠️ Technical Stack

### Cloud & Infrastructure

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=for-the-badge&logo=terraform&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

### Containers, CI/CD & GitOps

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=for-the-badge&logo=helm&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo_CD-EF7B4D?style=for-the-badge&logo=argo&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

### Scripting & Automation

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge)
![SQL](https://img.shields.io/badge/SQL-336791?style=for-the-badge)

### Monitoring & Security

![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![Loki](https://img.shields.io/badge/Loki-F5A623?style=for-the-badge)
![Trivy](https://img.shields.io/badge/Trivy-1904DA?style=for-the-badge)

### Software QA & Test Automation

![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![Jira](https://img.shields.io/badge/Jira-0052CC?style=for-the-badge&logo=jira&logoColor=white)
![HP Quality Center](https://img.shields.io/badge/HP_Quality_Center-007D87?style=for-the-badge)

**Professional QA:** Functional, Regression, Integration, E2E, Smoke, Acceptance Testing and UAT.

**Test automation:** Pytest, CI/CD test integration, automated smoke tests and release validation.

### Enterprise Systems & AI Integration

![Oracle ERP Cloud](https://img.shields.io/badge/Oracle_ERP_Cloud-C74634?style=for-the-badge&logo=oracle&logoColor=white)
![REST API](https://img.shields.io/badge/REST_API-00796B?style=for-the-badge)
![MCP](https://img.shields.io/badge/MCP-292929?style=for-the-badge)
![AI Agents](https://img.shields.io/badge/AI_Agents-087F8C?style=for-the-badge)

<details>
<summary><b>View complete skills matrix</b></summary>

<br />

| Domain | Practical Skills |
|---|---|
| Infrastructure & IaC | AWS EC2, Terraform, VPC, Security Groups, SSH |
| Containers | Docker, K3s, Minikube, Docker Compose, Docker Hub, GHCR |
| CI/CD & GitOps | Jenkins, GitHub Actions, Pipeline Automation, Release Promotion, Quality Gates |
| Deployment Engineering | Kubernetes, Helm, Argo CD, ApplicationSet, Rollout, Rollback |
| Networking | Linux, SSH, HTTP/HTTPS, Ingress, Load Balancing |
| DevSecOps | Trivy, Bandit, Credential Management, Security Scanning |
| Automated Validation | Pytest, Flake8, Kubeconform, Helm Lint, Manifest Validation |
| Software QA | Functional, Regression, Integration, E2E and Smoke Testing |
| Acceptance Testing | Acceptance Testing, UAT, Release Readiness and Validation |
| Test Management | Jira, HP Quality Center, STP, STD, STR, Defect Management |
| Monitoring | Prometheus, Grafana, Loki, Metrics, Logs, Health Checks |
| AI Automation | MCP, Multi-Agent Workflows, Prompt Engineering, Human Approval Gates |
| Enterprise Integration | Oracle ERP Cloud, REST APIs, JSON, SQL, OTBI, Smart View |
| Technical Operations | Python, Bash, PowerShell, YAML, Troubleshooting, Technical Documentation |

</details>

---

## 🏗️ Engineering Architecture

### CI/CD & GitOps — Delivery Architecture

```mermaid
flowchart TD
    A["Application Source Code"]

    A --> B["GitHub Actions"]
    A --> C["Jenkins - Kubernetes Agents"]

    B --> D["Pytest / Flake8 / Bandit"]
    C --> E["Application Tests and Code Analysis"]

    D --> F["Docker Build / Artifact / Trivy"]
    E --> G["Docker Build / Trivy"]

    F --> H{"DEV Push?"}
    H -->|No| I["PR Validation Only"]
    H -->|Yes| J["Publish Image and Update DEV"]

    G --> K["Publish Image and Update DEV Only"]

    J --> L["QA Promotion"]
    L --> M["Helm and Kubeconform Validation"]
    M --> N{"QA and Tag Checks Passed?"}
    N -->|Yes| O["Recheck Tag and Update PRD"]
    N -->|No| P["Stop PRD Promotion"]

    J --> Q["GitOps Repository"]
    K --> Q
    L --> Q
    O --> Q

    Q --> R["Helm / ApplicationSet / Argo CD"]

    R --> S["DEV"]
    R --> T["QA"]
    R --> U["PRD"]

    U --> V["PostSync Smoke Test"]
    W["Manual E2E Workflow"] -.-> U

    classDef ci fill:#2088FF,color:#fff
    classDef jenkins fill:#D24939,color:#fff
    classDef quality fill:#2E7D32,color:#fff
    classDef gitops fill:#C75B32,color:#fff
    classDef env fill:#326CE5,color:#fff

    class B,D,F,H ci
    class C,E,G jenkins
    class M,N,P,V,W quality
    class Q,R gitops
    class S,T,U env
```

**Implementation boundaries:** Jenkins automates DEV delivery. GitHub Actions implements QA and PRD promotion. QA manifest validation does not establish live application health. Manual PRD E2E validation is separate from automated promotion.

The GitHub Actions Trivy policy blocks matching critical findings, while Jenkins uses non-blocking handling for selected quality and security checks.

<details>
<summary><b>☁️ Terraform & AWS Infrastructure Architecture</b></summary>

<br />

```mermaid
flowchart TD
    A["Terraform Configuration"]
    A --> B["Init / Plan / Apply"]

    B --> C["Security Group"]
    B --> D["AWS SSH Key Pair"]
    B --> E["EC2 Ubuntu Instance"]

    F["Existing VPC and Subnet"] --> E
    C --> E
    D --> E

    E --> G["Automated SSH Bootstrap"]
    G --> H["Docker and Docker Compose"]
    G --> I["K3s Kubernetes"]

    I --> J["Argo CD"]
    J --> K["Secure SSH Tunnel"]

    H --> L["Runtime Validation"]
    K --> L

    classDef terraform fill:#844FBA,color:#fff
    classDef aws fill:#FF9900,color:#000
    classDef docker fill:#2496ED,color:#fff
    classDef kube fill:#326CE5,color:#fff
    classDef validation fill:#2E7D32,color:#fff

    class A,B,G terraform
    class C,D,E,F aws
    class H docker
    class I,J,K kube
    class L validation
```

Historical lab evidence recorded on November 16, 2026. Six resources were provisioned and seven Argo CD pods were observed running.

[View infrastructure project](https://github.com/hatif007/Terraform-Task)

</details>

<details>
<summary><b>🤖 Shalom La Malka — AI Multi-Agent Architecture</b></summary>

<br />

```mermaid
flowchart TD
    A["Business Owner"]
    A --> B["Human Approval and Governance"]
    B -.-> C["Growth Manager"]

    C -.-> D["Data Agent"]
    C -.-> E["SEO Agent"]
    C -.-> F["Website Agent"]

    D -.-> G["MCP and API Integrations"]
    E -.-> G
    F -.-> G

    G -.-> H["Wix / GA4 / Search Console"]

    D -.-> I["Structured Reports"]
    E -.-> I
    F -.-> I

    I -.-> J["GitHub Agent Registry"]
    J --> K["CI and Synthetic Validation"]
    J --> L["Access Policies"]

    I -.-> M["Authorized Slack Reporting"]
    I -.-> C
    C -.-> N["Evidence-Based Recommendations"]
    N -.-> A

    classDef governance fill:#2E7D32,color:#fff
    classDef manager fill:#844FBA,color:#fff
    classDef agents fill:#087F8C,color:#fff
    classDef integration fill:#2563EB,color:#fff
    classDef registry fill:#333333,color:#fff

    class A,B,L governance
    class C,N manager
    class D,E,F agents
    class G,H,M integration
    class I,J,K registry
```

**Verified registry evidence:** CI passed, JSON syntax checks passed, and synthetic guard tests passed.

Dashed connections represent designed or conditionally authorized workflows. Full autonomous execution has not been independently validated.

[View agent registry](https://github.com/hatif007/shalom-lamalka-agent-registry)

</details>

---

## 🎓 Professional Background

| Area | Experience |
|---|---|
| **DevOps Engineering** | John Bryce professional training, 2026. Hands-on infrastructure, CI/CD, Kubernetes and GitOps projects. |
| **Software Quality Assurance** | Approximately five years of professional QA experience, including functional, regression, integration, acceptance testing, test documentation and defect management. |
| **Enterprise Systems** | Oracle ERP Cloud implementation, business process analysis, SQL, system integration and technical troubleshooting. |
| **AI & Automation** | Independent AI agent projects, MCP integrations, governance and workflow automation. |

---

## 🎯 Career Focus

Seeking my first professional DevOps opportunity, bringing established experience in software quality and enterprise systems.

**Primary roles:** Junior DevOps Engineer · Cloud Operations · Deployment Engineer · Build & Release · Infrastructure Automation

**Related opportunities:** QA Infrastructure, Systems Integration and Technical Operations.

📍 Based in Israel.

<p align="center">
  <a href="https://github.com/hatif007?tab=repositories">
    <img src="https://img.shields.io/badge/Explore_My_Repositories-181717?style=for-the-badge&logo=github&logoColor=white" alt="Explore My Repositories" />
  </a>
</p>

---

<p align="center">
  <b>Build · Automate · Test · Validate · Deploy</b>
</p>
