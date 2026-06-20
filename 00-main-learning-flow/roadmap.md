# DevOps Learning Roadmap — Pavan
# Goal: DevOps / SRE / Cloud Engineer — Ireland
# Started: May 2026

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
THE BIG PICTURE — WHERE THIS JOURNEY GOES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  LOCAL DEV          CONTAINERISE        CLOUD INFRA
  ──────────         ────────────        ───────────
  React App    →     Docker          →   Terraform (AWS)
  Node.js API  →     Docker Compose  →   EKS (Kubernetes)
  PostgreSQL   →     Dockerfiles     →   RDS PostgreSQL
                                         CloudFront / S3

  CI/CD              OBSERVABILITY       SECURITY
  ─────              ─────────────       ────────
  GitHub Actions →   Prometheus      →   Trivy Scanning
  ArgoCD (GitOps)→   Grafana         →   SonarQube
  Helm Charts    →   Alerting        →   RBAC / Secrets

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PHASE 1 — LOCAL FULL-STACK DEVELOPMENT ✅
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

GOAL:
  Build and run TrackSphere.fit locally using Docker Compose.
  Understand how Frontend, Backend, and Database talk to each other.

WHAT YOU LEARNED:
  ✅ Full-stack architecture (Frontend / Backend / API / Database)
  ✅ Docker fundamentals (Image, Container, Dockerfile)
  ✅ Docker Compose (multi-container orchestration locally)
  ✅ PostgreSQL with Docker volumes (data persistence)
  ✅ Environment variables and port mapping
  ✅ Health checks and container startup order
  ✅ JWT authentication and password hashing (Bcrypt)
  ✅ Database migrations (Expand and Contract pattern)

TOOLS: React.js, Node.js, Express, PostgreSQL, Docker, Docker Compose

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PHASE 2 — PRODUCTION DOCKERFILES ✅
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

GOAL:
  Replace development containers with production-optimised Dockerfiles.
  Make containers secure, small, and production-ready.

WHAT YOU LEARNED:
  ✅ Multi-stage Docker builds (builder + runner stages)
  ✅ Running containers as non-root users (USER node, USER nginx)
  ✅ Nginx serving React static files with SPA routing (try_files)
  ✅ Image size reduction from ~1GB to ~30MB

TOOLS: Docker, Nginx

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PHASE 3 — TERRAFORM (AWS INFRASTRUCTURE AS CODE) ✅
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

GOAL:
  Provision all AWS cloud resources using code (not manual clicks).

WHAT YOU LEARNED:
  ✅ Terraform IaC (declarative, plan/apply/destroy, state management)
  ✅ AWS VPC (10.0.0.0/16 CIDR, 2 subnets, IGW, route tables)
  ✅ AWS IAM (EKS cluster role, node role, trust policies)
  ✅ AWS Security Groups (EKS SG + RDS SG, SG-to-SG references)
  ✅ AWS EKS (t3.small nodes, scaling 1-3, managed node groups)
  ✅ AWS RDS PostgreSQL 15.4 (private, db.t3.micro, 20GB)
  ✅ AWS S3 (private bucket, versioning, all public access blocked)
  ✅ AWS CloudFront CDN (OAC, SigV4, redirect-to-https)

TOOLS: Terraform, AWS (VPC, IAM, EKS, RDS, S3, CloudFront)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PHASE 4 — KUBERNETES + HELM ✅
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

GOAL:
  Deploy TrackSphere containers onto managed Kubernetes on AWS.

WHAT YOU LEARNED:
  ✅ Kubernetes orchestration (declarative, self-healing, scaling)
  ✅ Pods, Deployments, Services, Ingress
  ✅ Helm Charts (Chart.yaml, values.yaml, Go templating)
  ✅ Resource limits (CPU 100m-200m, Memory 128Mi-256Mi)
  ✅ Kubernetes Secrets (tracksphere-db-secret for DB_PASSWORD)
  ✅ Security Context (runAsNonRoot, runAsUser 1000)

TOOLS: Kubernetes (EKS), Helm, kubectl

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PHASE 5 — CI/CD PIPELINE ✅
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

GOAL:
  Automate the entire journey from code push to production deployment.

WHAT YOU LEARNED:
  ✅ GitHub Actions (triggers, jobs, steps, needs dependency chain)
  ✅ SonarQube static analysis (quality gate — first job in pipeline)
  ✅ Trivy container scanning (CRITICAL severity fails pipeline)
  ✅ AWS ECR push with git commit SHA tags
  ✅ ArgoCD GitOps (prune, selfHeal, automated sync from GitHub)

TOOLS: GitHub Actions, SonarQube, Trivy, ArgoCD, AWS ECR

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PHASE 6 — MONITORING & OBSERVABILITY ✅
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

GOAL:
  Know what is happening inside your cluster at all times.

WHAT YOU LEARNED:
  ✅ Prometheus (pull-based scraping, prom-client, /metrics endpoint)
  ✅ Custom histogram (http_request_duration_seconds with labels)
  ✅ Grafana dashboards (PromQL, p95 latency, request rate, error rate)
  ✅ Alert rules (high latency, high error rate → Slack notifications)

TOOLS: Prometheus, Grafana, prom-client

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PRODUCTION ARCHITECTURE — COMPLETE ✅
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Full production pipeline:
  GitHub → SonarQube → Trivy → ECR → ArgoCD → EKS → CloudFront → User
  Monitoring: Prometheus → Grafana → Slack Alerts

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SKILLS FOR YOUR CV (TrackSphere.fit)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  - Provisioned AWS EKS cluster using Terraform with multi-AZ VPC
  - Implemented multi-stage Docker builds with non-root security hardening
  - Configured Helm charts with templated deployments and resource limits
  - Built GitOps CD pipeline using ArgoCD with selfHeal and prune
  - Integrated SonarQube quality gate and Trivy CRITICAL scanning
  - Instrumented Node.js with Prometheus and built Grafana dashboards
  - Automated CI/CD with GitHub Actions (SonarQube → Trivy → ECR → ArgoCD)
