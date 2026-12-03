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

## 3. Scan of Existing Work
*(Draft placeholder — to be expanded with two peer-reviewed sources and planned methodology.)*
