<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/cloud-reliability-static.png">
    <img src="assets/cloud-reliability.gif" alt="Illustrated engineering lifecycle: Design, Automate, Deploy, Observe, Recover. Conceptual animation, not a recording of a production deployment." width="100%">
  </picture>
</p>

<h1 align="center">Yugandhar Ethamukkala</h1>
<p align="center"><strong>Cloud & DevOps Engineer · Platform Engineering · Site Reliability</strong></p>
<p align="center">I build cloud platforms that are easier to deploy, safer to operate, and simpler to recover.</p>
<p align="center">
  <a href="https://www.linkedin.com/in/yugandhar-devops">LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://yugandhar-portfolio-psi.vercel.app/">Portfolio</a> &nbsp;·&nbsp;
  <a href="https://github.com/yugandhar99?tab=repositories">All repositories</a>
</p>

---

## The engineering story

A deployment is only the beginning. Production systems also need clear ownership, repeatable infrastructure, safe changes, measurable reliability, and a path to recovery when something fails.

I'm a **Cloud, DevOps, and Platform Engineer with 5+ years of experience**, working across cloud infrastructure, delivery automation, Kubernetes, and operational reliability in healthcare and enterprise environments. My hands-on focus is **AWS, Terraform, Kubernetes, CI/CD, GitOps, and observability**, with Azure and Google Cloud experience.

My portfolio explores the problems that interest me most: **self-service infrastructure, safe Kubernetes operations, resilient AI services, and evidence-driven engineering**.

> **Design for failure. Automate the repeatable. Measure what matters.**

## What I work on

| Engineering area | Focus and tools |
| --- | --- |
| **Cloud foundations** | AWS, Microsoft Azure, Google Cloud, VPC, IAM, EKS, AKS, GKE |
| **Platform delivery** | Terraform, Ansible, Docker, Kubernetes, Helm, Argo CD, GitOps |
| **CI/CD and security** | GitHub Actions, Jenkins, Azure DevOps, Trivy, RBAC, least-privilege access |
| **Reliability and observability** | Prometheus, Grafana, Amazon CloudWatch, Datadog, OpenTelemetry, incident response, SLIs and SLOs |
| **Automation and AI infrastructure** | Python, Bash, FastAPI, job queues, failure recovery, simulated GPU scheduling, inference reliability |

## Selected engineering projects

Each project has its own specialization. Click through for the architecture, reproduction steps, test evidence, and documented limits.

### 01 / PlatformForge — Self-Service Developer Platform

**The challenge:** Infrastructure requests become difficult to audit when approvals, ownership, and cluster changes are disconnected.

**What I built:** A service catalog and approval workflow, an operator-controlled Kubernetes lifecycle, scoped identities, and GitOps-style quota reconciliation. The implementation keeps cluster credentials separate from the public-facing API.

**Core engineering:** Terraform · Kubernetes · GitOps · FastAPI · RBAC · Approval Controls

