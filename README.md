#Student Performance Analysis and Prediction
-Project Overview

This project analyzes student academic performance based on key factors such as study hours, attendance, assignments, and previous scores. It also uses a Machine Learning model (Linear Regression) to predict final exam scores.

The goal is to understand how different academic habits influence student outcomes and to build a simple predictive system.

##Dataset Description

The dataset contains the following features:

Name → Student name
Study_Hours → Hours spent studying
Attendance → Class attendance percentage
Assignments → Number of assignments completed
Previous_Score → Previous academic performance
Final_Score → Actual final exam score (target variable)
##Technologies Used
Python 
Pandas 
Matplotlib 
Scikit-learn 
##Methodology
Created and structured dataset using Pandas
Performed Exploratory Data Analysis (EDA)
Calculated correlation between variables
Visualized relationships using scatter plots
Trained a Linear Regression model
Predicted final scores based on input features
Compared actual vs predicted values
##Key Findings
Previous Score is the strongest predictor of final performance (correlation ≈ 0.99)
Assignments, Study Hours, and Attendance also show strong positive impact (≈ 0.93–0.95)
Students with higher discipline and consistency tend to perform better
##Results
### Performance Summary
Average Final Score: 67.0
Highest Score: 85
Lowest Score: 55
###Model Predictions

The Linear Regression model predicted scores very close to actual values:

Student	Actual Score	Predicted Score
Stanzin	55	53.82
Lhamo	60	60.88
Padma	70	70.29
Rigzin	85	84.41
Adol	65	65.59
##Insights
Academic performance is highly influenced by consistent study habits
Previous performance plays a major role in future outcomes
Attendance and assignment completion significantly improve results
Simple ML models can effectively predict student performance trends
##Limitations
Dataset is very small (5 students only)
Real-world performance data may be more complex and less linear
Model accuracy may vary with larger datasets
##Future Improvements
Use larger dataset for better accuracy
Try advanced models (Random Forest, Decision Tree)
Add performance classification (A, B, C grades)
Build interactive dashboard using Streamlit
##Conclusion

This project demonstrates how machine learning can be applied to analyze and predict student performance based on academic behavior. It highlights the importance of study habits, attendance, and previous performance in determining final outcomes.

##Author

Rigzin Dolkar
