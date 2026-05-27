# ⚖️ BMR & TDEE Target Calorie Calculations

### 1. What is it?
BMR (Basal Metabolic Rate) is the number of calories your body burns at rest to survive. TDEE (Total Daily Energy Expenditure) multiplies BMR by an activity factor to estimate total daily burn, which calibrates target calories for deficit (loss) or surplus (gain).

---

### 2. Simple Analogy
Think of your daily energy budget like a server cluster's power consumption:
- **BMR** is the baseline power draw of your servers when idling in the rack (CPU at 1% to run operating systems).
- **TDEE** is the active power draw when the server handles real network requests (processing database queries and API traffic).
To prevent crashes (deficit/loss) or disk overflow (surplus/gain), you must scale power input (food intake) exactly according to load.

---

### 3. Why We Use It
Generic calorie targets (like the standard 2,000 kcal recommendation) are inaccurate because they ignore body height, weight, gender, age, and activity levels. Calibrating BMR and TDEE dynamically dynamically updates the calorie budget ring as weights change.

---

### 4. How It Works
The system uses the **Mifflin-St Jeor Equation** to calculate baseline BMR:
- **Male**: $\text{BMR} = 10 \times \text{Weight (kg)} + 6.25 \times \text{Height (cm)} - 5 \times \text{Age (years)} + 5$
- **Female**: $\text{BMR} = 10 \times \text{Weight (kg)} + 6.25 \times \text{Height (cm)} - 5 \times \text{Age (years)} - 161$

#### Activity Factor (Multiplier)
To find TDEE, BMR is multiplied by the user's activity factor:
- **Sedentary** (no exercise): $\text{BMR} \times 1.2$
- **Lightly Active** (1-2 days/week): $\text{BMR} \times 1.375$
- **Moderately Active** (3-5 days/week): $\text{BMR} \times 1.55$
- **Very Active** (daily intense): $\text{BMR} \times 1.725$

#### Target Offset
- **Weight Loss Goal**: $\text{TDEE} - 500\text{ kcal}$ (creates a calorie deficit)
- **Weight Gain Goal**: $\text{TDEE} + 500\text{ kcal}$ (creates a calorie surplus)
- **Maintain Goal**: Equal to TDEE

---

### 5. Diagram
```
[Height, Weight, Age, Gender] ──> [Mifflin-St Jeor Engine] ──> [BMR (Baseline)]
                                                                     │
[Activity Multiplier Settings] ──────────────────────────────────────┼──> [TDEE (Total Burn)]
                                                                     │
[Weekly Goal (Deficit/Surplus)] ─────────────────────────────────────┘──> [Calorie Budget Target]
```

---

### 6. SRE/DevOps Interview Answer
> **Question**: How does a Kubernetes cluster's CPU request/limit reservation model relate to BMR/TDEE calculations?
> **Answer**: The Kubernetes CPU `requests` setting is like BMR—it represents the baseline resource guarantee a container needs to survive at rest. The CPU `limits` threshold is like TDEE—the maximum load it can burst to under active stress. When designing autoscaling models (HPA), we calibrate thresholds between request (BMR) and limit (TDEE) to trigger replicas when CPU load approaches limits, matching how TrackSphere recalculates calorie targets when active fitness burns occur.

---

### 7. Common Mistakes
- **Hardcoding targets**: Failing to recalculate TDEE when the user logs a new weight leads to inaccurate daily calorie targets.
- **Extreme calorie deficits**: Creating targets below 1200 kcal can trigger starvation response. The application enforces a safety floor of 1200 kcal.
