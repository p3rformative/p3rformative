## Jorge González

Platform and DevOps engineer. Guadalajara, Mexico · `UTC−6`

Eleven years in infrastructure, security and networks. The last three building platform: applications, environments, and the migrations that move them.

I spent a decade learning how infrastructure fails quietly — a route nobody associated, a claim that doesn't match, a policy that works in one job and silently denies the next. Now I build the things that make it say so out loud.

---

### Track record

**Security**

- **~90 automated controls** across AWS and Azure — identity and access, cryptography, data, compute, network. They run on a schedule, not on a vibe.
- **Security in CI/CD.** Dependency, secret and static analysis gates assembled from open-source parts and shipped as pipeline templates, so they run on every build without anyone remembering to add them.
- **Centralized logging and SIEM.** Perimeter, platform and application telemetry in one place, with the alerting to match.
- **DRP and BCP.** Backup, replication and documented recovery paths for the platform — exercised, not filed.
- **Code signing** moved off a manual legacy process onto Cloud KMS, across **~46 repositories**.
- **Vaultwarden** deployed and operated as the organization's credential store.

**Platform and delivery**

- **Built the DevSecOps practice from nothing.** There was no such practice before; it now runs on every build in the organization.
- **Infrastructure as code** consolidated into a monorepo with enforced standards and real module boundaries.
- **Templated CI/CD** across GitHub Actions and Azure DevOps.
- **~50 .NET applications** in flight to a new platform and delivery pipeline, database moves included. Next phase: Azure to AWS.
- **ChatOps in Microsoft Teams.** An internal assistant built on OpenAI and Azure AI Foundry, so the team queries environments and runs routine operations from the channel it already lives in.

**Infrastructure and networks**

- A datacenter network migrated from **1 to 10 Gbps**.
- **20 interconnected firewalls** operated across on-premise and cloud.
- VPN access backed by RADIUS and NPS.

**In progress**

- A **multi-cloud telemetry path from AWS, Azure and GCP into the corporate SIEM** — one normalized stream across three providers instead of three consoles.

---

### What people call me for

> **"The pipeline says access denied and the error tells us nothing."**
> OIDC federation between GitHub and AWS. Trust policies, and conditions that match in one job and fail silently in the next.

> **"It works from my laptop but not from the app."**
> Private endpoints, DNS zones, routing, security groups, data-plane RBAC — hop by hop, until something actually explains itself.

> **"These fifty apps need to be somewhere else by next quarter."**
> Datacenter, cloud-to-cloud and legacy-to-managed migrations, including the unglamorous half: rewiring delivery so the team keeps shipping mid-move.

---

### Projects

**[oidcwhy](https://github.com/p3rformative/oidcwhy)** · Go · *v0.1.1*
Why a GitHub Actions job cannot assume an AWS IAM role over OIDC. Predicts the claims each job will present, evaluates them against the trust policy, and names the condition that rejected them. Text, JSON and SARIF.

**[reachwhy](https://github.com/p3rformative/reachwhy)** · Python
Why an Azure app cannot reach its PaaS dependency. DNS, private endpoint, network and data-plane RBAC — hop by hop, read-only.

**[openfamiliar](https://github.com/p3rformative/openfamiliar)** · Rust · Tauri
A pixel-art desktop companion for the Codex CLI. No account, no telemetry, no saved history.

Both diagnostic tools follow one rule: **anything the documentation does not back is reported as `UNKNOWN`, never as a pass.** A tool that guesses is worse than no tool.

---

### Stack

| | |
|---|---|
| **Clouds** | Azure · AWS · GCP |
| **IaC** | Terraform · Terragrunt · monorepo at scale |
| **Delivery** | GitHub Actions · Azure DevOps · templated pipelines · DevSecOps gates |
| **Security** | IAM & RBAC · Cloud KMS · code signing · SIEM · firewalls · RADIUS/NPS · DRP/BCP |
| **Runtime** | Docker · containers · Kubernetes · Linux · Windows Server |
| **Code** | Go · Rust · Python · PowerShell · Bash · .NET |

---

### Certifications

**Active**
Microsoft Certified: DevOps Engineer Expert `2027` · Azure Solutions Architect Expert `2027` · Azure Security Engineer Associate `2027` · HashiCorp Certified: Terraform Associate 003 `2027` · MCSE: Core Infrastructure · MCSA: Windows Server 2016

**Earned, now expired**
Microsoft Certified: Azure Administrator Associate · Microsoft 365 Certified: Security Administrator Associate · Microsoft 365 Identity and Services

**In progress**
AWS

---

[LinkedIn](https://www.linkedin.com/in/jorgegozz/)

<sub>常に簡素で、動じることなく。</sub>
