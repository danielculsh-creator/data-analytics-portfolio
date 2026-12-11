# Financial Stress Prediction

## 1. Project Overview
This project focuses on predicting whether an individual is likely to experience financial stress within the next 30 days using financial and transactional data.

The objective is to identify patterns in financial behaviour that may help predict future liquidity stress.

## 2. Problem Statement
Financial stress can affect an individual's ability to meet financial obligations. This project uses machine learning classification techniques to predict the likelihood of liquidity stress based on historical financial activity and customer characteristics.

## 3. Dataset
- Training records: 40,000
- Test records: 30,000
- Original training features: 183, including the target and ID columns.
- Target variable: `liquidity_stress_next_30d`

The target is imbalanced, with approximately 85% class 0 and 15% class 1.

## 4. Data Preparation and Feature Engineering
The project involved:
- Loading and inspecting the training and test datasets.
- Identifying numerical and categorical variables.
- Handling missing values using imputation.
- Scaling numerical features.
- Encoding categorical features using One-Hot Encoding.
- Excluding the ID column from model training.
- Creating additional transaction-based features, including transaction volumes, total values, average values and highest transaction amounts.

## 5. Machine Learning Models
The following classification models were evaluated:
1. Logistic Regression
2. Decision Tree
3. Random Forest
4. Gradient Boosting

## 6. Model Evaluation
Models were assessed using:
- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion Matrix
- Precision-Recall Curve

Gradient Boosting achieved the highest ROC-AUC of approximately 0.8174.

At the selected provisional probability threshold of 0.20, it achieved:
- Accuracy: 0.8115
- Precision: 0.4117
- Recall: 0.5983
- F1-score: 0.4878

The threshold was selected based on validation performance and may be adjusted depending on the relative importance of false positives and false negatives.

## 7. Feature Importance
The most influential predictive features included monthly average daily balances and deposit transaction values.

These results indicate predictive relationships, not proof of causation.

## 8. Final Predictions
The selected Gradient Boosting pipeline was refitted using all 40,000 training records and used to generate predictions for 30,000 test records.

The prediction output contains:
- `ID`
- `Predicted_Stress_Probability`
- `Predicted_Stress`

## 9. Tools and Technologies
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

## 10. Project Limitations
- The target variable is imbalanced.
- The selected threshold represents a trade-off between precision and recall.
- Validation results may differ from performance on unseen data.
- Feature importance does not establish causal relationships.

## 11. Conclusion
The project demonstrates how machine learning can be applied to financial transaction data to predict potential liquidity stress. Gradient Boosting was the strongest model among those evaluated based on ROC-AUC and the selected validation F1-score operating point.
