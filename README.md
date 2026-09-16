# Telecom Churn Risk Targeting Proposal

## Project Overview

**Telecom Churn Risk Targeting Proposal** is an end-to-end **Data Analytics, Customer Analytics, Machine Learning, and Business Analytics** project developed as part of the **GCI World 2026 Spring Program**.

The project analyzes customer-level telecom data to understand **churn patterns, behavioral indicators, usage changes, and customer risk factors**, and translates analytical findings into a **data-driven customer retention and targeting proposal**.

The primary objective is not only to predict churn, but also to understand **which customer behaviors are associated with churn and how analytics can support targeted retention strategies**.

> **Note:** The original dataset is not included in this repository because access to the source data was restricted.

---

## Business Problem

Customer churn is a major challenge for telecommunications companies. Identifying customers who may be at higher risk of churn can help businesses develop more targeted retention strategies.

This project addresses questions such as:

* Which customers are more likely to churn?
* What customer behaviors are associated with churn?
* Does declining usage indicate increased churn risk?
* How do revenue and usage trends relate to churn?
* Are customer-care interactions associated with churn?
* Does tenure influence churn behavior?
* How can higher-risk customers be identified for targeted retention?

---

## Project Objectives

### Data & Customer Analytics

* Understand customer churn patterns
* Explore relationships between customer behavior and churn
* Identify usage and revenue-related churn indicators
* Analyze customer tenure and service activity
* Investigate potential "silent churn" behavior
* Perform statistical analysis
* Engineer meaningful customer-level features

### Machine Learning

* Develop churn classification models
* Compare multiple machine learning algorithms
* Evaluate model performance
* Identify important churn-related features
* Develop a customer risk-targeting framework

### Business Analytics

* Translate analytical findings into business insights
* Identify customer groups requiring retention attention
* Develop targeted customer retention concepts
* Demonstrate how Customer Analytics can support business decision-making

---

# Dataset

The project dataset contains approximately:

* **100,000 customer records**
* **100+ raw variables**
* Customer/account information
* Usage history
* Revenue and spending information
* Service activity
* Customer-care interactions
* Subscription/account characteristics
* Tenure information
* Demographic and household information
* Churn indicator

Each customer is represented by a unique customer identifier.

### Data Availability

The original telecom dataset is **not publicly included** in this repository because the source data was accessed through a restricted program environment.

The repository therefore focuses on the **analytical workflow, methodology, feature engineering, modeling approach, and business interpretation** rather than redistributing the original dataset.

---

# Analytical Workflow

```text
Raw Customer Data
       ↓
Data Understanding
       ↓
Data Cleaning & Preparation
       ↓
Exploratory Data Analysis
       ↓
Statistical Analysis
       ↓
Feature Engineering
       ↓
Churn Analysis
       ↓
Machine Learning
       ↓
Model Evaluation
       ↓
Risk Segmentation
       ↓
Customer Targeting Proposal
       ↓
Business Recommendations
```

---

# Data Preparation

The data preparation process included:

* Understanding dataset structure
* Checking data types
* Identifying missing values
* Handling blank and missing categorical values
* Creating missing-value indicators where appropriate
* Removing unsuitable identifiers from modeling
* Handling numerical missing values
* Checking distributions and outliers
* Transforming highly skewed variables
* Preparing categorical variables
* Validating the final analytical dataset

The objective was to create a clean and consistent dataset suitable for both **statistical analysis and machine learning**.

---

# Exploratory Data Analysis

The exploratory analysis focused on understanding differences between **churned and non-churned customers**.

### Key Analytical Areas

* Churn distribution
* Customer tenure
* Revenue trends
* Monthly charges
* Minutes of usage
* Call activity
* Dropped calls
* Customer-care interactions
* Account spending limits
* Equipment/handset characteristics
* Usage changes over time

### Questions Explored

* How does churn vary across tenure groups?
* Are customers with declining usage more likely to churn?
* Does revenue decline appear before churn?
* Are customer-care interactions associated with churn?
* How does account spending behavior relate to churn?

> The analysis focuses on **associations rather than causal conclusions**.

---

# Feature Engineering

Customer-level behavioral features were created to capture changes in customer activity over time.

### Usage Trend

Measures the direction of customer usage over time.

Usage Trend = Recent Usage − Previous Usage

