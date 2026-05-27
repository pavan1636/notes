# CONCEPT 004 — What is a Database?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WHAT IS IT?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
A database is permanent storage that never forgets.
It saves data to disk so it survives restarts, crashes, and reboots.
In our project: PostgreSQL

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SIMPLE ANALOGY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Backend memory  = Whiteboard
    → You write something, turn off the server, it is GONE

  Database        = Notebook locked in a filing cabinet
    → You write something, even if power goes off, it is SAFE

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
3 KEY FACTS TO REMEMBER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
1. Data is saved permanently to DISK (not memory)
2. Only the BACKEND talks to the database (never frontend)
3. We use SQL language to query it (SELECT, INSERT, UPDATE, DELETE)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
HOW IT WORKS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Backend sends SQL → PostgreSQL executes it → data saved to disk

  Save:    INSERT INTO health_metrics (date, steps) VALUES ('2026-05-23', 8500)
  Read:    SELECT * FROM health_metrics WHERE date = '2026-05-23'
  Update:  UPDATE health_metrics SET steps = 9000 WHERE date = '2026-05-23'
  Delete:  DELETE FROM health_metrics WHERE date = '2026-05-23'

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DIAGRAM
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  WITHOUT database:              WITH database:
  ─────────────────              ──────────────────
  User saves data                User saves data
  → stored in memory             → stored in PostgreSQL
  Server restarts                Server restarts
  → DATA GONE ❌                 → DATA SAFE ✅

  ┌─────────────────────────────────────┐
  │  POSTGRESQL DATABASE                │
  │  Port: 5432 / hostname: db          │
  │                                     │
  │  TABLE: health_metrics              │
  │  ┌──────────┬───────┬───────┐       │
  │  │ date     │ steps │ water │       │
  │  ├──────────┼───────┼───────┤       │
  │  │2026-05-20│ 7500  │ 1800  │       │
  │  │2026-05-21│ 9200  │ 2200  │       │
  │  │2026-05-22│ 8500  │ 2000  │       │
  │  └──────────┴───────┴───────┘       │
  │             saved on disk ↓         │
  │         pg_data VOLUME              │
  └─────────────────────────────────────┘

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
IN OUR PROJECT (TrackSphere.fit)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Technology: PostgreSQL 15
  Port:       5432
  Hostname:   db (inside Docker network)
  Database:   tracksphere
  Table:      health_metrics
  Stores:     date, steps, water_ml, calories, sleep_hours, focus_hours

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
INTERVIEW ANSWER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
"A database is a persistent storage system for structured data.
We use PostgreSQL which is a relational database using tables and SQL.
Data is written to disk so it survives container restarts and reboots.
In our Docker setup, we use a named volume (pg_data) mapped to
PostgreSQL's data directory so data persists even if the container
is deleted and recreated."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
COMMON MISTAKE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
❌ Running PostgreSQL in Docker WITHOUT a volume
✅ Always add: - pg_data:/var/lib/postgresql/data
   Without it, ALL DATA IS DELETED every time you docker-compose down
