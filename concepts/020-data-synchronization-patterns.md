# Data Synchronization Patterns (Transactional vs Aggregate)

### 1. What is it?
Data synchronization is the process of keeping data consistent between two or more database tables, data stores, or services. In web architecture, it frequently involves aggregating low-level transactional events (e.g., logging individual meals) and syncing the summary statistics into a high-level table (e.g., daily vitals records) to improve query speeds.

---

### 2. Simple Analogy
Imagine running a grocery shop:
- **Transactional Log (Receipts):** Every time a customer buys milk, bread, or fruit, you print an itemized paper receipt and drop a duplicate copy into a box.
- **Aggregated Log (Daily Ledger):** At the end of the day, you count the cash in the register and write a single line in a ledger book: "May 24th — Total Sales: €1,450".
- **Synchronization:** The process of calculating the sum of all receipt items and writing it in the ledger. If you return a carton of milk (delete a transaction), you must immediately subtract it from the daily ledger total to keep the ledger accurate.

---

### 3. Why We Use It
- **Query Performance:** It is extremely expensive for the frontend dashboard to run `SUM()` queries across millions of raw food item rows every time the page loads. Fetching a pre-aggregated row from `health_metrics` is near-instant.
- **Separation of Concerns:** Low-level food diaries require detailed columns (`food_name`, `meal_type`, `carbs_g`), while vital metrics require simple summaries (`date`, `calories`).
- **Data Integrity:** Ensures that historical graphs and daily dashboards reflect identical figures, preventing visual mismatches on the user interface.

---

### 4. How It Works (Application-Level Sync)
In TrackSphere.fit, we implement **Application-Level Sync Hooks** inside our Express API endpoints:

1. **Write Event:** User logs a food item.
2. **Database Insert:** Save the entry to `food_logs` table.
3. **Trigger Sync Hook:** Backend calculates the sum of calories for that date and user:
   ```sql
   SELECT SUM(calories) FROM food_logs WHERE user_id = $1 AND date = $2;
   ```
4. **Update Aggregate:** Upsert the sum into `health_metrics.calories` for that date and user.
5. **Re-calculate:** The same sequence runs during **Delete** events, ensuring calories are subtracted correctly.

---

### 5. Architectural Diagram
```
  [ Client UI ] ---> (1) Log Oatmeal (150 kcal)
                           |
                           v
                     [ Express API ]
                           |
            +--------------+--------------+
            |                             | (4) Sync Hook: Recalculate Total
            v (2) Insert Row              |     and update daily vitals table
     +--------------+                     v
     |  food_logs   |              +----------------+
     +--------------+              | health_metrics |
     | id: 45       |              +----------------+
     | user: 1      |              | user_id: 1     |
     | date: May 24 |              | date: May 24   |
     | cals: 150    |              | cals: 150      | <--(5) Updated sum!
     +--------------+              +----------------+
```

---

### 6. Interview Answer (for SRE/DevOps Roles in Ireland)
> **Question:** "What are some patterns for synchronizing aggregated stats with transactional logs in production, and how do you ensure consistency?"
>
> **Answer:** "There are three common patterns: Application-Level Sync, Database Triggers, and Event-Driven asynchronous workers (like using Kafka or RabbitMQ). 
> 
> For simple, lightweight services, **Application-Level Sync** is easiest to maintain; we wrap the transactional database write and the aggregate table upsert inside an API database transaction. 
> 
> For high-volume services, we decouple them using **Outbox Patterns** or **Change Data Capture (CDC)** tools like Debezium, which read the database write-ahead log (WAL) and send updates to a queue. This prevents blocking API requests and guarantees eventual consistency even under heavy database loads."

---

### 7. Common Mistakes
- **Race Conditions:** If two API requests write to the same user/date at the exact same millisecond, they might read the old sum concurrently and write an incorrect total. In production, we use **DB transactions with isolation levels** (`SERIALIZABLE`) or row locks (`SELECT ... FOR UPDATE`) to prevent race conditions.
- **Orphaned Aggregates:** Forgetting to sync during **Delete** or **Update** events, resulting in the daily total remaining high even after the user deletes all meals from their food diary.
- **Blocking API Threads:** Executing heavy aggregate queries synchronously on the main API thread. If the query is slow, it slows down the entire user experience.
