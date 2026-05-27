# 🐳 Multi-Stage Dockerfile
# Phase 2: Production Dockerfiles

================================================================================
# 1. WHAT IS IT?
================================================================================
Multi-stage Docker builds allow you to use multiple `FROM` statements in a single `Dockerfile` to separate the compiler/build environment from the final execution runner, resulting in smaller, highly secure container images.

================================================================================
# 2. SIMPLE ANALOGY
================================================================================
Think of a professional restaurant kitchen:
* **Stage 1 (Prep Kitchen/Builder)**: You chop vegetables, peel potatoes, and wash the raw meat. There is trash, dirty water, and tools scattered everywhere.
* **Stage 2 (Final Plate/Runner)**: You take only the clean, cooked meal and place it on a clean plate. You discard all the peelings, dirty water, and prep tools. The customer only receives the clean plate (the runner), not the messy prep kitchen (the builder).

================================================================================
# 3. WHY WE USE IT
================================================================================
* **Minimized Image Size**: Final runner images only copy production requirements, reducing image footprint by up to 90% (e.g. from 1GB down to 100MB).
* **Enhanced Security (Hardening)**: Development packages, compilers, and vulnerability-prone build dependencies are kept out of the production environment.
* **Faster Deployment**: Smaller image sizes mean faster uploads/downloads to registries like AWS ECR, speeding up Kubernetes rolling updates.

================================================================================
# 4. HOW IT WORKS
================================================================================
Each `FROM` instruction starts a fresh build stage. You can name these stages using `AS <name>` and copy files from previous stages using `COPY --from=<name>`:
1. **Builder Stage**: Copies source files, installs all dependencies (including devDependencies), and builds/transpiles the app.
2. **Runner Stage**: Starts from a minimal base image (like Alpine Linux), creates a non-root user, copies only compiled binaries/static files, and runs the app.

================================================================================
# 5. DIAGRAM
================================================================================
```
  STAGE 1: BUILDER (node:18-alpine)
  ├── Copies source code
  ├── Installs devDependencies & packages
  └── Compiles files (e.g., React build -> /dist)
            │
            ▼ (COPY --from=builder /app/dist /usr/share/nginx/html)
  STAGE 2: RUNNER (nginx:alpine)
  ├── Minimal base image
  ├── Serves pre-built assets
  └── Runs under non-privileged USER
```

================================================================================
# 6. INTERVIEW ANSWER
================================================================================
> *"For production readiness, I implemented multi-stage Docker builds for our full-stack services. By segregating the compilation environments (node/npm build) from the runtime environments (nginx/node runner), we ensured that development tools, source files, and heavy package managers never reach production. This significantly reduced our image size, minimized our container attack surface, and increased deployment speed."*

================================================================================
# 7. COMMON MISTAKES
================================================================================
* **Copying all files instead of build output**: Accidentally copying `/app` instead of `/app/dist` or `/app/node_modules`, which pulls in dev source code and tests.
* **Not using non-root permissions**: Running the final container as root user, exposing the host system to potential container-escape vulnerabilities.
* **Failing to clean cache**: Installing packages in the runner stage without clearing package manager caches, which inflates the final image size.
