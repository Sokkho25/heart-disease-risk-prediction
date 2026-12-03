# Data Directory

## Dataset Summary
- **Dataset:** UCI Heart Disease Dataset (Cleveland processed subset)
- **File:** `processed.cleveland.data` (303 rows, 14 comma-separated attributes, no header row, `?` denotes missing values)
- **Official Repository:** [UCI Machine Learning Repository — Heart Disease](https://archive.ics.uci.edu/dataset/45/heart+disease)
- **DOI:** `10.24432/C52P4X`
- **Original Creators:** András Jánosi, William Steinbrunn, Matthias Pfisterer, and Robert Detrano (1988)

## Attribute Schema (14 Columns)
1. `age` — Age in years
2. `sex` — Sex (`1` = male, `0` = female)
3. `cp` — Chest pain type (`1` = typical angina, `2` = atypical angina, `3` = non-anginal pain, `4` = asymptomatic)
4. `trestbps` — Resting blood pressure (mm Hg on admission)
5. `chol` — Serum cholesterol (mg/dl)
6. `fbs` — Fasting blood sugar > 120 mg/dl (`1` = true, `0` = false)
7. `restecg` — Resting electrocardiographic results (`0` = normal, `1` = ST-T wave abnormality, `2` = left ventricular hypertrophy)
8. `thalach` — Maximum heart rate achieved
9. `exang` — Exercise-induced angina (`1` = yes, `0` = no)
10. `oldpeak` — ST depression induced by exercise relative to rest
11. `slope` — Slope of peak exercise ST segment (`1` = upsloping, `2` = flat, `3` = downsloping)
12. `ca` — Number of major vessels (`0`–`3`) colored by fluoroscopy
13. `thal` — Thalassemia (`3` = normal, `6` = fixed defect, `7` = reversible defect)
14. `num` — Angiographic heart disease diagnosis (`0` = absence, `1`–`4` = presence; binarized to `0` vs `>0` for binary classification)
