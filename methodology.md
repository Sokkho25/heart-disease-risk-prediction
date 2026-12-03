# Experimental Methodology: Coronary Heart Disease Risk Classification

## 1. Refined Research Question
**Can supervised binary classification models trained on noninvasive clinical measurements—augmented with domain-informed cardiovascular features inside a leakage-free pipeline—accurately distinguish patients with angiographic coronary heart disease (`num > 0`) from healthy individuals (`num == 0`), and how does an interpretable linear baseline (Logistic Regression) compare against non-linear tree ensembles (Random Forest and Gradient Boosting) in Recall (Sensitivity), ROC-AUC, and F1-score?**

---

## 2. Dataset Description
- **Dataset:** UCI Heart Disease Dataset — Cleveland Processed Subset (`data/processed.cleveland.data`)
- **Source:** UCI Machine Learning Repository ([archive.ics.uci.edu/dataset/45/heart+disease](https://archive.ics.uci.edu/dataset/45/heart+disease), DOI: `10.24432/C52P4X`), originally collected at the Cleveland Clinic Foundation (Detrano et al., 1989).
- **Size:** 303 patient instances and 14 attributes (13 clinical predictors + 1 diagnostic target), with 303 unique rows (0 exact duplicates).
- **Target Variable (`num`):** Originally graded from `0` (no significant coronary artery narrowing) to `4` (severe multivessel narrowing). For binary risk screening, the target is binarized to `target = 0` (absence of disease, `num == 0`: **164 instances, 54.1%**) and `target = 1` (presence of disease, `num > 0`: **139 instances, 45.9%**).
- **Predictor Features (13 Attributes):**
  - *Continuous numeric (5):* `age` (years), `trestbps` (resting blood pressure in mm Hg), `chol` (serum cholesterol in mg/dl), `thalach` (maximum heart rate achieved), `oldpeak` (exercise-induced ST depression relative to rest).
  - *Binary indicators (3):* `sex` (`1` = male, `0` = female), `fbs` (fasting blood sugar > 120 mg/dl: `1` = true, `0` = false), `exang` (exercise-induced angina: `1` = yes, `0` = no).
  - *Categorical / discrete clinical codes (5):* `cp` (chest pain type: `1` typical angina, `2` atypical angina, `3` non-anginal pain, `4` asymptomatic), `restecg` (resting ECG: `0` normal, `1` ST-T wave abnormality, `2` left ventricular hypertrophy), `slope` (peak exercise ST slope: `1` upsloping, `2` flat, `3` downsloping), `ca` (number of major vessels colored by fluoroscopy, `0`–`3`), and `thal` (thalassemia defect status: `3` normal, `6` fixed defect, `7` reversible defect).
- **Dataset Limitations:**
  1. **Small sample size ($N = 303$):** Increases variance across train/test splits and creates overfitting risk for high-capacity models.
  2. **Single-cohort & historical bias:** Records were collected at a single U.S. medical center in the late 1980s, which limits generalizability across modern clinical populations and international cohorts (as noted by Detrano et al., 1989).
  3. **Missing values:** Six records (~1.98%) contain `'?'` markers (`ca`: 4 missing, `thal`: 2 missing).
  4. **Target binarization & test accessibility:** Collapsing `num` grades `1`–`4` discards disease severity granularity; additionally, `ca` (fluoroscopy) and `thal` (thallium scintigraphy) require specialized hospital imaging rather than low-cost primary-care vitals.

---

## 3. Data Cleaning Plan
1. **Schema Enforcement & Parsing:** Load `data/processed.cleveland.data` with explicit column names from `data/README.md`, interpret `'?'` as `NaN`, and cast all predictor columns to numeric dtypes.
2. **Integrity & Duplicate Checks:** Verify row count (303), absence of duplicate patient rows, valid categorical value ranges, and inspect extreme physiological values (e.g., high `chol` or `trestbps`) to confirm they represent genuine clinical variation rather than corrupt records.
3. **Target Construction:** Create binary `target = (num > 0).astype(int)` and drop `num` from the feature matrix immediately to prevent target leakage.
4. **Leakage-Free Missing Data Handling:** Rather than dropping the 6 rows with missing `ca` (4) or `thal` (2) values, retain all 303 patients and impute missing values **inside** the scikit-learn `ColumnTransformer` pipeline using training-fold statistics only (`SimpleImputer(strategy="most_frequent")` for discrete `ca` and `thal`, and `SimpleImputer(strategy="median")` as a safeguard for continuous features). Also track missingness counts in EDA to document whether missingness is rare (~2%).
5. **Strict Split Ordering:** Perform a stratified 80/20 train-test split (`random_state=42`) **before** fitting any imputer, encoder, scaler, or feature selector.

---

## 4. Feature Engineering & Preprocessing Plan
To test whether domain-specific cardiovascular interactions improve predictive signal beyond the raw 13 attributes, we construct three clinically grounded features inside a stateless transformer/preprocessing step:
1. **`thalach_pct_max` (Age-Predicted Heart Rate Reserve Ratio):** $\text{thalach} / (220 - \text{age})$. Measures chronotropic competence during exercise testing relative to expected age-adjusted maximum heart rate.
2. **`rate_pressure_product` (Myocardial Oxygen Demand Proxy):** $\text{trestbps} \times \text{thalach}$. Approximates cardiac workload by combining resting systolic pressure and peak heart rate.
3. **`oldpeak_exang_interaction` (Exercise Ischemia Severity):** $\text{oldpeak} \times \text{exang}$. Captures the compounding clinical risk when ST-segment depression co-occurs with exercise-induced angina.

**Encoding & Scaling Inside `ColumnTransformer`:**
- **Continuous & Engineered Numeric Features** (`age`, `trestbps`, `chol`, `thalach`, `oldpeak`, plus the 3 engineered features): Standardized with `StandardScaler()` (fit strictly on training folds).
- **Nominal Categorical Features** (`cp`, `restecg`, `slope`, `thal`): Encoded via `OneHotEncoder(handle_unknown="ignore")` after mode imputation, avoiding false ordinal spacing between categories like `thal` codes (`3`, `6`, `7`).
- **Ordinal & Binary Features** (`ca`, `sex`, `fbs`, `exang`): `ca` (`0`–`3`) retains its natural integer ordering after mode imputation; binary indicators remain `0`/`1`.

We will run an explicit ablation comparing **raw base features** vs. **base + engineered features** under identical cross-validation splits.

---

## 5. Models & Rationale
To compare interpretable linear modeling against non-linear ensemble methods (and verify performance against a trivial baseline), we evaluate:
1. **Dummy Classifier (Most-Frequent Baseline):** Establishes the naive accuracy floor (54.1% on the full dataset) to verify that all trained models learn genuine signal.
2. **Logistic Regression ($L_2$-Regularized Linear Baseline):** Directly aligns with Detrano et al. (1989) and clinical risk scoring. Offers calibrated probabilities, low variance on $N=303$, and transparent coefficient/odds-ratio interpretability for clinicians. Hyperparameter `C` will be tuned via training-set CV to prevent under/overfitting.
3. **Random Forest Classifier (Bagging Ensemble):** Aligns with Mohan et al. (2019) and Latha & Jeeva (2019). Aggregates decorrelated decision trees to capture non-linear feature interactions (e.g., age $\times$ chest pain type $\times$ ST depression) without requiring feature linearity. Constrained `max_depth` and `min_samples_leaf` will regularize tree growth on this small dataset.
4. **Gradient Boosting Classifier (Sequential Boosting Ensemble):** Complements Random Forest by iteratively correcting residual classification errors on hard borderline patients. Regularized via shallow trees (`max_depth`), learning rate, and subsampling to guard against overfitting.

---

## 6. Evaluation Metrics & Validation Design
- **Validation Protocol:**
  - **Stratified 5-Fold Cross-Validation** on the training set (80%, $n=242$) for model comparison, feature ablation, and `GridSearchCV` hyperparameter selection.
  - **Held-Out Test Set** (20%, $n=61$, stratified) evaluated once per final model, with **1,000-sample bootstrap 95% confidence intervals** for ROC-AUC and Recall to quantify uncertainty on a small test sample.
  - **Diagnostics:** Confusion matrices, ROC curves, calibration/probability inspection, permutation feature importance / Logistic Regression coefficients, and slice-based error analysis across sex and age subgroups.
- **Metrics:**
  1. **Recall (Sensitivity) — Primary Clinical Metric:** Measures the proportion of true CHD patients correctly flagged ($\text{TP} / (\text{TP} + \text{FN})$). Minimizing false negatives is paramount in medical screening because missed coronary disease carries severe clinical risk.
  2. **ROC-AUC — Primary Discrimination Metric:** Evaluates threshold-independent ranking quality across all sensitivity–specificity operating points.
  3. **F1-Score & Precision — Balance Metrics:** Prevent models from achieving high Recall trivially by over-predicting disease (excessive false alarms).
  4. **Accuracy:** Reported for direct comparability with benchmark UCI Cleveland literature (Detrano et al., 1989; Mohan et al., 2019; Amin et al., 2019; Ali et al., 2019).
