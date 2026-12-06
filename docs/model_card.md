# Model card – Job change prediction (random forest)

Structure based on *Model Cards for Model Reporting* (Mitchell et al., 2019).

## 1. Model details
- **Developed by:** Efe Hüseyin Albayrak (5003240016) and Efe Aksakal (5003240015), AIDE2107, Istanbul University, Fall 2026–2027.
- **Date and version:** December 2026, version 1.
- **Type:** random forest classifier (scikit-learn): 200 trees, no depth limit, `min_samples_leaf = 5`,
  `class_weight = "balanced"`. Settings chosen with 5-fold cross-validation on the training set (scoring: F1).
- **Preprocessing:** median imputation for numeric columns, one-hot encoding for categories – inside a
  `Pipeline`, fitted on the training set only.
- **Inputs (10):** city development index, training hours, years of experience, years since last job change,
  relevant experience, university enrolment, education level, major, company size, company type.
  **Not used:** `gender` (kept only for the fairness check), `city`, `enrollee_id`.
- **Output:** probability that a candidate is looking for a job change; class 1 if ≥ 0.5.
- **File:** `models/random_forest.joblib` (notebook 03). Load it only after checking its MD5.

## 2. Intended use
- **Intended:** a course project that shows a full pipeline (data → model → explanation → ethics check).
- **Out of scope:** automatic decisions about real candidates (hiring, training budget, promotion). At most,
  the model could support a human who checks every case.

## 3. Factors
Groups for which we checked the model separately:
- **Gender** (sensitive column): Male, Female, Other, Unknown.
- **Location:** city development level – low (< 0.70), medium (0.70–0.85), high (> 0.85) – because the
  city index is the model's most important input.

## 4. Metrics
- **F1 for class 1** (main metric) and **ROC-AUC**. Accuracy alone is misleading: 75 % of the candidates are
  class 0, so a model that always says 0 already gets 75 % accuracy.
- Also precision, recall and the false positive rate per group (for fairness).
- Uncertainty: bootstrap ranges (1,000 resamples) of F1 per gender group.

## 5. Training data
- `aug_train.csv` after cleaning (`data/curated/candidates_curated.csv`): 15,326 rows (80 %), stratified split,
  `random_state = 42`.

## 6. Evaluation data
- The remaining 3,832 rows (20 %), never used during training or tuning. Same share of class 1 (24.9 %).

## 7. Quantitative analyses
| model (test set) | accuracy | precision (1) | recall (1) | F1 (1) | ROC-AUC |
|---|---|---|---|---|---|
| baseline (always 0) | 0.751 | 0.000 | 0.000 | 0.000 | 0.500 |
| **random forest** | 0.785 | 0.549 | 0.783 | 0.645 | 0.814 |
| random forest on k = 5 anonymised data | – | 0.499 | 0.786 | 0.610 | 0.797 |

- Train vs test: F1 0.67 / 0.65, ROC-AUC 0.91 / 0.81 → mild overfitting.
- **By gender:** F1 Female 0.66, Male 0.63, Unknown 0.68; the bootstrap ranges of Female and Male overlap →
  no clear gap. `Other` has only 33 test people (F1 range 0.31–0.80) → cannot be judged. `Unknown` gets the
  most false alarms (28 %).
- **By location:** in less developed cities the model flags 85 % of candidates, and 73 % of those who are not
  looking are flagged wrongly; in developed cities it is 11 %, but there it misses about 40 % of job seekers.
- **Explanations:** permutation importance and SHAP agree that the city development index matters most,
  then company size (mainly when it is missing) and company type. Training hours have almost no effect.

## 8. Ethical considerations
- The data describes real people and is only pseudonymised; many people can be singled out (k = 1).
- The model judges people mostly by **where they live**: removing `city` did not help, because the city
  index carries the same information.
- It treats empty form fields as a sign of leaving, so people who share less about themselves are flagged
  more often.
- Making the data k = 5 anonymous removed 21 % of the `Other` gender group – privacy and fairness pull in
  different directions for small groups.
- Candidates would not know that an algorithm evaluates them.

## 9. Caveats and recommendations
- Unknown origin of the data (country, time, consent); some rows may be synthetic (`aug_` file names).
- Reasons like salary or job satisfaction are not in the data, so the model cannot see them.
- A human must check every prediction, with extra care for candidates from less developed cities.
- Before any real use: check error rates per region, adjust the threshold if needed, and collect more data
  for small groups.
