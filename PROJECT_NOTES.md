# HR Analytics — Employee Attrition Project Notes
*Use these to explain your project if asked by a mentor/interviewer*

## 1. The One-Line Summary
"I analyzed the IBM HR Analytics dataset (1,470 employees) to find out why people leave, built a
model that predicts who's likely to leave next, and turned the findings into an interactive
Power BI dashboard and a PDF of prevention recommendations."

## 2. Dataset
- **Source:** IBM HR Analytics Employee Attrition dataset (public, 1,470 employees, 35 original columns)
- **Cleaning:** Dropped 3 constant columns (EmployeeCount, Over18, StandardHours — same value for
  every row, so no predictive power) and the EmployeeNumber ID column
- **No missing values** — a clean dataset, so no imputation needed
- **Target variable:** `Attrition` (Yes/No) — 16.1% of employees left (imbalanced: 237 "Yes" vs 1,233 "No")

## 3. EDA — What I found before modeling
| Question | Finding |
|---|---|
| Which department has the most attrition? | Sales (20.6%) > HR (19.0%) > R&D (13.8%) |
| Does salary matter? | Lowest income quartile: 29.3% attrition vs. highest quartile: 10.3% |
| Does overtime matter? | Yes — 30.5% attrition if working overtime vs. 10.4% if not (biggest single gap found) |
| Do stalled promotions matter? | Employees who left had gone longer, on average, since their last promotion |

**If asked "why these three EDA angles specifically?"**
→ They were the ones specified in the task brief, and they turned out to genuinely be three of
the strongest patterns in the data, not just arbitrary categories.

## 4. Modeling — Decisions & Why
- **Split:** 80/20 train/test, stratified (keeps the same 16%/84% ratio in both sets)
- **Preprocessing:** Label-encoded categorical columns (Department, JobRole, etc.), standardized
  numeric features for Logistic Regression (trees don't need scaling, so the Decision Tree used
  raw features)
- **class_weight="balanced"** was used on both models — without it, a model could just predict
  "No" for everyone and still be ~84% accurate while catching zero at-risk employees. Balancing
  forces the model to actually learn what separates leavers from stayers.

### Why Logistic Regression over Decision Tree as the primary model
- ROC-AUC: **Logistic Regression ~0.81** vs Decision Tree lower
- Recall (catching actual leavers) was prioritized over raw accuracy, because in a retention
  context, missing an at-risk employee (false negative) is more costly than flagging someone who
  was never going to leave (false positive)
- Logistic Regression is also more interpretable — its coefficients (and SHAP values) show
  direction and magnitude of each feature's effect clearly

### Key metrics to know (Logistic Regression)
- **Accuracy:** ~75-78%
- **Recall:** ~76.6% (catches roughly 3 in 4 people who actually leave)
- **ROC-AUC:** ~0.81

## 5. SHAP — Why it was used
SHAP explains *individual* predictions, not just overall feature importance — it shows how much
each feature pushed a specific employee's risk score up or down, and in which direction.

**Top drivers found (ranked by average impact):**
1. OverTime
2. YearsWithCurrManager
3. Department
4. TotalWorkingYears
5. EnvironmentSatisfaction

**If asked "what's the difference between SHAP and just looking at correlations?"**
→ Correlation shows association across the whole dataset. SHAP shows causal-style contribution
*per prediction* — e.g., it can show that overtime pushed this specific employee's risk score up
by 0.4, all else held constant, which a simple correlation can't do.

## 6. Power BI Dashboard — Structure
- **Page 1 (Overview):** KPI card (16.1% attrition rate), Department chart, OverTime chart,
  SalaryBand chart, Department slicer for interactivity
- **Page 2 (Deep Dive):** JobRole chart, Promotions chart (Years Since Last Promotion vs Attrition Rate)
- **Design choice:** Split into two pages rather than cramming 7 visuals onto one, so each chart
  is readable rather than cluttered — headline numbers up front, detail one click away

## 7. PDF Report — What's in it
1. Model comparison table (both models' metrics side by side)
2. Confusion matrices for both models
3. SHAP-ranked driver table + summary plot
4. Seven concrete prevention recommendations, each tied directly to a specific finding
   (not generic HR advice) — e.g. "audit overtime" ties to the OverTime finding, "review
   comp bands for lowest quartile" ties to the salary finding

## 8. Likely Follow-Up Questions & Short Answers
- **"Why not just use accuracy?"** → With 84% of employees staying, a model that always predicts
  "No" hits 84% accuracy while being useless. Recall/F1/ROC-AUC actually measure whether it
  catches the minority class (leavers).
- **"How would you deploy this?"** → Score active employees monthly, flag the top-risk decile,
  route those names to managers for proactive 1:1s — mentioned in the PDF's final recommendation.
- **"What would you do with more time/data?"** → Try ensemble models (Random Forest, XGBoost) for
  potentially higher recall, and validate findings against the company's real data instead of the
  public IBM sample.
