# Architecture Flow — TrackSphere.fit
# This file tracks how the architecture GROWS at every phase.
# Each step shows: what changed, why we added it, and how data flows.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
STEP 1 — BARE APPLICATION (No Docker, No Cloud)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

STATUS: ✅ COMPLETED

WHY THIS STEP:
  We first understand what the application DOES before thinking about
  how to deploy it. We need to know the three layers and how they talk.

WHAT WE ADDED:
  - React Frontend
  - Node.js + Express Backend
  - PostgreSQL Database

ARCHITECTURE:
  User Browser (Chrome)
       │
       │  Opens http://localhost:5173
       ▼
  React Frontend
  (Running in the browser itself)
       │
       │  Sends API requests: POST /api/metrics
       │  URL: http://localhost:5000/api/...
       ▼
  Node.js + Express API Server
  (Running natively on your laptop: node src/app.js)
       │
       │  Runs SQL queries: INSERT INTO health_metrics ...
       ▼
  PostgreSQL Database
  (Running natively on your laptop: port 5432)
       │
       │  Saves data permanently to disk
       ▼
  Hard Disk (Data files on your laptop)

DATA FLOW (When user saves metrics):
  1. User fills form and clicks "Save"
  2. React collects { date, steps, water, calories, sleep, focus }
  3. React sends POST request to http://localhost:5000/api/metrics
  4. Express validates the data
  5. Express runs: INSERT INTO health_metrics VALUES(...)
  6. PostgreSQL saves row to disk
  7. PostgreSQL returns: success
  8. Express returns: 200 OK { message: "Saved" }
  9. React shows: ✅ "Saved!" and refreshes charts

PROBLEMS WITH THIS APPROACH:
  - "Works on my machine" — code breaks on other computers
  - Different Node.js versions cause errors
  - Different PostgreSQL versions cause errors
  - New team members spend days setting up environment
  - No environment isolation

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
STEP 2 — DOCKER ADDED (Containers, Not Bare Metal)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

STATUS: ✅ COMPLETED

WHY WE ADDED IT:
  Docker packages the app and its dependencies into a portable box.
  That box runs identically on every computer.

WHAT WE ADDED:
  - Docker image for Node.js backend
  - Docker image for React frontend
  - Docker image for PostgreSQL (official image)

ARCHITECTURE:
  User Browser (Chrome)
       │
       ▼
  ┌────────────────────────────────────┐
  │         YOUR LAPTOP               │
  │                                   │
  │  ┌─────────┐  ┌─────────┐  ┌────┐ │
  │  │frontend │  │backend  │  │ db │ │
  │  │container│  │container│  │cont│ │
  │  │ :5173   │  │ :5000   │  │:5432│ │
  │  └─────────┘  └─────────┘  └────┘ │
  └────────────────────────────────────┘

WHAT DOCKER GIVES US:
  ✅ Consistent environment on every machine
  ✅ Easy to share with team: docker run ...
  ✅ Isolated dependencies (no version conflicts)
  ✅ Foundation for cloud deployment

PROBLEMS WITH THIS APPROACH:
  - Must run 3 separate docker run commands manually
  - Must manually link containers on same network
  - Must remember all settings (ports, env vars, volumes)
  - No guaranteed startup order (db must start before backend)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
STEP 3 — DOCKER COMPOSE ADDED (Local Orchestration)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

STATUS: ✅ COMPLETED

WHY WE ADDED IT:
  One file describes all 3 containers.
  One command starts everything in correct order.
  Containers can find each other by service name.

WHAT WE ADDED:
  - docker-compose.yml defining all 3 services
  - Private Docker network (tracksphere-net)
  - Named volume (pg_data) for database persistence
  - Bind mounts for hot-reloading code
  - Health check on the database
  - depends_on with condition: service_healthy

