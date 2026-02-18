# Employee Attrition Prediction: A Comparative Machine Learning Study

## 📌 Project Overview
This project addresses a critical organizational challenge: **Employee Attrition Prediction**. Attrition represents a significant strategic and financial burden, leading to the loss of human capital and organizational expertise. 

The primary objective was to build and compare multiple classification models, including **Random Forest** and **Deep Learning (ANN)**, to identify the most reliable predictor for actionable HR recommendations.

## 📊 Dataset & Insights
The project utilized the **IBM HR Analytics Employee Attrition & Performance** dataset.

* **Size**: 1,470 employees and 35 distinct features.
* **Target Variable**: Binary classification of the `Attrition` column ("Yes" or "No").
* **Class Imbalance**: The dataset is skewed, with 16.1% Attrition ("Yes") vs. 83.9% Retention ("No").
* **Evaluation Strategy**: We prioritized **ROC-AUC** and **F1-Score** to ensure accurate assessment of the minority class.

### Key Findings
* **Top Predictor**: `OverTime` is the single strongest risk factor (+0.25 correlation).
* **High-Risk Roles**: Research & Development and Sales are the primary drivers of attrition.
* **Stabilizing Factors**: Higher `Monthly Income`, `Age`, and `Total Working Years` act as key factors promoting retention.

## 🛠️ Methodology
1.  **Cleaning**: Dropped constant features (`EmployeeCount`, `StandardHours`, `Over18`).
2.  **Stratified Splitting**: 80/20 split with `stratify=y` to maintain class proportions.
3.  **Encoding**: `LabelEncoder` for target; **One-Hot Encoding** for categorical features.
4.  **Scaling**: `StandardScaler` applied to numerical features to prevent data leakage.

## 📈 Performance Results

| Model | Accuracy | F1-Score (Yes) | ROC-AUC |
| :--- | :--- | :--- | :--- |
| **Logistic Regression** | **0.748** | **0.448** | **0.796** |
| XGBoost | 0.867 | 0.381 | 0.777 |
| SVM (RBF) | 0.473 | 0.317 | 0.637 |
| Random Forest | 0.837 | 0.172 | 0.773 |
| Neural Network (ANN) | 0.820 | 0.159 | 0.631 |

**Strategic Selection**: **Logistic Regression** was chosen as the optimal model. While XGBoost had higher accuracy, Logistic Regression provided the best balance for identifying true leavers (Recall = 0.638).

## 💡 Recommendations for HR
* **Limit Overtime**: Address mandatory overtime immediately as the primary risk factor.
* **Targeted Retention**: Focus resources on the R&D and Sales departments, specifically Laboratory Technicians.
* **Future Work**: Apply SMOTE for better class balancing and fine-tune the ANN architecture.
