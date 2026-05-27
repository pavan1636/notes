# 🏗️ Architecture Flow — TrackSphere.fit
# This file tracks how the architecture GROWS at every phase.
# Each step shows: what changed, why we added it, and how data flows.

================================================================================
# STEP 1 — BARE APPLICATION (No Docker, No Cloud)
================================================================================

STATUS: ✅ COMPLETED (Concept understood)

WHY THIS STEP:
  We first understand what the application DOES before thinking about
  how to deploy it. We need to know the three layers and how they talk.

WHAT WE ADDED:
  - React Frontend
  - Node.js + Express Backend
  - PostgreSQL Database

ARCHITECTURE:
```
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
```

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

WHAT COMES NEXT:
  → Add Docker to containerise each service

================================================================================
# STEP 2 — DOCKER ADDED (Containers, Not Bare Metal)
================================================================================

STATUS: ✅ COMPLETED (Concept understood)

WHY WE ADDED IT:
  Docker packages the app and its dependencies into a portable box.
  That box runs identically on every computer.

WHAT WE ADDED:
  - Docker image for Node.js backend
  - Docker image for React frontend
  - Docker image for PostgreSQL (official image)

ARCHITECTURE:
```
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
```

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

WHAT COMES NEXT:
  → Add Docker Compose to orchestrate all 3 containers together

================================================================================
# STEP 3 — DOCKER COMPOSE ADDED (Local Orchestration)
================================================================================

STATUS: ✅ FILES CREATED | ⬜ RUNNING AND VALIDATED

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
```
  User Browser (Chrome)
       │
       │ visits localhost:5173
       │ (port mapped from container to laptop)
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
```

WHAT DOCKER COMPOSE GIVES US:
  ✅ One command to start everything: docker-compose up
  ✅ Automatic service discovery via DNS names
  ✅ Data persistence with named volumes
  ✅ Hot-reload coding with bind mounts
  ✅ Guaranteed startup order with healthchecks
  ✅ Isolated private network

PROBLEMS WITH THIS APPROACH:
  - Still only runs on ONE machine
  - Cannot scale horizontally (run multiple backend instances)
  - No automated deployment when code is pushed
  - No cloud hosting — only local

WHAT COMES NEXT:
  → Write production Dockerfiles (multi-stage, secure)
  → Then: Terraform to provision AWS cloud infrastructure
  → Then: EKS to run containers in the cloud at scale

================================================================================
# STEP 4 — PRODUCTION DOCKERFILES (Multi-Stage & Hardened)
================================================================================

STATUS: ✅ COMPLETED (Production-hardened images running)

WHY WE ADDED IT:
  The development setup used official images directly and mounted local directories.
  For production SRE readiness, we implemented:
  - Multi-stage builds (separating build environments from runtime to minimize final layer size).
  - Hardened non-root user execution context (`USER node` and `USER nginx`) for runtime protection.
  - Port binding on standard port 80 utilizing unprivileged directory routing configurations.
  - Dedicated Nginx proxy serving React static files, ensuring low-latency asset delivery.

WHAT WE ADDED:
  - backend/Dockerfile (Multi-stage Node.js builder/runner running under non-root node user).
  - frontend/Dockerfile (Multi-stage React build served by an unprivileged nginx user).
  - frontend/nginx.conf (Custom config managing SPA path fallback).
  - Updated docker-compose.yml (Removed volumes, compiled images directly, mapped port 5173 to container port 80).

================================================================================
# STEP 5 — TERRAFORM + AWS (Coming)
================================================================================

STATUS: ⬜ NOT STARTED

ARCHITECTURE PREVIEW:
```
  terraform apply
       │
       ▼
  ┌──────────────────────────────────────────────────────┐
  │                    AWS CLOUD                         │
  │                                                      │
  │  VPC (Virtual Private Cloud)                         │
  │  ├── Public Subnet  → ALB (Load Balancer)            │
  │  ├── Private Subnet → EKS Node Groups               │
  │  └── Private Subnet → RDS PostgreSQL                │
  │                                                      │
  │  ECR → Container Registry (stores Docker images)    │
  │  S3  → Terraform state storage                      │
  └──────────────────────────────────────────────────────┘
```

================================================================================
# STEP 6 — KUBERNETES ON EKS (Coming)
================================================================================

STATUS: ⬜ NOT STARTED

ARCHITECTURE PREVIEW:
```
  ┌──────────────────────────────────────────────────────┐
  │              AWS EKS CLUSTER                         │
  │                                                      │
  │  ┌─────────────────────────────────────────────┐    │
  │  │  INGRESS CONTROLLER (Nginx)                 │    │
  │  └──────────────────┬──────────────────────────┘    │
  │                     │                                │
  │  ┌──────────────────▼──────────────────────────┐    │
  │  │  BACKEND DEPLOYMENT                         │    │
  │  │  Pod 1 | Pod 2 | Pod 3 (auto-scaling)       │    │
  │  └──────────────────┬──────────────────────────┘    │
  │                     │                                │
  │  ┌──────────────────▼──────────────────────────┐    │
  │  │  AWS RDS PostgreSQL (outside cluster)        │    │
  │  └─────────────────────────────────────────────┘    │
  └──────────────────────────────────────────────────────┘
```

================================================================================
# STEP 7 — CI/CD PIPELINE (Coming)
================================================================================

STATUS: ⬜ NOT STARTED

FLOW PREVIEW:
```
  You push code to GitHub
       │
       ▼
  GitHub Actions CI
  ├── Lint and test
  ├── Trivy security scan
  ├── Build Docker image
  └── Push to AWS ECR
       │
       ▼
  ArgoCD detects new image
       │
       ▼
  ArgoCD deploys to EKS
       │
       ▼
  New version live on tracksphere.fit
```

================================================================================
# STEP 8 — MONITORING (Coming)
================================================================================

STATUS: ⬜ NOT STARTED

FLOW PREVIEW:
```
  EKS Cluster
       │
       │ metrics every 15s
       ▼
  Prometheus Server
       │
       │ query
       ▼
  Grafana Dashboard
  ├── CPU Usage
  ├── Memory Usage
  ├── HTTP Request Rate
  ├── Error Rate
  └── Response Times
```
