# 📊 Learning Progress Tracker — Pavan
# Last Updated: May 2026

================================================================================
# PHASE 1: LOCAL FULL-STACK WITH DOCKER COMPOSE
================================================================================

## Concepts Learned
  ✅ What is Frontend (React) — runs in browser, no memory
  ✅ What is Backend (Node.js/Express) — processes requests, talks to DB
  ✅ What is an API — the menu of requests to a backend
  ✅ What is a Database (PostgreSQL) — permanent storage (notebook not whiteboard)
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
  ✅ Anonymous Volumes — protect Linux node_modules from Windows overwrite
  ✅ Healthchecks — restaurant phone call before driving there
  ✅ depends_on — startup ordering with condition: service_healthy
  ✅ Why DB_HOST=db not localhost — DNS names vs self-reference
  ✅ Why VITE_API_URL=localhost:5000 — React runs in browser not Docker

## Files Created
  ✅ tracksphere/backend/package.json
  ✅ tracksphere/backend/.env.example
  ✅ tracksphere/backend/src/app.js
  ✅ tracksphere/frontend/package.json
  ✅ tracksphere/frontend/.env.example
  ✅ tracksphere/frontend/vite.config.js
  ✅ tracksphere/frontend/src/index.css
  ✅ tracksphere/frontend/src/App.jsx
  ✅ tracksphere/frontend/src/main.jsx
  ✅ tracksphere/frontend/index.html
  ✅ tracksphere/docker-compose.yml
  ✅ tracksphere/sample_health_data.csv
  ✅ tracksphere/notes/concepts/016-jwt-authentication.md
  ✅ tracksphere/notes/concepts/017-password-hashing.md
  ✅ tracksphere/notes/concepts/018-database-migrations.md
  ✅ tracksphere/notes/concepts/019-macronutrient-breakdown.md
  ✅ tracksphere/notes/concepts/020-data-synchronization-patterns.md
  ✅ tracksphere/notes/concepts/021-metabolic-equivalent-task.md
  ✅ tracksphere/notes/concepts/022-bmr-tdee-calculations.md

## Next Actions
  ✅ Run: docker-compose up
  ✅ Verify backend health at http://localhost:5000/api/health
  ✅ Verify dashboard at http://localhost:5173
  ✅ Upload sample_health_data.csv
  ✅ Test AI chat assistant
  ✅ Test manual metric logging
  ✅ Implement JWT Authentication & Multi-user isolation
  ✅ Implement FatSecret Calorie & Weight Tracker Upgrade
  ✅ Add Exercise logging (MET), Water Cups tracking, custom recipes vault

================================================================================
# PHASE 1.5: SAAS ARCHITECTURE & AUTH SECURITY (COMPLETED)
================================================================================

## Concepts Learned
  ✅ Stateless Auth vs Stateful Sessions
  + How JWT verification scales across container replicas without shared DB sessions
  ✅ Password Hashing vs Encryption
  + Salting and work factor (cost) mechanics of Bcrypt algorithm for GDPR compliance
  ✅ Database Migrations & Schema Evolution
  + Isolating user data with foreign keys and composite constraints UNIQUE (user_id, date)
  + SRE best practices for backward-compatible "Expand and Contract" migration scripts
  ✅ Macronutrients & Calorie Densities
  + Calorie mapping formulas (Carbs: 4kcal/g, Prot: 4kcal/g, Fat: 9kcal/g)
  ✅ Transactional vs Aggregated Sync Patterns
  + Syncing meal event tables with daily summaries using application-level DB transaction hooks
  ✅ Metabolic Equivalent of Task (MET) calculations
  + Calorie burn computation via physical activity duration, user weight, and MET indices
  ✅ BMR & TDEE Target Calorie Calibration
  + Estimating energy targets via Mifflin-St Jeor formula and activity multipliers

================================================================================
# PHASE 2: PRODUCTION DOCKERFILES (COMPLETED)
================================================================================

  ✅ Write backend/Dockerfile (multi-stage, non-root)
  ✅ Write frontend/Dockerfile (multi-stage, Nginx)
  ✅ Test production builds locally
  ✅ Clean up duplicate notes & code redundancies (removed root `devops_notes.md`, `notes/docker/`, and duplicate comments)

================================================================================
# PHASE 3: TERRAFORM (AWS)  ← YOU ARE HERE
================================================================================

  ⬜ Install and configure Terraform
  ⬜ Write VPC configuration
  ⬜ Write EKS cluster configuration
  ⬜ Write RDS PostgreSQL configuration
  ⬜ terraform init / plan / apply

================================================================================
# PHASE 4: KUBERNETES + HELM
================================================================================

  ⬜ Understand K8s concepts
  ⬜ Write Helm chart for TrackSphere
  ⬜ Deploy to EKS

================================================================================
# PHASE 5: CI/CD (GITOPS AUTOMATION)
================================================================================

  ⬜ Write GitHub Actions frontend-ci.yml
  ⬜ Write GitHub Actions backend-ci.yml
  ⬜ Configure Trivy scanning
  ⬜ Configure ArgoCD
  ⬜ Understand GitOps Pipeline: how pushes triggers builds, scans, and rolling updates for live features with ZERO downtime

================================================================================
# PHASE 6: MONITORING
================================================================================

  ⬜ Instrument backend with prom-client
  ⬜ Deploy Prometheus
  ⬜ Build Grafana dashboards
