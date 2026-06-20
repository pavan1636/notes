# CONCEPT 021 — What is MET (Metabolic Equivalent)?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WHAT IS IT?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
MET (Metabolic Equivalent of Task) is a standardized measure used to
estimate calorie burn for physical activities. It simplifies complex
metabolic calculations into a single coefficient per exercise type.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SIMPLE ANALOGY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Think of MET as a fuel mileage rating for your body:
  Standing still = Car idling at red lights (1 MET)
  Brisk walking  = Cruising in second gear (3.3 METs)
  Running fast   = Flooring the accelerator on the highway (9.8 METs)
  The higher the gear, the more fuel (calories) per minute!

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
THE FORMULA
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Calories Burned = Duration (mins) x (MET x 3.5 x Weight kg) / 200

  Common MET Values:
    Brisk Walking:     3.3
    Gym Weightlifting: 3.5
    Swimming:          5.8
    Cycling:           7.5
    Running:           9.8

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DIAGRAM
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  [Activity Selection] ──> [MET Value Lookup]
                                  │
  [User Body Weight]   ───────────┼──> [MET Formula] ──> [Calorie Burn]
                                  │
  [Workout Duration]   ───────────┘

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
IN OUR PROJECT (TrackSphere.fit)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  File location: tracksphere/backend/src/app.js
  Table:         exercise_logs (exercise_name, duration_mins, calories_burned)
  Sync:          Burns feed into syncDailyMetrics → health_metrics.calories_burnt
  Dashboard:     Exercise tab shows activity log with computed calorie burns

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
INTERVIEW ANSWER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
"MET is a standardized coefficient for estimating energy expenditure.
We map each exercise type to a MET value and compute calorie burn
using the formula: Duration x (MET x 3.5 x Weight) / 200. This
approach is scalable because adding new exercises only requires
inserting a new MET coefficient — no formula changes needed."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
COMMON MISTAKES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
❌ Ignoring body weight in the calculation
✅ Running burns different calories for a 60kg vs 100kg person.
   Always sync the latest weight before computing MET math.

❌ Double counting step calories with exercise calories
✅ Step trackers include baseline BMR. Ensure active exercise
   logs don't overlap with step-based calorie estimates.
