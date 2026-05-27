# CONCEPT 005 — How Data Flows (Browser to Database)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WHAT IS IT?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
The complete journey of data from when a user clicks a button
to when it is safely saved in the database and confirmed back.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SIMPLE ANALOGY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Like ordering food in a restaurant:
  Customer (You) → Waiter (Frontend) → Kitchen (Backend) → Fridge (Database)
  Kitchen → Waiter → Customer (confirmation back)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
THE FULL JOURNEY — STEP BY STEP
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Scenario: User clicks "Save Today's Metrics" with 8500 steps

  STEP 1: User clicks the Save button on the dashboard
          Location: Browser (your laptop screen)

  STEP 2: React collects the form data
          Data: { date: "2026-05-23", steps: 8500, water_ml: 2000 }

  STEP 3: React sends a POST request to the backend
          URL: POST http://localhost:5000/api/metrics
          Body: { date: "2026-05-23", steps: 8500, water_ml: 2000 }

  STEP 4: Express backend receives the request
          It validates: "Is steps a valid number? Is date valid?"

  STEP 5: Express runs SQL to PostgreSQL
          INSERT INTO health_metrics (date, steps, water_ml)
          VALUES ('2026-05-23', 8500, 2000)
          ON CONFLICT (date) DO UPDATE SET steps=8500, water_ml=2000

  STEP 6: PostgreSQL saves the row to disk (inside pg_data volume)
          Confirms to Express: "1 row affected"

  STEP 7: Express sends HTTP 200 response to React
          Body: { message: "Metric saved successfully" }

  STEP 8: React receives the success response
          Shows: ✅ green "Saved!" notification
          Refreshes: charts with the new data

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DIAGRAM
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  YOU click Save
       │
       ▼
  ┌─────────────────────┐
  │  REACT (Frontend)   │  Step 2: Collects form data
  │  Runs in browser    │  Step 3: Sends POST request
  └──────────┬──────────┘
             │
             │  ──── POST /api/metrics ────▶
             ▼
  ┌─────────────────────┐
  │  EXPRESS (Backend)  │  Step 4: Validates data
  │  Port 5000          │  Step 5: Runs SQL query
  └──────────┬──────────┘
             │
             │  ──── INSERT INTO health_metrics ────▶
             ▼
  ┌─────────────────────┐
  │  POSTGRESQL (DB)    │  Step 6: Saves to disk
  │  hostname: db       │
  └──────────┬──────────┘
             │
             │  ◀──── "1 row saved" ────
             ▼
  ┌─────────────────────┐
  │  EXPRESS (Backend)  │  Step 7: Returns 200 OK
  └──────────┬──────────┘
             │
             │  ◀──── 200 OK { message: "Saved" } ────
             ▼
  ┌─────────────────────┐
  │  REACT (Frontend)   │  Step 8: Shows ✅ "Saved!"
  │  Refreshes charts   │
  └─────────────────────┘

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
INTERVIEW ANSWER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
"In a 3-tier architecture, data flows from the browser through the
presentation layer, to the application layer, then to the data layer.
The frontend collects user input and sends an HTTP POST request to the
backend API. The backend validates the data and executes an SQL INSERT
into PostgreSQL. The database confirms the write, the backend returns
a success response, and the frontend updates the UI to reflect the change."
