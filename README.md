<!-- Header -->
<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=3DFFB0&height=120&section=header&text=&fontSize=0" width="100%"/>
</div>

<div align="center">
  <h1>Vivian Chiamaka Okose</h1>
  <h3>DevOps &amp; Cloud Infrastructure Engineer &nbsp;|&nbsp; AWS &nbsp;•&nbsp; Kubernetes &nbsp;•&nbsp; Terraform &nbsp;•&nbsp; CI/CD</h3>
  <p>
    <a href="https://www.linkedin.com/in/okosechiamaka/">
      <img src="https://img.shields.io/badge/LinkedIn-okosechiamaka-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>
    </a>
    &nbsp;
    <a href="https://dev.to/vivian_okose">
      <img src="https://img.shields.io/badge/dev.to-vivian__okose-0A0A0A?style=for-the-badge&logo=devdotto&logoColor=white"/>
    </a>
    &nbsp;
    <a href="https://hashnode.com/@vivianokose">
      <img src="https://img.shields.io/badge/Hashnode-vivianokose-2962FF?style=for-the-badge&logo=hashnode&logoColor=white"/>
    </a>
    &nbsp;
    <a href="https://medium.com/@vivianokose">
      <img src="https://img.shields.io/badge/Medium-vivianokose-12100E?style=for-the-badge&logo=medium&logoColor=white"/>
    </a>
  </p>
</div>

---

I build reproducible, production-grade cloud infrastructure on AWS, and I treat every deployment like a controlled experiment. My background is in Biochemistry and Biotechnology, not Computer Science. Nearly a decade of scientific research trained me to document every variable, question every assumption, and never trust a result I cannot reproduce. Modern infrastructure engineering rewards those exact habits.

Every project below is built end to end and documented publicly.

---

## Featured Project: Agentic AWS Deployment Pipeline

A production-grade agentic DevOps pipeline built from scratch using Claude Code, Terraform, Model Context Protocol (MCP), and a hook-based safety system.

> **Architecture Flow:** `Environment` -> `CLAUDE.md` -> `Skills` -> `Live Deploy` -> `SubAgents` -> `MCP` -> `Safety Hooks`

| Component | What It Does |
|---|---|
| `CLAUDE.md` | Persistent project memory: agent knows architecture, conventions, and constraints |
| `/scaffold-terraform` | Generates complete Terraform configuration from a template spec |
| `/tf-plan` | Validates, plans, scans for destructions, and returns a plain-English summary |
| `/tf-apply` | Applies saved plan and provisions real AWS resources |
| `/deploy` | Syncs build artifacts to S3, triggers CloudFront invalidation, and reports the live URL |
| `security-auditor` | Read-only SubAgent: audits Terraform configurations for misconfigurations |
| `tf-writer` | Read-write SubAgent: generates Terraform using live MCP provider schemas |
| `cost-optimizer` | Read-only SubAgent: reviews infrastructure for cost inefficiencies |
| SAY hook | Blocks destructive prompts before Claude processes them |
| DO hook | Blocks dangerous tool calls before they execute |
| LOG hook | Writes a timestamped audit entry to `deploy.log` on every `terraform apply` |

**Core principle:** Minimal permissions are architecture, not policy. An AI agent that cannot exceed its scope is safer than one that relies on an engineer remembering the right constraints.