[Explore PlatformForge](https://github.com/yugandhar99/platformforge-idp) · [Architecture](https://github.com/yugandhar99/platformforge-idp/blob/main/ARCHITECTURE.md) · [Verification evidence](https://github.com/yugandhar99/platformforge-idp/blob/main/README.md#verification-evidence)

### 02 / GPU-Aware LLM Orchestrator — Scheduling Under Pressure

**The challenge:** An inference service needs admission limits, capacity reservations, deadline handling, and a clear picture of overload.

**What I built:** Best-fit scheduling against **simulated GPU inventory**, bounded job queues, deterministic mock inference, timeout and retry handling, and Prometheus/Grafana monitoring. A dedicated Kind lab validates **real CPU-backed Kubernetes isolation**.

**Recorded evidence:** 35 Python tests, a real local six-panel Grafana dashboard, and documented Kubernetes isolation checks. GPU capacity and inference output are simulated.

**Core engineering:** FastAPI · Capacity Planning · Kubernetes Isolation · Queue Backpressure · Observability

[Explore the project](https://github.com/yugandhar99/GPU-Aware-Infrastructure-LLM-Inference-Orchestration) · [Project evidence and limitations](https://github.com/yugandhar99/GPU-Aware-Infrastructure-LLM-Inference-Orchestration/blob/main/README.md#verification)

### 03 / Intelligent Kubernetes Reliability — Safe Maintenance and Recovery

**The challenge:** A node drain can disrupt workloads when safety checks or worker ownership fail.

**What I built:** Maintenance dry runs, disruption-aware planning, an auditable job lifecycle, fenced recovery, incident correlation, and a guarded local Kind adapter.

**Core engineering:** Kubernetes · Pod Disruption Budgets · OpenTelemetry · Incident Correlation · Recovery

[Explore Kubernetes Reliability](https://github.com/yugandhar99/Intelligent-K8s-Reliability-Platform)

### 04 / GPU FleetPilot — Resource Efficiency and Fairness

**The challenge:** Shared inference capacity forces tradeoffs among latency, memory use, fairness, and cost.

**What I built:** A **CPU-based GPU fleet simulator** modeling VRAM placement, KV-cache reuse, continuous batching, model residency, recoverable leases, and illustrative FinOps. A local Kind lab exercises CPU Jobs with virtual accelerator slots.

**Core engineering:** VRAM Modeling · KV Cache · Continuous Batching · Tenant Fairness · GPU FinOps

[Explore GPU FleetPilot](https://github.com/yugandhar99/GPU-FleetPilot) · [Observability evidence](https://github.com/yugandhar99/GPU-FleetPilot/blob/main/docs/OBSERVABILITY.md)

### 05 / AI Gateway Reliability — Durable Work Through Failures

**The challenge:** Multi-provider requests need predictable behavior when providers time out, workers restart, or clients retry.

**What I built:** Tenant-aware admission, a persistent SQLite queue, priority aging, leases and heartbeats, circuit breakers, idempotency, failover, and recovery checks using **deterministic provider simulators**.

**Verified evidence:** The project's recorded release checks include 83 Python tests and 30 container smoke checks.

**Core engineering:** Durable Queues · SQLite · Circuit Breakers · Tenant Isolation · Failover

[Explore AI Gateway Reliability](https://github.com/yugandhar99/AI-Gateway-Reliability-Platform) · [Validation](https://github.com/yugandhar99/AI-Gateway-Reliability-Platform/blob/master/docs/validation.md)

### More projects

- **[AWS Intelligent Observability & AIOps](https://github.com/yugandhar99/AWS-AIOps-Intelligent-Observability-Anomaly-Detection-Framework)** — CloudWatch, Lambda-based anomaly scoring, Amazon Bedrock integration, and incident alerting.
- **[Customer 360 Analytics Lakehouse](https://github.com/yugandhar99/Customer-360-Real-Time-Streaming-Lakehouse-Predictive-Analytics-Platform)** — Event streaming, S3, Glue, Athena, churn prediction, and customer segmentation.

## Engineering evidence, not just diagrams

My projects include runnable local demos, architectures, CI results, failure scenarios, observability captures, and security limitations. I distinguish **simulated services** from real Kubernetes execution and measured local operations.

<a href="https://github.com/yugandhar99/GPU-Aware-Infrastructure-LLM-Inference-Orchestration/blob/main/docs/images/stage4-grafana.png">
  <img src="https://raw.githubusercontent.com/yugandhar99/GPU-Aware-Infrastructure-LLM-Inference-Orchestration/main/docs/images/stage4-grafana.png" alt="Real six-panel Grafana dashboard from the local GPU-aware LLM orchestration lab; GPU inventory and inference remain simulated." width="100%">
</a>

<sub>Original screenshot from the GPU-Aware LLM Orchestrator local observability lab. The metrics are from controlled demonstration traffic, not physical GPU model serving.</sub>

## Certifications and education

- **AWS Certified Solutions Architect – Associate** — Amazon Web Services
- **Associate Cloud Engineer** — Google Cloud
- **Master of Science, Management Information Systems**

## Let's connect

I'm interested in **Cloud Engineering, DevOps, Platform Engineering, Site Reliability, and AI Infrastructure**—especially work that makes complex systems more dependable and easier to operate.

[LinkedIn](https://www.linkedin.com/in/yugandhar-devops) · [Portfolio website](https://yugandhar-portfolio-psi.vercel.app/) · [GitHub projects](https://github.com/yugandhar99?tab=repositories)

---

<p align="center"><sub>Built to be reviewed: architecture, code, reproducible evidence, and honest limitations.</sub></p>
