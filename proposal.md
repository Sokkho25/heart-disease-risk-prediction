# Project Proposal: Predicting Coronary Heart Disease Risk Using Supervised Classification

## 1. Research Question
**Can supervised classification models trained on noninvasive clinical measurements accurately distinguish patients with angiographic coronary heart disease from healthy individuals, and how does an ensemble tree classifier (Random Forest) compare against an interpretable linear baseline (Logistic Regression) in sensitivity (recall) and ROC-AUC?**

### Motivation
Early screening of coronary artery disease using routine clinical attributes (blood pressure, cholesterol, electrocardiographic readings, chest pain type, and exercise stress metrics) can prioritize patients for invasive coronary angiography while reducing missed diagnoses.

## 2. Dataset (Link and Source)
- **Dataset Name:** Heart Disease Dataset (Cleveland processed subset)
- **Primary Source:** UCI Machine Learning Repository (Center for Machine Learning and Intelligent Systems, University of California, Irvine)
- **Direct Link:** [https://archive.ics.uci.edu/dataset/45/heart+disease](https://archive.ics.uci.edu/dataset/45/heart+disease)
- **DOI:** `https://doi.org/10.24432/C52P4X`
- **Original Data Collectors:** András Jánosi (Hungarian Institute of Cardiology, Budapest), William Steinbrunn (University Hospital, Zurich), Matthias Pfisterer (University Hospital, Basel), and Robert Detrano (V.A. Medical Center, Long Beach & Cleveland Clinic Foundation), 1988.
- **Size & Structure:** 303 patient records from the Cleveland Clinic Foundation (`data/processed.cleveland.data`), with 13 clinical predictor features (`age`, `sex`, `cp`, `trestbps`, `chol`, `fbs`, `restecg`, `thalach`, `exang`, `oldpeak`, `slope`, `ca`, `thal`) and 1 target column (`num`, binarized as `0` = no disease vs. `1`–`4` = disease present).

## 3. Two-Source Scan of Existing Work

1. **Detrano, R., Jánosi, A., Steinbrunn, W., Pfisterer, M. E., Schmid, J.-J., Sandhu, S., Guppy, K. H., Lee, S., & Froelicher, V. (1989).** *"International application of a new probability algorithm for the diagnosis of coronary artery disease."* **The American Journal of Cardiology**, 64(5), 304–310. DOI: [10.1016/0002-9149(89)90524-9](https://doi.org/10.1016/0002-9149(89)90524-9).
   - **Summary & Relevance:** This foundational study introduced the clinical angiography data collected from 303 Cleveland Clinic patients (the origin of the UCI Cleveland dataset) and evaluated a logistic-discriminant probability model across international cohorts (United States, Hungary, and Switzerland). It demonstrated that noninvasive clinical attributes carry measurable predictive signal (~77% baseline classification accuracy reported in subsequent ML benchmarks on the processed Cleveland cohort) while highlighting cross-hospital generalization challenges.

2. **Mohan, S., Thirumalai, C., & Srivastava, G. (2019).** *"Effective Heart Disease Prediction Using Hybrid Machine Learning Techniques."* **IEEE Access**, 7, 81542–81554. DOI: [10.1109/ACCESS.2019.2923707](https://doi.org/10.1109/ACCESS.2019.2923707).
   - **Summary & Relevance:** Mohan et al. evaluated feature-selection pipelines alongside multiple supervised classifiers on the UCI Cleveland Heart Disease dataset and proposed **HRFLM** (Hybrid Random Forest with a Linear Model). By combining linear feature characteristics with Random Forest ensemble learning, HRFLM achieved **88.7% prediction accuracy**, outperforming standalone baseline classifiers and underscoring the trade-off between linear interpretability and non-linear tree ensembles.

## 4. Planned Methodology & Evaluation
- **Technique Covered in Class:** Supervised Binary Classification (`num == 0` vs. `num > 0`).
- **Preprocessing:** Handle missing values (`?` in `ca` and `thal`, 6 rows total) via imputation or complete-case analysis, one-hot encode categorical clinical variables (`cp`, `restecg`, `slope`, `thal`), and standardize continuous features (`age`, `trestbps`, `chol`, `thalach`, `oldpeak`) inside a cross-validation pipeline.
- **Models to Compare:** Logistic Regression (interpretable linear baseline) vs. Random Forest Classifier (non-linear bagging ensemble).
- **Evaluation Metrics:** Stratified 5-fold cross-validation reporting Accuracy, Precision, Recall (Sensitivity, critical to minimize false negatives), F1-score, and ROC-AUC.

