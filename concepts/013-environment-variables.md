# CONCEPT 013 — What are Environment Variables?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WHAT IS IT?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Environment variables are configuration values passed into an
application at runtime — not hardcoded in the source code.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SIMPLE ANALOGY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Setting up a new phone for the first time:
    Language:  English
    Country:   Ireland
    Username:  Pavan
    Password:  ********

  These settings configure HOW the phone behaves.
  They are not built into the phone hardware.
  You set them at startup and the phone reads them.

  Environment variables do the SAME for apps:
    DB_HOST=db        → "find database here"
    DB_PASSWORD=xyz   → "use this password"
    PORT=5000         → "listen on this port"

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WHY NOT HARDCODE IN THE CODE?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  BAD (hardcoded):
    const password = "mySecretPassword123"  ← committed to GitHub
    → ANYONE can see your password on GitHub
    → Security breach!

  GOOD (environment variable):
    const password = process.env.DB_PASSWORD  ← reads from env
    → Password stored separately in .env file
    → .env file added to .gitignore
    → Never committed to GitHub
    → SAFE ✅

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
3 KEY FACTS TO REMEMBER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
1. Different values for different environments:
   Dev:        DB_HOST=localhost
   Docker:     DB_HOST=db
   Production: DB_HOST=rds.amazonaws.com

2. Never commit passwords/secrets to Git
   Always use environment variables + .gitignore

3. Node.js reads them with: process.env.VARIABLE_NAME

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DIAGRAM
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  docker-compose.yml injects variables when container starts:

  ┌─────────────────────────────────┐
  │  environment:                   │
  │    - DB_HOST=db                 │──────────────────┐
  │    - DB_PORT=5432               │──────────────────┤
  │    - DB_USER=postgres           │──────────────────┤
  │    - DB_PASSWORD=secret123      │──────────────────┤
  │    - DB_NAME=tracksphere        │──────────────────┤
  └─────────────────────────────────┘                  │
                                                       ▼
  ┌──────────────────────────────────────────────────────────┐
  │  BACKEND CONTAINER starts                                │
  │                                                          │
  │  Node.js reads these with process.env:                   │
  │    process.env.DB_HOST     → "db"                        │
  │    process.env.DB_PORT     → "5432"                      │
  │    process.env.DB_USER     → "postgres"                  │
  │    process.env.DB_PASSWORD → "secret123"                 │
  │    process.env.DB_NAME     → "tracksphere"               │
  │                                                          │
  │  Connects to PostgreSQL with these values                │
  └──────────────────────────────────────────────────────────┘

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
THE .env FILE SYSTEM
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  .env             → Real values (NEVER commit to Git)
  .env.example     → Template with fake values (safe to commit)
  .gitignore       → Lists .env so Git ignores it

  .env (your real file):
    DB_PASSWORD=myRealPassword123

  .env.example (teammates see this):
    DB_PASSWORD=your_password_here

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
INTERVIEW ANSWER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
"Environment variables store configuration separately from code.
This is essential for security (passwords never in source code),
portability (different values per environment: dev/staging/production),
and the 12-Factor App principle of strict separation of config from code.
In Docker Compose we inject them via the environment section.
Node.js reads them via process.env. Secrets are never committed to Git."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
COMMON MISTAKE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
❌ Committing .env file to GitHub
✅ Add .env to .gitignore BEFORE your first git commit
   Provide .env.example so teammates know what variables are needed
