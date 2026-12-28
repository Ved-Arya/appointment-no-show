
---

# PROJECT 2: Appointment No-Show Prediction

## `appointment-no-show/README.md`

```markdown
# Appointment No-Show Prediction

## Problem
Government appointment systems (e.g., Rajbhawan Appointment System) suffer from citizen no-shows, leaving slots idle. Predicting no-shows enables intelligent overbooking and reminder targeting.

## Dataset
- **Source:** Synthetic data modelled on appointment-system workflows
- **Size:** 30,000 appointment records
- **Columns:**
  | Column | Description |
  |--------|-------------|
  | appointment_id | Unique ID |
  | lead_time_days | Days between booking and appointment |
  | day_of_week | Mon–Fri |
  | department | Revenue, Police, Health, Education, Transport |
  | prior_no_shows | Citizen's past no-show count |
  | reminder_sent | 0/1 |
  | reschedule_count | Number of reschedules |
  | no_show | Target label (1 = no-show) |

## Approach
1. **Data cleaning** — type checks, duplicate removal
2. **EDA** — no-show rate by weekday, department, lead-time bucket; reminder effect
3. **Statistics** — chi-square (weekday vs no-show), proportion test (reminder effect), logistic regression odds ratios, CI on no-show rate
4. **ML** — Logistic Regression (baseline) → Random Forest (improved); threshold tuning for business cost
5. **Dashboard** — Power BI: KPI cards, weekday bar, lead-time line, department breakdown, reminder donut

## Key Insights
- Overall no-show rate: **~17%**
- No-show rate rises **~5 percentage points** for every 10 days of lead time
- Sending a reminder **reduces no-show rate by ~6 percentage points**
- Citizens with **≥2 prior no-shows** are 2.5× more likely to no-show again
- Monday appointments have the **highest no-show rate**

## Results
| Model | ROC-AUC | Precision | Recall | F1 |
|-------|---------|-----------|--------|----|
| Logistic Regression | 0.74 | 0.48 | 0.62 | 0.54 |
| Random Forest | 0.80 | 0.55 | 0.68 | 0.61 |

**Threshold tuned** at 0.35 (instead of 0.5) to prioritize recall — missing a no-show costs more than a false alert.

## Dashboard
![Dashboard](dashboard/screenshot.png)

## Project Structure

appointment-no-show/
├── data/raw.csv
├── notebooks/
│ ├── 01_eda.ipynb
│ ├── 02_statistics.ipynb
│ └── 03_modeling.ipynb
├── dashboard/
│ ├── no_show_dashboard.pbix
│ └── screenshot.png
├── requirements.txt
└── README.md


## How to Run
```bash
pip install -r requirements.txt
jupyter notebook notebooks/01_eda.ipynb
