# Literature Review: Supervised Machine Learning for Coronary Heart Disease Prediction

This literature review surveys five peer-reviewed studies on predicting coronary heart disease (CHD) from clinical attributes, with particular focus on the UCI Cleveland Heart Disease benchmark dataset.

---

## 1. Detrano et al. (1989)
**Citation:** Detrano, R., Jánosi, A., Steinbrunn, W., Pfisterer, M. E., Schmid, J.-J., Sandhu, S., Guppy, K. H., Lee, S., & Froelicher, V. (1989). *International application of a new probability algorithm for the diagnosis of coronary artery disease.* **The American Journal of Cardiology**, 64(5), 304–310. DOI: [10.1016/0002-9149(89)90524-9](https://doi.org/10.1016/0002-9149(89)90524-9).

**Summary:**
Detrano and colleagues collected angiographic and noninvasive clinical records from patient cohorts across multiple institutions, including the 303 Cleveland Clinic patients that form the widely used UCI Cleveland dataset. They evaluated a logistic-discriminant probability model across international hospital populations and demonstrated that routine clinical measurements carry substantial diagnostic signal for coronary artery disease. At the same time, their cross-institutional results revealed that models calibrated at one medical center can lose accuracy when applied to external patient populations, underscoring the need for careful validation and calibration.

---

## 2. Mohan, Thirumalai, & Srivastava (2019)
**Citation:** Mohan, S., Thirumalai, C., & Srivastava, G. (2019). *Effective Heart Disease Prediction Using Hybrid Machine Learning Techniques.* **IEEE Access**, 7, 81542–81554. DOI: [10.1109/ACCESS.2019.2923707](https://doi.org/10.1109/ACCESS.2019.2923707).

**Summary:**
Mohan et al. investigated how combining feature selection with hybrid modeling improves cardiovascular risk classification on the UCI Cleveland Heart Disease dataset. They introduced the Hybrid Random Forest with a Linear Model (HRFLM), which pairs linear feature insights with Random Forest ensemble learning, achieving 88.7% accuracy. Their findings highlight that blending interpretable linear representations with non-linear tree ensembles captures complex clinical interactions more effectively than standalone baseline models.

---

## 3. Latha & Jeeva (2019)
**Citation:** Latha, C. B. C., & Jeeva, S. C. (2019). *Improving the accuracy of prediction of heart disease risk based on ensemble classification techniques.* **Informatics in Medicine Unlocked**, 16, 100203. DOI: [10.1016/j.imu.2019.100203](https://doi.org/10.1016/j.imu.2019.100203).

**Summary:**
Latha and Jeeva examined whether ensemble strategies—specifically bagging, boosting, and majority voting—can strengthen weak base classifiers when predicting heart disease risk on the Cleveland dataset. By aggregating diverse base learners, their ensemble approach improved classification accuracy by up to approximately 7% over individual models. They also showed that pairing ensemble classifiers with targeted feature selection further reduces noise and boosts diagnostic reliability.

---

## 4. Amin, Chiam, & Varathan (2019)
**Citation:** Amin, M. S., Chiam, Y. K., & Varathan, K. D. (2019). *Identification of significant features and data mining techniques in predicting heart disease.* **Telematics and Informatics**, 36, 82–93. DOI: [10.1016/j.tele.2018.11.007](https://doi.org/10.1016/j.tele.2018.11.007).

**Summary:**
Amin, Chiam, and Varathan systematically evaluated seven classification algorithms—including Logistic Regression, Decision Trees, k-NN, Naïve Bayes, SVM, Neural Networks, and a hybrid Vote classifier—across different feature subsets of the UCI Cleveland data. They demonstrated that eliminating redundant clinical variables and retaining only the most predictive attributes consistently improved model performance across 10-fold cross-validation. Their top configuration, a Vote ensemble combining Naïve Bayes and Logistic Regression on a reduced feature subset, reached 87.4% accuracy.

---

## 5. Ali et al. (2019)
**Citation:** Ali, L., Niamat, A., Khan, J. A., Golilarz, N. A., Xiong, X., Noor, A., Nour, R., & Bukhari, S. A. C. (2019). *An Optimized Stacked Support Vector Machines Based Expert System for the Effective Prediction of Heart Failure.* **IEEE Access**, 7, 54007–54014. DOI: [10.1109/ACCESS.2019.2909969](https://doi.org/10.1109/ACCESS.2019.2909969).

**Summary:**
Ali and co-authors developed a two-stage clinical decision system that pairs an $L_1$-regularized linear Support Vector Machine for sparse feature selection with an $L_2$-regularized SVM for final disease classification, tuned via a Hybrid Grid Search Algorithm. By shrinking uninformative clinical attributes to seven optimal features on the Cleveland dataset, their stacked architecture achieved 93.33% accuracy and reduced overfitting compared to unregularized baselines. This work demonstrates that proper regularization and feature-space refinement are especially impactful on small clinical datasets where noisy predictors degrade generalization.

---

## Synthesis & Implications for This Study
Across these five studies, two consistent themes emerge: (1) combining **clinical feature engineering/selection** with **leakage-free cross-validation** is crucial on the small 303-record Cleveland cohort, and (2) comparing an **interpretable linear baseline** (Logistic Regression) against **non-linear ensemble or regularized classifiers** (such as Random Forest and Gradient Boosting) reveals meaningful trade-offs between clinical transparency, sensitivity (recall), and overall discrimination (ROC-AUC).
