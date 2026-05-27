# Database Migrations & Schema Evolution

### 1. What is it?
Database migration is the process of managing incremental, reversible, and version-controlled changes to a relational database schema. It allows developers to safely evolve the database structure (such as adding columns, dropping tables, or altering constraints) across local dev, staging, and production environments.

---

### 2. Simple Analogy
Imagine building a house.
- **Without Migrations:** Every time you want to add a window, expand the kitchen, or install electrical outlets, you scribble changes on scrap paper and make adjustments on-the-fly. Eventually, the blueprints don't match the house, and trying to build a second identical house is impossible because you forgot how you made the changes.
- **With Migrations:** You maintain a ledger of official building extensions (Revision 1: Add foundation, Revision 2: Erect walls, Revision 3: Add second floor). You can execute these steps sequentially to build the exact same house anywhere, or rollback a revision if you notice an issue.

---

### 3. Why We Use It
- **Consistency:** Ensures that development databases match production databases exactly, preventing "works on my machine" errors.
- **Automation (CI/CD):** Enables automated deployment pipelines to automatically apply database schema updates during releases without manual DBA interventions.
- **Reliability:** Allows tracking changes in Git, making schema modifications reviewable, testable, and roll-backable.
- **Data Isolation:** Safely refactors table relations (e.g. converting our single-user metrics table to a multi-user table by adding foreign keys and composite constraints).

---

### 4. How It Works (DevOps/SRE Strategy)
In production environments, database migrations must be executed carefully to avoid data loss and downtime.

#### A. Code-Driven Migrations
We write migration scripts (SQL files or ORM migration classes) that contain:
- `Up`: The changes to apply (e.g. `ALTER TABLE ... ADD COLUMN ...`).
- `Down`: The changes to revert if something goes wrong (e.g. `ALTER TABLE ... DROP COLUMN ...`).

#### B. SRE Migration Flow (Zero-Downtime)
1. **Never make breaking changes in a single release:** E.g., if you rename a column, the old API running on Kubernetes will instantly crash because it is looking for the old name.
2. **Expand and Contract pattern:**
   - **Phase 1 (Expand):** Add the new column or table. The code supports both old and new.
   - **Phase 2 (Migrate):** Copy old data to the new structure.
   - **Phase 3 (Contract):** Update code to only use the new structure.
   - **Phase 4 (Cleanup):** Delete the old column/table.

---

### 5. Schema Evolution in TrackSphere.fit
In this phase, we migrated the PostgreSQL health metrics table:

```sql
/* 1. Create a parent user table */
CREATE TABLE IF NOT EXISTS users (
  id SERIAL PRIMARY KEY,
  username VARCHAR(255) UNIQUE NOT NULL,
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL
);

/* 2. Add foreign key column to metrics table */
ALTER TABLE health_metrics ADD COLUMN IF NOT EXISTS user_id INT REFERENCES users(id) ON DELETE CASCADE;

/* 3. Drop legacy global constraint */
ALTER TABLE health_metrics DROP CONSTRAINT IF EXISTS health_metrics_date_key;

/* 4. Add composite constraint (user_id, date) so dates are unique per user account */
ALTER TABLE health_metrics ADD CONSTRAINT health_metrics_user_date_key UNIQUE (user_id, date);
```

---

### 6. Interview Answer (for SRE/DevOps Roles in Ireland)
> **Question:** "How do you handle database migrations in a CI/CD pipeline, and how do you ensure zero-downtime during schema updates?"
>
> **Answer:** "In a CI/CD pipeline, migrations are managed as code and versioned in Git. We execute migrations as a pre-deployment step (e.g. using a Kubernetes Job or Helm hook) before rolling out the new API containers. To ensure zero-downtime, we follow the 'Expand and Contract' pattern. We ensure all DDL operations are backward-compatible. For instance, we never drop columns or rename them directly. Instead, we add new columns, write code to read/write to both, run a background job to sync historical data, and drop the old column only in a subsequent release once we verify the stability of the new code."

---

### 7. Common Mistakes
- **Running Migrations directly from Application Containers:** If you scale your API service to 10 instances on Kubernetes, and they all boot at the same time, they will all try to run the migration query simultaneously, causing lock contention or database corruption. Always run migrations from a single-point runner (like a Kubernetes Job or a deploy lock).
- **Locking Tables (DDL Locks):** Adding a column with a default value or altering constraint types in older versions of PostgreSQL/MySQL can lock the table for writes. For massive tables, this can trigger a major production outage. Always verify if the database engine will lock the table, and use operations like `CREATE INDEX CONCURRENTLY` or split migrations where necessary.
