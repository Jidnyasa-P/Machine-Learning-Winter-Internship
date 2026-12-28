# Machine Learning Winter Internship — Titanic Survival Prediction

End-to-end machine learning workflow completed for the **YuvaIntern Machine Learning Winter Internship** (Dec 2026 – Jan 2027). Using the classic **Titanic dataset (891 passengers)**, this project covers exploratory data analysis, preprocessing, baseline modeling, feature engineering, hyperparameter tuning, and model interpretability.

---

## Project Roadmap & Deliverables

| Week | Module | Key Objectives | Status |
| :--- | :--- | :--- | :---: |
| **Week 1** | **Explore a Dataset** | Supervised vs. unsupervised learning review, `pandas` dataset inspection (`shape`, `dtypes`, missing values, summary stats), and 4 `matplotlib`/`seaborn` visualizations. | Completed |
| **Week 2** | **Prepare the Data** | Missing value imputation, binary/one-hot encoding, `StandardScaler` normalization, stratified 80/20 train-test split, and top-5 feature selection. | Completed |
| **Week 3** | **Train Two Models** | Trained and evaluated **Logistic Regression** vs. **Random Forest** using accuracy, precision, recall, F1-score, and confusion matrices. | Completed |
| **Week 4** | **Improve & Present** | Feature engineering (`family_size`, `is_alone`), `GridSearchCV` hyperparameter tuning, feature importance analysis, and executive summary. | Completed |

---

## Key Results & Model Progression

All models were evaluated on the same **20% unseen test split (179 passengers)** using stratified sampling:

| Model Stage | Accuracy | Precision | Recall | F1-Score |
| :--- | :---: | :---: | :---: | :---: |
| **Logistic Regression (Baseline)** | 80.45% | 0.7931 | 0.6667 | 0.7244 |
| **Random Forest (Week 3 Default)** | 81.56% | 0.8000 | 0.6957 | 0.7442 |
| **Random Forest (Week 4 Baseline)** | 81.01% | 0.7966 | 0.6812 | 0.7344 |
| **Random Forest + Feature Engineering (`family_size`, `is_alone`)** | **82.68%** | **0.7969** | **0.7391** | **0.7669** |
| **Random Forest + Feature Engineering + `GridSearchCV`** | 80.45% | 0.7931 | 0.6667 | 0.7244 |

### Top Feature Importances (Tuned Random Forest)
1. **`sex` (34.18%)** — Strongest predictor reflecting evacuation priority for women (74.2% female survival vs. 18.9% male survival).
2. **`fare` (21.84%)** — Higher ticket prices corresponded to upper-deck cabins closer to lifeboats.
3. **`age` (17.15%)** — Captures higher survival odds for young children alongside adult variations.
4. **`pclass` (11.30%)** — Separates 1st-class survival rates (63.0%) from 3rd-class rates (24.2%).
5. **`family_size` (5.58%)** — Engineered feature (`sibsp + parch + 1`) outperforming individual sibling/parent counts.

---
