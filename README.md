# 📈 Designing a Credit Card Launch Strategy Using Customer Analytics and A/B Testing

## 🚀 Overview

This project focuses on designing a data-driven strategy for launching a new credit card targeting the 18–25 age segment. The analysis combines **exploratory data analysis (EDA)**, **customer segmentation**, and **A/B testing** to evaluate the effectiveness of the new product.

The goal is to identify the right customer segment, understand behavioral patterns, and validate whether the new credit card improves customer spending.

---

## 🎯 Objectives

* Analyze customer demographics and financial behavior
* Identify high-potential customer segments
* Handle data quality issues using context-aware techniques
* Evaluate the effectiveness of a new credit card using A/B testing
* Provide actionable business recommendations

---

## 📂 Dataset Description

The project uses multiple datasets:

* **Customers**: Demographics (age, income, occupation, etc.)
* **Credit Profiles**: Credit score, credit limit, debt, utilization
* **Transactions**: Customer spending behavior across platforms and categories

---

## 🧹 Data Cleaning & Preprocessing

* Handled missing values using **group-based median imputation**
* Identified and corrected **invalid values** (e.g., unrealistic income)
* Performed **segment-based anomaly detection** (e.g., zero transaction issue)
* Ensured data consistency across merged datasets

---

## 📊 Exploratory Data Analysis (EDA)

* Analyzed income distribution across:

  * Occupation
  * Location
  * Demographics

* Identified key drivers of income:

  * **Occupation and location** as primary factors
  * Limited impact from gender and marital status

* Discovered behavioral patterns:

  * Younger customers prefer **digital payment methods**
  * Spending concentrated in lifestyle categories (fashion, electronics)

---

## 🎯 Customer Segmentation

* Focused on **18–25 age group** as a high-potential segment
* Identified:

  * Low current income but strong future potential
  * High engagement with digital platforms
* Positioned this segment as a **long-term acquisition opportunity**

---

## 🧪 A/B Testing Design

### 📌 Sample Size Planning

* Effect size assumed: **0.4 (moderate effect)**
* Statistical power: **80%**
* Significance level: **0.05**
* Estimated sample size: ~100 customers 

### 📌 Experiment Setup

* Selected customers willing to use credit cards

* Randomly assigned:

  * **Control Group** → Existing credit card
  * **Test Group** → New credit card

* Campaign duration: **2 months**

---

## 🧠 Hypothesis

* **H₀:** No difference in average transaction amount between groups
* **H₁:** New credit card leads to higher average transaction amount

---

## 📈 Results

* Z-test results showed:

  * **Z-score > Z-critical**
  * **p-value < 0.05**

👉 The null hypothesis was **rejected**

---

## 💡 Key Insights

* The new credit card significantly improves customer spending
* Occupation and income strongly influence credit behavior
* Young customers are **digitally active but credit-limited**
* Segment-based data cleaning improves analysis reliability

---

## 🚀 Business Recommendations

* Roll out the new credit card to similar customer segments
* Introduce **entry-level credit products** for young customers
* Use **data-driven segmentation** for targeted marketing
* Monitor long-term behavior and adjust credit limits dynamically

---

## ⚠️ Limitations

* Results depend on assumed effect size and sample size
* Short-term campaign (2 months) may not capture long-term behavior
* External factors (seasonality, promotions) not considered

---

## 🔮 Future Work

* Build predictive models for:

  * Credit risk scoring
  * Customer lifetime value

* Perform advanced segmentation using clustering

* Extend A/B testing across broader customer segments

---

## 🧠 Key Takeaway

This project demonstrates how combining **data analysis, segmentation, and experimentation** can drive informed business decisions and improve product strategy in the financial domain.
