# Diabetes Risk Prediction ML Pipeline

An end to end machine learning framework for predicting Type 2 diabetes risk using clinical and anthropometric features. This project emphasizes gender specific modeling, weighted ensemble learning, and interpretable risk factor analysis on real world clinical data.

---

## Project Background

This research was conducted in association with **Belle Vue Clinic, Kolkata** and has been **published in Springer proceedings**. The study leverages outpatient clinical data to evaluate modern machine learning approaches for diabetes risk assessment.

The repository translates the academic study into a structured, reproducible data science pipeline suitable for real world deployment and further research.

---

## Business and Clinical Motivation

Early identification of high risk individuals is critical for preventive healthcare planning and long term cost reduction. Traditional screening approaches often rely heavily on BMI, which may not fully capture central obesity and metabolic risk.

This project investigates whether **Waist to Height Ratio (WHtR)**, age, and lifestyle indicators provide superior predictive power compared to BMI, while also examining gender specific differences in risk dynamics.

From a data science perspective, the project demonstrates:

- structured clinical ML pipeline design  
- comparative model evaluation  
- weighted ensemble construction  
- interpretable feature importance analysis  
- reproducible experimentation  

---

## Dataset Overview

**Source:** Belle Vue Clinic, Kolkata  
**Study design:** Cross sectional clinical study

| Metric | Value |
|--------|-------|
| Total patients | 428 |
| Diabetic | 211 |
| Non diabetic | 217 |
| Train test split | 80 20 |

### Features Used

- Age  
- Gender  
- Body Mass Index (BMI)  
- Waist to Height Ratio (WHtR)  
- Lifestyle activity level  

---

## Modeling Framework

The project follows a production minded machine learning workflow:

1. Data preprocessing and validation  
2. Feature engineering  
3. Stratified train test split  
4. Base learner training  
5. Weighted ensemble construction  
6. ROC based performance evaluation  
7. Confusion matrix diagnostics  
8. Feature importance analysis  

---

## Weighted Ensemble Strategy

A weighted ensemble is constructed to combine complementary strengths of individual learners. Model weights are determined based on validation performance, enabling the final predictor to achieve improved robustness and generalization.

**Why ensemble?**

- reduces model specific bias  
- improves predictive stability  
- enhances out of sample performance  
- aligns with industry grade ML practice  

---

## Key Findings

- The weighted ensemble provides the most stable predictive performance  
- Waist to height ratio emerges as the strongest predictor across genders  
- Age ≥ 45 is a major risk amplifier  
- BMI and lifestyle show stronger predictive signal in males than females  
- WHtR based models consistently outperform BMI based approaches  

**Practical implication:** Central obesity measures may be more effective than traditional BMI based screening in this population.

---

## Repository Structure
