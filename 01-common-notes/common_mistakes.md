# 🔴 Common Mistakes — DevOps Beginners
# Learn from mistakes BEFORE making them

================================================================================
# DOCKER MISTAKES
================================================================================

MISTAKE: Using DB_HOST=localhost for database connection
WHY IT FAILS: localhost inside a container = that container itself
FIX: Use the service name: DB_HOST=db

MISTAKE: Not using volumes for PostgreSQL
WHY IT FAILS: All database data is wiped when container is stopped
FIX: Always declare: - pg_data:/var/lib/postgresql/data

MISTAKE: Starting backend before database is ready
WHY IT FAILS: Backend crashes with "Connection refused"
FIX: Use healthcheck on db + depends_on with condition: service_healthy

MISTAKE: Using node_modules from Windows on Linux container
WHY IT FAILS: Windows and Linux compile native modules differently
FIX: Use anonymous volume: - /app/node_modules

MISTAKE: Storing secrets in docker-compose.yml and committing to Git
WHY IT FAILS: Passwords exposed on GitHub
FIX: Use .env file and add .env to .gitignore

MISTAKE: Using "latest" tag for images
WHY IT FAILS: Image changes unexpectedly, breaks builds
FIX: Pin versions: postgres:15-alpine not postgres:latest

MISTAKE: Running containers as root
WHY IT FAILS: Security risk — attacker gets root access
FIX: Add USER instruction in Dockerfile with non-root user

MISTAKE: Not using .dockerignore
WHY IT FAILS: COPY . . copies node_modules (500MB) into image
FIX: Create .dockerignore with node_modules and .git

================================================================================
# DOCKER COMPOSE MISTAKES
================================================================================

MISTAKE: docker-compose down -v when you want to keep data
WHY IT FAILS: -v flag deletes named volumes = database gone
FIX: Use docker-compose down (without -v) to preserve data

MISTAKE: Forgetting to declare volumes at bottom of docker-compose.yml
WHY IT FAILS: Docker refuses to create the volume
FIX: Always declare at the end:
  volumes:
    pg_data:

MISTAKE: Not defining a custom network
WHY IT FAILS: Services may not reliably find each other
FIX: Define tracksphere-net and attach all services to it

MISTAKE: Using expose instead of ports for services needed by browser
WHY IT FAILS: expose only works container-to-container, not browser
FIX: Use ports for anything your browser or external tools need

================================================================================
# GIT MISTAKES
================================================================================

MISTAKE: Committing .env files to Git
WHY IT FAILS: Passwords and API keys are exposed publicly
FIX: Add .env to .gitignore before first commit

MISTAKE: Committing node_modules to Git
WHY IT FAILS: node_modules is 200MB+ and shouldn't be versioned
FIX: Add node_modules/ to .gitignore

MISTAKE: Pushing directly to main branch
WHY IT FAILS: No code review, breaks production directly
FIX: Create feature branches, open Pull Requests

MISTAKE: Unclear commit messages like "fix" or "update"
WHY IT FAILS: Cannot understand history of changes
FIX: Write clear messages: "fix: resolve database connection race condition"

================================================================================
# NETWORKING MISTAKES
================================================================================

MISTAKE: Hardcoding IP addresses instead of hostnames
WHY IT FAILS: Container IPs change on every docker-compose up
FIX: Always use service names (Docker DNS handles resolution)

MISTAKE: Exposing database port 5432 publicly in production
WHY IT FAILS: Anyone on the internet can try to connect to your database
FIX: Keep database in private subnet, no public port mapping in production

================================================================================
# ENVIRONMENT VARIABLE MISTAKES
================================================================================

MISTAKE: Hardcoding passwords in code
WHY IT FAILS: Passwords committed to Git, security breach
FIX: Use environment variables, read with process.env.DB_PASSWORD

MISTAKE: Not providing .env.example file
WHY IT FAILS: New developers don't know what variables are needed
FIX: Always include .env.example with placeholder values (not real secrets)
