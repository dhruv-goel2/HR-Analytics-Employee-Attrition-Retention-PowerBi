# 📊 HR Analytics — Employee Attrition & Retention Dashboard

An interactive **Power BI HR Analytics Dashboard** designed to analyze employee attrition, retention, workforce demographics, departments, job roles, employee tenure, and overtime patterns.

---

## 📌 Project Overview

This project focuses on analyzing employee data using **Microsoft Power BI** to understand workforce patterns and employee attrition.

The project consists of two interactive dashboards:

1. **Employee Attrition Analysis**
2. **Employee Retention Analysis**

The dashboards allow users to explore HR metrics across different departments, job roles, age groups, gender, marital status, employee tenure, and overtime.

---

## 🎯 Project Objectives

The main objectives of this project are to:

* Analyze overall employee attrition and retention.
* Monitor important HR KPIs.
* Analyze workforce distribution across departments.
* Identify job roles with different attrition patterns.
* Analyze employee demographics.
* Compare attrition across different age groups.
* Analyze employee tenure.
* Examine overtime and employee attrition.
* Build an interactive dashboard using slicers and filters.
* Present HR data in a clear and user-friendly format.

---

## 🛠️ Tools & Technologies

| Tool                   | Purpose                                     |
| ---------------------- | ------------------------------------------- |
| **Microsoft Power BI** | Dashboard development and visualization     |
| **Power Query**        | Data cleaning and transformation            |
| **DAX**                | Measures and calculated columns             |
| **CSV**                | Source dataset                              |
| **GitHub**             | Project documentation and portfolio hosting |

---

## 📂 Repository Structure

```text
HR-Analytics-Attrition-Retention-PowerBI/
│
├── HR_Analytics_Dashboard.pbix
├── HR_Analytics.csv
├── HR_Analytics_Business_Insights_Report.pdf
├── README.md
│
└── images/
    ├── attrition-analysis.png
    └── retention-analysis.png
```

### Files

| File                                        | Description                                    |
| ------------------------------------------- | ---------------------------------------------- |
| `HR_Analytics_Dashboard.pbix`               | Complete interactive Power BI project          |
| `HR_Analytics.csv`                          | Dataset used for the analysis                  |
| `HR_Analytics_Business_Insights_Report.pdf` | Supporting detailed analysis report            |
| `images/attrition-analysis.png`             | Screenshot of the Attrition Analysis dashboard |
| `images/retention-analysis.png`             | Screenshot of the Retention Analysis dashboard |
| `README.md`                                 | Project documentation                          |

---

# 📊 Dataset Overview

The dataset contains approximately **1,480 employee records** and includes information related to employee demographics, job characteristics, compensation, satisfaction, career history, and attrition.

### Important Columns

* Employee ID
* Age
* Gender
* Department
* Job Role
* Attrition
* Monthly Income
* Overtime
* Job Satisfaction
* Environment Satisfaction
* Work-Life Balance
* Years at Company
* Years in Current Role
* Years Since Last Promotion
* Total Working Years
* Business Travel
* Marital Status
* Percent Salary Hike

---

## 🧹 Data Preparation

Before building the dashboard, the dataset was prepared and transformed for analysis.

The process included:

* Checking data types
* Checking missing values
* Checking duplicate records
* Standardizing categorical values
* Creating calculated columns
* Creating DAX measures
* Creating employee age groups
* Creating employee tenure groups
* Creating sorting columns for categorical groups
* Validating KPI calculations

---

# 📈 Dashboard 1 — Employee Attrition Analysis

The **Employee Attrition Analysis Dashboard** provides an overview of employee turnover across different workforce segments.

## Key KPIs

* Total Employees
* Active Employees
* Inactive Employees
* Attrition Rate
* Average Monthly Income
* Average Employee Tenure
* Average Salary Hike
* High-Risk Employee Count

## Visualizations

The dashboard contains analysis based on:

* Age Group
* Gender
* Marital Status
* Job Role
* Department

## Interactive Slicers

Users can filter the dashboard using:

* Department
* Job Role
* Marital Status

---

## 📸 Attrition Analysis Dashboard

![Attrition Analysis Dashboard](images/attrition-analysis.png)

---

# 📉 Dashboard 2 — Employee Retention Analysis

The **Employee Retention Analysis Dashboard** focuses on workforce composition and employee retention patterns.

## Key KPIs

* Active Employees
* Attrition Rate
* Retention Rate
* Average Monthly Income
* Average Employee Tenure

## Visualizations

The dashboard contains:

* Workforce by Department
* Employees by Age Group & Gender
* Attrition Rate by Employee Tenure
* Impact of Overtime on Attrition

## Interactive Slicers

Users can filter the dashboard using:

* Department
* Job Role
* Gender
* Overtime

---

## 📸 Employee Retention Dashboard

![Employee Retention Analysis Dashboard](images/retention-analysis.png)

---

# 🧮 DAX Measures & Calculated Columns

DAX was used to create several measures and calculated columns required for the dashboard.

### Attrition Rate

```DAX
Attrition Rate =
DIVIDE(
    [Attrition Count],
    [Total Employees],
    0
)
```

### Retention Rate

```DAX
Retention Rate =
1 - [Attrition Rate]
```

### Employee Tenure Group

```DAX
Tenure Group =
SWITCH(
    TRUE(),
    HR_Analytics[YearsAtCompany] <= 2, "0-2 Years",
    HR_Analytics[YearsAtCompany] <= 5, "3-5 Years",
    HR_Analytics[YearsAtCompany] <= 10, "6-10 Years",
    "10+ Years"
)
```

### Tenure Sort

```DAX
Tenure Sort =
SWITCH(
    TRUE(),
    HR_Analytics[YearsAtCompany] <= 2, 1,
    HR_Analytics[YearsAtCompany] <= 5, 2,
    HR_Analytics[YearsAtCompany] <= 10, 3,
    4
)
```

---

# ✨ Dashboard Features

* Interactive Power BI dashboard
* Two dedicated analysis pages
* Dynamic slicers and filters
* KPI cards
* DAX measures
* Calculated columns
* Employee segmentation
* Age-group analysis
* Gender analysis
* Department analysis
* Job-role analysis
* Employee tenure analysis
* Overtime analysis
* Attrition and retention tracking
* Consistent dashboard design and theme

---

# 🚀 How to Use

1. Clone or download this repository.
2. Download the `.pbix` file.
3. Open `HR_Analytics_Dashboard.pbix` using **Microsoft Power BI Desktop**.
4. Navigate between the Attrition Analysis and Retention Analysis pages.
5. Use the slicers to interact with the dashboard and explore different employee segments.

---

# 📚 Skills Demonstrated

This project demonstrates practical skills in:

* Microsoft Power BI
* Power Query
* DAX
* Data Cleaning
* Data Transformation
* Data Visualization
* Dashboard Development
* HR Analytics
* Employee Attrition Analysis
* Employee Retention Analysis
* Business Intelligence
* KPI Development
* Interactive Reporting

---

# 📁 Project Files

### Power BI Dashboard

`HR_Analytics_Dashboard.pbix`

Contains the complete interactive Power BI dashboard.

### Dataset

`HR_Analytics.csv`

Contains the employee dataset used to develop the dashboard.

### Supporting Report

`HR_Analytics_Business_Insights_Report.pdf`

Contains additional detailed analysis and documentation related to the project.

---

# 👤 Author

**Dhruv Goel**

Data Analytics | Power BI | SQL | Python | Excel

---

⭐ If you found this project useful, feel free to star the repository.
