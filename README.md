# HR Analytics Dashboard | Power BI

An interactive HR Analytics Dashboard built using Microsoft Power BI to analyze employee demographics, workforce distribution, and employee attrition patterns.

## 📌 Project Overview

This project focuses on analyzing Human Resources data to understand employee attrition, workforce demographics, departmental distribution, salary categories, and employee experience.

The dashboard provides an interactive view of HR metrics, helping users explore workforce trends and identify areas that may require further investigation.

## 🎯 Project Objectives

- Analyze overall employee distribution.
- Understand employee attrition patterns.
- Examine attrition across different departments.
- Analyze attrition by gender and salary slab.
- Explore employee age groups and experience.
- Compare employee distribution across departments.
- Understand job roles and job satisfaction.

## 🛠️ Tools & Technologies

- **Microsoft Power BI** – Dashboard development and data visualization.
- **Microsoft Excel / CSV** – Dataset handling.
- **Power Query** – Data transformation and preparation.
- **DAX** – Measures and KPI calculations.

## 📂 Dataset Description

The project uses an HR Analytics dataset containing 1,480 records and 37 columns.

Key dataset attributes include:

| Category | Columns |
|---|---|
| Employee Details | EmpID, Age, Gender |
| Department | Department, JobRole |
| Attrition | Attrition, BusinessTravel |
| Salary | MonthlyIncome, SalarySlab |
| Experience | TotalExperience(Years), YearsatCompany |
| Satisfaction | JobSatisfaction, EnvironmentSatisfaction |
| Work-Life Balance | WorkLifeBalance, OverTime |

## 📊 Dashboard Features

The dashboard includes the following visualizations:

1. **KPI Cards**
   - Total Employees
   - Active Employees
   - Attrition Count
   - Attrition Rate
   - Average Age
   - Average Experience

2. **Attrition by Department** – Department-wise attrition distribution.

3. **Attrition by Salary Slab** – Analysis of attrition across salary categories.

4. **Attrition by Job Role and Satisfaction** – Examines job roles against satisfaction levels.

5. **Attrition by Gender** – Gender-wise attrition distribution.

6. **Attrition Trend by Experience** – Explores attrition across experience levels.

7. **Department-wise Employee Count** – Compares workforce distribution by department.

8. **Age Group Distribution** – Visualizes employee distribution across age categories.

## 🖼️ Dashboard Preview

![HR Analytics Dashboard](Dashboard_Preview.webp)

## 📈 Key KPIs

The dashboard displays the following headline metrics in its current screenshot:

| KPI | Displayed Value |
|---|---:|
| Total Employees | 1.417K |
| Active Employees | 1.186K |
| Attrition Count | 231 |
| Attrition Rate | 16.3% |
| Average Age | 36.94 |
| Average Experience | 7.04 |

*Note: These are the values displayed in the dashboard screenshot. Validate them against the final cleaned dataset and Power BI measures before treating them as final results.*

## 🔍 Interactive Features

- Age Group slicer
- Department slicer
- Interactive charts and visual filtering
- Department-wise and employee-level analysis

## 🚀 How to Use This Project

1. Download or clone this repository.
2. Download the `.pbix` Power BI file.
3. Open the file using Microsoft Power BI Desktop.
4. If required, update the dataset source path.
5. Refresh the data.
6. Explore the dashboard using the available slicers and visuals.

## 📁 Repository Structure

```text
HR-Analytics-PowerBI-Dashboard/
│
├── HR_Analytics_Dashboard.pbix
├── HR_Analytics.csv
├── Dashboard_Preview.webp
└── README.md
```

## 💡 Learning Outcomes

Through this project, I explored:

- HR data analysis and interpretation.
- Employee attrition analysis.
- Power BI dashboard development.
- Data visualization techniques.
- KPI creation and reporting.
- Interactive dashboard filtering.
- Workforce analytics.

## 👩‍💻 Author

**Shravani Katkar**

Aspiring Data Analyst | Data Analytics Enthusiast

Interested in transforming raw data into meaningful insights using data analysis and visualization tools.

---

⭐ If you find this project useful, feel free to explore the repository and share your feedback.
