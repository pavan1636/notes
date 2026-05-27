# CONCEPT 008 — What is a Dockerfile?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WHAT IS IT?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
A Dockerfile is a plain text file containing step-by-step instructions
for Docker to build an image of your application.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SIMPLE ANALOGY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Dockerfile = A recipe card YOU write for Docker

  "Dear Docker, here is how to build my application:
   1. Start with Node.js 20 on Alpine Linux
   2. Go into the /app folder
   3. Copy my package list
   4. Install all packages
   5. Copy my code
   6. When someone runs this, start with: node src/app.js"

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
EVERY DOCKERFILE INSTRUCTION EXPLAINED
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

FROM node:20-alpine
  → WHAT: Choose the starting base image
  → WHY:  You don't build from zero. You start from an existing image.
  → node:20-alpine = Node.js 20 + Alpine Linux (tiny 5MB OS)
  → Alternative: node:20 = Node.js + Ubuntu (300MB — much bigger)

WORKDIR /app
  → WHAT: Sets the working directory inside the container
  → WHY:  All future commands run from this folder
  → Like: mkdir /app && cd /app combined in one command
  → Without it: files go to root / folder (messy)

COPY package.json .
  → WHAT: Copies one file from your laptop to the container
  → WHY:  We copy package.json BEFORE the rest of code
  → REASON: So Docker can cache the npm install layer
  → The . means "paste it here" (current WORKDIR = /app)

RUN npm install
  → WHAT: Executes a command DURING image build
  → WHY:  Installs all Node.js packages listed in package.json
  → This runs ONCE when building — not when container starts
  → Result: /app/node_modules folder created inside image

COPY . .
  → WHAT: Copy ALL remaining files from laptop to container
  → First . = everything on your laptop (current folder)
  → Second . = paste into /app inside the container
  → Runs AFTER npm install so changing code doesn't re-trigger install

EXPOSE 5000
  → WHAT: Documents which port this app uses
  → WHY:  Just a label for humans and tools — does NOT open the port
  → Actual port opening happens in docker-compose.yml ports section

CMD ["node", "src/app.js"]
  → WHAT: The command that runs when the container STARTS
  → WHY:  Tells Docker how to start the application
  → Only ONE CMD allowed per Dockerfile
  → JSON array format is preferred (no shell interpretation issues)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DIAGRAM — HOW DOCKERFILE BUILDS AN IMAGE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  YOUR LAPTOP                    DOCKER IMAGE (being built)
  ┌─────────────────┐            ┌──────────────────────────┐
  │  Dockerfile     │            │                          │
  │                 │            │  Layer 1: Alpine Linux   │
  │  FROM node:20   │──builds──▶ │  Layer 2: Node.js 20     │
  │  WORKDIR /app   │            │  Layer 3: /app created   │
  │  COPY pkg.json  │            │  Layer 4: package.json   │
  │  RUN npm install│            │  Layer 5: node_modules   │
  │  COPY . .       │            │  Layer 6: your code      │
  │  CMD [...]      │            │  Layer 7: start command  │
  └─────────────────┘            └──────────────────────────┘
                                           │
                                      docker run
                                           │
                                           ▼
                                  ┌─────────────────┐
                                  │   CONTAINER     │
                                  │   (Running!)    │
                                  │   Port: 5000    │
                                  └─────────────────┘

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
IMPORTANT: RUN vs CMD
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  RUN npm install
    → Runs DURING BUILD (when creating the image)
    → Used for: installing packages, creating folders, setup tasks

  CMD ["node", "src/app.js"]
    → Runs when CONTAINER STARTS (after image is built)
    → Used for: starting the application

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
INTERVIEW ANSWER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
"A Dockerfile is a text file with instructions to build a Docker image.
Each instruction creates a layer in the image. FROM sets the base image,
WORKDIR sets the working directory, COPY copies files, RUN executes
commands during the build, and CMD defines the startup command.
Docker caches each layer so unchanged layers are reused, making
subsequent builds faster. In production we use multi-stage Dockerfiles
to keep the final image small and secure."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
COMMON MISTAKES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
❌ Putting COPY . . before RUN npm install
   (breaks layer caching — every code change triggers full npm install)
✅ Always: COPY package.json → RUN npm install → COPY . .

❌ No .dockerignore file
   (COPY . . copies node_modules, .env, .git — makes image huge and insecure)
✅ Create .dockerignore:
   node_modules
   .env
   .git
   *.log
