# 🎯 Master Interview Notes — Pavan
# Goal: DevOps / SRE / Cloud Engineer — Ireland
# These are the exact answers to give in interviews

================================================================================
# TOPIC 1: FULL-STACK ARCHITECTURE
================================================================================

Q: Can you explain a 3-tier architecture?
A: A 3-tier architecture separates an application into three layers:
   Tier 1 (Presentation) = Frontend — what the user sees (React)
   Tier 2 (Application)  = Backend  — business logic (Node.js/Express)
   Tier 3 (Data)         = Database — permanent storage (PostgreSQL)
   Each tier only talks to its adjacent tier.
   The frontend never directly queries the database.
   All data access goes through the backend API.

Q: What is the difference between frontend and backend?
A: Frontend runs in the user's browser — it is what you see and click.
   Backend runs on a server — it is invisible and processes requests.
   Frontend has no memory and cannot store data permanently.
   Backend validates data, applies business logic, and talks to the database.

Q: What is a REST API?
A: REST API is a set of rules for how clients communicate with servers.
   It uses HTTP methods:
   GET    → retrieve data
   POST   → create new data
   PUT    → update existing data
   DELETE → remove data
   Each action maps to a URL endpoint like /api/metrics.

================================================================================
# TOPIC 2: DOCKER
================================================================================

Q: What problem does Docker solve?
A: Docker solves the "works on my machine" problem.
   Without Docker, applications behave differently across computers
   because of different OS versions, software versions, and configurations.
   Docker packages the app and all its dependencies into a container
   that runs identically on every machine.

Q: What is the difference between a Docker image and a container?
A: An image is a static blueprint — like a recipe card.
   It sits on disk and contains instructions to build the application.
   A container is the running instance — like the actual baked cake.
   You create a container by running an image.
   One image can run as many identical containers as needed.

Q: What is a Dockerfile?
A: A Dockerfile is a text file containing instructions to build a Docker image.
   Each line is one instruction.
   FROM sets the base image.
   COPY copies files into the image.
   RUN executes commands during build.
   CMD defines what runs when the container starts.

Q: What is the difference between CMD and ENTRYPOINT in a Dockerfile?
A: CMD provides default arguments that can be overridden at runtime.
   ENTRYPOINT defines the main executable that always runs.
   Combined, ENTRYPOINT is the command and CMD provides its default arguments.

Q: How do you reduce Docker image size?
A: Use Alpine Linux base images instead of Ubuntu.
   Use multi-stage builds — build in one stage, copy only the output to another.
   Avoid installing unnecessary packages.
   Clean up cache after RUN commands using --no-cache.

================================================================================
# TOPIC 3: DOCKER COMPOSE
================================================================================

Q: What is Docker Compose and why do we use it?
A: Docker Compose is a tool for defining and running multi-container Docker
   applications. It uses a YAML file to configure all services.
   With one command (docker-compose up) it starts all containers in the
   correct order with all correct settings.
   We use it for local development because our app has 3 containers
   (frontend, backend, database) that must all run together and communicate.

Q: What is the difference between a Dockerfile and docker-compose.yml? Why do we need both?
A: A Dockerfile builds a single, custom container image from source code (e.g. compiling our React frontend or setting up Node.js runtimes).
   A docker-compose.yml is an orchestrator that coordinates and runs multiple container images together (managing networks, volumes, ports, and start order).
   We need Dockerfiles for our custom frontend and backend code because Docker Compose needs a recipe card to compile and package them before it can run them. We don't need a Dockerfile for PostgreSQL because we use the official pre-built image directly in compose.

Q: How do containers communicate in Docker Compose?
A: Docker Compose creates a private bridge network for all services.
   Each service gets the service name as its DNS hostname.
   Containers find each other using these names.
   Example: backend connects to database using hostname "db".
   Docker's internal DNS resolves "db" to the correct container IP.

Q: What is the difference between ports and expose in Docker Compose?
A: ports maps a container port to the host machine:
     "5000:5000" means laptop port 5000 → container port 5000.
     This makes the service accessible from outside Docker.
   expose only makes a port accessible to other containers on the same
   Docker network — not to the host machine.

