# 🚨 Docker Errors — Troubleshooting Guide
# Every error: what happened, why, how to fix, how to avoid

================================================================================
# ERROR 002 — Port Already In Use (REAL CASE: 24 May 2026)
================================================================================

ERROR MESSAGE:
  Bind for 0.0.0.0:5000 failed: port is already allocated
  Bind for 0.0.0.0:5173 failed: port is already allocated

WHAT HAPPENED (Our Real Case):
  TrackSphere needed ports 5000 and 5173.
  Another project (Sri Laxmi Industries) had containers already running
  on BOTH of those same ports.
  Docker cannot give the same port to two containers at the same time.

HOW WE DIAGNOSED IT:
  Ran: docker ps -a
  Saw:
    srilaxmi-frontend  → 0.0.0.0:5173 (CONFLICT with TrackSphere frontend)
    srilaxmi-backend   → 0.0.0.0:5000 (CONFLICT with TrackSphere backend)

HOW WE FIXED IT:
  Step 1: Stop the conflicting containers
    docker stop srilaxmi-frontend srilaxmi-backend

  Step 2: Clean up stuck tracksphere containers
    docker-compose down

  Step 3: Start fresh
    docker-compose up

RESULT: All 3 containers started successfully ✅

HOW TO AVOID IN FUTURE:
  Before starting a project, stop the previous project first.
  Rule: Only ONE project should use ports 5000/5173 at a time.
  Command to stop everything: docker-compose down

IMPORTANT RULE:
  Only ONE application can use a port at a time.
  Think of it like a phone line — only one caller at a time.

INTERVIEW EXPLANATION:
  Port conflicts occur when two processes try to bind to the same TCP port.
  Docker maps host ports to container ports (HOST:CONTAINER).
  If the host port is already allocated by another process or container,
  Docker cannot complete the port binding and the container fails to start.
  The fix is to identify what process owns the port (docker ps, netstat)
  and either stop it or change the port mapping.

COMMANDS USED:
  docker ps -a                              → see all containers and their ports
  docker stop srilaxmi-frontend srilaxmi-backend → stop specific containers
  docker-compose down                       → clean up our own stack
  netstat -ano | findstr :5000              → find which process uses a port



================================================================================
# ERROR 001 — Connection Refused (Backend cannot reach Database)
================================================================================

ERROR MESSAGE:
  Error: connect ECONNREFUSED 127.0.0.1:5432
  or
  Error: connect ECONNREFUSED db:5432

ROOT CAUSE:
  The backend container started BEFORE the database container was ready.
  This is the startup race condition problem.

HOW TO DIAGNOSE:
  1. Run: docker-compose ps
     Look for db container status — if it shows "starting" not "healthy"
     the database is not ready yet.
  2. Run: docker-compose logs db
     Look for: "database system is ready to accept connections"
     If this line is not there, PostgreSQL has not finished booting.

HOW TO FIX:
  Option A (Quick): Wait 20-30 seconds and run docker-compose up again.
  Option B (Proper): Ensure docker-compose.yml has healthcheck on db
                     and depends_on with condition: service_healthy on backend.

  In docker-compose.yml:
    db:
      healthcheck:
        test: ["CMD-SHELL", "pg_isready -U postgres -d tracksphere"]
        interval: 5s
        timeout: 5s
        retries: 5

    backend:
      depends_on:
        db:
          condition: service_healthy

HOW TO AVOID IN FUTURE:
  Always use healthcheck + depends_on with condition: service_healthy.
  Also write a retry loop in app.js (our backend already has 5 retries).

INTERVIEW EXPLANATION:
  This is called a startup race condition. When multiple services start
  simultaneously, a dependent service (backend) may try to connect to
  its dependency (database) before it is ready. The solution is a
  healthcheck on the dependency and depends_on with condition: service_healthy
  to delay the dependent service until the dependency is confirmed healthy.

RELATED CONCEPTS:
  healthcheck, depends_on, pg_isready, startup race condition

================================================================================
# ERROR 002 — Port Already In Use
================================================================================

ERROR MESSAGE:
  Error starting userland proxy: listen tcp 0.0.0.0:5432: bind: address already in use
  or
  Bind for 0.0.0.0:5000 failed: port is already allocated

