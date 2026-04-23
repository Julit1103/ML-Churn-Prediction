\# 📊 Customer Churn Prediction: Project Report



\## 1. Project Objective

The primary goal of this project was to transform raw, fragmented customer data into a unified, machine-learning-ready dataset. The objective is to enable the development of a predictive model that can identify customers at risk of "churning" (discontinuing service) based on their historical behavior, demographics, and service interactions.



\## 2. Data Gathering \& Integration

We consolidated five distinct data sheets into a single "Master Dataset." The integration process relied on a Left Join strategy, using `CustomerID` as the primary key.

\* \*\*Base Table:\*\* We used the Demographic sheet as the foundation to ensure that the final dataset represents a comprehensive view of each individual customer.

\* \*\*Master Join Flow:\*\* The integration proceeded from Demographics to Transactional features, then to Service Interactions, Digital Behavior, and finally the Target Variable (`ChurnStatus`). This hierarchical approach ensured that no customer data was lost during the merging process.



\## 3. Data Selection \& Rationale

To build an accurate model, we selected features based on their potential to signal churn:

\* \*\*Demographics:\*\* Provided the foundational profile (age, gender, etc.) to detect if churn is concentrated within specific customer segments.

\* \*\*Transaction History:\*\* Captured spending habits and purchase frequency, which are vital for understanding how much a customer values the service.

\* \*\*Customer Interactions:\*\* Specifically tracked `UnresolvedCount`. This is a high-priority feature because unresolved service issues are the most frequent catalysts for customer dissatisfaction.

\* \*\*Digital Behavior:\*\* Logins and service usage patterns served as a "pulse check" on customer engagement.



\## 4. Feature Engineering: Solving Data Format Challenges

A significant portion of this project involved converting raw data into actionable features:

\* \*\*Aggregating "Long" Data:\*\* Sheets 2 and 3 contained multiple rows per customer. Direct merging would have created duplicate customer records and distorted the analysis. We aggregated this data to a single row per customer, using methods like `.sum()` for lifetime spend, `.count()` for interaction frequency, and pivot tables for category-specific spending.

\* \*\*Temporal Logic:\*\* Raw dates (e.g., `TransactionDate`) cannot be used by ML algorithms. We converted these into numerical "Recency" metrics (e.g., Days Since Last Interaction). This allows the model to calculate how "fresh" or "stale" a customer’s relationship is with the brand.

\* \*\*Data Cleaning:\*\* We removed empty columns (`Column1`) and unique identifiers (`TransactionID`, `InteractionID`) that provided no predictive value, ensuring the model focuses only on meaningful data.



\## 5. Exploratory Data Analysis (EDA)

EDA was performed to validate our features before modeling:

\* \*\*Heatmap Analysis:\*\* Revealed that while variables like `TotalTransactions` and `TotalSpent` are highly correlated with each other, their relationship to `ChurnStatus` is more complex and non-linear.

\* \*\*Box Plot Insights:\*\* We compared churners vs. non-churners across key metrics. The `LoginFrequency` box plot was a standout finding, showing that churned customers have a distinctly lower median login rate. This serves as an early-warning signal for potential churn.

\* \*\*Distribution Check:\*\* Age distributions showed no significant difference between churners and non-churners, indicating that age might be a lower-priority feature for the final model.



\## 6. Preprocessing \& Standardization

Before feeding the data into a machine learning model, we applied a standardized preprocessing pipeline:

\* \*\*Standardization:\*\* We used `StandardScaler` to ensure that all numerical features (e.g., Age vs. TotalSpent) are on a comparable scale. This prevents features with large values from overpowering those with smaller values during model training.

\* \*\*One-Hot Encoding:\*\* Categorical variables were converted to binary format using `OneHotEncoder`. By setting `drop='first'`, we eliminated redundant columns, ensuring the model remains computationally efficient.

\* \*\*Data Integrity:\*\* The final dataset contains 1,000 unique, clean records with zero missing values, providing a robust, high-integrity foundation for future predictive modeling.



\## 7. Model Training: Selected Algorithm and Rationale

After preprocessing the data and evaluating 9 different machine learning algorithms (including ensemble methods like XGBoost and Random Forest) using Stratified 5-Fold Cross Validation, \*\*Logistic Regression\*\* was selected as the final model.



\*\*Rationale for this choice:\*\*

