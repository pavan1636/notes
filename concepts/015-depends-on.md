# CONCEPT 015 — What is depends_on?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WHAT IS IT?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
depends_on tells Docker Compose the startup ORDER of services.
It says: "Do not start THIS service until THAT service is ready."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SIMPLE ANALOGY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Building a house:
    You cannot build the WALLS until the FOUNDATION is ready.
    You cannot fit the ROOF until the WALLS are up.

    FOUNDATION → WALLS → ROOF (strict order)

  Our containers:
    DATABASE → BACKEND → FRONTEND (strict order)

  depends_on enforces this order.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
TWO LEVELS OF depends_on
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  LEVEL 1 — Basic (waits for container to START):
    depends_on:
      - db
    → Backend waits for db container to start
    → But db might not be READY yet
    → Backend can still crash if DB is still booting

  LEVEL 2 — With healthcheck (waits for container to be READY):
    depends_on:
      db:
        condition: service_healthy
    → Backend waits until db passes its healthcheck
    → Database is GENUINELY READY before backend starts
    → No crashes ✅

  ALWAYS USE LEVEL 2 for databases!

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
IN docker-compose.yml
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  backend:
    depends_on:
      db:
        condition: service_healthy
    → "Start backend ONLY AFTER db healthcheck passes"

  frontend:
    depends_on:
      - backend
    → "Start frontend AFTER backend has started"
    → (No healthcheck needed here — simpler dependency)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DIAGRAM
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  WITHOUT depends_on:
  ─────────────────────────────────────────────────
  Docker starts all 3 containers AT THE SAME TIME:

  db        starts (booting...)
  backend   starts → "Hello db!" → 💥 CRASH (db not ready)
  frontend  starts → loads empty dashboard

  WITH depends_on:
  ─────────────────────────────────────────────────

  STEP 1:
  db starts
  │
  │ healthcheck runs every 5 seconds
  │
  STEP 2:
  db becomes healthy ✅
  │
  │ condition: service_healthy met
  │
  STEP 3:
  backend starts → "Hello db!" → Connected ✅
  │
  │ backend is now running
  │
  STEP 4:
  frontend starts → Dashboard loads ✅

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
THE 3 POSSIBLE CONDITIONS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  condition: service_started  → container has started (basic)
  condition: service_healthy  → healthcheck has passed (recommended)
  condition: service_completed_successfully → one-time setup task finished

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
INTERVIEW ANSWER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
"depends_on in Docker Compose controls the startup order of services.
Without it, all containers start simultaneously which causes race
conditions when dependent services try to connect before their
dependencies are ready. We use depends_on with condition: service_healthy
for the backend-database dependency. This ensures the backend only starts
after the database healthcheck passes, confirming PostgreSQL is fully
ready to accept connections. This pattern also appears in Kubernetes
as init containers and readiness probes."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
COMMON MISTAKE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
❌ Using basic depends_on without condition: service_healthy
   depends_on: [db]
   → Waits for container to START only — not to be READY
   → Backend still crashes sometimes

✅ Always use:
   depends_on:
     db:
       condition: service_healthy
   + make sure db has a healthcheck defined