ROOT CAUSE:
  Another application on your laptop is already using that port.
  Common causes:
  - PostgreSQL installed natively on laptop uses port 5432
  - Another Node.js server running on port 5000
  - A previous Docker container still running on that port

HOW TO DIAGNOSE:
  On Windows PowerShell:
    netstat -ano | findstr :5432
    netstat -ano | findstr :5000
  This shows which process ID is using the port.

HOW TO FIX:
  Option A: Stop the process using the port.
    Stop native PostgreSQL service in Windows Services.
    Or kill the process by its PID.

  Option B: Change the port in docker-compose.yml.
    Change "5432:5432" to "5433:5432"
    Now your laptop uses 5433 but container still uses 5432 internally.

  Option C: Stop old Docker containers.
    docker-compose down
    docker ps -a  (see all containers)
    docker stop <container-id>

HOW TO AVOID IN FUTURE:
  Run docker-compose down before running docker-compose up.
  Do not install PostgreSQL natively on your laptop if using Docker.

INTERVIEW EXPLANATION:
  Port conflicts occur when two processes try to bind to the same port.
  Docker maps host ports to container ports. If the host port is taken,
  Docker cannot complete the mapping. The fix is to either change the
  host port mapping or stop the process using that port.

================================================================================
# ERROR 003 — Cannot Find Module (npm install failed)
================================================================================

ERROR MESSAGE:
  Error: Cannot find module 'express'
  or
  Cannot find module 'pg'

ROOT CAUSE:
  npm install did not run successfully inside the container.
  Or the node_modules folder has a conflict between Windows and Linux versions.

HOW TO DIAGNOSE:
  1. docker-compose logs backend
     Look for errors during the npm install step.
  2. Check if package.json exists in the backend folder.

HOW TO FIX:
  Option A: Rebuild the container.
    docker-compose down
    docker-compose up --build

  Option B: Clear node_modules and rebuild.
    docker-compose down -v
    Remove node_modules folder from your laptop if it exists
    docker-compose up

HOW TO AVOID IN FUTURE:
  Always use the anonymous volume for node_modules:
    volumes:
      - ./backend:/app
      - /app/node_modules    ← This line is critical
  This prevents the container's Linux node_modules from being overwritten
  by the Windows node_modules on your laptop.

INTERVIEW EXPLANATION:
  When mounting a host directory into a container using bind mounts,
  the mount overwrites the container's directory contents including
  node_modules. Since Node modules compiled on Windows are not compatible
  with Linux containers, we use an anonymous volume on /app/node_modules
  to shield that specific subdirectory from the bind mount.

================================================================================
# ERROR 004 — Container Unhealthy
================================================================================

ERROR MESSAGE:
  dependency failed to start: container tracksphere-db is unhealthy

ROOT CAUSE:
  The database container started but its healthcheck is failing.
  PostgreSQL did not boot correctly.

HOW TO DIAGNOSE:
  1. docker-compose logs db
     Look for error messages from PostgreSQL.
  2. docker inspect tracksphere-db
     Look for the Health section to see healthcheck results.

HOW TO FIX:
  Option A: Check environment variables.
    Make sure POSTGRES_USER, POSTGRES_PASSWORD, POSTGRES_DB are correct.
  Option B: Delete volume and restart (if data is corrupted).
    docker-compose down -v
    docker-compose up
    ⚠️ This deletes all database data.

HOW TO AVOID IN FUTURE:
  Never forcefully kill the database container while it is writing.
  Always use docker-compose down to shut down gracefully.

================================================================================
# ERROR 005 — Permission Denied on Volume
================================================================================

ERROR MESSAGE:
  FATAL: data directory "/var/lib/postgresql/data" has wrong ownership

ROOT CAUSE:
  The pg_data volume was created with wrong permissions.
  This can happen if you ran the container as root first and then changed.

HOW TO FIX:
  docker-compose down -v    ← Deletes the volume (and data!)
  docker-compose up         ← Recreates with correct permissions

HOW TO AVOID:
  Do not manually modify files inside the Docker volume folder.
  Let PostgreSQL manage its own data directory.
