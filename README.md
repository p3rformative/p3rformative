<div align="center">

```text
       ██████╗   ██████╗  ███████╗ ███████╗
      ██╔════╝  ██╔═══██╗ ╚══███╔╝ ╚══███╔╝
      ██║  ███╗ ██║   ██║   ███╔╝    ███╔╝
      ██║   ██║ ██║   ██║  ███╔╝    ███╔╝
      ╚██████╔╝ ╚██████╔╝ ███████╗ ███████╗
       ╚═════╝   ╚═════╝  ╚══════╝ ╚══════╝

   ─── E L E V E N   Y E A R S   T E A C H I N G ───
   ───  I N F R A S T R U C T U R E   T O   ─────────
   ───      E X P L A I N   I T S E L F     ─────────
```

**Jorge González** · Platform & DevOps Engineer · Guadalajara, MX `UTC−6`

![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-FF9900?style=flat-square&logo=amazonwebservices&logoColor=white)
![GCP](https://img.shields.io/badge/GCP-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

</div>

---

```text
┌─ whoami ──────────────────────────────────────────────────────────────┐
│                                                                       │
│   11 years   infrastructure · security · networks                     │
│    3 years   platform — applications, environments, migrations        │
│                                                                       │
│   I spent a decade learning how infrastructure fails quietly.         │
│   Now I build the things that make it say so out loud.                │
│                                                                       │
│   verdict   ALLOW                                                     │
│                                                                       │
└───────────────────────────────────────────────────────────────────────┘
```

### Track record

|  |  |
|---:|:---|
| **~90** | security controls automated across AWS and Azure — identity, cryptography, data, compute, network |
| **~46** | repositories migrated from manual code signing to Cloud KMS |
| **~50** | .NET applications in flight to a new platform and delivery pipeline |
| **20** | interconnected firewalls operated across on-premise and cloud |
| **1 → 10 Gbps** | datacenter network migration |
| **0** | DevSecOps practice before I built one. It runs on every build now. |

### Problems I get called for

> **"The pipeline says access denied and the error tells us nothing."**
> OIDC federation between GitHub and AWS. IAM trust policies. Conditions that match in one job and fail silently in the next.

> **"It works from my laptop but not from the app."**
> Private endpoints, DNS zones, routing, security groups, data-plane RBAC — hop by hop, until something actually explains itself.

> **"We don't know whether this cloud account is secure."**
> Security auditing that runs on a schedule instead of on a vibe. Across two clouds, in one report.

> **"Every build is a snowflake."**
> Templated CI/CD, DevSecOps gates assembled from open-source parts, signing keys that live in a KMS instead of on someone's laptop.

> **"This Terraform is unmaintainable."**
> IaC monorepos with real module boundaries, enforced standards, and the discipline to keep them boring.

> **"These 50 apps need to be somewhere else by next quarter."**
> Datacenter, cloud-to-cloud and legacy-to-managed migrations — including the unglamorous half, where you rewire delivery so the team keeps shipping mid-move.

### Building

```text
oidcwhy      Which OIDC claim your AWS trust policy rejected, and why.        Go
             Predicts each Actions job's claims, evaluates them against
             the policy, explains the mismatch. Text · JSON · SARIF.

reachwhy     Which hop breaks between an Azure app and its private            Python
             endpoint. DNS, network, RBAC. Read-only, evidence first.

openfamiliar Pixel-art desktop companion for the Codex CLI.                   Rust
             No account, no telemetry, no saved history.                      Tauri
```

Both diagnostic tools follow one rule: **anything the documentation does not back is reported as `UNKNOWN`, never as a pass.** A tool that guesses is worse than no tool.

### Stack

```text
clouds       Azure · AWS · GCP
iac          Terraform · Terragrunt · monorepo at scale
delivery     GitHub Actions · Azure DevOps · templated pipelines · DevSecOps gates
security     IAM & RBAC · Cloud KMS · code signing · SIEM · firewalls · RADIUS/NPS
runtime      Docker · containers · Kubernetes (growing) · Linux · Windows Server
code         Go · Rust · Python · PowerShell · Bash · .NET
```

### Certifications

![Microsoft](https://img.shields.io/badge/DevOps_Engineer_Expert-0078D4?style=flat-square&logo=microsoft&logoColor=white)
![Microsoft](https://img.shields.io/badge/Azure_Solutions_Architect_Expert-0078D4?style=flat-square&logo=microsoft&logoColor=white)
![Microsoft](https://img.shields.io/badge/Azure_Security_Engineer-0078D4?style=flat-square&logo=microsoft&logoColor=white)
![HashiCorp](https://img.shields.io/badge/Terraform_Associate-7B42BC?style=flat-square&logo=terraform&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-in_progress-FF9900?style=flat-square&logo=amazonwebservices&logoColor=white)

---

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jorgegozz/)

<sub>常に簡素で、動じることなく。</sub>

</div>
