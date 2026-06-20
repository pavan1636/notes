# CONCEPT 019 — What are Macronutrients?

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
WHAT IS IT?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Macronutrients are the three primary nutrients the body needs in large
quantities: Carbohydrates, Proteins, and Fats. Each provides a specific
amount of energy per gram (calorie density).

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SIMPLE ANALOGY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Think of fuel types for a vehicle fleet:
  Carbs = Electricity. Quick energy, powers sprints,
    but stored in small battery capacity (glycogen).
  Protein = Steel replacement parts. Not fuel, but
    essential to rebuild engine pistons (muscle tissue).
  Fat = Dense diesel oil. Slow to ignite, but extremely
    energy-dense for long steady distances.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
CALORIE DENSITY FORMULA
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Carbohydrates:  4 kcal per gram
  Proteins:       4 kcal per gram
  Fats:           9 kcal per gram

  Total Calories = (Carbs g x 4) + (Protein g x 4) + (Fat g x 9)

  Example: A meal of 50g Carbs, 30g Protein, 10g Fat:
  (50 x 4) + (30 x 4) + (10 x 9) = 200 + 120 + 90 = 410 kcal

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DIAGRAM
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

                   DAILY ENERGY INTAKE (kcal)
                            │
         ┌──────────────────┼──────────────────┐
         │                  │                  │
         ▼                  ▼                  ▼
  [ Carbohydrates ]   [ Proteins ]         [ Fats ]
   Energy / Glycogen   Muscle / Repair     Hormones / Joints
    4 kcal per gram     4 kcal per gram     9 kcal per gram

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
IN OUR PROJECT (TrackSphere.fit)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  File location: tracksphere/backend/src/app.js
  Table:         food_logs (columns: carbs_g, protein_g, fat_g, calories)
  Feature:       Food diary tracks per-meal macronutrient breakdown
  Dashboard:     Nutrition charts display macro splits vs calorie totals

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
INTERVIEW ANSWER
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
"To support granular tracking, we store food entries in a food_logs
table with separate columns for calories, carbs_g, protein_g, and
fat_g. On the frontend, we sum these to display nutritional budgets.
The total calorie formula is: (carbs x 4) + (protein x 4) + (fat x 9).
This ensures mathematical integrity between macro breakdowns and
the aggregated calorie statistics shown in dashboard charts."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
COMMON MISTAKES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
❌ Assuming all calories are equal
✅ 2,000 kcal of pure sugar vs 2,000 kcal of balanced macros
   have completely different effects on insulin and recovery.

❌ Ignoring fat calories because portions look small
✅ Fat has 9 kcal/g (over double carbs/protein at 4 kcal/g).
   A tablespoon of olive oil is 120 kcal.
