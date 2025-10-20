# 🧠 HR Attrition Analysis: Uncovering the Drivers of Employee Turnover
## 1. Introduction: Project Purpose and Objectives
<p>This project utilizes Exploratory Data Analysis (EDA) in Python to investigate and understand the primary factors contributing to employee attrition (turnover) within a corporate setting. Employee attrition poses significant costs to an organization (recruitment, training, lost productivity).</p>

<p>The main objectives are:</p>
<ul>
  <li>To identify key demographic and work-related variables that correlate strongly with an employee's decision to leave.</li>
  <li>To calculate and visualize attrition rates across various organizational segments (e.g., Department, Job Role).</li>
  <li>To provide data-driven, actionable recommendations for Human Resources (HR) and management to improve retention strategies.</li>
</ul>

## 2. Methodology
- **2.1 Data Source and Tools**
  - Data: Simulated HR Analytics Dataset (originally HR_Analytics.csv).
  - Tools: Python, Pandas (Data Manipulation), Matplotlib & Seaborn (Visualization).
- **2.2 Data Preprocessing and Cleaning**
  The initial dataset underwent several critical cleaning and transformation steps to ensure data quality and readiness for analysis:
  - **Type Conversion:** Several numerical rating columns (e.g., Education, EnvironmentSatisfaction, JobSatisfaction, WorkLifeBalance) were converted to categorical string values (e.g., $1 \rightarrow$ 'Low', $4 \rightarrow$ 'Very High' / 'Best') for better interpretability and visualization.
  - **Irrelevant Column Removal:** Columns like EmployeeCount and EmployeeNumber were dropped as they were constant or unique identifiers with no analytical value for turnover prediction.
  - **Missing Value & Duplicates Handling:**
    - 7 duplicate rows were identified and removed.
    - 57 rows containing null values (primarily in YearsWithCurrManager) were removed, resulting in a clean dataset of 1416 employee records for the final analysis.
   
## 3. Findings
The exploratory analysis revealed several significant drivers of employee attrition and key characteristics of the workforce:

- **3.1 Attrition Risk by Department & Geography**
  - **Highest Attrition Rate:** The Sales Department has the highest proportion of leavers, followed by Human Resources (HR). The Research & Development (R&D) department has the lowest rate.
  - **Long Commute Correlation:** The Sales Department and HR Department also have the highest average DistanceFromHome. This suggests that a stressful commute, combined with departmental pressures, significantly compounds the risk of turnover.

- **3.2 Compensation and Tenure**
  - **Income Progression:** There is a strong positive correlation between TotalWorkingYears and MonthlyIncome, showing that income generally increases with experience, though with high variance at senior levels.
  - **Age and Income:** Average MonthlyIncome steadily increases with each AgeGroup, peaking in the 55+ group, reinforcing the link between experience/age and compensation.

- **3.3 Job Distribution**
  - **Headcount:** The Research and Development Department employs the highest number of people, followed by Sales and HR.
  - **Job Level Focus:** The distribution of JobLevel is heavily skewed towards Level 1 roles (entry-level or associate), indicating a wide base of non-managerial employees.
## 4. Recommendations
Based on the insights gained, the following actionable recommendations are proposed to enhance employee retention:
<table> 
<thead>
  <tr>
    <td>Priority</td>
    <td>Focus Area</td>
    <td>Recommendation</td>
    <td>Justification</td>
  </tr>
</thead>
<tbody>
  <tr>
    <th>High</th>
    <th>Sales & HR Retention</th>
    <td>Implement targeted Retention Interviews (stay interviews) within the Sales and HR departments to diagnose specific, non-monetary stressors (e.g., workload, managerial support, targets).</td>
    <td>These two departments show the highest attrition rates, indicating critical, localized issues.</td>
  </tr>

  <tr>
    <th>Medium</th>
    <th>Commute & Work-Life</th>
    <td>Introduce or expand a robust Flexible Work/Hybrid Schedule policy for employees with long commutes (high DistanceFromHome).</td>
    <td>Reducing daily commute stress, especially in high-attrition departments, directly addresses a significant negative factor.</td>
  </tr>

  <tr>
    <th>Low</th>
    <th>Compensation Review</th>
    <td>Conduct a market review specifically for entry-level compensation, cross-referenced with the 18-25 Age Group, to ensure competitive wages for new hires.</td>
    <td>Compensation satisfaction early in a career can be a major retention factor.</td>
  </tr>
</tbody>
</table>

## 5. Conclusion
This HR Attrition Analysis successfully segmented the workforce and identified clear areas of risk. The analysis strongly suggests that attrition is driven less by a single factor and more by the compounding effect of organizational pressures and geographical challenges.

The primary retention focus must be on mitigating stress in the Sales and HR departments and addressing the burden of long commutes. By implementing targeted retention efforts and formalizing career progression for junior employees, the organization can significantly reduce turnover costs and stabilize its workforce.
