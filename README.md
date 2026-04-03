# Sports Expenditure Data Analysis

A data-driven investigation into the fiscal disparities between men’s and women’s intercollegiate sports programs using 2021 U.S. Department of Education data.

## 📋 Project Overview
This project analyzes a subset of the **Equity in Athletics Data Analysis (EADA)** dataset to explore how educational institutions allocate budgets across gendered sports teams. The analysis focuses on two primary metrics:
1. **Total Expenditure Proportions**: The percentage of an institution's budget dedicated to women's teams.
2. **Per-Player Investment**: Identifying which sports exhibit the largest gender gap in spending per athlete.

## 📊 Key Findings

### 1. Biases Towards Male Sports Teams
Analysis of all institutions shows a significant **leftward trend** in budget allocation. Most institutions allocate **less than 50%** of their total sports budget to women's teams. While some outliers exist (single-gender institutions), the overall data points to a consistent bias in favor of men's athletic expenditures.

### 2. Basketball Exhibited the Most Extreme Expenditure Biases
When looking at expenditure-per-player, **Basketball** shows the most extreme disparity. 
* **Top Gap:** One institution spent over **$850,000 more per male player** than per female player.
* **Consistency:** At least seven institutions showed a per-player gap exceeding $550,000 in favor of men.

### 3. Outlier Cases 
Unique cases were identified in Golf (UNC Charlotte) and Track & Field (Tulane) where extreme spending was tied to very low participation rates in specific gender categories.

## 🛠️ Technical Stack
* **Language:** R
* **Libraries:** `tidyverse`, `dplyr`, `ggplot2`
* **Format:** Quarto / R Markdown (`.qmd`)

## 📂 Data Dictionary
The dataset (sourced from [ope.ed.gov/athletics](https://ope.ed.gov/athletics/#/)) includes:
- **Enrollment:** Total male/female student body.
- **Participation:** Number of athletes per sport/gender.
- **Expense:** Total expenditure per team.
- **Revenue:** Total revenue generated per team.

## 🚀 How to Run
1. Ensure you have **R** and **RStudio** installed.
2. Clone this repository.
3. Place the `sports.csv` file in the root directory.
4. Open the `.qmd` or `.Rmd` file and run the chunks or render the document to PDF/HTML.

---
**Author:** Aren Lampman  
