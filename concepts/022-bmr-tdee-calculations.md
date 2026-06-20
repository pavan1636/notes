# CONCEPT 022 — What are BMR & TDEE Calculations?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WHAT IS IT?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
BMR (Basal Metabolic Rate) = calories your body burns at rest to survive.
TDEE (Total Daily Energy Expenditure) = BMR multiplied by an activity
factor, giving total daily burn. This calibrates calorie targets for
weight loss (deficit) or gain (surplus).

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SIMPLE ANALOGY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Think of a server cluster's power consumption:
  BMR  = Baseline power draw when servers idle in the rack
         (CPU at 1%, just running the operating system)
  TDEE = Active power draw when handling real traffic
         (processing database queries and API requests)
  To prevent crashes (deficit) or disk overflow (surplus),
  you scale power input exactly according to load.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
THE FORMULA (MIFFLIN-ST JEOR)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Male:   BMR = 10 x Weight(kg) + 6.25 x Height(cm) - 5 x Age + 5
  Female: BMR = 10 x Weight(kg) + 6.25 x Height(cm) - 5 x Age - 161

  Activity Multipliers:
    Sedentary        (no exercise):      BMR x 1.2
    Lightly Active   (1-2 days/week):    BMR x 1.375
    Moderately Active (3-5 days/week):   BMR x 1.55
    Very Active      (daily intense):    BMR x 1.725

  Goal Offset:
    Weight Loss:  TDEE - 500 kcal (calorie deficit)
    Weight Gain:  TDEE + 500 kcal (calorie surplus)
    Maintain:     TDEE (no change)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DIAGRAM
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  [Height, Weight, Age, Gender]
           │
           ▼
  [Mifflin-St Jeor Engine] ──> [BMR (Baseline)]
                                       │
  [Activity Multiplier] ───────────────┼──> [TDEE (Total Burn)]
                                       │
  [Goal: Lose/Gain/Maintain] ──────────┘──> [Calorie Target]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
IN OUR PROJECT (TrackSphere.fit)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  File location: tracksphere/backend/src/app.js
  Function:      calculateCalorieTarget(height, weight, age, gender,
                   activityLevel, goal)
  Safety floor:  1200 kcal minimum (prevents dangerously low targets)
  Used in:       POST /api/profile (recalculates when profile updates)
  Storage:       users.daily_calorie_goal column

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
INTERVIEW ANSWER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
"We use the Mifflin-St Jeor equation to calculate BMR from user
biometrics, then multiply by an activity factor to get TDEE. A
goal offset of +/- 500 kcal adjusts for weight loss or gain. The
system enforces a 1200 kcal safety floor. When a user logs a new
weight, the target recalculates automatically — similar to how
Kubernetes HPA recalculates replica count when CPU load changes."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
COMMON MISTAKES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
❌ Hardcoding calorie targets (like 2000 kcal for everyone)
✅ Targets must be recalculated dynamically when weight, age,
   or activity level changes.

❌ Allowing extreme calorie deficits below 1200 kcal
✅ This triggers starvation response. The app enforces a
   Math.max(target, 1200) safety floor.
