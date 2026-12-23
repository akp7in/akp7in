<!-- =========================================================================
     AMIT PRADHAN | AZURE DEVSECOPS ENGINEER (5 YEARS EXPERIENCE @ TCS)
     SIGNATURE CONTROL-PLANE GITHUB PROFILE
========================================================================= -->

<div align="center">

<!-- 1. Bespoke Animated Radar & Cyber Control-Plane Hero -->
<img src="./assets/banner.svg" alt="Amit Pradhan - Azure DevSecOps Command Center" width="100%" />

<!-- 2. Interactive Terminal Profile Card -->
<img src="./assets/terminal-bio.svg" alt="Amit Pradhan Terminal Profile" width="100%" />

<br/>

<!-- 3. Dynamic Headline Ticker -->
<a href="https://github.com/akp7in">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=15&pause=1200&color=00E5FF&center=true&vCenter=true&width=880&height=36&lines=%E2%96%B6+Provisioning+Zero-Drift+Azure+Infrastructure+with+Reusable+Terraform+Modules;%E2%96%B6+Automating+Multi-Stage+Azure+DevOps+YAML+%26+GitHub+Actions+Pipelines;%E2%96%B6+Enforcing+TFLint%2C+tfsec%2C+Checkov%2C+Trivy%2C+Gitleaks%2C+TruffleHog+%26+SonarQube;%E2%96%B6+Protecting+Cloud+Workloads+with+CAF%2C+Hub-Spoke%2C+WAF+%26+Private+Endpoints" alt="Dynamic Engineering Ticker" />
</a>

<br/>

<!-- 4. Quick Navigation Pill Bar -->
<table align="center">
  <tr>
    <td align="center"><a href="#-live-architecture-blueprint"><img src="https://img.shields.io/badge/🏗️_Architecture-1E293B?style=flat-square" alt="Architecture" /></a></td>
    <td align="center"><a href="#-shift-left-devsecops-pipeline"><img src="https://img.shields.io/badge/⚙️_DevSecOps_CICD-7C3AED?style=flat-square" alt="DevSecOps CI/CD" /></a></td>
    <td align="center"><a href="#-technology-stack"><img src="https://img.shields.io/badge/🧰_Tech_Stack-4F46E5?style=flat-square" alt="Tech Stack" /></a></td>
    <td align="center"><a href="#-enterprise-caf-governance--cloud-delivery"><img src="https://img.shields.io/badge/🏛️_CAF_%26_Governance-0284C7?style=flat-square" alt="CAF and Governance" /></a></td>
    <td align="center"><a href="#-experience-certifications--recognition"><img src="https://img.shields.io/badge/🏅_Experience_%26_Certs-F59E0B?style=flat-square" alt="Experience and Certs" /></a></td>
    <td align="center"><a href="#-engineering-telemetry"><img src="https://img.shields.io/badge/📈_Telemetry-059669?style=flat-square" alt="Telemetry" /></a></td>
  </tr>
</table>

<br/>

<!-- 5. Direct Contact Badges -->
<p align="center">
  <a href="https://www.linkedin.com/in/amitpradhan-devsecops">
    <img src="https://img.shields.io/badge/LinkedIn-amitpradhan--devsecops-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:akp7.in@gmail.com">
    <img src="https://img.shields.io/badge/Email-akp7.in%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <a href="https://github.com/akp7in?tab=repositories">
    <img src="https://img.shields.io/badge/GitHub-akp7in-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  </a>
  <img src="https://komarev.com/ghpvc/?username=akp7in&label=PROFILE+VIEWS&style=for-the-badge&color=0078D4" alt="Profile Views" />
</p>

</div>

<img src="./assets/divider.svg" width="100%" alt="Divider" />

## 🏗️ Live Architecture Blueprint

**Real-World Domain Showcase — Enterprise Supply Chain Management & IoT Logistics Platform**
Streamlining multi-location plant operations (**vehicle movement tracking**, **weighbridge transactions**, and **real-time material tracking**) with zero-public-PaaS Azure Hub-and-Spoke security, automated Terraform IaC, and centralized observability.

<!-- Custom Animated Architecture Blueprint SVG -->
<img src="./assets/architecture-matrix.svg" alt="Animated Azure Supply Chain & IoT Logistics Architecture Blueprint" width="100%" />

