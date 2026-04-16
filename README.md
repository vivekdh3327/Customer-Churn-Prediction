# Customer Churn Prediction

## Project Overview
This project aims to predict whether a customer will churn (leave the telecom service) using machine learning models.

Churn prediction helps businesses identify customers at risk and take preventive actions.



## Dataset
- Telecom customer dataset
- Contains customer demographics, services, and billing information
- Target variable: **Churn (Yes/No)**



## Problem Type
- Binary Classification  
- 0 → No Churn  
- 1 → Churn  



## Steps Performed

### 1. Data Cleaning
- Converted `TotalCharges` to numeric
- Handled missing values

### 2. Feature Engineering
- Encoded categorical variables using one-hot encoding

### 3. Model Training
Trained multiple models:
- Logistic Regression
- Support Vector Machine (SVM)
- Decision Tree
- Random Forest
- XGBoost

### 4. Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC



## Results

- Random Forest and XGBoost performed best
- Balanced performance across metrics
- Churn prediction remains challenging (lower recall)
- 


## Key Insights
- Customers with longer tenure are less likely to churn
- High monthly charges may increase churn probability



## Future Improvements
- Hyperparameter tuning
- Handling class imbalance
- Advanced feature engineering



## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost



## Project Structure
churn_project/
│ 
├── data/
│ └── Tele_churn.csv
├── churn_analysis.ipynb
├── requirements.txt
└── README.md


### Final Model Selection
XGBoost and SVM provide strong overall classification performance with high ROC-AUC scores.
However, Decision Tree achieves the highest recall for churn prediction, making it more suitable for business scenarios where identifying potential churn customers is critical.

### Final Conclusion

In this project, multiple machine learning models were developed to predict customer churn in a telecom company.

The models evaluated include Logistic Regression, Decision Tree, Random Forest, Linear Support Vector Machine (Linear SVM), and XGBoost.

Among these models:
- Linear SVM and XGBoost achieved strong overall performance with high ROC-AUC scores (~0.83).
- Random Forest provided stable and balanced results across all evaluation metrics.
- Decision Tree achieved the highest recall (~0.51) for churn prediction, making it the most effective model for identifying customers likely to leave.

Although most models achieved an accuracy between 76%–80%, accuracy alone was not a reliable metric due to class imbalance in the dataset.

A key observation is the trade-off between precision and recall:
- Models like Linear SVM and XGBoost were more precise but failed to identify a large number of churn customers.
- Decision Tree captured more churn cases but had lower overall classification performance.

From a business perspective, recall is more important than accuracy, as failing to identify churn customers can lead to revenue loss.

Therefore, while ensemble models like Random Forest and XGBoost perform best overall, Decision Tree may be preferred when the goal is to maximize churn detection.

Further improvements can include:
- Hyperparameter tuning
- Handling class imbalance
- Advanced feature engineering

This project highlights the importance of selecting models based on business objectives rather than relying solely on accuracy.

### Author
Vivek D H