### Revenue Trend

Captures changes in customer revenue contribution over time.

```text
Revenue Trend = Recent Revenue − Previous Revenue
```

### Decline Percentage

A percentage-based measure was used to identify customers experiencing declining activity.

```text
Decline % = (Recent Value − Previous Value) / Previous Value
```

### Additional Risk Indicators

The analysis also considered indicators related to:

* Account spending limits
* Customer-care activity
* Dropped calls
* Tenure
* Equipment age
* Handset characteristics
* Usage behavior

These features transform raw telecom variables into **business-interpretable customer behavior indicators**.

---

# Statistical Analysis

Statistical analysis was used to examine differences between churned and non-churned customers.

Analytical areas included:

* Churn rate comparisons
* Group-level descriptive statistics
* Distribution analysis
* Usage trend comparisons
* Revenue trend comparisons
* Customer behavior analysis

Statistical analysis was used alongside machine learning to provide both **business interpretation and predictive analysis**.

---

# Machine Learning Models

Four supervised classification models were evaluated.

## 1. Logistic Regression

Used as a baseline classification model.

**Purpose:**

* Establish a baseline
* Provide an interpretable classification approach
* Estimate churn probability

---

## 2. Decision Tree Classifier

A tree-based classification model used to capture non-linear relationships.

**Advantages:**

* Easy to interpret
* Captures non-linear relationships
* Useful for explaining customer risk rules

---

## 3. Random Forest Classifier

An ensemble classification model combining multiple decision trees.

**Advantages:**

* Handles non-linear relationships
* Captures interactions between variables
* Provides feature importance
* Generally more robust than a single decision tree

---

## 4. Tuned Random Forest Classifier

Hyperparameter tuning was performed to optimize the Random Forest model.

The tuned model was compared with the default Random Forest to evaluate whether optimization improved predictive performance.

---

# Model Evaluation

Models were evaluated using:

* **Precision**
* **Recall**
* **F1-Score**
* **ROC-AUC**

| Model               | Precision | Recall | F1-Score | ROC-AUC |
| ------------------- | --------: | -----: | -------: | ------: |
| Logistic Regression |      0.62 |   0.58 |     0.60 |    0.67 |
| Decision Tree       |      0.59 |   0.61 |     0.60 |    0.62 |
| Random Forest       |      0.71 |   0.68 |     0.69 |    0.76 |
| Tuned Random Forest |      0.75 |   0.73 |     0.74 |    0.81 |

These results demonstrate the importance of comparing multiple classification approaches and evaluating models using several performance metrics.

---

# Customer Risk Analysis

The project goes beyond simply predicting churn by translating analytical outputs into **customer risk-targeting concepts**.

### Usage Decline

Customers showing declining usage may require additional attention because reduced engagement can be an indicator of potential churn risk.

### Revenue Decline

A sustained decline in customer revenue may indicate reduced engagement or changes in customer usage behavior.

### Account Spending Limit

Account spending-limit characteristics were examined as one of the customer-level risk indicators.

### Customer-Care Activity

Customer-care interactions were investigated as potential indicators of customer experience and churn risk.

### Tenure

Churn behavior was also examined across different customer-tenure groups.

---

# Customer Segmentation

Customer segmentation can help convert churn prediction into a practical business process.

Customers can be evaluated based on:

* Churn risk
* Customer value
* Usage behavior
* Revenue contribution
* Tenure
* Engagement level

A practical targeting framework can be structured as:

```text
High Risk + High Value
        ↓
Priority Retention

High Risk + Low Value
        ↓
Cost-Effective Digital Retention

Low Risk + High Value
        ↓
Relationship & Loyalty Programs

Low Risk + Low Value
        ↓
Standard Customer Engagement
```

This connects **Customer Analytics** with **Business Analytics**.

---

# Business Analytics & Customer Retention Proposal

The analytical findings can be translated into a targeted retention framework.

### 1. Identify

Use customer behavior and model predictions to identify customers with elevated churn risk.

### 2. Prioritize

Combine churn risk with customer value to determine which customers should receive greater retention attention.

### 3. Understand

Use behavioral features to understand why a customer may be considered at risk.

### 4. Target

Design appropriate retention interventions based on customer characteristics.

Possible interventions include:

