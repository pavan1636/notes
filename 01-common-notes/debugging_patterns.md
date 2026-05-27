# 🔍 Debugging Patterns — How to Think Like a DevOps Engineer
# When something breaks, follow these patterns

================================================================================
# THE DEBUGGING MINDSET
================================================================================

RULE 1: Read the error message FULLY before doing anything.
  Most beginners panic and randomly restart things.
  The error message tells you exactly what is wrong 80% of the time.

RULE 2: Check the LOGS first.
  docker-compose logs
  docker-compose logs <service-name>

RULE 3: Divide and conquer.
  Is it a Docker problem? A network problem? A code problem? A config problem?
  Isolate each layer.

RULE 4: Check the most recent change first.
  What did you change last? Start there.

RULE 5: Reproduce the error reliably before fixing.
  If you cannot reproduce it, you cannot confirm you fixed it.

================================================================================
# DEBUGGING DOCKER COMPOSE ISSUES
================================================================================

STEP 1: Is Docker Desktop running?
  Look for whale icon in system tray.
  If not running: open Docker Desktop first.

STEP 2: Are all containers running?
  docker-compose ps
  Look at STATUS column — should show "running" and "healthy"

STEP 3: What do the logs say?
  docker-compose logs
  docker-compose logs backend
  docker-compose logs db

STEP 4: Is the network created?
  docker network ls
  Look for tracksphere-net

STEP 5: Is the volume created?
  docker volume ls
  Look for tracksphere_pg_data

STEP 6: Can you reach the backend manually?
  curl http://localhost:5000/api/health
  If this works, backend is fine. Problem is frontend.
  If this fails, backend has an issue.

STEP 7: Can you get into the container?
  docker exec -it tracksphere-backend sh
  Check if files are there: ls /app
  Check if env vars are set: env | grep DB

================================================================================
# DEBUGGING API ISSUES
================================================================================

STEP 1: Test the specific endpoint:
  curl http://localhost:5000/api/metrics
  curl -X POST http://localhost:5000/api/metrics -H "Content-Type: application/json" -d '{}'

STEP 2: Check what error code you get:
  200 = success
  400 = bad request (you sent wrong data)
  404 = endpoint not found (wrong URL)
  500 = server error (bug in backend code)

STEP 3: Check backend logs when the request happens:
  docker-compose logs -f backend
  Then in another terminal send the request.
  Watch what logs appear.

================================================================================
# DEBUGGING DATABASE ISSUES
================================================================================

STEP 1: Is database healthy?
  docker-compose ps
  db container should show "healthy"

STEP 2: Connect directly to database:
  docker-compose exec db psql -U postgres -d tracksphere
  \dt                  → see if tables exist
  SELECT COUNT(*) FROM health_metrics;  → see if data is there

STEP 3: Check connection string:
  From backend container, env should show:
  DB_HOST=db
  DB_PORT=5432
  DB_USER=postgres
  DB_NAME=tracksphere

STEP 4: Test connection from backend container:
  docker exec -it tracksphere-backend sh
  Then inside: ping db   (should resolve)
  Or: node -e "const {Pool}=require('pg'); const p=new Pool({host:'db',user:'postgres',password:'postgres_secure_pass_123',database:'tracksphere'}); p.query('SELECT 1').then(()=>console.log('CONNECTED')).catch(e=>console.log(e))"

================================================================================
# HOW TO READ DOCKER LOGS
================================================================================

PATTERN: Look for keywords
  ERROR  → something failed
  WARN   → something is not ideal
  FATAL  → critical failure, container will exit
  INFO   → normal operational messages

  For PostgreSQL:
  "database system is ready to accept connections" → DB is up ✅
  "FATAL: password authentication failed"          → wrong password ❌
  "could not bind IPv4 address"                   → port conflict ❌

  For Node.js backend:
  "Express API server running on port 5000"        → server is up ✅
  "Connected to PostgreSQL successfully"           → DB connected ✅
  "ECONNREFUSED"                                   → cannot reach DB ❌
  "MODULE_NOT_FOUND"                               → npm install issue ❌
