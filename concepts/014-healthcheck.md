# CONCEPT 014 — What is a Healthcheck?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WHAT IS IT?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
A healthcheck is a command Docker runs INSIDE a container
every few seconds to check if the service is GENUINELY ready —
not just started, but actually ready to accept connections.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
THE PROBLEM IT SOLVES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  PostgreSQL takes 10-15 seconds to fully boot up after starting.
  Docker starts the container in 1 second.
  But container "started" ≠ service "ready".

  WITHOUT healthcheck: The race condition problem
    Time 0s:   Database container starts (still booting)
    Time 1s:   Backend container starts
    Time 1s:   Backend: "Hello database, are you there?"
    Time 1s:   Database: (still loading... not ready)
    Time 1s:   Backend: 💥 CRASH "Connection refused!"

  WITH healthcheck: The problem is solved
    Time 0s:   Database container starts
    Time 5s:   Docker checks: "Is database ready?" → No
    Time 10s:  Docker checks: "Is database ready?" → No
    Time 15s:  Docker checks: "Is database ready?" → YES ✅
    Time 15s:  Docker NOW starts the backend container
    Time 16s:  Backend: "Hello database, are you there?"
    Time 16s:  Database: "YES! Connected." ✅

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SIMPLE ANALOGY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Restaurant scenario:
  ❌ WITHOUT healthcheck:
     You assume the restaurant is open because the lights are on.
     You drive 30 minutes there.
     You arrive. They are still setting up. Turned away.
     Wasted journey!

  ✅ WITH healthcheck:
     You phone ahead first: "Are you open and ready to serve?"
     They say "Not yet" at 6pm, "Not yet" at 6:05pm.
     At 6:10pm: "YES, we are ready!"
     You leave now. You arrive. Seated immediately.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
THE COMMAND WE USE: pg_isready
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  pg_isready is a PostgreSQL built-in tool.
  It tries to connect to PostgreSQL and reports:
    Exit code 0 = "Ready! Accepting connections."
    Exit code 1 = "Not ready yet."

  Docker reads this exit code to know if container is healthy.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
IN docker-compose.yml
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  db:
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d tracksphere"]
      interval: 5s
      timeout: 5s
      retries: 5

  Line by line:
  test:     → The command to run inside the container
  interval: → Run this test every 5 seconds
  timeout:  → Give the test 5 seconds to respond
  retries:  → After 5 failures → mark container as UNHEALTHY

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
CONTAINER HEALTH STATES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  starting  → healthcheck has not run yet
  healthy   → last healthcheck passed ✅
  unhealthy → healthcheck has failed 5 times ❌

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DIAGRAM
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  time 0s  ─── db container starts
               status: "starting"
               │
  time 5s  ─── Docker runs: pg_isready
               result: not ready
               status: "starting"
               │
  time 10s ─── Docker runs: pg_isready
               result: not ready
               status: "starting"
               │
  time 15s ─── Docker runs: pg_isready
               result: READY ✅
               status: "healthy" ✅
               │
               │  depends_on condition met!
               ▼
  time 15s ─── backend container starts
               backend connects to db
               status: "running" ✅

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
INTERVIEW ANSWER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
"A Docker healthcheck is a periodic test that verifies a container is
not just running but genuinely ready to serve requests. It solves the
startup race condition where dependent services start before their
dependencies are ready. For PostgreSQL we use the pg_isready command
which returns a success exit code only when the database accepts connections.
Combined with depends_on and condition: service_healthy, it ensures the
backend only starts after the database is confirmed healthy."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
COMMON MISTAKE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
❌ Using depends_on without condition: service_healthy
✅ depends_on alone only waits for container to START — not to be READY
   You MUST add condition: service_healthy to wait for healthcheck to pass