ARCHITECTURE:
  User Browser (Chrome)
       │
       │ visits localhost:5173
       ▼
  ╔══════════════════════════════════════════════════════╗
  ║         DOCKER COMPOSE (tracksphere-net)             ║
  ║                                                      ║
  ║  ┌──────────────────────────────────────────────┐   ║
  ║  │ FRONTEND CONTAINER          port: 5173       │   ║
  ║  │ image: node:20-alpine                        │   ║
  ║  │ Volume: ./frontend:/app (hot reload)         │   ║
  ║  └──────────────────────────────────────────────┘   ║
  ║                     │                               ║
  ║  browser calls localhost:5000/api/... (exits Docker) ║
  ║                     │                               ║
  ║  ┌──────────────────────────────────────────────┐   ║
  ║  │ BACKEND CONTAINER           port: 5000       │   ║
  ║  │ image: node:20-alpine                        │   ║
  ║  │ Volume: ./backend:/app (hot reload)          │   ║
  ║  │ DB_HOST=db (Docker DNS resolves this)        │   ║
  ║  └──────────────────────────────────────────────┘   ║
  ║                     │                               ║
  ║  hostname "db" resolved inside Docker network       ║
  ║                     │                               ║
  ║  ┌──────────────────────────────────────────────┐   ║
  ║  │ DATABASE CONTAINER          hostname: db     │   ║
  ║  │ image: postgres:15-alpine                    │   ║
  ║  │ Volume: pg_data:/var/lib/postgresql/data     │   ║
  ║  │ Healthcheck: pg_isready every 5s             │   ║
  ║  └──────────────────────────────────────────────┘   ║
  ║                     │                               ║
  ║               pg_data VOLUME                        ║
  ║         (permanent storage on hard drive)           ║
  ╚══════════════════════════════════════════════════════╝

  STARTUP ORDER:
    1st → DATABASE starts and healthcheck begins
    2nd → HEALTHCHECK PASSES (PostgreSQL ready)
    3rd → BACKEND starts (connects to "db" successfully)
    4th → FRONTEND starts (ready for browser)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
STEP 4 — PRODUCTION DOCKERFILES (Multi-Stage & Hardened)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

STATUS: ✅ COMPLETED

WHY WE ADDED IT:
  Dev setup used official images directly with bind mounts.
  For production we need:
  - Multi-stage builds (smaller images, no dev tools in final)
  - Non-root users (security hardening)
  - Nginx serving React static files (faster than Node.js)

WHAT WE ADDED:
  - backend/Dockerfile (multi-stage, node:18-alpine, USER node)
  - frontend/Dockerfile (multi-stage, nginx:alpine, USER nginx)
  - frontend/nginx.conf (SPA routing with try_files)
  - Updated docker-compose.yml (builds from Dockerfiles, no bind mounts)

ARCHITECTURE:
  Same as Step 3, but containers now run hardened production images:
  - Frontend: nginx:alpine (30MB) instead of node:20-alpine (1GB)
  - Backend: node:18-alpine with only production deps
  - Both run as non-root users

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
STEP 5 — TERRAFORM + AWS (Cloud Infrastructure)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

STATUS: ✅ COMPLETED

WHY WE ADDED IT:
  Docker Compose only runs on ONE laptop. For production we need
  cloud infrastructure: networking, compute, database, storage, CDN.
  Terraform codifies all of this as version-controlled .tf files.

WHAT WE ADDED:
  - VPC (10.0.0.0/16) with 2 subnets across 2 availability zones
  - IAM roles for EKS cluster and worker nodes
  - Security Groups (EKS nodes SG + RDS SG)
  - EKS cluster (tracksphere-eks, t3.small nodes)
  - RDS PostgreSQL 15.4 (db.t3.micro, private)
  - S3 bucket for frontend assets (all public access blocked)
  - CloudFront CDN with OAC (serves S3 content globally)

ARCHITECTURE:
  terraform apply
       │
       ▼
  ┌──────────────────────────────────────────────────────┐
  │                    AWS CLOUD (eu-west-1)              │
  │                                                      │
  │  VPC (10.0.0.0/16)                                   │
  │  ├── Subnet 10.0.1.0/24 (eu-west-1a)                │
  │  ├── Subnet 10.0.2.0/24 (eu-west-1b)                │
  │  └── Internet Gateway                               │
  │                                                      │
  │  EKS Cluster (tracksphere-eks)                       │
  │  ├── t3.small Node 1 (eu-west-1a)                   │
  │  └── t3.small Node 2 (eu-west-1b)                   │
  │                                                      │
  │  RDS PostgreSQL (tracksphere-db)                     │
  │  └── db.t3.micro, private, port 5432 from EKS only  │
  │                                                      │
  │  S3 (tracksphere-frontend-assets-pavan)              │
  │  └── Private, versioned, CloudFront access only      │
  │                                                      │
  │  CloudFront CDN                                      │
  │  └── OAC → S3, HTTPS, 400+ edge locations            │
  └──────────────────────────────────────────────────────┘

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
STEP 6 — KUBERNETES ON EKS (Container Orchestration)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

