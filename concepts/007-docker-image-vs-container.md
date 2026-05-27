# CONCEPT 007 — Docker Image vs Container

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WHAT IS IT?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Image   = A static blueprint stored on disk (the recipe)
Container = The running result of that blueprint (the baked cake)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SIMPLE ANALOGY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  IMAGE     = Recipe card
              → Written instructions on paper
              → Sitting in your cookbook
              → Does nothing by itself

  CONTAINER = Baked cake
              → You followed the recipe
              → The actual cake sitting on your table
              → You can eat it (use it), share it, or throw it away

  KEY POINT:
  One recipe card → bake as many IDENTICAL cakes as you want
  One Docker image → run as many IDENTICAL containers as you want

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
3 KEY FACTS TO REMEMBER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
1. Image is READ-ONLY and static — it never changes after build
2. Container is a LIVE running process — it starts, runs, stops
3. Deleting a container does NOT delete the image
   You can always recreate a container from the image

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DIAGRAM
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  ┌──────────────────────────────────────┐
  │         DOCKER IMAGE                 │
  │         (recipe card)                │
  │                                      │
  │  Layer 1: Alpine Linux               │
  │  Layer 2: Node.js 20                 │
  │  Layer 3: npm packages installed     │
  │  Layer 4: Your application code      │
  │                                      │
  │  Stored on disk. Static. Read-only.  │
  └────────────────────┬─────────────────┘
                       │
              docker run (follow the recipe)
                       │
          ┌────────────┴────────────┐
          ▼            ▼            ▼
  ┌───────────┐ ┌───────────┐ ┌───────────┐
  │CONTAINER 1│ │CONTAINER 2│ │CONTAINER 3│
  │ Running   │ │ Running   │ │ Running   │
  │ Port 5000 │ │ Port 5001 │ │ Port 5002 │
  └───────────┘ └───────────┘ └───────────┘
  (3 identical containers from 1 image — this is scaling!)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
IMAGE vs CONTAINER — SIDE BY SIDE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  IMAGE                          CONTAINER
  ─────────────────────────      ─────────────────────────
  Stored on disk                 Running in memory
  Static / read-only             Dynamic / running
  Like a recipe card             Like the baked cake
  Created by: docker build       Created by: docker run
  Listed by:  docker images      Listed by:  docker ps
  Deleted by: docker rmi         Deleted by: docker rm
  Shared via: Docker Hub         Lives on: your machine

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
HOW IMAGES ARE BUILT IN LAYERS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Each line in a Dockerfile = one layer
  Layers are CACHED after first build

  FROM node:20-alpine    ← Layer 1 (downloaded once, cached forever)
  WORKDIR /app           ← Layer 2 (cached)
  COPY package.json .    ← Layer 3 (cached unless package.json changes)
  RUN npm install        ← Layer 4 (cached unless package.json changes)
  COPY . .               ← Layer 5 (rebuilds every time you change code)
  CMD ["node","app.js"]  ← Layer 6

  WHY THIS MATTERS:
  If you only changed app.js → Layers 1-4 served from cache → FAST build
  If you changed package.json → All layers from 3 onwards rebuild → SLOW

  LESSON: Put rarely-changing things at TOP of Dockerfile

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
INTERVIEW ANSWER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
"A Docker image is an immutable, read-only template containing the
application code, runtime, libraries, and configuration. It is built
from a Dockerfile and stored on disk. A container is a running instance
of that image — a live process in memory. One image can spawn multiple
identical containers, which is how horizontal scaling works. Deleting
a container does not delete the image."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
COMMON MISTAKE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
❌ Confusing: "I deleted the container so the image is gone"
✅ Image and container are separate things.
   docker rm  → removes the container (image stays)
   docker rmi → removes the image itself
