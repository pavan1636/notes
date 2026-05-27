# CONCEPT 009 — What is Docker Compose?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WHAT IS IT?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Docker Compose is a tool that lets you define and run
MULTIPLE containers together using a single YAML file.
One command starts all of them in the correct order.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
THE PROBLEM IT SOLVES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Our app needs 3 containers running TOGETHER:
    Container 1: React Frontend
    Container 2: Node.js Backend
    Container 3: PostgreSQL Database

  WITHOUT Docker Compose:
    → Run 3 long complex commands manually
    → Manually connect them on same network
    → Manually set all environment variables
    → Guess the startup order (DB must start before backend!)
    → Hard to share with teammates

  WITH Docker Compose:
    → Write everything in docker-compose.yml ONCE
    → Run: docker-compose up
    → Everything starts in the right order automatically

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SIMPLE ANALOGY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Docker Compose = Orchestra Conductor

  WITHOUT conductor:
    Drummer starts at 9:00
    Guitarist starts at 9:03
    Pianist starts at 9:01
    → Everyone out of sync → noise → chaos

  WITH conductor:
    Step 1: Start the bassist (database)
    Step 2: Wait until bassist is warmed up (healthcheck)
    Step 3: Start the guitarist (backend)
    Step 4: Start the full orchestra (frontend)
    → Perfect sync → beautiful music

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
THE 2 MOST IMPORTANT COMMANDS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  docker-compose up
    → Starts ALL containers defined in docker-compose.yml
    → Shows logs in terminal
    → Containers start in dependency order

  docker-compose down
    → Stops and removes ALL containers and networks
    → Named volumes are PRESERVED (data stays safe)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WHAT HAPPENS INTERNALLY WHEN YOU RUN docker-compose up
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  STEP 1: Docker reads docker-compose.yml
          "I see 3 services: db, backend, frontend"

  STEP 2: Docker creates the network
          "Creating tracksphere-net (bridge network)"

  STEP 3: Docker creates volumes
          "Creating pg_data volume"

  STEP 4: Docker starts SERVICE 1 (db) first
          "Starting tracksphere-db container"
          "Running healthcheck: pg_isready every 5s"

  STEP 5: Healthcheck passes
          "tracksphere-db is healthy ✅"

  STEP 6: Docker starts SERVICE 2 (backend)
          "Starting tracksphere-backend"
          "Running: npm install && npm run dev"
          "Backend connects to db:5432 successfully"

  STEP 7: Docker starts SERVICE 3 (frontend)
          "Starting tracksphere-frontend"
          "Running: npm install && npm run dev"
          "Vite ready on http://localhost:5173"

  RESULT: All 3 containers running and connected ✅

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DIAGRAM
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  docker-compose.yml defines:

  ┌─────────────────────────────────────────┐
  │  services:                              │
  │    db:        ← Container 1             │
  │    backend:   ← Container 2             │
  │    frontend:  ← Container 3             │
  │  volumes:                               │
  │    pg_data:   ← Persistent storage      │
  │  networks:                              │
  │    tracksphere-net: ← Private network   │
  └─────────────────────────────────────────┘

  docker-compose up starts them in this order:

  db (starts + healthcheck)
  ↓ (passes healthcheck)
  backend (starts + connects to db)
  ↓ (backend running)
  frontend (starts)
  ↓ (all running)
  Your browser → http://localhost:5173 ✅

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
INTERVIEW ANSWER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
"Docker Compose is a tool for defining and running multi-container
applications. It uses a YAML file to configure all services, networks,
and volumes. With a single command (docker-compose up) it starts all
containers in the correct order based on dependencies. We use it in
local development because our application has three services (React,
Node.js, PostgreSQL) that must run together and communicate. It is not
used for production hosting — Kubernetes handles production orchestration."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
COMMON MISTAKE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
❌ Using Docker Compose for production deployments
✅ Docker Compose = local development only
   Production = Kubernetes (EKS on AWS)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DOCKERFILE vs DOCKER COMPOSE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Many developers get confused between these two tools. Here is the difference:

  | Feature | Dockerfile | docker-compose.yml |
  | :--- | :--- | :--- |
  | **Purpose** | **Builds** a single image from source code | **Runs & coordinates** multiple containers together |
  | **Scope** | One image / one service (e.g. Backend) | The entire application stack (Frontend + Backend + DB) |
  | **Result** | Creates a blueprint / recipe card | Boots up active running containers |
  | **File format**| Plain text with capitalised steps (`FROM`, `RUN`) | YAML file with nested key-value pairs |
  | **Why we need both** | Compose runs containers, but it needs a `Dockerfile` to first package our custom code into an image. |