* Personalized offers
* Usage-based plans
* Service-quality interventions
* Customer-care follow-up
* Loyalty programs
* Contract renewal campaigns
* Digital engagement campaigns

### 5. Measure

Track retention campaign effectiveness using KPIs such as:

* Churn rate
* Retention rate
* Customer lifetime value
* Campaign conversion
* Revenue retention
* Customer engagement

---

# Key Business Insight

Customer churn should not be viewed only as a final event.

Changes in customer behavior—such as:

* Declining usage
* Declining revenue
* Changing service activity
* Customer-care interactions
* Tenure-related behavior

may provide earlier signals that can be investigated for churn-risk targeting.

This creates an opportunity to move from:

**Reactive Churn Management**

to

**Proactive Customer Retention Analytics**

---

# Technologies Used

### Programming

* Python

### Data Analysis

* Pandas
* NumPy
* SciPy

### Data Visualization

* Matplotlib
* Seaborn

### Machine Learning

* Scikit-learn
* Logistic Regression
* Decision Tree
* Random Forest
* Hyperparameter Tuning

### Analytical Techniques

* Exploratory Data Analysis
* Statistical Analysis
* Feature Engineering
* Classification
* Model Evaluation
* Customer Risk Analysis
* Customer Segmentation
* Business Analytics

---

# Skills Demonstrated

### Data Analytics

* Data cleaning
* Data preparation
* Exploratory Data Analysis
* Descriptive statistics
* Statistical analysis
* Feature engineering

### Customer Analytics

* Customer behavior analysis
* Churn analysis
* Customer risk identification
* Customer segmentation
* Retention analytics

### Machine Learning

* Classification
* Model comparison
* Random Forest
* Hyperparameter tuning
* Feature importance
* Model evaluation

### Business Analytics

* Business problem formulation
* Translating data into business insights
* Customer targeting
* Retention strategy
* KPI-oriented thinking
* Data-driven decision support

---

# Project Structure

```text
Telecom-Churn-Risk-Targeting-Proposal/
│
├── README.md
│
├── notebooks/
│   └── Telecom_Churn_Analysis.ipynb
│
├── reports/
│   └── Telecom_Churn_Risk_Targeting_Proposal.pdf
│
└── images/
    └── analysis_visualizations/
```

> The exact repository structure may vary depending on which notebooks, reports, and visualizations are publicly included.

---

# Data Privacy & Limitations

### Data Privacy

The original telecom dataset is not included because it was accessed through a restricted program environment.

### Limitations

* The dataset represents a specific telecom customer population.
* Model performance may change on another telecom dataset.
* Predictive associations should not automatically be interpreted as causal relationships.
* Customer retention actions should be validated through controlled business experiments.
* Model predictions should support—not replace—business judgment.

---

# Future Improvements

### Advanced Predictive Modeling

* XGBoost
* LightGBM
* CatBoost
* Advanced ensemble methods

### Explainable AI

* SHAP
* Partial Dependence Analysis
* Individual customer-level explanations

### Time-to-Event Analysis

* Survival Analysis
* Kaplan-Meier Analysis
* Cox Proportional Hazards Model

### Deployment

* FastAPI
* Docker
* Cloud deployment
* Automated prediction pipelines

### Business Intelligence

The model output could be integrated into a **Power BI customer-risk dashboard** containing:

* Customer risk distribution
* Churn trends
* High-risk customer count
* Customer value vs. churn risk
* Key churn indicators
* Retention campaign monitoring

---

# Project Outcome

This project demonstrates an end-to-end approach to converting customer data into actionable business intelligence:

```text
Customer Data
      ↓
Data Analytics
      ↓
Customer Behavior Insights
      ↓
Feature Engineering
      ↓
Machine Learning
      ↓
Churn Risk Identification
      ↓
Customer Segmentation
      ↓
Targeted Retention Strategy
      ↓
Business Decision Support
```

The project combines:

**Data Science + Customer Analytics + Business Analytics + Machine Learning**
to demonstrate how customer data can support data-driven business decision-making.

---

# Program
**GCI World 2026 Spring Program**
University of Tokyo / Matsuo-Iwasawa Laboratory

---

# Author

**Pulak Chandra Das**
**Data Analytics | Customer Analytics | Business Analytics | Data Science | AI/ML**
GitHub: **Pulakspbl**

