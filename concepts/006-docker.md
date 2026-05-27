# CONCEPT 006 — What is Docker?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WHAT IS IT?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Docker is a tool that packages your application and everything it needs
into a portable container that runs identically on every machine.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
THE PROBLEM IT SOLVES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Developer A (Windows, Node 20) → App works ✅
  Developer B (Mac, Node 18)     → App crashes ❌
  Server (Linux, Node 16)        → App crashes ❌

  This is called "works on my machine" problem.
  Docker makes the environment IDENTICAL everywhere.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SIMPLE ANALOGY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Before shipping containers:
    Loading a ship = irregular shapes, different sizes = CHAOS
    Items get damaged, loading takes forever

  After shipping containers:
    Everything fits into the SAME standard metal box
    Same crane lifts it, same ship carries it, same truck delivers it
    PREDICTABLE. RELIABLE. FAST.

  Docker = The standard metal shipping container for software
  Your app + its dependencies = the items packed inside
  Any computer = any ship

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
3 KEY FACTS TO REMEMBER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
1. Docker packages: your code + runtime + libraries + OS layer
2. The container runs the SAME on Windows, Mac, Linux, AWS, Azure
3. Containers are ISOLATED from each other (one crash doesn't affect others)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DIAGRAM
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  WITHOUT DOCKER:
  ──────────────────────────────────────────────
  Your Laptop    Colleague Mac    AWS Server
  Node.js v20    Node.js v18 ❌   Node.js v16 ❌
  PG 15          PG 13       ❌   PG 12       ❌
  Works ✅        Breaks ❌        Breaks ❌

  WITH DOCKER:
  ──────────────────────────────────────────────
  ┌─────────────────────────────┐
  │  DOCKER CONTAINER           │
  │  Node.js v20 (exact)        │
  │  PostgreSQL 15 (exact)      │
  │  Your code (exact)          │
  │  All settings (exact)       │
  └─────────────────────────────┘
       │          │          │
       ▼          ▼          ▼
  Your Laptop  Colleague   AWS Server
  Works ✅     Works ✅     Works ✅

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WITHOUT vs WITH DOCKER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  WITHOUT:                       WITH:
  Install Node.js manually       docker-compose up
  Install PostgreSQL manually    (that's it)
  Set env variables manually
  Pray it works
  Debug for 2 hours when it doesn't

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WHY DOCKER MATTERS FOR DEVOPS JOBS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Every company uses Docker: Google, Stripe, Meta, AWS, Accenture
  Foundation for Kubernetes (next level)
  Used in CI/CD pipelines to build and test consistently
  Interviewers ALWAYS ask about it

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
INTERVIEW ANSWER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
"Docker is a containerisation platform that solves the
'works on my machine' problem. It packages an application along
with its runtime, libraries, and configuration into a container
that runs identically across all environments. In my project I
containerised a 3-tier application (React, Node.js, PostgreSQL)
using Docker Compose for local orchestration."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
COMMON MISTAKE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
❌ Thinking Docker is only for production
✅ Docker is used in development, testing, CI/CD, AND production
