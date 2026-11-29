#### Employee Retention and Attrition Analysis

**Tools Used:** Microsoft Power BI • Microsoft Excel • GitHub 

#### Project Overview

Employee turnover and attrition are critical operational challenges that lead to increased hiring costs, loss of institutional knowledge, and productivity disruptions. In this project, I analyzed HR employee records to identify the primary drivers of employee attrition, evaluate workforce satisfaction across departments, and deliver actionable, data-driven retention strategies. 

#### Data Source & Key Columns

The dataset was sourced from an **HR Database** (provided in Microsoft Excel format) containing demographic, compensation, and job satisfaction attributes: 

* **Attrition:** Indicates whether an employee left the organization (Yes / No)
* **Department & Job Role:** Employee's functional work area, education field, and specific position
* **Demographics:** Age group, gender, and education level
* **Job Satisfaction Ratings:** Employee satisfaction scores across key workplace factors

#### Tools Used

* **Microsoft Power BI:** Data modeling, DAX measures, and interactive dashboard visualization
* **Microsoft Excel:** Initial dataset inspection and storage
* **GitHub:** Portfolio documentation and version control

#### Methodology

1. **Data Cleaning & Preparation (Power Query):** Handled missing values, standardized data types, and created calculated columns and custom segments (such as income brackets and job satisfaction categories) to support deeper workforce segmentation.
2. **Data Modeling & DAX Calculations:** Built core KPI measures to track overall headcount, total attrition count, and overall attrition rate.
3. **Interactive Exploration & Visualization:** Designed a dynamic Power BI report featuring slicers for department, gender, and job role, alongside matrix breakdowns for multi-dimensional analysis.

#### Key Analysis Areas

* **Overall Attrition Metrics:** Calculated total employee headcount, total attrition count, and overall attrition rate.
* **Demographic & Departmental Breakdown:** Analyzed attrition counts across **Department**, **Education Level**, **Gender**, and **Age Group**.
* **Role & Education Matrix:** Cross-tabulated attrition counts by **Job Role** and **Education Field** using a Power BI matrix to pinpoint high-turnover positions.

### Attrition Count Analysis & Dashboard Insights

#### 1. Attrition by Department
![image](https://github.com/user-attachments/assets/3ca1aee9-d222-4852-8cf8-39ce893cd1fb)

*Insight:* The *Research & Development (R&D)* department recorded the highest attrition count, whereas the *Human Resources (HR)* department recorded the lowest.

#### 2. Attrition by Education Field
![image](https://github.com/user-attachments/assets/2fdff0e1-827a-45e4-b19a-afe5c34ee26c)

 *Insight:* Employees from the *Life Sciences* field experienced the highest attrition, followed closely by the *Medical* field, while *Human Resources* had the lowest attrition count.

 #### 3. Attrition by Gender
![image](https://github.com/user-attachments/assets/f0cfc1cb-4121-445f-83c3-600f252c330c)

*Insight:* *Female* employees accounted for a higher attrition count compared to male employees.

### Key Findings & Actionable Recommendations
* *Target High-Turnover Technical & Specialized Teams:* Because *R&D* and specialized backgrounds (*Life Sciences* and *Medical*) drive the majority of employee exits, HR should conduct targeted stay interviews, review workload distribution, and benchmark compensation in these functions.
* *Strengthen Gender-Focused Retention & Career Support:* With higher attrition observed among *female employees*, leadership should evaluate workplace flexibility, mentorship opportunities, and career progression pathways to improve long-term retention.
* *Proactive Satisfaction Monitoring:* Implement quarterly pulse surveys across high-risk departments to detect declining job satisfaction early before it results in turnover.