> **Featured Repository:** [**`akp7in/azure_landing_zone`**](https://github.com/akp7in/azure_landing_zone) — CAF-aligned Microsoft Azure Landing Zone Terraform foundation with Management Group isolation, Hub-and-Spoke networking, Azure Firewall, Private Endpoints, and Entra ID RBAC.

<img src="./assets/divider.svg" width="100%" alt="Divider" />

## ⚙️ Shift-Left DevSecOps Pipeline

<!-- Custom Animated DevSecOps Pipeline HUD SVG -->
<img src="./assets/pipeline-hud.svg" alt="Animated Shift-Left DevSecOps Pipeline Engine" width="100%" />

<br/><br/>

| Security Layer | Controls, Practices & Production Tooling |
| :--- | :--- |
| 🔐 **Identity & Secrets** | Microsoft **Entra ID**, scoped **RBAC**, **Managed Identities**, and **Azure Key Vault** for centralized secrets & certificates. |
| 🌐 **Network & Perimeter** | **Hub-and-Spoke** VNets, VNet Peering, **NSGs**, **UDRs**, **Azure Firewall**, **Application Gateway + WAF**, **Azure Load Balancer**, **Azure Bastion**, **Service & Private Endpoints**, Private & Public DNS Zones. |
| ⚙️ **Pipeline & AppSec** | **TFLint**, **tfsec**, **Checkov**, **Trivy**, **Gitleaks**, **TruffleHog**, **SonarQube**, **SAST**, **DAST**, dependency scanning, **Infracost**, protected branch policies & **self-hosted build agents**. |
| 📊 **Governance, Ops & BCDR** | **Azure Landing Zones (CAF)**, Terraform remote state & locking, **Azure Monitor**, **Log Analytics**, **Azure Backup**, and **LRS / ZRS / GRS** resiliency. |

<details>
<summary><b>🔎 Expand: Full CI/CD Sequence Diagram, Terraform Patterns &amp; Azure Repos Branch Policies</b></summary>
<br/>

```mermaid
sequenceDiagram
    autonumber
    actor Dev as Engineer
    participant Repo as Azure Repos / GitHub
    participant CI as Multi-Stage YAML CI
    participant Sec as Security & Cost Gates
    participant CD as Approvals & Release Gates
    participant Azure as Microsoft Azure
    participant Drift as Drift Detection Job

    Dev->>Repo: Pull Request (Trunk-Based Feature Branch)
    Repo->>Repo: Branch Policy Check (Protected Main + Peer Review)
    Repo->>CI: Trigger CI on Self-Hosted Build Agent
    CI->>Sec: TFLint, terraform fmt & validate
    CI->>Sec: tfsec, Checkov, Trivy, Gitleaks, TruffleHog & SonarQube
    CI->>Sec: SAST, DAST, Dependency Scan & Infracost Diff
    Sec-->>Repo: All Quality, Security & Cost Gates Passed
    Dev->>Repo: Peer Review Sign-Off
    Repo->>CD: Merge to Main ➔ Multi-Stage CD Pipeline
    CD->>CD: Environment Approvals & Release Gates
    CD->>Azure: Terraform Apply (Managed Identity + Remote State Lock)
    loop Scheduled Drift Check
        Drift->>Azure: terraform plan -detailed-exitcode
        Drift-->>Dev: Alert on Out-of-Band Console Drift
    end
```

* **Terraform Engineering:** Reusable modules using `for_each`, `dynamic` blocks, `locals`, `data` sources, `Workspaces`, `terraform import`, and private Azure Storage remote state with lease-based locking.
* **Azure Repos Governance:** Trunk-based branching (`feature/*`, `fix/*`), protected `main` (no direct push, no delete), mandatory PR reviews, `CODEOWNERS` enforcement, and reusable YAML templates on **self-hosted build agents**.

</details>

<img src="./assets/divider.svg" width="100%" alt="Divider" />

## 🧰 Technology Stack

<div align="center">

<a href="https://skillicons.dev">
  <img src="https://skillicons.dev/icons?i=azure,gcp,terraform,githubactions,git,linux,bash,powershell,python&perline=9" alt="Technology Stack Icons" />
</a>

</div>

<br/>

| Domain | Skills, Platforms & Production Tooling |
|---|---|
| ☁️ **Cloud & Architecture** | Microsoft Azure, Google Cloud Platform (GCP), Azure Landing Zones (CAF), Hub-and-Spoke Architecture, Azure Cost Management |
| 🌐 **Azure Networking** | VNets, VNet Peering, NSGs, UDRs, Azure Firewall, Application Gateway, WAF, Load Balancer, Azure Bastion, Service & Private Endpoints, Private & Public DNS Zones |
| 🖥️ **Compute, Storage & PaaS** | Azure VMs, VMSS, App Service, Azure Functions, Storage Accounts, Azure SQL, Azure Backup |
| 🏗️ **Infrastructure as Code** | Terraform (reusable modules, remote state & locking, Workspaces, dynamic blocks, `locals`, data sources, `for_each`, `terraform import`), Azure CLI |
| 🔄 **CI/CD & Automation** | Azure DevOps (multi-stage YAML, reusable templates, self-hosted agents, environment approvals, release gates), GitHub Actions |
| 🛡️ **DevSecOps & AppSec** | SonarQube, SAST, DAST, dependency scanning, Checkov, tfsec, TFLint, Trivy, Gitleaks, TruffleHog, Infracost |
| 🔑 **IAM, Ops & Scripting** | Microsoft Entra ID, RBAC, Managed Identities, Azure Key Vault, Azure Monitor, Log Analytics, Git, Azure Repos, PowerShell, Bash, Python |

<img src="./assets/divider.svg" width="100%" alt="Divider" />

## 🏛️ Enterprise CAF Governance & Cloud Delivery

<div align="center">
  <img src="https://img.shields.io/badge/MICROSOFT_CAF-STRATEGY_%E2%9E%94_PLAN_%E2%9E%94_READY_%E2%9E%94_ADOPT_%E2%9E%94_GOVERN_%E2%9E%94_SECURE_%26_MANAGE-0284C7?style=for-the-badge&labelColor=0A192F" alt="CAF Methodology" />
</div>

<br/>

```mermaid
graph TD
    Root["🏢 Entra ID Tenant Root Group"]
    Root --> Platform["📁 Platform MG"]
    Root --> LZ["📁 Landing Zones MG"]
    Root --> Sandbox["🧪 Sandbox & Decommissioned MG"]

    Platform --> Id["🔑 Identity<br/>Entra ID • DNS • Key Vault"]
    Platform --> Mgmt["📊 Management<br/>Azure Monitor • Log Analytics"]
    Platform --> Conn["🌐 Connectivity<br/>Hub VNet • Firewall • WAF • Bastion"]

    LZ --> Corp["🔒 Corp (Internal)"]
    LZ --> Online["🌍 Online (Public DMZ)"]
    Corp --> Envs["🛠️ Dev  |  🧪 UAT  |  🚀 Prod Subscriptions"]

    classDef rootStyle fill:#0A1120,stroke:#00D2FF,stroke-width:2px,color:#fff;
    classDef mgStyle fill:#0F172A,stroke:#8B5CF6,stroke-width:2px,color:#fff;
    classDef subStyle fill:#1E1B4B,stroke:#38BDF8,stroke-width:1px,color:#fff;
    class Root rootStyle;
    class Platform,LZ,Sandbox,Corp,Online mgStyle;
    class Id,Mgmt,Conn,Envs subStyle;
```

<details>
<summary><b>🔎 Expand: FinOps, BCDR (LRS / ZRS / GRS / RTO &amp; RPO), Migration Lifecycle &amp; Delivery Governance</b></summary>
<br/>

| Pillar | Reference Standards & Engineering Practices |
|---|---|
| **FinOps & Cost** | `Infracost` PR spend gates, unattached disk/snapshot/public-IP cleanup, VM rightsizing, non-prod start/stop schedules, Log Analytics ingestion filtering, Azure Cost Management budgets. |
| **BCDR & HA** | Tiered storage redundancy (**LRS**, **ZRS**, **GRS**), **VMSS** across Availability Zones, automated **Azure Backup**, target **RTO / RPO** alignment. |
| **Migration Lifecycle** | `Discovery` (inventory & dependencies) ➔ `Assessment` (sizing & architecture) ➔ `Readiness` (CAF Landing Zone & gates) ➔ `Cutover` (traffic switch & validation) ➔ `Hypercare` (Azure Monitor & triage). |
| **Delivery Governance** | Explicit **RACI** ownership, **SOP** runbooks, **KT** handover sessions, release gates, and blameless incident retrospectives. |

</details>

<img src="./assets/divider.svg" width="100%" alt="Divider" />

## 🏅 Experience, Certifications & Recognition

<!-- Custom Dark Glassmorphic Credentials & Experience HUD -->
<img src="./assets/credentials-hud.svg" alt="TCS Experience, Certifications, Awards and Education" width="100%" />

<img src="./assets/divider.svg" width="100%" alt="Divider" />

## 📈 Engineering Telemetry

<div align="center">

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=akp7in&theme=tokyonight" alt="Amit's GitHub Profile Summary & Contribution Graph" width="95%" />
</p>

<img src="https://github-readme-stats.vercel.app/api?username=akp7in&show_icons=true&hide_rank=true&theme=tokyonight&hide_border=true&bg_color=0A1120&title_color=00D2FF&text_color=94A3B8&icon_color=00D2FF&include_all_commits=true" alt="Amit's GitHub Stats" width="48%" />
<img src="https://github-readme-streak-stats.herokuapp.com/?user=akp7in&theme=tokyonight&hide_border=true&background=0A1120&ring=00D2FF&fire=F59E0B&currStreakLabel=00D2FF" alt="GitHub Streak" width="48%" />

</div>

<img src="./assets/divider.svg" width="100%" alt="Divider" />

## 🤝 Connect

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-amitpradhan--devsecops-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/amitpradhan-devsecops)
[![Email](https://img.shields.io/badge/Email-akp7.in%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:akp7.in@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-akp7in-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/akp7in)

<br/>

<img src="./assets/footer.svg" alt="Amit Pradhan Azure DevSecOps Footer" width="100%" />

</div>
