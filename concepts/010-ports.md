# CONCEPT 010 — What are Ports?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WHAT IS IT?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
A port is a numbered door on a computer or container.
Applications listen on specific port numbers for incoming requests.
Port mapping connects a door on your laptop to a door on the container.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SIMPLE ANALOGY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Think of an office building:
  Building       = Your computer
  Apartments     = Applications running on the computer
  Apartment doors = Ports (numbered entrances)

  Apartment 5173 = React Frontend
  Apartment 5000 = Node.js Backend
  Apartment 5432 = PostgreSQL Database

  Visitor (browser) must knock on the RIGHT door.
  Wrong door = no answer.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
THE FORMAT — ALWAYS REMEMBER THIS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  "HOST_PORT : CONTAINER_PORT"
   (your laptop) : (inside Docker)

  Example:  "5000:5000"
    Your laptop port 5000  →  Container port 5000

  Example:  "8080:5000"
    Your laptop port 8080  →  Container port 5000
    (Container internally uses 5000, but you access it at 8080)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
3 KEY FACTS TO REMEMBER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
1. Without port mapping: container runs but nobody can reach it
2. Port mapping: opens a door FROM your laptop INTO the container
3. Containers on the same Docker network talk to each other
   WITHOUT port mapping (internal network handles it)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DIAGRAM
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  YOUR LAPTOP (outside Docker)
  ┌────────────────────────────────────────────┐
  │                                            │
  │  Browser goes to localhost:5173            │
  │                  │                         │
  │   port mapping   │  "5173:5173"            │
  └──────────────────┼─────────────────────────┘
                     │ traffic passes through
  ┌──────────────────┼─────────────────────────┐
  │  DOCKER WORLD    │                         │
  │                  ▼                         │
  │  ┌────────────────────┐                    │
  │  │ FRONTEND CONTAINER │                    │
  │  │ Internal port 5173 │                    │
  │  └────────────────────┘                    │
  │                                            │
  │  Browser goes to localhost:5000            │
  │                  │                         │
  └──────────────────┼─────────────────────────┘
                     │ port mapping "5000:5000"
  ┌──────────────────┼─────────────────────────┐
  │  DOCKER WORLD    │                         │
  │                  ▼                         │
  │  ┌────────────────────┐                    │
  │  │ BACKEND CONTAINER  │                    │
  │  │ Internal port 5000 │                    │
  │  └────────────────────┘                    │
  │            │                               │
  │  backend connects to db:5432               │
  │  (NO port mapping needed — same network)   │
  │            ▼                               │
  │  ┌────────────────────┐                    │
  │  │ DATABASE CONTAINER │                    │
  │  │ Internal port 5432 │                    │
  │  └────────────────────┘                    │
  └────────────────────────────────────────────┘

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
PORTS vs EXPOSE IN DOCKER COMPOSE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  ports:
    - "5000:5000"
  → Opens the door for EVERYONE
  → Your browser, external tools, AND other containers can reach it

  expose:
    - "5432"
  → Opens the door for INTERNAL containers only
  → Your browser CANNOT reach it
  → Other containers on same network CAN

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
OUR PROJECT PORTS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  5173  → Frontend  → Open browser: http://localhost:5173
  5000  → Backend   → Test API:     http://localhost:5000/api/health
  5432  → Database  → DBeaver/pgAdmin can connect on this port

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
INTERVIEW ANSWER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
"Port mapping in Docker connects a port on the host machine to a port
inside the container. The format is HOST:CONTAINER. Without port mapping
a container is running but completely unreachable from outside. Containers
on the same Docker network can communicate without port mapping using
their service names and internal ports. In production we do NOT expose
database ports to the internet — databases stay in private subnets."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
COMMON MISTAKE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
❌ Thinking containers need port mapping to talk to EACH OTHER
✅ Containers on the same Docker network find each other by service name.
   Port mapping is only needed to reach containers FROM your laptop/browser.
