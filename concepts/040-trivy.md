# CONCEPT 040 — What is Trivy?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WHAT IS IT?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Trivy is an open-source container vulnerability scanner by Aqua Security.
It scans Docker images for known security vulnerabilities (CVEs) in OS
packages and application dependencies BEFORE they reach production.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SIMPLE ANALOGY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Think of airport security:
  Trivy = The X-ray scanner at the airport
  Docker Image = Your luggage
  CVE (Vulnerability) = A prohibited item inside the bag
  exit-code 1 = "Bag rejected! Cannot board the plane."
  If the scanner finds a CRITICAL item (weapon), the luggage
  is rejected and cannot proceed to the gate (production).

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
3 KEY FACTS TO REMEMBER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  1. Trivy scans BEFORE push to ECR — vulnerabilities never reach production
  2. exit-code: 1 + severity: CRITICAL = pipeline FAILS on critical vulnerabilities
  3. Trivy checks both OS packages (Alpine/Ubuntu) AND app dependencies (npm)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
HOW IT WORKS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  In our pipeline (devops-pipeline.yml):

  Step: Scan backend image
    uses: aquasecurity/trivy-action@master
    with:
      image-ref: tracksphere-backend:latest
      exit-code: "1"              ← Fail pipeline if found
      severity: "CRITICAL"        ← Only fail on CRITICAL CVEs

  Step: Scan frontend image
    uses: aquasecurity/trivy-action@master
    with:
      image-ref: tracksphere-frontend:latest
      exit-code: "1"
      severity: "CRITICAL"

  Flow:
    1. Docker image built
    2. Trivy downloads latest CVE database
    3. Trivy scans every layer of the image
    4. If CRITICAL found → exit code 1 → pipeline stops
    5. If clean → pipeline continues to ECR push

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DIAGRAM
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Docker Build
       │
       ▼
  ┌──────────────────────┐
  │  Trivy Scanner       │
  │                      │
  │  Scans image layers: │
  │  ├── OS packages     │
  │  ├── npm modules     │
  │  └── Known CVEs      │
  │                      │
  │  CRITICAL found?     │
  │  ├── YES → ❌ FAIL   │
  │  └── NO  → ✅ PASS   │
  └──────────┬───────────┘
             │ clean
             ▼
  Push to AWS ECR

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
IN OUR PROJECT (TrackSphere.fit)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  File location: .github/workflows/devops-pipeline.yml (build-and-push job)
  Action:        aquasecurity/trivy-action@master
  Severity:      CRITICAL (blocks pipeline on critical vulnerabilities)
  Images:        Both tracksphere-backend and tracksphere-frontend scanned
  When:          After Docker build, before ECR push

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
INTERVIEW ANSWER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
"We integrated Trivy into our CI/CD pipeline as a security gate.
After building Docker images, Trivy scans both backend and frontend
images for known CVEs. We configured exit-code 1 with CRITICAL
severity, so the pipeline fails immediately if any critical
vulnerability is detected. This ensures no vulnerable images
ever reach our ECR registry or EKS cluster."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
COMMON MISTAKES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
❌ Scanning AFTER pushing to ECR
✅ By then the vulnerable image is already in your registry.
   Always scan BEFORE push to prevent contamination.

❌ Setting exit-code to 0 (always passes)
✅ This makes Trivy informational only — it reports but never
   blocks. Use exit-code 1 to enforce security gates.

❌ Only scanning for HIGH severity, ignoring CRITICAL
✅ CRITICAL vulnerabilities are actively exploited in the wild.
   Always block on CRITICAL at minimum.
