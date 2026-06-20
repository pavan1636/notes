# Learning Progress Tracker — Pavan
# Last Updated: June 2026

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PHASE 1: LOCAL FULL-STACK WITH DOCKER COMPOSE ✅
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Concepts Learned:
  ✅ What is Frontend (React) — runs in browser, no memory
  ✅ What is Backend (Node.js/Express) — processes requests, talks to DB
  ✅ What is an API — the menu of requests to a backend
  ✅ What is a Database (PostgreSQL) — permanent storage
  ✅ How data flows: User click → React → Express → PostgreSQL → back
  ✅ What problem Docker solves — "works on my machine" problem
  ✅ Docker Image vs Container — recipe vs baked cake
  ✅ What is a Dockerfile — instructions to build an image
  ✅ What is Docker Compose — orchestra conductor for multi-container apps
  ✅ Ports — doors to containers (HOST:CONTAINER format)
  ✅ Networks — private virtual phone system between containers
  ✅ Environment variables — configuration settings passed at startup
  ✅ Named Volumes — permanent storage (notebook not whiteboard)
  ✅ Bind Mounts — shared Google Doc (laptop code = container code)
  ✅ Healthchecks — restaurant phone call before driving there
  ✅ depends_on — startup ordering with condition: service_healthy

Files Created:
  ✅ tracksphere/backend/package.json
  ✅ tracksphere/backend/src/app.js
  ✅ tracksphere/frontend/package.json
  ✅ tracksphere/frontend/src/App.jsx
  ✅ tracksphere/frontend/index.html
  ✅ tracksphere/docker-compose.yml
  ✅ tracksphere/sample_health_data.csv

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PHASE 1.5: SAAS ARCHITECTURE & AUTH SECURITY ✅
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Concepts Learned:
  ✅ JWT Authentication — stateless token auth (no session DB needed)
  ✅ Password Hashing — Bcrypt with salt rounds (one-way, GDPR compliant)
  ✅ Database Migrations — Expand and Contract pattern, IF NOT EXISTS
  ✅ Macronutrients — calorie densities (Carbs 4, Protein 4, Fat 9 kcal/g)
  ✅ Data Synchronization — transactional vs aggregate tables, UPSERT
  ✅ MET Calculations — calorie burn from exercise type, duration, weight
  ✅ BMR & TDEE — Mifflin-St Jeor equation, activity multipliers, goal offsets

Features Built:
  ✅ JWT login/register with authenticateToken middleware
  ✅ Multi-user isolation (UNIQUE user_id + date constraints)
  ✅ Food diary with macro tracking (food_logs table)
  ✅ Exercise logging with MET-based calorie computation
  ✅ BMR/TDEE auto-calculation with 1200 kcal safety floor

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PHASE 2: PRODUCTION DOCKERFILES ✅
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Concepts Learned:
  ✅ Multi-Stage Dockerfiles — builder + runner stages (90% smaller images)
  ✅ Nginx — serves React static files, SPA routing with try_files

Files Created:
  ✅ tracksphere/backend/Dockerfile (multi-stage, USER node)
  ✅ tracksphere/frontend/Dockerfile (multi-stage, USER nginx)
  ✅ tracksphere/frontend/nginx.conf (SPA routing)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PHASE 3: TERRAFORM + AWS ✅
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Concepts Learned:
  ✅ Terraform — Infrastructure as Code (declarative, plan/apply/destroy)
  ✅ VPC — Virtual Private Cloud (10.0.0.0/16, 2 subnets, IGW)
  ✅ IAM — Identity & Access Management (EKS cluster + node roles)
  ✅ Security Groups — cloud firewalls (EKS SG + RDS SG, SG-to-SG rules)
  ✅ EKS — Elastic Kubernetes Service (t3.small nodes, scaling 1-3)
  ✅ RDS — Managed PostgreSQL 15.4 (private, db.t3.micro)
  ✅ S3 — Object storage (private bucket, versioning, force_destroy)
  ✅ CloudFront — CDN (OAC, SigV4, redirect-to-https)

Files Created:
  ✅ tracksphere/terraform/providers.tf
  ✅ tracksphere/terraform/main.tf (7 modules)
  ✅ tracksphere/terraform/variables.tf
  ✅ tracksphere/terraform/outputs.tf
  ✅ tracksphere/terraform/modules/vpc/main.tf
  ✅ tracksphere/terraform/modules/iam/main.tf
  ✅ tracksphere/terraform/modules/security_groups/main.tf
  ✅ tracksphere/terraform/modules/eks/main.tf
  ✅ tracksphere/terraform/modules/rds/main.tf
  ✅ tracksphere/terraform/modules/s3/main.tf
  ✅ tracksphere/terraform/modules/cloudfront/main.tf

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PHASE 4: KUBERNETES + HELM ✅
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Concepts Learned:
  ✅ Kubernetes — container orchestration (declarative, self-healing)
  ✅ Pods — smallest deployable unit (ephemeral, one container each)
  ✅ Deployments — replica management (rolling updates, auto-restart)
  ✅ Services — stable network endpoint (ClusterIP, DNS discovery)
  ✅ Ingress — external HTTP routing (ALB, path-based, TLS termination)
  ✅ Helm — Kubernetes package manager (charts, values, templating)

Files Created:
  ✅ k8s/tracksphere-backend/Chart.yaml
  ✅ k8s/tracksphere-backend/values.yaml
  ✅ k8s/tracksphere-backend/templates/deployment.yaml
  ✅ k8s/tracksphere-backend/templates/service.yaml
  ✅ k8s/tracksphere-frontend/ (same structure)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PHASE 5: CI/CD PIPELINE ✅
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Concepts Learned:
  ✅ GitHub Actions — CI/CD automation (triggers, jobs, steps, needs)
  ✅ Trivy — container vulnerability scanner (CRITICAL → fail pipeline)
  ✅ SonarQube — static code analysis (quality gate before build)
  ✅ ArgoCD — GitOps CD (prune, selfHeal, automated sync)

Files Created:
  ✅ .github/workflows/devops-pipeline.yml (2 jobs: sonar-scan → build-and-push)
  ✅ argocd/application.yaml (2 Application resources)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PHASE 6: MONITORING & OBSERVABILITY ✅
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Concepts Learned:
  ✅ Prometheus — metrics collection (pull-based, prom-client, /metrics)
  ✅ Grafana — dashboarding & alerting (PromQL, p95 latency, error rate)

Instrumentation:
  ✅ collectDefaultMetrics() in backend/src/app.js
  ✅ Custom histogram: http_request_duration_seconds
  ✅ Labels: method, route, status_code
  ✅ Buckets: [0.1, 0.3, 0.5, 1, 3, 5] seconds
  ✅ GET /metrics endpoint for Prometheus scraping
