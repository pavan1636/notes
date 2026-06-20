# CONCEPT 041 — What is SonarQube?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WHAT IS IT?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SonarQube is a static code analysis tool that scans your source code
for bugs, security vulnerabilities, code smells, and technical debt
BEFORE deployment. It acts as a quality gate in the CI/CD pipeline.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SIMPLE ANALOGY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Think of a building inspector:
  SonarQube = The inspector who checks blueprints BEFORE construction
  Code Smells = Using duct tape instead of proper wiring
  Bugs = A load-bearing wall that's 2 inches too thin
  Quality Gate = "This building cannot open to the public until
    ALL safety violations are fixed."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
3 KEY FACTS TO REMEMBER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  1. SonarQube scans SOURCE CODE — Trivy scans DOCKER IMAGES (they complement)
  2. It runs as the FIRST job in the pipeline (quality gate before build)
  3. Credentials (SONAR_TOKEN, SONAR_HOST_URL) are stored in GitHub Secrets

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
HOW IT WORKS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  In our pipeline (devops-pipeline.yml):

  Job 1: sonar-scan (runs FIRST)
    Steps:
      1. Checkout source code
      2. Run SonarQube scan:
         uses: sonarsource/sonarqube-scan-action@master
         env:
           SONAR_TOKEN: (from GitHub Secrets)
           SONAR_HOST_URL: (from GitHub Secrets)

    What SonarQube checks:
      Bugs              → Logic errors that will cause failures
      Vulnerabilities   → Security holes (SQL injection, XSS)
      Code Smells       → Maintainability issues (duplicated code)
      Coverage          → Percentage of code covered by tests
      Technical Debt    → Estimated time to fix all issues

  If the Quality Gate fails → Job 2 (build-and-push) never starts.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DIAGRAM
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Push to main
       │
       ▼
  ┌──────────────────────┐
  │  SonarQube Scan      │
  │                      │
  │  Checks:             │
  │  ├── Bugs            │
  │  ├── Vulnerabilities │
  │  ├── Code Smells     │
  │  └── Coverage        │
  │                      │
  │  Quality Gate:       │
  │  ├── PASS → ✅       │
  │  └── FAIL → ❌ STOP  │
  └──────────┬───────────┘
             │ passes
             ▼
  Job 2: build-and-push (starts)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
IN OUR PROJECT (TrackSphere.fit)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  File location:  .github/workflows/devops-pipeline.yml (sonar-scan job)
  Action:         sonarsource/sonarqube-scan-action@master
  Secrets:        SONAR_TOKEN, SONAR_HOST_URL (in GitHub Settings)
  Position:       First job — build-and-push requires it to pass first

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
INTERVIEW ANSWER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
"SonarQube is integrated as the first job in our GitHub Actions
pipeline. It performs static analysis on the source code, checking
for bugs, security vulnerabilities, and code smells. The build-and-push
job uses the 'needs' keyword to depend on it — so if SonarQube's
quality gate fails, no Docker images are built or pushed. This
ensures code quality issues are caught at the earliest stage."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
COMMON MISTAKES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
❌ Running SonarQube AFTER the build job
✅ Code quality should be the FIRST gate. If code is bad,
   don't waste time building and scanning Docker images.

❌ Committing SONAR_TOKEN to the repository
✅ Tokens must be stored in GitHub Secrets, never in YAML.
   Leaked tokens let attackers bypass quality gates.

❌ Ignoring code smells because "it works"
✅ Code smells create technical debt that compounds over time.
   Fixing them early is 10x cheaper than fixing them later.