Q: Why do we use volumes in Docker Compose?
A: Containers are stateless — data is lost when they are deleted.
   Volumes persist data outside the container on the host machine.
   For PostgreSQL we use a named volume so database data survives restarts.
   For development we use bind mounts so code changes appear instantly
   inside containers without rebuilding (hot reload).

Q: What is a healthcheck in Docker Compose?
A: A healthcheck is a command Docker runs periodically inside a container
   to verify it is genuinely ready to accept connections.
   For PostgreSQL we use pg_isready.
   Combined with depends_on and condition: service_healthy it ensures
   the backend only starts after the database is truly ready.
   Without it, the backend starts too early and crashes with connection refused.

Q: Why does the backend use DB_HOST=db instead of localhost?
A: Inside a container, localhost refers to that container itself.
   The database is in a different container.
   Docker Compose creates an internal DNS where service names resolve
   to the correct container IPs.
   So using "db" as the hostname routes to the database container correctly.

Q: Why does the React frontend use VITE_API_URL=http://localhost:5000
   instead of http://backend:5000?
A: React code runs in the user's browser, not inside Docker.
   The browser uses the host machine's network.
   From the browser, the backend is reachable at localhost:5000
   because Docker maps the container port 5000 to the host port 5000.
   The hostname "backend" only exists inside Docker's internal network.
   A browser cannot resolve Docker internal DNS names.

Q: What does restart: always do?
A: It tells Docker to automatically restart the container if it crashes
   or the host machine reboots.
   This implements self-healing infrastructure — a core SRE principle.
   Without it, a crash at 3am means the service stays down until morning.

================================================================================
# TOPIC 4: NETWORKING
================================================================================

Q: What is a Docker bridge network?
A: A bridge network is Docker's default network type.
   It creates a virtual switch on the host machine.
   All containers connected to it can communicate using their service names.
   Traffic between containers stays inside this private network.
   Only explicitly mapped ports are accessible from outside.

Q: What is port mapping in Docker?
A: Port mapping connects a port on the host machine to a port inside
   the container.
   Format: "HOST_PORT:CONTAINER_PORT"
   Example: "5000:5000" — host port 5000 maps to container port 5000.
   Without port mapping the container is running but unreachable from outside.

================================================================================
# TOPIC 5: VOLUMES
================================================================================

Q: What types of Docker volumes are there?
A: Named volumes: Docker manages the storage location.
     Used for databases to persist data permanently.
   Bind mounts: You specify a host folder to map into the container.
     Used in development for hot-reloading code.
   Anonymous volumes: No name, Docker manages it.
     Used to protect specific container folders from being overwritten
     by bind mounts (like node_modules).

================================================================================
# TOPIC 6: SRE CONCEPTS
================================================================================

Q: What is self-healing infrastructure?
A: Systems that automatically recover from failures without human intervention.
   In Docker Compose: restart: always restarts crashed containers.
   In Kubernetes: deployments automatically replace failed pods.
   In AWS: Auto Scaling Groups replace failed EC2 instances.

Q: What is a readiness probe vs liveness probe in Kubernetes?
A: Liveness probe: Is the container alive? If no, restart it.
   Readiness probe: Is the container ready to receive traffic?
   If not ready, remove it from the load balancer pool.

Q: What is meant by idempotent operations?
A: An operation that produces the same result no matter how many times you run it.
   Example: Our backend uses INSERT ... ON CONFLICT DO UPDATE (upsert).
   Running it multiple times with the same data does not create duplicates.
   This is critical in DevOps for safe automation and retries.

================================================================================
# TOPIC 7: POSTGRES SPECIFIC
================================================================================

Q: What is pg_isready?
A: pg_isready is a PostgreSQL utility that checks if the database server
   is ready to accept connections.
   Returns exit code 0 (healthy) or non-zero (not ready).
   Used in Docker healthchecks to verify PostgreSQL is fully booted.

Q: What is a database transaction and why is it important in DevOps?
A: A transaction is a group of operations that all succeed or all fail together.
   In our CSV upload: we wrap all INSERT statements in BEGIN/COMMIT.
   If any row fails, we ROLLBACK all changes.
   This ensures data integrity — no partial uploads corrupt the database.
