# CONCEPT 002 — What is Backend?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WHAT IS IT?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Backend is the invisible brain that runs on a server.
It receives requests, processes them, and talks to the database.
In our project: Node.js + Express

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SIMPLE ANALOGY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Think of a restaurant:
  Backend = The kitchen
  - Customers never see inside
  - Chef receives orders from waiter (frontend)
  - Chef cooks the food (processes data)
  - Chef sends food back to waiter

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
3 KEY FACTS TO REMEMBER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
1. Backend runs on a SERVER — not in the browser
2. Backend validates data before saving it
3. Backend is the ONLY layer that talks to the database

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
HOW IT WORKS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  1. Frontend sends a request: POST /api/metrics
  2. Express receives the request
  3. Express validates the data: "Is step count a number?"
  4. Express runs SQL to PostgreSQL: INSERT INTO health_metrics
  5. PostgreSQL saves and confirms
  6. Express sends response back: 200 OK "Saved!"

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DIAGRAM
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Frontend (Browser)
       │
       │  POST /api/metrics { steps: 8500 }
       ▼
  ┌──────────────────────────────────┐
  │  BACKEND (Node.js + Express)     │
  │  Port: 5000                      │
  │                                  │
  │  1. Receives request             │
  │  2. Validates data               │
  │  3. Queries database             │
  │  4. Returns response             │
  └──────────────────────────────────┘
       │
       │  SQL: INSERT INTO health_metrics
       ▼
  Database (PostgreSQL)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
IN OUR PROJECT (TrackSphere.fit)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  File location: tracksphere/backend/src/app.js
  Technology:    Node.js + Express
  Port:          5000
  Does:          Handles metrics, CSV upload, AI insights, chat

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
INTERVIEW ANSWER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
"The backend is the server-side layer that handles business logic.
It runs on a server, not in the browser. It receives API requests
from the frontend, validates data, applies business rules, queries
the database, and returns responses. In our project it is built
with Node.js and Express running on port 5000."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
COMMON MISTAKE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
❌ Letting frontend query the database directly
✅ All database access must go through the backend API
   (This is a security and architecture rule)
