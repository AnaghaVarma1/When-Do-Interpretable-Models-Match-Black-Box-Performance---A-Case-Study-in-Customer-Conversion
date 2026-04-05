# When Do Interpretable Models Match Black-Box Performance? A Case Study in Customer Conversion

*Please note that the dataset cannot be shared due to confidentiality constraints.*

## Overview

This project investigates a central question in applied machine learning:

**When can simple, interpretable models match the performance of complex black-box models?**

Using a real-world customer conversion setting, multiple modelling approaches are compared to understand whether increased complexity leads to meaningful performance improvements.

---

## Problem

The task is a binary classification problem:

- Predict whether a customer will convert (make a purchase)  
- Target variable: `target_converted` (1 = converted, 0 = not converted)  

Beyond prediction accuracy, the focus is on evaluating the trade-off between model performance and interpretability.

---

## Data

The dataset consists of anonymised customer-level behavioural and transactional data, including:

- Customer attributes  
- Marketing activity  
- Session-level interaction data  
- Product information  
- Purchase (order) data  

Due to confidentiality constraints, the raw dataset is not included.

---

## Methodology

### Target Construction

The target variable is derived from purchase behaviour:

- Customers with at least one recorded order are labelled as converted (1)  
- All others are labelled as non-converted (0)  

---

### Feature Engineering

Key considerations in feature design:

- Point-in-time correctness enforced to prevent data leakage  
- Post-conversion data excluded from features  
- Session data aggregated to the customer level  
- Feature binning applied to support interpretability  
- Binary features used for scorecard construction  

---

### Train/Test Strategy

- Time-based split applied to preserve chronological structure  
- Approximate 80/20 train-test split  
- Ensures realistic evaluation and avoids forward-looking bias  

---

## Models

The following models are compared:

- Logistic Regression — baseline, interpretable  
- Scorecard Model — sparse, fully interpretable  
- Random Forest — ensemble tree-based model  
- XGBoost — gradient boosting, high-performance black-box  

---

## Evaluation

Models are evaluated using:

- Accuracy  
- Precision  
- Recall  
- F1 Score  

---

## Key Insight

This study shows that:

- Interpretable models can achieve comparable performance to black-box models in certain settings  
- Increased model complexity does not always translate to meaningful gains  
- Simpler models provide advantages in transparency, debugging, and stakeholder communication  

---

## Conclusion

In practical applications, model choice should not be driven by performance alone.

Where performance is similar, interpretable models offer a more robust and trustworthy solution, particularly in business contexts where decisions must be understood and justified.
