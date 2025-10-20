# attrition-analysis

In this data analysis, I explored the IBM HR Analytics Employee Attrition & Performance
dataset and performed various steps to understand the factors influencing employee attrition. 

I started with data cleaning and preprocessing, where I handled missing values, reassigned targets, and dropped useless features. Then, I conducted descriptive statistics to gain insights into the data distribution and correlation between variables. I also performed feature engineering and selection to create new features and eliminate highly correlated variables.

Next, I utilized the XGBoost algorithm for classification and performed hyperparameter tuning using random search. The optimized XGBoost model achieved an accuracy of 0.8911 on the testing set. I evaluated the model's performance using evaluation metrics, such as precision, F1-score, and ROC curve. I also analyzed feature importance, cumulative gains curve, and conducted cross-validation to validate the model's performance.

Based on analysis, I found that *overtime, time spent in each company, and total satisfaction* are the most influential factors affecting employee attrition. The XGBoost model demonstrated good predictive performance in identifying attrition cases.

Overall, this analysis provides valuable insights into understanding and predicting employee attrition in an organization, allowing companies to take proactive measures to retain their valuable talent and improve employee retention rates.