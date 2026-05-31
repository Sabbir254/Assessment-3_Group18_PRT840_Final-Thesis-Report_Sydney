# Assessment-3_Group18_PRT840_Final-Thesis-Report_Sydney
(i)	Execution Steps
1.	Load the dataset (dataset_healthcare_iot.csv) into your Google Drive folder or local Colab environment.
2.	Open the provided Jupyter notebook (.ipynb).
3.	Run all cells in top-down order.
4.	Review outputs including model performance metrics, SHAP plots, adversarial block rates, and drift detection results.

(ii)	Environmental Requirements
1.	Python 3.9 or above
2.	Google Colab or Jupyter Notebook

(iii)	Required Libraries
1.	pandas, numpy, scikit-learn, xgboost, lightgbm, optuna, shap, matplotlib

(iv)	File Reference
1.	dataset_healthcare_iot.csv → Dataset (Section IV)
2.	ai_access_control_model.ipynb → Model implementation (Sections III & IV)
3.	results_analysis.ipynb → Evaluation and metrics (Section V)

(v)	Code Documentation 
The code includes inline comments covering:
1.	Data preprocessing steps
2.	Feature selection and transformation
3.	Model training procedures
4.	Risk score calculation
5.	Evaluation metrics (Accuracy, Precision, Recall, F1 Score, AUC, ECE)

Note: For full HIPAA §164.312(b) compliance in production, the audit call must be embedded directly within the authorisation_decision() function. See Section 5.8 of the report for details.
