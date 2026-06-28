# State-Level Education Clustering

Unsupervised learning project that segments U.S. states by exam participation and performance patterns to identify geographic disparities and surface actionable intervention opportunities.

> **Note:** Raw data is not included due to NDA. All outputs shown are aggregated state-level statistics.

---
## Problem

An educational credentialing organization sought to move beyond reactive, anecdotal feedback and proactively identify which states needed additional support. The core question:

> *Can we identify patterns of testing performance disparity across geographic regions that correlate with regional testing resources, and what are the potential drivers of those disparities?*

The goal: generate actionable insights that help jurisdictions achieve higher persistence rates among registered candidates.

---

## My Contribution / Analytical Approach

This is a team project. I owned the **geographic clustering analysis**. Rather than treating the 'testing performance' as a single problem, I breaking the exam funnel journey into two distinct failure modes:
```
Registered → Take Exam → Pass
                ↑              ↑
          Conversion       Performance
            Issue             Issue
```

- **Conversion** — candidates who registered but never showed up to take the exam, 
  potentially driven by insufficient testing centers, lack of student confidence, 
  scheduling conflicts, or inadequate follow-up reminders
- **Performance** — candidates who took the exam but failed to pass, 
  potentially driven by poor preparation quality, limited access to prep resources, 
  or significant gaps in foundational skills

To capture both dimensions, I engineered five state-level metrics from candidate-level exam records:

| Feature | Description |
|---|---|
| `Enrollment_rate` | Share of registered candidates who scheduled an exam |
| `No_show_rate` | Share of scheduled candidates who did not attend |
| `Pass_rate` | Share of exam takers who passed |
| `Avg_score` | Average exam score across subjects |
| `Online_pct` | Share of exams delivered online vs. in-person |

K-Means clustering is applied to group states with similar behavioral patterns, then each cluster is deep-dived to diagnose which part of the funnel is breaking down.
---

## Features Used

Five standardized state-level metrics were constructed from candidate-level exam records:

| Feature | Description |
|---|---|
| `Enrollment_rate` | Share of registered candidates who scheduled an exam |
| `No_show_rate` | Share of scheduled candidates who did not attend |
| `Pass_rate` | Share of exam takers who passed |
| `Avg_score` | Average exam score across subjects |
| `Online_pct` | Share of exams delivered online vs. in-person |

All features were standardized with `StandardScaler` before clustering.

---

| Cluster | # States | Profile | Key Issue |
|---|---|---|---|
| 1 | 22 | High enrollment, moderate pass rate | Baseline — no major issue |
| 2 | 1 | Low enrollment (64%), very low pass rate (15%) | Conversion + preparation |
| 3 | 6 | Small candidate base, very low pass rate (13–25%) | Performance issue |
| 4 | 1 | 365K candidates, 96% take exam, only 9% pass | Outlier — scale + performance gap |
| 5 | 5 | Elevated no-show rate | Engagement drop-off |
| 6 | 13 | Moderate enrollment, lower pass rate | Preparation quality |

---

## Key Finding

Low pass rate looks the same on the surface — but the root cause differs by cluster:

- **Cluster 2 :** Candidates drop out *before* the exam. Fix: automated reminders, booking incentives, prep access.
- **Cluster 3 :** Candidates show up but can't pass. Fix: mock exams, personalized learning support.
- **Cluster 4 :** Structural outlier — massive scale with extremely low pass rate (9%), averaging 9.5 attempts per passing candidate. Signals systemic preparation or readiness issues.

---

## Techniques

- Feature engineering from candidate-level transaction data
- `StandardScaler` for normalization
- K-Means clustering (`sklearn`)
- Elbow method for k selection
- Funnel conversion analysis
- Cluster profiling with heatmap, scatter plot, bar chart (`matplotlib`, `seaborn`)

---

## Repo Structure

```
├── README.md
├── notebooks/
│   └── geo_clustering_analysis.ipynb
└── outputs/
    └── (selected aggregated visualizations)
```

---

## Tools & Libraries

`Python` · `pandas` · `numpy` · `scikit-learn` · `matplotlib` · `seaborn`
