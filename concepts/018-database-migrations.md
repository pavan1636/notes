# CONCEPT 018 — What are Database Migrations?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WHAT IS IT?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Database migration is the process of managing incremental, version-controlled
changes to a database schema. It lets you safely add columns, create tables,
or alter constraints across dev, staging, and production environments.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SIMPLE ANALOGY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Think of building a house:
  Without migrations = You scribble changes on scrap paper and
    adjust the house on-the-fly. Eventually the blueprints
    don't match the house, and building a second identical
    house is impossible.
  With migrations = You keep a ledger of official revisions:
    Revision 1: Add foundation
    Revision 2: Erect walls
    Revision 3: Add second floor
    You can replay these steps anywhere to build the same house.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
3 KEY FACTS TO REMEMBER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  1. Migrations are CODE — they live in Git, not manual SQL scripts
  2. Never make breaking changes in a single release (Expand and Contract pattern)
  3. Always use IF NOT EXISTS to make migrations safe to re-run

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
HOW IT WORKS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  SRE Migration Flow (Zero-Downtime):
    Phase 1 (Expand)  → Add new column/table. Code supports old AND new.
    Phase 2 (Migrate) → Copy old data to the new structure.
    Phase 3 (Contract)→ Update code to only use the new structure.
    Phase 4 (Cleanup) → Delete old column/table.

  In TrackSphere, we migrated from single-user to multi-user:

    1. Create parent users table
       CREATE TABLE IF NOT EXISTS users (
         id SERIAL PRIMARY KEY,
         username VARCHAR(255) UNIQUE NOT NULL,
         email VARCHAR(255) UNIQUE NOT NULL,
         password_hash VARCHAR(255) NOT NULL
       );

    2. Add foreign key to metrics table
       ALTER TABLE health_metrics
         ADD COLUMN IF NOT EXISTS user_id INT REFERENCES users(id);

    3. Drop old global constraint
       ALTER TABLE health_metrics
         DROP CONSTRAINT IF EXISTS health_metrics_date_key;

    4. Add composite constraint (unique per user per day)
       ALTER TABLE health_metrics
         ADD CONSTRAINT health_metrics_user_date_key UNIQUE (user_id, date);

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
IN OUR PROJECT (TrackSphere.fit)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  File location: tracksphere/backend/src/app.js (initDatabase function)
  Total tables:  11 (users, health_metrics, food_logs, weight_logs,
                     exercise_logs, custom_meals, sleep_logs, goals,
                     badges, user_profiles)
  Pattern:       ALTER TABLE ADD COLUMN IF NOT EXISTS (safe re-runs)
  Constraints:   UNIQUE (user_id, date) on metrics, sleep_logs, weight_logs

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
INTERVIEW ANSWER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
"In a CI/CD pipeline, migrations are managed as code in Git. We
execute them as a pre-deployment step before rolling out new API
containers. To ensure zero-downtime, we follow the Expand and
Contract pattern — we never drop or rename columns directly.
Instead, we add new columns, write code to read both old and new,
sync historical data, and only drop the old column in a subsequent
release once the new code is verified stable."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
COMMON MISTAKES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
❌ Running migrations from every application container on startup
✅ If 10 Kubernetes replicas boot simultaneously, they all try to
   run the same migration causing lock contention. Use a single
   runner (Kubernetes Job or deploy lock).

❌ Locking tables during heavy ALTER operations
✅ Adding columns with defaults on massive tables can lock writes.
   Use CREATE INDEX CONCURRENTLY or split migrations.