\* \*\*Handling Class Imbalance:\*\* Customer churn datasets inherently have a class imbalance. Logistic Regression allows for the seamless integration of `class\_weight='balanced'`, which penalizes the model heavier for missing the minority class.

\* \*\*Probability Outputs:\*\* Unlike some models that only output a hard 1 or 0, Logistic Regression outputs a probability (e.g., \*"This customer has a 72% chance of churning"\*). This allowed us to perform threshold tuning to align the model's sensitivity with business costs.

\* \*\*High Interpretability:\*\* In a business context, stakeholders often want to know \*why\* a prediction was made. Logistic Regression provides clear coefficients, allowing us to see exactly which features (e.g., Unresolved Support Tickets, Recency) drive churn.

\* \*\*Performance:\*\* It achieved a highly competitive F1 score during cross-validation without the risk of severe overfitting often seen in complex tree-based models on noisy data.



\## 8. Model Performance Metrics and Evaluation Results

The model's evaluation was split into two phases to demonstrate the impact of prediction thresholds.



\*\*Baseline Evaluation (Default 0.50 Threshold):\*\*

At the standard 50% probability threshold, the model prioritized a balance between precision and recall.

\* \*\*Recall:\*\* 46% \*(Successfully identified 19 out of 41 true churners)\*

\* \*\*Precision:\*\* 20% \*(Of those predicted to churn, 20% actually did)\*

\* \*\*F1-Score:\*\* 0.28

\* \*\*Confusion Matrix:\*\* 83 True Negatives, 76 False Positives, 22 False Negatives, 19 True Positives.



\*\*Tuned Evaluation (Optimized 0.30 Threshold):\*\*

To maximize the capture of churning customers, we tuned the decision threshold down to 0.30.

\* \*\*Recall:\*\* 95% \*(Successfully identified 39 out of 41 true churners)\*

\* \*\*Precision:\*\* 21%

\* \*\*F1-Score:\*\* 0.35 \*(Best achieved)\*

\* \*\*Confusion Matrix:\*\* 15 True Negatives, 144 False Positives, 2 False Negatives, 39 True Positives.



\*\*Evaluation Conclusion:\*\*

By lowering the threshold, the model's Recall skyrocketed to 95%. While this increased the False Positive rate (flagging loyal customers as churn risks), it successfully ensured that almost no churning customers slipped through the cracks.



\## 9. Business Utilization and Potential Improvements

\*\*Business Utilization:\*\*

\* \*\*Tiered Retention Campaigns:\*\* Instead of treating all predictions equally, the business can use the model's probability outputs to create tiered interventions:

&#x20; \* \*High-Risk (Probability > 0.70):\* Expensive interventions. Call the customer or offer a \\$50 credit.

&#x20; \* \*Medium-Risk (Probability 0.30 - 0.69):\* Cheap interventions. Send an automated "We miss you" email with a small 5% discount code.

\* \*\*Customer Support Prioritization:\*\* Customers flagged by the model as high churn risks can be automatically routed to the front of the queue when they submit a customer service ticket.



\*\*Areas for Improvement:\*\*

\* \*\*Feature Engineering \& Data Collection:\*\* The high False Positive rate indicates that the current data lacks a strong, definitive signal separating some loyal customers from churners. Collecting new behavioral data (e.g., app login duration, specific page clicks, or customer satisfaction survey scores) would drastically improve model precision.

\* \*\*Advanced Imbalance Techniques:\*\* Future iterations could explore Synthetic Minority Over-sampling Technique (SMOTE) to synthetically generate more examples of churning customers during training, rather than relying solely on class weights.

\* \*\*Pipeline Automation:\*\* The current workflow is contained within a Jupyter Notebook. The next technical improvement is wrapping this model in an Object-Oriented Python script (`.py`) and deploying it as an API (FastAPI) so the business can stream live customer data to it in real-time.



\## 10. Conclusion

The dataset is now optimized for non-linear predictive algorithms such as Random Forest or XGBoost. By synthesizing demographic, transactional, and behavioral data, we have created a clear and actionable dataset. This structured approach ensures that the model will be able to pick up on subtle signs of customer disengagement, allowing the business to intervene effectively before a customer leaves.



\---

\## 11. Appendix: Data Processing Pipeline \& EDA

\*(Visualizations, data pipelines, and detailed code logic are housed within the Jupyter Notebook associated with this repository).\*

