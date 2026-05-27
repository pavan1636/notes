# 🗺️ DevOps Learning Roadmap — Pavan
# Goal: DevOps / SRE / Cloud Engineer — Ireland
# Started: May 2026

================================================================================
# THE BIG PICTURE — WHERE THIS JOURNEY GOES
================================================================================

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

================================================================================
# PHASE 1 — LOCAL FULL-STACK DEVELOPMENT
================================================================================

STATUS: ✅ COMPLETED

GOAL:
  Build and run TrackSphere.fit locally using Docker Compose.
  Understand how Frontend, Backend, and Database talk to each other.

WHAT YOU LEARN:
  ✅ Full-stack architecture (Frontend / Backend / API / Database)
  ✅ Docker fundamentals (Image, Container, Dockerfile)
  ✅ Docker Compose (multi-container orchestration locally)
  ✅ PostgreSQL with Docker volumes (data persistence)
  ✅ Environment variables and port mapping
  ✅ Health checks and container startup order
  ✅ Running and validating the local stack

TOOLS IN THIS PHASE:
  React.js, Node.js, Express, PostgreSQL, Docker, Docker Compose

OUTCOME:
  Full stack runs locally on your laptop with one command:
  docker-compose up

================================================================================
# PHASE 2 — PRODUCTION DOCKERFILES
================================================================================

STATUS: ✅ COMPLETED

GOAL:
  Replace development containers with production-optimised Dockerfiles.
  Make containers secure, small, and production-ready.

WHAT YOU LEARN:
  ✅ Multi-stage Docker builds (build stage + run stage)
  ✅ Running containers as non-root users (security hardening)
  ✅ Nginx serving React static files in production
  ✅ Minimising image size with Alpine Linux
  ✅ Docker image scanning with Trivy

TOOLS: Docker, Nginx, Trivy

================================================================================
# PHASE 3 — TERRAFORM (AWS INFRASTRUCTURE AS CODE)  ← YOU ARE HERE
================================================================================

STATUS: 🏁 IN PROGRESS

GOAL:
  Provision all AWS cloud resources using code (not manual clicks).

WHAT YOU LEARN:
  - What Terraform is and why we use it
  - AWS VPC, Subnets, Internet Gateway
  - AWS EKS Cluster (Kubernetes)
  - AWS RDS PostgreSQL
  - AWS ECR (Container Registry)
  - Terraform state files and S3 backend
  - Terraform plan, apply, destroy

TOOLS: Terraform, AWS

================================================================================
# PHASE 4 — KUBERNETES + HELM
================================================================================

STATUS: NOT STARTED

GOAL:
  Deploy TrackSphere containers onto a managed Kubernetes cluster on AWS.

WHAT YOU LEARN:
  - What Kubernetes is and why we use it
  - Pods, Deployments, Services, Ingress
  - Helm Charts (packaging K8s configurations)
  - Resource limits (FinOps)
  - Secrets management
  - Horizontal scaling

TOOLS: Kubernetes (EKS), Helm

================================================================================
# PHASE 5 — CI/CD PIPELINE (GitHub Actions + ArgoCD)
================================================================================

STATUS: NOT STARTED

GOAL:
  Automate the entire journey from code push to production deployment.

WHAT YOU LEARN:
  - GitHub Actions CI pipeline
  - Docker image build and push to AWS ECR
  - Trivy container security scanning in pipeline
  - ArgoCD GitOps deployment to Kubernetes
  - SonarQube code quality scanning

TOOLS: GitHub Actions, ArgoCD, Trivy, SonarQube

================================================================================
# PHASE 6 — MONITORING (Prometheus + Grafana)
================================================================================

STATUS: NOT STARTED

GOAL:
  Know what is happening inside your cluster at all times.

WHAT YOU LEARN:
  - What Prometheus is (metrics collection)
  - What Grafana is (dashboarding and alerting)
  - Instrumenting Node.js with prom-client
  - Creating custom dashboards
  - Setting up alerts for CPU, memory, errors

TOOLS: Prometheus, Grafana, prom-client

================================================================================
# PHASE 7 — PRODUCTION ARCHITECTURE COMPLETE
================================================================================

STATUS: NOT STARTED

  Full production architecture:
  GitHub → GitHub Actions → ECR → ArgoCD → EKS → CloudFront → User

================================================================================
# SKILLS COVERED BY PROJECT 1 (TrackSphere.fit) FOR YOUR CV
================================================================================

  - Provisioned AWS EKS cluster using Terraform with multi-AZ VPC
  - Implemented GitOps CD pipeline using ArgoCD and Helm charts
  - Configured Prometheus scraping and built custom Grafana dashboards
  - Automated container security scanning using Trivy in GitHub Actions
