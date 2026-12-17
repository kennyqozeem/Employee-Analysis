# 👥 Employee Lifecycle & Attrition Predictive Analysis

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)

An end-to-end HR analytics and machine learning project that explores why employees leave and tests whether resignations can be predicted, using **3,000 employee records**.

## 📑 Contents

- [Highlights](#-highlights)
- [Objectives](#-objectives)
- [Key Findings](#-key-findings)
- [Predictive Modelling](#-predictive-modelling)
- [Recommendations](#-recommendations)
- [Getting Started](#️-getting-started)
- [Future Work](#-future-work)

## ✨ Highlights

| Metric | Result |
|---|---|
| Employee records | 3,000 |
| Overall exit rate | **48.97%** (1,469 resignations) |
| Average tenure before resignation | **18.35 months** (about 558 days) |
| Exit rate, 0–6 months tenure | **82.5%** |
| Exit rate, over 48 months tenure | **15.6%** |
| Model accuracy | **49%** (not yet predictive) |

## 🎯 Objectives

- Analyse workforce composition, retention and attrition trends.
- Identify the departments with the highest turnover.
- Examine how tenure, qualifications, performance and training relate to attrition.
- Investigate resignation patterns and reasons for leaving.
- Build and evaluate a classification model that predicts resignations.

## 📊 Key Findings

### ⏳ Early tenure is the highest-risk period

Employees with 0–6 months of tenure had an exit rate of **82.5%**, compared with about **15.6%** for those with more than 48 months. This points to onboarding and early engagement as priorities.

### 🏢 Attrition varies by department

| Department | Attrition rate |
|---|---|
| Sales (highest) | ~55.3% |
| Customer Support (lowest) | ~45.7% |

### 🚪 Reasons for leaving

The leading reported reasons each account for about 11–12% of exits:

- Career changes
- Better opportunities
- Personal reasons

### 📈 Training and performance

- Tenure and months since last training showed a moderate relationship.
- Average performance ratings were consistent across departments, at about 3.0.
- Performance rating alone did little to separate leavers from stayers.

## 🤖 Predictive Modelling

A **Random Forest Classifier** (200 estimators, balanced class weights) was trained to predict resignation.

```mermaid
flowchart LR
    A[Employee data] --> B[Numerical features]
    A --> C[Categorical features]
    B --> D[SimpleImputer] --> E[StandardScaler]
    C --> F[OneHotEncoder]
    E --> G[ColumnTransformer output]
    F --> G
    G --> H[Random Forest]
```

### Features

| Type | Features |
|---|---|
| Categorical | Department, Employment Status, Qualification |
| Numerical | Performance Rating, Months Since Last Training |

### Results (test set: 600 records)

| Class | Precision | Recall | F1-score | Support |
|---|---|---|---|---|
| 0 | 0.51 | 0.49 | 0.50 | 306 |
| 1 | 0.49 | 0.50 | 0.49 | 294 |

**Overall accuracy: 49%**

> [!IMPORTANT]
> The model performs no better than chance. Always predicting class 0 would score 51% on this test set. It should **not** be used to make decisions about employees.

The current features do not appear to capture what drives resignation. The value of this project so far lies in the exploratory analysis and in establishing a baseline pipeline.

## 💡 Recommendations

1. **Strengthen onboarding** and early-stage retention programmes.
2. **Investigate departmental differences**, starting with Sales.
3. **Improve career development** and employee engagement.
4. **Review training coverage** to identify development gaps.
5. **Collect richer data** before relying on attrition predictions.

## ⚙️ Getting Started

### Installation

```bash
pip install pandas numpy seaborn matplotlib scikit-learn
```

### Workflow

1. **Data preparation:** load and inspect the data, handle missing values, convert date columns.
2. **Feature engineering:** create resignation indicators, tenure categories and months since last training.
3. **Exploratory analysis:** examine composition, attrition, performance, training and tenure.
4. **Visualisation:** plot distributions, departmental comparisons and correlation heatmaps.
5. **Modelling:** build and train the Random Forest pipeline.
6. **Evaluation:** report precision, recall, F1-score and accuracy.

## 🛠️ Tech Stack

| Tool | Use |
|---|---|
| Python | Analysis and machine learning |
| pandas | Data manipulation |
| NumPy | Numerical computation |
| Matplotlib, Seaborn | Visualisation |
| scikit-learn | Modelling and evaluation |

## 🔭 Future Work

Add features likely to carry stronger signal:

- Salary and compensation
- Satisfaction and engagement scores
- Work-life balance and workload
- Promotion and career history
- Manager effectiveness and employee feedback
- Organisational climate
