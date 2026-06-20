# CONCEPT 039 — What is GitHub Actions?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WHAT IS IT?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
GitHub Actions is a CI/CD automation platform built into GitHub.
It runs workflows (pipelines) automatically when you push code
or create a pull request — building, testing, scanning, and
deploying your application.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SIMPLE ANALOGY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Think of a factory assembly line:
  GitHub Actions = The assembly line manager
  Workflow = The entire production line blueprint
  Jobs = Individual stations on the line (welding, painting, QA)
  Steps = Specific tasks at each station (pick up tool, weld seam)
  Trigger = The button that starts the assembly line
    (push to main = press the "Start" button)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
3 KEY FACTS TO REMEMBER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  1. Workflows live in .github/workflows/ directory as YAML files
  2. Jobs run in parallel by default — use "needs" to create dependencies
  3. Secrets (tokens, passwords) are injected via GitHub Secrets settings

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
HOW IT WORKS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Our pipeline: .github/workflows/devops-pipeline.yml

  Trigger: On push or pull request to main branch

  Job 1: sonar-scan
    Runs SonarQube quality analysis using SONAR_TOKEN secret
    If code quality fails → pipeline STOPS (no build)

  Job 2: build-and-push (needs: sonar-scan)
    Only starts AFTER sonar-scan passes
    Steps:
      1. Checkout code
      2. Build backend Docker image
      3. Build frontend Docker image
      4. Run Trivy security scans on both images
      5. Login to AWS ECR
      6. Tag images with git commit SHA
      7. Push images to ECR

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DIAGRAM
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Developer pushes to main
         │
         ▼
  ┌──────────────────────┐
  │  Job 1: sonar-scan   │
  │  SonarQube Analysis  │
  │  (Quality Gate)      │
  └──────────┬───────────┘
             │ passes
             ▼
  ┌──────────────────────────────────┐
  │  Job 2: build-and-push           │
  │                                  │
  │  1. Build backend Docker image   │
  │  2. Build frontend Docker image  │
  │  3. Trivy scan (CRITICAL → FAIL) │
  │  4. Login to AWS ECR             │
  │  5. Tag with git SHA             │
  │  6. Push to ECR                  │
  └──────────────────────────────────┘
             │
             ▼
  Images in AWS ECR → ArgoCD detects → Deploys to EKS

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
IN OUR PROJECT (TrackSphere.fit)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  File location: .github/workflows/devops-pipeline.yml
  Trigger:       push/PR to main
  AWS Region:    eu-west-1
  ECR Repos:     tracksphere-backend, tracksphere-frontend
  Secrets:       AWS credentials, SONAR_TOKEN, SONAR_HOST_URL
  Image tags:    Git commit SHA (unique per push)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
INTERVIEW ANSWER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
"Our CI/CD pipeline uses GitHub Actions with two dependent jobs.
The first job runs SonarQube static analysis as a quality gate.
The second job, which only runs after SonarQube passes, builds
Docker images for both services, runs Trivy vulnerability scans
that fail the pipeline on CRITICAL severity, and pushes the
clean images to AWS ECR tagged with the git commit SHA for
traceability."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
COMMON MISTAKES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
❌ Hardcoding secrets in the workflow YAML file
✅ Use GitHub Secrets (Settings → Secrets → Actions).
   Secrets are encrypted and never exposed in logs.

❌ Not using "needs" to order dependent jobs
✅ Without "needs: sonar-scan", both jobs run in parallel
   and you could push an image that failed quality checks.

❌ Tagging images with "latest" instead of git SHA
✅ "latest" is ambiguous — you can never trace which commit
   is running in production. Git SHA tags are unique and traceable.
