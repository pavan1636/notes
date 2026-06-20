# CONCEPT 023 — What is a Multi-Stage Dockerfile?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WHAT IS IT?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Multi-stage Docker builds use multiple FROM statements in one Dockerfile
to separate the build environment from the final runtime. This produces
smaller, more secure container images.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SIMPLE ANALOGY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Think of a restaurant kitchen:
  Stage 1 (Prep Kitchen/Builder) = You chop vegetables, peel potatoes,
    wash the meat. Trash, dirty water, and tools scattered everywhere.
  Stage 2 (Final Plate/Runner) = You take ONLY the clean cooked meal
    and place it on a clean plate. The customer receives the plate,
    not the messy prep kitchen.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
3 KEY FACTS TO REMEMBER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  1. Builder stage installs ALL dependencies and compiles the app
  2. Runner stage copies ONLY the compiled output (no source code, no dev tools)
  3. Final image can be 90% smaller than a single-stage build

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
HOW IT WORKS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Each FROM instruction starts a fresh build stage.
  You name stages with AS <name> and copy files with COPY --from=<name>:

  Stage 1 (Builder):
    FROM node:18-alpine AS builder
    WORKDIR /app
    COPY package*.json ./
    RUN npm install
    COPY . .
    RUN npm run build          ← Compiles React into /app/dist

  Stage 2 (Runner):
    FROM nginx:alpine
    COPY --from=builder /app/dist /usr/share/nginx/html
    USER nginx                 ← Runs as non-root for security
    EXPOSE 80
    CMD ["nginx", "-g", "daemon off;"]

  Result: Final image has ONLY nginx + compiled files. No Node.js,
  no npm, no source code, no dev dependencies.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DIAGRAM
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  STAGE 1: BUILDER (node:18-alpine)
  ├── Copies source code
  ├── Installs devDependencies & packages
  └── Compiles files (React build -> /dist)
            │
            ▼ (COPY --from=builder /app/dist /usr/share/nginx/html)
  STAGE 2: RUNNER (nginx:alpine)
  ├── Minimal base image
  ├── Serves pre-built assets
  └── Runs under non-privileged USER

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
IN OUR PROJECT (TrackSphere.fit)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Backend:  tracksphere/backend/Dockerfile
            Builder: node:18-alpine → Runner: node:18-alpine (USER node)
  Frontend: tracksphere/frontend/Dockerfile
            Builder: node:18-alpine → Runner: nginx:alpine (USER nginx)
  Benefit:  Frontend image dropped from ~1GB to ~30MB

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
INTERVIEW ANSWER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
"For production readiness, I implemented multi-stage Docker builds.
By separating the compilation environment from the runtime, we
ensured that development tools, source files, and heavy package
managers never reach production. This reduced our image size by
90%, minimized the container attack surface, and increased
deployment speed to our EKS cluster."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
COMMON MISTAKES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
❌ Copying /app instead of /app/dist to the runner stage
✅ This pulls in dev source code and tests. Only copy build output.

❌ Running the final container as root user
✅ This exposes the host to container-escape vulnerabilities.
   Always use USER node or USER nginx.

❌ Not clearing package manager caches in the runner stage
✅ Installing packages in the runner without clearing caches
   inflates the final image size unnecessarily.