**Stack:** Claude Code • Terraform • AWS S3 • CloudFront • MCP • Bash • WSL2  
-> [View Repository](https://github.com/vivianokose/Ultimate-Agentic-DevOps-with-Claude-Code)

---

## Other Projects

### Google Online Boutique on AWS EKS

Deployed an 11-service e-commerce application to AWS EKS from scratch. Terraform provisions the VPC, EKS cluster, and managed node groups. GitHub Actions builds all 11 Docker images in parallel and pushes them to ECR. ArgoCD handles declarative GitOps sync, while Prometheus and Grafana handle cluster observability. Debugged pod scheduling failures, CI race conditions, and EKS IAM authentication issues end to end.

**Stack:** AWS EKS • Terraform • GitHub Actions • ArgoCD • Helm • Prometheus • Grafana • Docker  
-> [View Repository](https://github.com/vivianokose/online-boutique)

---

### PetClinic Microservices on Kubernetes (Team Lead)

Led a team of 11 engineers to deploy a 12-service Spring Boot microservices application to a managed Kubernetes cluster, cutting pull-request-to-production deployment time to under 8 minutes. Configured Kubernetes Network Policies, Sealed Secrets, automated rollback workflows, and full Prometheus/Grafana monitoring with live alerting.

**Stack:** AWS EKS • Kubernetes • Terraform • GitHub Actions • Helm • Prometheus • Grafana • Docker  
-> [View Repository](https://github.com/Petcare-Clinic/petcareClinic-cloudops)

---

### Three-Tier High-Availability AWS Web Platform (CloudAdvisory)

Architected and deployed a fault-tolerant, three-tier application on AWS across two Availability Zones. Configured public and private subnet isolation, a containerized Next.js frontend behind a public ALB, a Node.js backend on private EC2 instances, and Amazon RDS with automated read-replica failover. Replaced bastion hosts entirely with AWS SSM Session Manager, leaving zero open inbound SSH ports.

**Stack:** AWS EC2 • ALB • RDS • VPC • IAM • SSM • Terraform • Docker  
-> [View Repository](https://github.com/vivianokose/book-review-app)

---

### `tagaudit`: AWS EC2 Cost & Governance CLI

Built a Python CLI governance tool (`boto3`, `typer`) that audits live AWS EC2 instances across regions for mandatory ownership tags and exits with code `1` to fail non-compliant CI/CD pipelines. Engineered with strict static typing and mocked AWS unit tests executing automatically on every push via GitHub Actions.

**Stack:** Python • boto3 • Typer • AWS EC2 • GitHub Actions • Pytest

---

### Ansible and Jenkins Infrastructure Automation

Built a Jenkins and Ansible control server to automate configuration management across web, NFS, database, and load balancer servers on AWS. Resolved OS differences between RHEL and Ubuntu nodes using structured inventory grouping and OS-aware Ansible playbooks.

**Stack:** Jenkins • Ansible • AWS • GitHub Actions • Bash • Linux  
-> [View Repository](https://github.com/vivianokose/ansible-config-mgt)

---

## Tech Stack & Training

### Agentic AI and Automation

![Claude Code](https://img.shields.io/badge/Claude%20Code-AI%20Agent-3DFFB0?style=flat-square)
![MCP](https://img.shields.io/badge/MCP-Model%20Context%20Protocol-4F9EFF?style=flat-square)
![Agentic AI](https://img.shields.io/badge/Agentic%20AI-Pipelines-FF6B6B?style=flat-square)

### Cloud and Infrastructure

<p>
  <img src="https://skillicons.dev/icons?i=aws,terraform,kubernetes,docker" />
</p>

### CI/CD and GitOps

<p>
  <img src="https://skillicons.dev/icons?i=githubactions,jenkins,git,github" />
</p>

### Monitoring

<p>
  <img src="https://skillicons.dev/icons?i=prometheus,grafana" />
</p>

### Scripting and OS

<p>
  <img src="https://skillicons.dev/icons?i=bash,python,linux" />
</p>

### Training & Foundations

- **The Linux Foundation:** Kubernetes and Cloud Native Essentials (`LFS250`), Introduction to Kubernetes (`LFS158`), Introduction to Linux (`LFS101`)
- **ALX Africa / Holberton School:** Software & Systems Engineering

---

## GitHub Stats

<div align="center">
  <img src="./profile/stats.svg" height="160"/>
  &nbsp;
  <img src="./profile/langs.svg" height="160"/>
</div>

<div align="center">
  <img src="https://streak-stats.demolab.com/?user=vivianokose&theme=tokyonight&hide_border=true" height="160"/>
</div>

---

## Technical Writing

I document everything publicly: real problems, root-cause debugging, and reproducible fixes.

- **LinkedIn:** [linkedin.com/in/okosechiamaka](https://www.linkedin.com/in/okosechiamaka/)
- **Dev.to:** [dev.to/vivian_okose](https://dev.to/vivian_okose)
- **Hashnode:** [hashnode.com/@vivianokose](https://hashnode.com/@vivianokose)
- **Medium:** [medium.com/@vivianokose](https://medium.com/@vivianokose)

---

## Connect

<div align="center">
  <a href="https://www.linkedin.com/in/okosechiamaka/">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/>
  </a>
  &nbsp;
  <a href="mailto:okosevivian@gmail.com">
    <img src="https://img.shields.io/badge/Email-okosevivian%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/>
  </a>
</div>

---

<div align="center">
  <p>
    <em>"Safety is architecture, not discipline."</em><br/>
    <small>Open to DevOps Engineering, Cloud Infrastructure, SRE, and Platform Engineering roles (Global Remote or Relocation to UK, EU, US, and Canada).</small>
  </p>
</div>

<!-- Footer -->
<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=3DFFB0&height=80&section=footer" width="100%"/>
</div>
