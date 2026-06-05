# Eniac A/B Test Case Study

## 📊 Project Overview
In this project, I worked on an A/B test from Eniac’s homepage to compare different versions of a call-to-action button (“SHOP NOW” and “SEE DEALS”). The goal was to see which version gets more user clicks.

## 🎯 Goal
The main goal of this analysis was to understand user behavior and compare click performance between four different website versions (A, B, C, and D).

## 📁 Dataset
The dataset contains four homepage versions:
- Version A
- Version B
- Version C
- Version D

Each version includes:
- Number of visits
- Number of clicks on the main button

## 🔬 Analysis Steps
- Loaded data from Google Drive links
- Extracted number of clicks and visits
- Calculated Click-Through Rate (CTR)
- Created a contingency table for clicks and non-clicks
- Performed Chi-Square test using SciPy
- Compared results using a significance level of 0.05
- Used post-hoc testing for pairwise comparisons
- Visualized results using a heatmap

## 🧪 Statistical Testing
- Null hypothesis: There is no difference between versions
- Alternative hypothesis: At least one version is different
- Significance level: α = 0.05
- Chi-square test was used to check relationships between variables

## 📊 Visualization
A heatmap was created to show which version differences are statistically significant.

## 🛠️ Tools I Used
- Python
- Pandas
- NumPy
- SciPy
- Regular Expressions (re)
- Seaborn

## 📌 Conclusion
This project helped me understand how A/B testing works and how to compare different website versions using statistical methods.

## 👤 Author
This is a beginner-level data analysis project completed during my training at WBS Coding School.
