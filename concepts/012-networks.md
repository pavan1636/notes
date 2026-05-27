# CONCEPT 012 — What are Docker Networks?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WHAT IS IT?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
A Docker network is a private virtual network that connects containers
so they can communicate with each other using service names as addresses.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SIMPLE ANALOGY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Docker Network = Office internal phone system

  Without the phone system:
    Staff shout across the building to communicate → chaos

  With the phone system:
    Press extension "db" → connects to the DB department
    Press extension "backend" → connects to the backend team
    No need to know the exact desk location (IP address)
    The switchboard handles routing for you

  Docker DNS = The office switchboard
  Service names = Extension numbers
  Containers = Staff members at their desks

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
3 KEY FACTS TO REMEMBER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
1. All containers on the SAME network can talk to each other
2. They use SERVICE NAMES as hostnames (not IP addresses)
3. Docker runs an internal DNS server that translates names to IPs

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
HOW DOCKER DNS WORKS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Backend container wants to connect to database:

  STEP 1: Backend code says: connect to host "db" port 5432
  STEP 2: Backend asks Docker DNS: "What is the IP of 'db'?"
  STEP 3: Docker DNS looks up: "db" = 172.18.0.2 (container IP)
  STEP 4: Backend connects to 172.18.0.2:5432
  STEP 5: Connection reaches database container ✅

  You never need to know the IP address.
  Docker manages IP assignment automatically.
  You just use the service name.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DIAGRAM
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  ╔══════════════════════════════════════════════════╗
  ║         tracksphere-net (Bridge Network)         ║
  ║         Docker's private virtual network         ║
  ║                                                  ║
  ║  ┌──────────┐   ┌──────────┐   ┌──────────┐     ║
  ║  │ frontend │   │ backend  │   │    db    │     ║
  ║  │          │   │          │   │          │     ║
  ║  │172.18.0.4│   │172.18.0.3│   │172.18.0.2│     ║
  ║  └──────────┘   └──────────┘   └──────────┘     ║
  ║                      │                          ║
  ║    backend calls "db:5432"                      ║
  ║    Docker DNS translates "db" → 172.18.0.2      ║
  ║    Connection reaches database ✅                ║
  ╚══════════════════════════════════════════════════╝
                         │
              Port mappings go OUTSIDE
                         │
  ┌──────────────────────────────────────────────────┐
  │  YOUR LAPTOP                                     │
  │  localhost:5173  → frontend container            │
  │  localhost:5000  → backend container             │
  │  localhost:5432  → database container            │
  └──────────────────────────────────────────────────┘

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WHY WE DEFINE A CUSTOM NETWORK
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Docker creates a DEFAULT network automatically.
  But we define our own (tracksphere-net) because:
  → Clearer naming — we know what it is for
  → Better isolation — only OUR containers join it
  → More control over network settings
  → Professional practice (production-ready mindset)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
IN docker-compose.yml
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  At the bottom of the file:
    networks:
      tracksphere-net:
        driver: bridge

  On each service:
    networks:
      - tracksphere-net

  driver: bridge = Standard Docker network type.
  Creates a virtual switch.
  All containers see each other.
  Traffic outside only through port mappings.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
INTERVIEW ANSWER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
"Docker networks provide isolated communication channels between containers.
When using Docker Compose, we define a bridge network and attach all
services to it. Docker runs an internal DNS server that resolves service
names to container IPs automatically. This means the backend can connect
to the database using the hostname 'db' without knowing its IP address.
Containers outside the network cannot communicate unless you explicitly
add them. This provides network isolation as a security boundary."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
COMMON MISTAKE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
❌ Using localhost to connect between containers
✅ localhost inside a container means THAT container itself
   Use the service name: DB_HOST=db (not DB_HOST=localhost)