STATUS: ✅ COMPLETED

WHY WE ADDED IT:
  Docker Compose cannot scale, self-heal, or handle rolling updates.
  Kubernetes manages pod replicas, auto-restarts crashed containers,
  and performs zero-downtime deployments.

WHAT WE ADDED:
  - Helm chart: k8s/tracksphere-backend/ (Chart.yaml, values.yaml, templates/)
  - Helm chart: k8s/tracksphere-frontend/
  - Deployment: 2 replicas, non-root user, resource limits
  - Service: ClusterIP on port 5000
  - Ingress: AWS ALB routing /api → backend, / → frontend
  - Secrets: tracksphere-db-secret for DB_PASSWORD

ARCHITECTURE:
  ┌──────────────────────────────────────────────────────┐
  │              AWS EKS CLUSTER                         │
  │                                                      │
  │  ┌─────────────────────────────────────────────┐    │
  │  │  INGRESS (AWS ALB)                          │    │
  │  │  /api/* → backend:5000                      │    │
  │  │  /*     → frontend:80                       │    │
  │  └──────────────────┬──────────────────────────┘    │
  │                     │                                │
  │  ┌──────────────────▼──────────────────────────┐    │
  │  │  BACKEND DEPLOYMENT (2 replicas)            │    │
  │  │  Pod 1 | Pod 2 (runAsUser: 1000)            │    │
  │  │  CPU: 100m-200m, Memory: 128Mi-256Mi        │    │
  │  └──────────────────┬──────────────────────────┘    │
  │                     │ Port 5432                      │
  │  ┌──────────────────▼──────────────────────────┐    │
  │  │  AWS RDS PostgreSQL (outside cluster)        │    │
  │  │  tracksphere-db, private, SG-restricted      │    │
  │  └─────────────────────────────────────────────┘    │
  └──────────────────────────────────────────────────────┘

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
STEP 7 — CI/CD PIPELINE (Automated Build & Deploy)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

STATUS: ✅ COMPLETED

WHY WE ADDED IT:
  Manual deployment (docker build → push → kubectl apply) is slow,
  error-prone, and not auditable. CI/CD automates the entire flow
  from code push to live deployment.

WHAT WE ADDED:
  - GitHub Actions pipeline (.github/workflows/devops-pipeline.yml)
  - SonarQube quality gate (first job)
  - Trivy vulnerability scanning (CRITICAL severity fails pipeline)
  - ECR push with git SHA tags
  - ArgoCD GitOps (argocd/application.yaml)
  - Automated sync with prune + selfHeal

FLOW:
  Developer pushes code to GitHub main branch
       │
       ▼
  GitHub Actions
  ├── Job 1: SonarQube scan (quality gate)
  └── Job 2: Build & Push (needs Job 1)
      ├── Build backend + frontend Docker images
      ├── Trivy scan (CRITICAL → FAIL)
      ├── Tag with git commit SHA
      └── Push to AWS ECR
               │
               ▼
  ArgoCD detects new image in Git
       │
       ▼
  ArgoCD auto-syncs to EKS
  (prune + selfHeal enabled)
       │
       ▼
  New version live on TrackSphere.fit

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
STEP 8 — MONITORING (Observability & Alerting)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

STATUS: ✅ COMPLETED

WHY WE ADDED IT:
  Without monitoring, you only learn about problems when users complain.
  Prometheus + Grafana give real-time visibility into application health,
  latency, and error rates with automated alerting.

WHAT WE ADDED:
  - prom-client instrumentation in backend/src/app.js
  - collectDefaultMetrics() for Node.js system metrics
  - Custom histogram: http_request_duration_seconds
  - GET /metrics endpoint (Prometheus text format)
  - Grafana dashboards: latency, CPU, memory, error rate
  - Alert rules: p95 > 2s, error rate > 5%

FLOW:
  EKS Cluster (Backend Pods)
       │
       │ GET /metrics every 15s
       ▼
  Prometheus Server
  (Time-Series Database)
       │
       │ PromQL queries
       ▼
  Grafana Dashboards
  ├── Request Rate (req/s)
  ├── P95 Latency (histogram_quantile)
  ├── CPU Usage
  ├── Memory Usage
  ├── Error Rate (5xx responses)
  └── Alerts → Slack notifications
