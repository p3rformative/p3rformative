<h3 align="center">Which part broke, and why.</h3>

```text
$ gozz --explain

  role       Platform / DevOps engineer · 11 years in infrastructure
  location   Guadalajara, MX (UTC−6)
  clouds     Azure · AWS · GCP
  focus      the gap between "it failed" and "here is the evidence"
  verdict    ALLOW
```

### Problems I get called for

**"The pipeline says access denied and the error tells us nothing."**
OIDC federation between GitHub and AWS, IAM trust policies, conditions that match in one job and silently fail in the next.

**"It works from my laptop but not from the app."**
Private endpoints, DNS zones, routing, network security groups, data-plane RBAC — hop by hop until something actually explains itself.

**"We don't know whether this cloud account is secure."**
~90 automated security controls across AWS and Azure: identity, cryptography, data, compute, networking. Audited on a schedule, not on a vibe.

**"Every build is a snowflake."**
Templated CI/CD, DevSecOps gates assembled from open-source parts, signing keys that live in a KMS instead of on someone's laptop.

**"This Terraform is unmaintainable."**
IaC monorepos with real module boundaries, security standards and review gates. Terraform, Terragrunt, and the discipline to keep them boring.

**"These 50 apps need to be somewhere else by next quarter."**
Datacenter, cloud-to-cloud and legacy-to-managed migrations — including the unglamorous half, where you rewire the delivery pipeline so the team keeps shipping during the move.

### Building

**[oidcwhy](https://github.com/p3rformative/oidcwhy)** · `Go`
Which OIDC claim your AWS trust policy rejected, and why. Predicts each GitHub Actions job's claims and evaluates them against the policy. Text, JSON or SARIF.

**[reachwhy](https://github.com/p3rformative/reachwhy)** · `Python`
Which hop breaks between an Azure app and its private endpoint: DNS, network, RBAC. Read-only.

**[openfamiliar](https://github.com/p3rformative/openfamiliar)** · `Rust` `Tauri`
Local-first pixel-art desktop companion for the Codex CLI. No account, no telemetry, no saved history.

Both diagnostic tools follow one rule: anything the documentation does not back is reported as `UNKNOWN`, never as a pass. A tool that guesses is worse than no tool.

### Stack

`Azure` `AWS` `GCP` `Kubernetes` `Terraform` `Terragrunt` `GitHub Actions` `Azure DevOps` `KMS`
`Go` `Rust` `Python` `TypeScript` `PowerShell` `Bash` `.NET`

### Certifications

Microsoft Certified: **DevOps Engineer Expert** · **Azure Solutions Architect Expert** ·
**Azure Security Engineer Associate** · **Azure Administrator Associate**
HashiCorp Certified: **Terraform Associate (003)** · AWS — in progress

---

[LinkedIn](https://www.linkedin.com/in/jorgegozz/)

<sub>常に簡素で、動じることなく。</sub>
