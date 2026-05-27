# 🏃‍♂️ Metabolic Equivalent of Task (MET)

### 1. What is it?
Metabolic Equivalent of Task (MET) is a standardized physiological measure used to estimate the energy expenditure (calorie burn) of physical activities, independent of individual variations.

---

### 2. Simple Analogy
Think of MET as the **fuel mileage rating** for your body:
- Standing still is like a car idling at red lights (1 MET).
- Brisk walking is like cruising in second gear (3.3 METs).
- Running fast is like flooring the accelerator on the highway (9.8 METs).
The higher the gear, the more fuel (calories) the engine burns per minute!

---

### 3. Why We Use It
Calculating workout calorie burns by hand is extremely complex because it involves metabolic rates, friction, and oxygen intake. The MET index simplifies this by mapping standard exercises to coefficients so the application can compute energy burn with a single unified formula.

---

### 4. How It Works
The standard scientific formula to compute calories burned is:
$$\text{Calories Burned} = \text{Duration (minutes)} \times \frac{\text{MET} \times 3.5 \times \text{Weight (kg)}}{200}$$

#### Common MET Values
- **Brisk Walking**: 3.3
- **Gym Weightlifting**: 3.5
- **Swimming**: 5.8
- **Cycling**: 7.5
- **Running**: 9.8

---

### 5. Diagram
```
[Activity Selection] ──> [MET Value Lookup] 
                               │
[User Body Weight]   ──────────┼──> [MET Formula Engine] ──> [Calorie Burn Output]
                               │
[Workout Duration]   ──────────┘
```

---

### 6. SRE/DevOps Interview Answer
> **Question**: How would you build a scalable rate-limiting engine based on computing costs, and what fitness metric calculation does it resemble?
> **Answer**: It resembles the MET calculation. In fitness logs, a MET acts as a task cost coefficient. For SRE applications, we can assign a 'Complexity Coefficient' (equivalent to MET) to different API endpoints (e.g., simple read = 1.0, heavy DB search = 8.5). When rate limiting, instead of counting raw requests, we count the total 'cost units' per minute by multiplying duration/resource usage by the endpoint coefficient, ensuring heavy database tasks throttle before cheap cache reads.

---

### 7. Common Mistakes
- **Ignoring body weight**: Running burns different amounts of calories for a 60kg user versus a 100kg user. Always sync current weight to run MET math.
- **Overestimating active burns**: Standard metabolic calculations include baseline BMR. Ensure step trackers do not double count active exercise logs.
