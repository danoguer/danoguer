# Daniel Nogueras

### Cloud & DevOps Engineer | Systems & Infrastructure

[danoguer.me](https://danoguer.me) · [LinkedIn](https://linkedin.com/in/daniel-nogueras) · [danoguer.dev@gmail.com](mailto:danoguer.dev@gmail.com)

**Open to Cloud, DevOps and SRE roles** · Madrid · Bilbao · Remote

Former professional League of Legends player and poker player with a decade of competitive experience in decision-making under uncertainty, risk assessment, and data-driven analysis. Now a systems-focused engineer combining low-level Linux/Unix fundamentals with cloud infrastructure, security, observability and automation, guided by Site Reliability Engineering principles.

---

### Tech Stack & Core Competencies

| Domain | Technologies & Skills |
| :--- | :--- |
| **Cloud** | AWS (VPC, EC2, S3, IAM, CloudFront, Lambda & Lambda@Edge, DynamoDB, SES, Secrets Manager, Route 53, ACM) |
| **IaC & Automation** | Terraform (encrypted S3 remote state), Ansible, GitHub Actions (OIDC, keyless) |
| **Containers & Observability** | Docker, Docker Compose, Prometheus, Grafana, docker-exporter |
| **Security** | TLS 1.2/1.3, least-privilege IAM, CloudFront OAC, CSP/HSTS headers, secret redaction, network isolation, 2FA & OAuth 2.0 |
| **Systems & Networking** | Linux internals, Bash, Go, C, C++, POSIX sockets, TCP/IP, NGINX |
| **Certifications** | AWS Certified Solutions Architect – Associate (SAA-C03) · [Verify on Credly](https://www.credly.com/badges/2edf2018-f4a1-4cdf-b56a-16af14dbb0e6/public_url) |

---

### Featured Projects

#### [Sentinel](https://github.com/danoguer/sentinel) — Security-First AI SRE Daemon & Context Engine
*Go, Linux, Gemini API, AWS Secrets Manager, Prometheus, Grafana, Docker*

Native Go CLI and containerized daemon that collects live Linux host and Docker container telemetry, redacts secrets in memory, and turns it into a bounded evidence payload for AI-assisted root-cause analysis.

- **Systems Architecture:** The CLI talks to the daemon over a local UNIX domain socket, so host collection stays isolated from the component that calls the LLM.
- **Security & Privacy:** Secrets, API keys and sensitive environment variables are masked in memory before anything leaves the host. The Gemini API key is resolved at runtime from AWS Secrets Manager through an IAM role, with an environment fallback.
- **Bounded Context & Resilience:** Collection is capped at 7 targeted host and container signals (~1.9 s) and a ~17 KB payload instead of raw log archives. A 256 MiB OOM kill was diagnosed end to end in ~3.7 s, with exponential backoff on API calls.
- **Observable AI Operations:** The daemon exposes latency, token spend, tool-call counts and redaction metrics to Prometheus and Grafana.

#### [Elemental Arena](https://github.com/danoguer/elemental-arena) — Multi-Service Platform & Real-Time Observability
*Docker Compose, Nginx, Prometheus, Grafana, docker-exporter, Node.js, Socket.IO, Laravel, MySQL 8.4, React*

Team project at 42 (four people) where I was Technical Lead for DevOps & Security. A real-time 60 FPS multiplayer game delivered as a production-style platform: 9 containers behind a single TLS entry point, started with one command (`make init`).

- **Service & Network Isolation:** MySQL runs on a private bridge network with zero published host ports, and the game server has no database access, so every state change goes through the authenticated Laravel API.
- **TLS Ingress:** One Nginx reverse proxy terminates TLS 1.2/1.3 and routes the SPA, game bundle, REST API, WebSockets and monitoring by path.
- **Observability & Recovery:** `docker-exporter` metrics scraped by Prometheus every 5 s feed provisioned Grafana dashboards with alert rules. Compose health checks enforce startup order, and backup/restore scripts keep a 7-day retention.
- **My ownership:** System architecture, the Compose stack, TLS ingress, observability, health checks, backup/DR and 2FA.

#### [CloudForge](https://github.com/danoguer/cloudforge) — Automated AWS Infrastructure Pipeline
*AWS, Terraform, Ansible, Docker, GitHub Actions, NGINX*

Production-style AWS environment with strict architectural layer separation and automated configuration management.

- **Infrastructure as Code:** Provisions modular VPC, public/private subnets, least-privilege IAM roles, security groups, and EC2 instances via Terraform with remote S3 state and DynamoDB locking.
- **Configuration Management:** Ansible playbooks automate host provisioning, package installations, and Docker daemon lifecycle.
- **Edge & Networking:** Web application stack containerized with Docker Compose, routed privately behind an automated NGINX reverse proxy with TLS termination.

#### [danoguer.me](https://github.com/danoguer/danoguer.dev) — Serverless Portfolio on AWS
*CloudFront, S3, Lambda@Edge, Lambda (Go ARM64), DynamoDB, SES, Route 53, ACM, Terraform, GitHub Actions*

Zero-maintenance, secure static web architecture hosted natively on AWS serverless services, with no idle compute.

- **Secure CI/CD Deployment:** Deployed via GitHub Actions authenticated through federated OpenID Connect (OIDC) roles, eliminating static, long-lived AWS credentials. Terraform state is encrypted in S3 with native lockfiles.
- **Edge Security & Performance:** Private S3 bucket accessible exclusively through CloudFront Origin Access Control (OAC); CSP, HSTS and anti-framing headers injected at the edge via Lambda@Edge.
- **Abuse-Protected Contact API:** Standalone Go ARM64 Lambda with per-IP rate limiting in DynamoDB (TTL) and email delivery through Amazon SES.

---

### Background

- **42 Madrid, Common Core:** Low-level work on POSIX sockets, memory management, signals, concurrency, and Unix internals, plus team projects such as Elemental Arena.
- **Competitive Esports & Poker:** 10 years competing professionally in high-stakes environments, shaping real-time decision-making, probability modeling, and mental resilience under pressure.
- **Spoken Languages:** Spanish (Native) · English (C1 Advanced, EF SET Certified).

---
