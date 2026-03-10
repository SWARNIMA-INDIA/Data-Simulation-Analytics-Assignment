# Insurance Policy Data Simulation and Analysis

## Overview

This project was created as part of a Business Intelligence Internship Assignment.
The goal of this assignment is to simulate insurance policy sales data and claims data, and then perform basic analysis using Python.

In this project, we generate a large dataset of insurance policies and analyze premium collection, claim costs, and potential future liabilities.

This project helps understand how data analysis can be used in the insurance industry.

---

## Objectives

The main objectives of this assignment are:

* Generate a simulated insurance policy dataset
* Create a claims dataset based on given conditions
* Calculate total premium collected
* Analyze claim costs by month and year
* Calculate claim cost to premium ratio
* Estimate potential future claim liability
* Understand how insurance data can be analyzed using Python

---

## Dataset Description

Two datasets were generated in this project.

### 1. Policy Sales Dataset

This dataset contains information about **1,000,000 insurance policies sold in 2024**.

Columns included:

* Customer_ID
* Vehicle_ID
* Vehicle_Value
* Policy_Tenure
* Premium
* Policy_Purchase_Date
* Policy_Start_Date
* Policy_End_Date

Assumptions used:

* Vehicle value = ₹100000
* Premium = ₹100 per year of policy tenure
* Policies sold between **Jan 1 and Dec 31, 2024**

Policy tenure distribution:

* 1 year → 20%
* 2 years → 30%
* 3 years → 40%
* 4 years → 10%

---

### 2. Claims Dataset

The claims dataset contains information about customers who filed claims.

#### Claims in 2025

Vehicles purchased on these days may file claims:

* 7th
* 14th
* 21st
* 28th

30% of these vehicles file a claim.

Claim amount = **10% of vehicle value**

---

#### Claims in 2026

* Only **4-year policies** are considered
* 10% of these vehicles file a claim
* Claims occur between **Jan 1 and Feb 28, 2026**

---

## Tools and Libraries Used

The project was implemented using Python.

Libraries used:

* Pandas – data manipulation
* NumPy – random data generation
* Matplotlib – visualization
* Datetime – date calculations

---

## Analysis Performed

### 1. Total Premium Collected

Calculate total premium from all policies sold in 2024.

### 2. Claim Cost by Month

Analyze claim amounts across months to identify patterns.

### 3. Claim Cost to Premium Ratio

Compare claim costs with premium revenue to understand profitability.

### 4. Claim Ratio by Month of Sale

Analyze whether policies purchased in certain months have higher claims.

### 5. Potential Claim Liability

Estimate possible future claim costs from policies that have not yet claimed.

### 6. Earned Premium

Calculate premium earned over time based on policy duration.

---

## Visualization

A simple bar chart was created to show monthly claim trends.
This helps visualize how claim amounts change across different months.

---

## Key Insights

* 3-year policies contribute the highest premium revenue.
* Claims occur only for specific purchase dates.
* Long tenure policies create longer financial risk.
* Monthly analysis helps identify claim patterns.

---

## Project Structure

policy_sales_data.csv
claims_data.csv
insurance_analysis.ipynb
README.md

---

## Conclusion

This project demonstrates how simulated data can be used to analyze insurance policy performance and claim patterns.

The analysis helps understand premium revenue, claim risks, and potential liabilities, which are important for decision making in the insurance industry.

---

⭐ This project was completed as part of a Business Intelligence Internship Assignment.
