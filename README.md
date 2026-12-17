Employee Lifecycle & Attrition Predictive Analysis
📌 Project Overview
This project presents an end-to-end HR analytics and machine learning solution designed to evaluate employee lifecycle trends, assess workforce retention, identify key attrition drivers, and predict employee resignations.
Using a dataset of 3,000 employee records, the analysis combines exploratory data analysis (EDA), statistical insights, data visualisation, and predictive modelling to uncover workforce patterns and provide actionable insights that can support strategic HR decision-making.
Key Objectives
•	Analyse workforce composition, employee retention, and overall attrition trends.
•	Identify departments with the highest employee turnover.
•	Examine the relationship between employee tenure, qualifications, performance, training, and attrition.
•	Investigate employee resignation patterns and the underlying reasons for workforce exits.
•	Develop and evaluate a machine learning classification model for predicting employee resignations.
________________________________________
📊 Exploratory Data Analysis & Key Findings
1. Workforce Retention Metrics
•	Overall Exit Rate: 48.97%, representing 1,469 employees out of 3,000 who have resigned.
•	Average Tenure Before Resignation: 18.35 months, equivalent to approximately 558 days.
2. Employee Attrition Drivers
Tenure and Retention Risk
Employee attrition is particularly pronounced during the early stages of employment. Employees with 0–6 months of tenure recorded an exit rate of 82.5%, compared with approximately 15.6% among employees with more than 48 months of tenure.
This highlights the importance of effective onboarding, early employee engagement, and retention strategies during the initial stages of employment.
Resignation Reasons
The leading reported reasons for employee exits include:
•	Career Changes
•	Better Opportunities
•	Personal Reasons
Each category accounts for approximately 11–12% of recorded employee exits.
Departmental Attrition
Sales recorded the highest attrition rate at approximately 55.3%, while Customer Support recorded the lowest at approximately 45.7%.
These differences highlight the need for department-specific workforce retention strategies.
3. Training, Performance & Employee Retention
•	A moderate relationship was observed between employee tenure and the number of months since the last training session, suggesting potential differences in training frequency across tenure groups.
•	Average employee performance ratings remained relatively consistent across departments, at approximately 3.0.
•	Performance ratings alone showed limited ability to distinguish employees who resigned from those who remained.
These findings suggest that employee retention may be influenced by broader organisational factors beyond performance and training.
________________________________________
🤖 Predictive Modelling
A Random Forest Classifier was developed to predict employee resignation outcomes using historical workforce data.
Model Features
Categorical Variables
•	Department
•	Employment Status
•	Qualification
These variables were transformed using One-Hot Encoding.
Numerical Variables
•	Performance Rating
•	Months Since Last Training
Missing numerical values were handled through imputation, while numerical features were standardised before model training.
Model Architecture
The machine learning pipeline incorporated:
•	SimpleImputer: Handles missing feature values.
•	StandardScaler: Standardises numerical variables.
•	OneHotEncoder: Converts categorical variables into numerical representations.
•	ColumnTransformer: Applies the appropriate preprocessing steps to each feature group.
•	RandomForestClassifier: Performs employee attrition classification using 200 estimators and balanced class weights.
Model Evaluation
The model was evaluated using a test dataset of 600 records.
Performance Metric	Class 0	Class 1
Precision	0.51	0.49
Recall	0.49	0.50
F1-Score	0.50	0.49
Support	306	294
Overall Accuracy: 49%
Model Interpretation & Limitations
The model achieved an accuracy of approximately 49%, indicating limited predictive performance and results comparable to random classification.
This suggests that the available feature set does not sufficiently capture the underlying factors influencing employee resignation.
Further improvements could involve incorporating additional employee-related variables, including:
•	Salary and compensation structure.
•	Employee satisfaction and engagement scores.
•	Work-life balance indicators.
•	Promotion and career progression history.
•	Managerial effectiveness and employee feedback.
•	Workload and organisational climate.
These additional variables could provide stronger predictive signals and improve the model's ability to identify employees at risk of attrition.
________________________________________
🛠️ Tools & Technologies
Technology	Application
Python	Data analysis and machine learning
Pandas	Data manipulation and preprocessing
NumPy	Numerical computations
Matplotlib	Data visualisation
Seaborn	Statistical visualisation
Scikit-learn	Machine learning and model evaluation
________________________________________
⚙️ Installation & Execution
Prerequisites
Install the required Python libraries:
pip install pandas numpy seaborn matplotlib scikit-learn
Execution Workflow
1.	Data Preparation: Load the employee dataset, inspect data quality, handle missing values, and convert date columns into appropriate datetime formats.
2.	Feature Engineering: Create analytical variables, including resignation indicators, employee tenure categories, and months since the last training session.
3.	Exploratory Analysis: Examine workforce composition, attrition patterns, employee performance, training trends, and tenure distributions.
4.	Data Visualisation: Generate statistical charts, departmental comparisons, distribution plots, and correlation heatmaps.
5.	Predictive Modelling: Build and train the Random Forest classification pipeline.
6.	Model Evaluation: Assess predictive performance using precision, recall, F1-score, and accuracy.
________________________________________
💡 Business Value & Recommendations
The analysis provides insights that can help organisations:
•	Strengthen employee onboarding and early-stage retention programmes.
•	Investigate departmental differences in employee turnover.
•	Improve employee engagement and career development opportunities.
•	Review training strategies and identify potential development gaps.
•	Enhance workforce planning through data-driven HR decisions.
•	Identify opportunities to improve future employee attrition prediction models.
________________________________________
📌 Conclusion
This project demonstrates how Python-based data analytics and machine learning can be applied to human resource management to understand workforce dynamics and employee attrition.
Although the initial predictive model achieved limited accuracy, the exploratory analysis revealed meaningful retention patterns, particularly around early employee exits and departmental turnover.
The project also establishes a foundation for more advanced HR analytics through richer employee data, improved feature engineering, and further model optimisation.

