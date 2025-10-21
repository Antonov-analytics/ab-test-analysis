# A/B Test Analysis — CTR Evaluation

### 🧩 Overview
This project presents a statistical analysis of an **A/B test** conducted to evaluate the impact of a new post recommendation algorithm on user engagement (CTR) in a mobile news feed application.

Two recommendation models were tested:
1. **Model A (Control)** - existing recommendation algorithm.  
2. **Model B (Test)** - new algorithm suggesting posts liked by similar users.

The experiment was conducted from **August 2 to August 8, 2025**, involving two user groups (Group 1 – Control, Group 2 – Test).

---

### Context
The A/B test was designed to verify the hypothesis that the new recommendation algorithm would **increase CTR** (Click-Through Rate).  
To ensure robustness of conclusions, multiple statistical approaches were applied.

**Main Objective:**
- Compare CTR between the control and test groups using various statistical tests;
- Determine whether the observed differences are statistically significant;
- Provide recommendations regarding deployment of the new algorithm.

---

### 📊 Methods Used
A combination of **parametric** and **non-parametric** statistical tests was applied to evaluate the reliability of results:

| Test | Purpose | Notes |
|------|----------|-------|
| Student’s t-test | Compare group means | Sensitive to skewness and outliers |
| Mann–Whitney U-test | Compare distributions | Robust to non-normal data |
| Poisson bootstrap | Estimate confidence interval | Non-parametric, stable under irregular data |

---

### Key Findings

**t-test**
- The result may be unreliable due to right-skewed and bimodal distribution in the test group.
- Despite p = 0.68, the visual analysis showed clear differences between groups.

**Mann–Whitney U-test**
- *p* < 0.05 - statistically significant difference.
- CTR in the control group was higher in 55.5% of cases.

**Poisson Bootstrap**
- Confidence interval (CTR2 - CTR1) = (-0.012, -0.006) — fully negative.  
- Indicates that the test group performed worse than the control group.

---

### Interpretation
- Parametric tests (like *t*-test) were affected by data skewness and heavy tails.  
- Non-parametric tests (Mann–Whitney, Poisson bootstrap) provided more consistent and reliable conclusions.
- The CTR decreased after implementing the new recommendation model.

---

### Possible Explanations
1. **Lack of content diversity** - users may have received overly similar recommendations.  
2. **Seasonality factor** - experiment conducted in August (vacation season).  
3. **New users effect** - algorithm might not yet capture new users’ preferences effectively.

---

### Recommendations
It is **not recommended to deploy** the new algorithm to all users yet.  
Instead:
- Continue testing on a smaller user segment.  
- Improve content diversity and personalization logic.  
- Reassess performance across different user cohorts and time periods.

---

### ⚙️ Tools & Technologies
![Python](https://img.shields.io/badge/Python-20A5A8?style=flat&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-20A5A8?style=flat&logo=postgresql&logoColor=white)
![ClickHouse](https://img.shields.io/badge/ClickHouse-20A5A8?style=flat&logo=clickhouse&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-20A5A8?style=flat&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-20A5A8?style=flat&logo=plotly&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-20A5A8?style=flat&logo=plotly&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-20A5A8?style=flat&logo=jupyter&logoColor=white)

---

### Usage
All materials are available for review only - no database connection is required.  

1. Open the Jupyter Notebook or PDF file.  
2. Review the methodology, statistical tests, and conclusions.  
3. No code execution is needed — results are fully documented.

---

### 📂 Repository structure

- AB Test Analysis.ipynb     # full analysis notebook.  
- AB Test Analysis.pdf       # static version of the notebook for quick review.  
- README.md                  # project description and summary.

---

### Author
**Aleksandr Antonov**  
📊 Product & Data Analyst  
🎓 [Karpov.Courses — Data Analyst Simulator](https://karpov.courses)

---
