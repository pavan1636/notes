# ⚡ Important Commands Reference — Pavan
# All commands you need — organised by tool

================================================================================
# DOCKER COMPOSE COMMANDS
================================================================================

docker-compose up
  → Start all containers. Shows logs in terminal.
  → Run this first time to see what is happening.

docker-compose up -d
  → Start all containers in BACKGROUND (detached mode).
  → Terminal is free to use for other commands.

docker-compose down
  → Stop and remove all containers and networks.
  → Data in named volumes is PRESERVED.

docker-compose down -v
  → Stop containers AND delete named volumes.
  → ⚠️ WARNING: This DELETES all database data permanently.

docker-compose ps
  → Show status of all containers.
  → See if they are running, stopped, or unhealthy.

docker-compose logs
  → Show logs from all containers.

docker-compose logs -f
  → Follow/tail logs in real time (like tail -f).

docker-compose logs backend
  → Show logs from ONLY the backend container.

docker-compose logs -f db
  → Follow logs from only the database container.

docker-compose restart backend
  → Restart only the backend container without stopping others.

docker-compose build
  → Rebuild images (needed when you change a Dockerfile).

docker-compose exec backend sh
  → Open a shell terminal INSIDE the backend container.
  → Useful for debugging.

docker-compose exec db psql -U postgres -d tracksphere
  → Open PostgreSQL terminal inside the database container.
  → Run SQL queries directly.

================================================================================
# DOCKER COMMANDS
================================================================================

docker ps
  → List all RUNNING containers.

docker ps -a
  → List ALL containers (including stopped ones).

docker images
  → List all downloaded Docker images.

docker image prune
  → Remove unused images to free disk space.

docker volume ls
  → List all volumes.

docker volume inspect pg_data
  → See details about a specific volume (where it is stored).

docker network ls
  → List all Docker networks.

docker inspect tracksphere-backend
  → Show detailed config of a specific container.

docker logs tracksphere-backend
  → Show logs of a specific container by name.

docker logs -f tracksphere-backend
  → Follow logs of a container in real time.

docker exec -it tracksphere-backend sh
  → Open interactive shell inside a running container.

docker stop tracksphere-backend
  → Gracefully stop a specific container.

docker rm tracksphere-backend
  → Remove a stopped container.

docker rmi node:20-alpine
  → Remove a specific image.

================================================================================
# POSTGRESQL COMMANDS (Inside Container)
================================================================================

# First get into the database container:
docker-compose exec db psql -U postgres -d tracksphere

# Then inside psql:
\l                          → List all databases
\c tracksphere              → Connect to tracksphere database
\dt                         → List all tables
\d health_metrics           → Describe the health_metrics table
SELECT * FROM health_metrics; → See all stored data
SELECT COUNT(*) FROM health_metrics; → Count rows
\q                          → Quit psql

================================================================================
# GIT COMMANDS (For reference)
================================================================================

git init                    → Initialise a git repository
git add .                   → Stage all changes
git commit -m "message"     → Commit with a message
git push origin main        → Push to GitHub
git status                  → See what files are changed
git log --oneline           → See commit history (short)
git branch                  → List branches
git checkout -b feature/x   → Create and switch to new branch

================================================================================
# LINUX / BASH COMMANDS (For reference)
================================================================================

ls -la                      → List files with permissions
pwd                         → Show current directory
cd /path/to/folder          → Change directory
mkdir -p folder/subfolder   → Create nested directories
cat filename                → Show file contents
tail -f /var/log/app.log    → Follow log file in real time
grep "ERROR" app.log        → Search for ERROR in log file
curl http://localhost:5000/api/health → Test an API endpoint
chmod +x script.sh          → Make a bash script executable
./script.sh                 → Run a bash script

================================================================================
# TESTING API ENDPOINTS (Curl commands)
================================================================================

# Test backend health:
curl http://localhost:5000/api/health

# Get all metrics:
curl http://localhost:5000/api/metrics

# Save a metric (POST):
curl -X POST http://localhost:5000/api/metrics \
  -H "Content-Type: application/json" \
  -d '{"date":"2026-05-23","steps":8500,"water_ml":2000,"calories":2200,"sleep_hours":7.5,"focus_hours":6}'

# Get insights:
curl http://localhost:5000/api/insights

# Test chat:
curl -X POST http://localhost:5000/api/chat \
  -H "Content-Type: application/json" \
  -d '{"message":"What was my best sleep week?"}'
