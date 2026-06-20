# CONCEPT 020 — What is Data Synchronization?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WHAT IS IT?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Data synchronization keeps data consistent between two or more
database tables. It involves aggregating low-level events (logging
individual meals) and syncing the summary into a high-level table
(daily vitals) to improve query speed.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SIMPLE ANALOGY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Think of running a grocery shop:
  Receipts (Transactional) = Every sale prints an itemized receipt
    and a copy goes in a box
  Daily Ledger (Aggregated) = At end of day, you total the cash
    and write one line: "May 24 — Total Sales: €1,450"
  Synchronization = Calculating the sum of receipt items and
    writing it in the ledger. If you return milk, you subtract
    it from the ledger immediately.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
3 KEY FACTS TO REMEMBER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  1. Transactional tables store raw events (individual meals)
  2. Aggregate tables store precomputed summaries (daily calorie totals)
  3. Sync must run on INSERT, UPDATE, and DELETE to stay accurate

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
HOW IT WORKS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  In TrackSphere we use Application-Level Sync Hooks:

  1. User logs a food item → POST /api/food
  2. Backend saves entry to food_logs table
  3. Sync hook runs:
     SELECT SUM(calories) FROM food_logs
       WHERE user_id = $1 AND date = $2
  4. Backend upserts the sum into health_metrics.calories
  5. Same sequence runs on Delete — calories get subtracted

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DIAGRAM
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  [ Client UI ] ---> (1) Log Oatmeal (150 kcal)
                           │
                           ▼
                     [ Express API ]
                           │
            ┌──────────────┼──────────────┐
            │                             │
            ▼ (2) Insert Row              │ (4) Sync Hook:
     ┌──────────────┐                     │   Recalculate Total
     │  food_logs   │                     ▼
     │──────────────│              ┌────────────────┐
     │ id: 45       │              │ health_metrics  │
     │ user: 1      │              │────────────────│
     │ date: May 24 │              │ user_id: 1     │
     │ cals: 150    │              │ date: May 24   │
     └──────────────┘              │ cals: 150      │ ← Updated!
                                   └────────────────┘

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
IN OUR PROJECT (TrackSphere.fit)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  File location: tracksphere/backend/src/app.js
  Function:      syncDailyMetrics(userId, date)
  Source tables:  food_logs, exercise_logs
  Target table:   health_metrics (calories, calories_burnt)
  Pattern:        UPSERT using ON CONFLICT (user_id, date) DO UPDATE

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
INTERVIEW ANSWER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
"There are three common sync patterns: Application-Level Sync,
Database Triggers, and Event-Driven workers (Kafka/RabbitMQ).
For lightweight services, Application-Level Sync is easiest —
we wrap the transactional write and aggregate upsert in a DB
transaction. For high-volume services, we use Change Data Capture
tools like Debezium which read the DB write-ahead log and send
updates to a queue for eventual consistency."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
COMMON MISTAKES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
❌ Race conditions when two requests hit the same user/date
✅ Use DB transactions with isolation levels (SERIALIZABLE)
   or row locks (SELECT ... FOR UPDATE) to prevent this.

❌ Forgetting to sync on DELETE events (orphaned aggregates)
✅ If a user deletes all meals, the daily total must drop to zero.
   Always trigger sync on insert, update, AND delete.

❌ Running heavy aggregate queries on the main API thread
✅ If the SUM query is slow, it blocks the entire user experience.
   Consider async workers for large datasets.
