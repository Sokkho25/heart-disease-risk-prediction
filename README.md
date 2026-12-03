# Heart Disease Risk Prediction (Classification Study)

A supervised machine learning classification project studying clinical risk factors for coronary heart disease using the **UCI Heart Disease (Cleveland)** dataset.

**Project Status:** Active — literature review, experimental methodology, and supervised classification experiment (`experiment.ipynb`) completed.

## Overview
This project explores binary classification techniques (Logistic Regression, Random Forest, and Gradient Boosting) to predict the presence of coronary heart disease from standard noninvasive clinical measurements.

## Dataset
- **Name:** Heart Disease Dataset (Cleveland processed subset)
- **Source:** UCI Machine Learning Repository — [https://archive.ics.uci.edu/dataset/45/heart+disease](https://archive.ics.uci.edu/dataset/45/heart+disease) (DOI: `10.24432/C52P4X`)
- **Records:** 303 patient instances, 14 standard attributes (13 clinical predictors + 1 target variable)

## Repository Structure
- `data/` — Dataset file and schema documentation
- `proposal.md` — Initial research question, dataset documentation, and two-source scan
- `literature_review.md` — Summaries of five peer-reviewed heart disease prediction studies
- `methodology.md` — Refined research question, cleaning, feature engineering, modeling, and evaluation plan
- `experiment.ipynb` — End-to-end executed experiment notebook with visible outputs, comparisons, and findings
- `requirements.txt` — Python package dependencies for reproducible execution
- `CONFLICT_NOTES.md` — Documentation of merge conflict and manual resolution
