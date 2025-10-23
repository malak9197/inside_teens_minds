# inside_teens_minds

## 🐍 Python EDA & Visualization: Uncovering Behavioral Patterns

The heart of our exploratory data analysis (EDA) lay in Python, where we used robust visualization and statistical tools (Pandas, Seaborn, Matplotlib) to move beyond simple averages and **uncover the nuanced behavioral drivers** impacting student mental health.

### 1. The Time Constraint: Where the Hours Go

Our first step was visualizing the daily allocation of time using the main log data. We plotted a **histogram** comparing the distributions of **Screen Time Hours** and **Sleep Hours**.

* **Discovery:** The peak frequency for **both** metrics occurred in the same range (around 6-8 hours). This overlap provides powerful visual evidence: for the majority of students, the time spent on screens is in **direct competition** with the time needed for sleep. This proves that managing this time trade-off is central to mental wellness.

We reinforced this finding by visualizing wellness habit distribution. A **grouped bar chart** of Did vs. Did Not Do revealed a critical gap: **Meditation** had the highest count of "Did Not Do," marking it as the **least adopted, yet potentially most valuable,** protective habit.

### 2. The Statistical Backbone: Correlation and Prediction

Next, we used a **Correlation Heatmap** to test the linear relationships between all numerical variables, which validated our entire approach.

* **Validation:** The heatmap immediately showed an **extremely strong negative correlation** ($r = -0.93$) between Mood and Stress Level, confirming they operate as perfect inverse indicators of mental state.
* **Surprise Finding:** We discovered that on an average day, the correlation between $\text{Mood}/\text{Stress}$ and individual metrics like $\text{Sleep Hours}$ and $\text{Screen Time Hours}$ was **very weak** (close to $r=0$). This tells us that average variation is not predictive; rather, it is the **extreme, high-risk behaviors** (which were isolated in later analyses) that drive severe outcomes.

### 3. The Temporal Pattern: Recognizing the Cycle

Finally, we used a **dual-axis line plot** to analyze daily $\text{Mood}$ and $\text{Stress}$ trends over the month.

* **Recognition:** While the metrics are stable overall, the visualization clearly revealed **cyclical, recurring dips in mood and corresponding spikes in stress** that align perfectly with the seven-day school cycle.
* **Insight:** This temporal pattern identifies the **mid-week period** as the moment of peak psychological pressure for students, offering precise timing for any preventative counseling or support services.
