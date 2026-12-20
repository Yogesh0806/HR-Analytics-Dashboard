# HR-Analytics-Dashboard
**HR Analytics Dashboard**

A Power BI dashboard designed to help HR teams monitor workforce composition, understand employee attrition patterns, and identify areas that may require further investigation.

**1. Business Problem**

Employee attrition can affect workforce stability, recruitment costs, team productivity, and the continuity of business operations. However, HR teams may find it difficult to identify where attrition is concentrated when employee information is spread across multiple records and dimensions.

A useful HR analytics view should help answer questions such as:
- How many employees are currently represented in the workforce data?
- What is the overall employee attrition rate?
- Which departments and job roles show higher attrition?
- How do factors such as age, overtime, business travel, and job satisfaction relate to attrition?
- Which workforce segments may need a closer review by HR?
Without a consolidated view, it can be difficult to monitor these patterns consistently and prioritize further analysis.

**2. Project Objective**

The objective of this project is to transform employee-level HR data into an interactive dashboard that supports workforce monitoring and attrition analysis.

The dashboard is intended to help users:
- Monitor key workforce and attrition indicators.
- Compare attrition across departments, job roles, and employee groups.
- Explore workforce patterns using relevant employee attributes.
- Identify segments that may warrant deeper investigation.
- Support data-informed HR discussions and retention planning.
  
**3. Dataset Overview**
  
The project uses the HR_Analytics-4.csv dataset available in the Dataset/ folder.
Dataset attribute	Details
Records	1,480
Columns	37
Attrition = Yes	241
Attrition = No	1,239
Overall attrition rate	16.28%
Average employee age	36.94 years
Average total experience	11.28 years
Average company tenure	7.01 years
The dataset includes employee and job-related attributes such as:
- Employee profile: age, gender, marital status, education and education field.
- Employment details: department, job role, job level, business travel and overtime.
- Experience and tenure: total working years, years at the company, years in current role and years with current manager.
- Workplace indicators: job satisfaction, environment satisfaction, relationship satisfaction, work-life balance and performance rating.
- Attrition status: whether an employee has left the organization.
These figures describe the supplied dataset and should not automatically be interpreted as the current workforce of a real organization.

**4. Dashboard Solution**
  
The Power BI dashboard brings the employee data into a consolidated analytical view. It combines high-level workforce indicators with breakdowns that allow users to explore attrition across employee and job dimensions.
KPI monitoring
The dashboard includes workforce and attrition indicators such as:
- Total employees
- Attrition count
- Attrition rate
- Average age
- Average experience
- Active employee count, where represented by the dashboard's employee status logic
Attrition analysis
The dashboard supports analysis across dimensions including:
- Department and job role
- Age group
- Gender and marital status
- Overtime
- Business travel
- Job satisfaction and workplace-related ratings
- Experience and tenure
How the dashboard addresses the business problem
HR information need	Dashboard contribution
Understand the overall attrition position	Provides attrition count and attrition rate indicators.
Identify where attrition is concentrated	Enables comparisons across departments, job roles and employee groups.
Explore possible workforce-related patterns	Allows attrition to be examined alongside overtime, travel, age, satisfaction and tenure.
Prioritize further HR investigation	Highlights segments with comparatively higher attrition for follow-up analysis.
Establish a shared view of workforce metrics	Presents key indicators and supporting breakdowns in one interactive report.
The dashboard is an analytical aid. It helps identify patterns for investigation; it does not establish why an employee left or prove that a particular factor caused attrition.

**5. Key Dataset Findings**

The following are descriptive results calculated from the supplied dataset. They are useful starting points for exploration, not causal conclusions.
Area	Observation
Overall attrition	241 of 1,480 records are marked as attrition, representing 16.28%.
Overtime	Attrition is 31.2% among employees marked Yes for overtime, compared with 10.4% among those marked No.
Age group	The 18–25 age group has the highest observed attrition rate at 36.6%.
Job role	Sales Representatives have the highest observed job-role attrition rate at 40.5%.
Department	HR has an observed attrition rate of 26.8%, Sales 25.2%, and Operations 8.3%.
Business travel	Employees in the frequent-travel group have an observed attrition rate of 25.8%, compared with 15.1% for the rarely-travel group.
Environment satisfaction	The group with an environment satisfaction rating of 1 has an observed attrition rate of 25.7%.
Interpretation note: These comparisons show association within this dataset only. They do not prove that overtime, age, job role, department, travel or satisfaction caused an employee to leave. Small group sizes and data-quality issues can also affect rates.

**6. Data Preparation and Quality Notes**

The dataset was reviewed for basic completeness and consistency. The following points were identified during analysis:
- YearsWithCurrManager contains 61 missing values.
- There are 16 repeated EmpID occurrences that should be checked before treating the identifier as unique.
- Two fully duplicated rows were identified.
- BusinessTravel contains inconsistent category labels, including Travel_Rarely, TravelRarely and Travel-Frequently.
- EmployeeCount and Over18 are constant fields in the supplied data and may not add analytical value.
For reliable reporting, category labels should be standardized, duplicate records investigated, and missing values handled using documented rules. Employee-level KPIs should use a validated employee key and an appropriate distinct-count approach.

**7. Recommended HR Follow-up**

The observed patterns can help HR teams decide where to investigate further. Possible follow-up actions include:
1. Review overtime practices: Examine workload distribution, scheduling and employee feedback in teams with higher overtime-related attrition.
2. Understand early-career attrition: Review onboarding, role expectations, training and career-development opportunities for younger employees.
3. Investigate role-level differences: Conduct deeper reviews of job responsibilities, manager support, compensation context and career paths in roles with higher attrition.
4. Review travel requirements: Understand whether travel frequency, scheduling or travel support is associated with employee experience.
5. Collect qualitative feedback: Use exit interviews, employee surveys and manager discussions to understand factors that cannot be established from the dataset alone.
These are investigation suggestions, not conclusions about the causes of attrition.

**8. Tools and Technologies**

- Microsoft Power BI — dashboard development and data visualization
- Power Query — data preparation and transformation
- DAX — measures and analytical calculations
- CSV — source dataset format
- GitHub — project version control and documentation

**9. Repository Structure**

```text
HR-Analytics-Dashboard/
├── Dashboard/
│   └── HR_Analytics_Dashboard.pbix
├── Dataset/
│   └── HR_Analytics-4.csv
├── assets/
│   ├── Screenshot/
│   │   └── dashboard-overview.png
│   └── KPI Icons/
└── README.md
```


**10. How to Explore the Project**

1. Clone or download this repository.
2. Open Dashboard/HR_Analytics_Dashboard.pbix using Microsoft Power BI Desktop.
3. If Power BI prompts for the source file, point it to Dataset/HR_Analytics-4.csv.
4. Refresh the data if required.
5. Use the report's available filters and visuals to explore workforce and attrition patterns.
11. Project Outcome
This project demonstrates how employee-level HR data can be organized into an interactive Power BI report for workforce monitoring and attrition analysis.

It provides a consolidated view of key HR indicators, helps compare attrition across workforce segments, and gives HR stakeholders a practical starting point for asking more focused questions about employee retention.

**Project: HR Analytics Dashboard
Repository: Yogesh0806/HR-Analytics-Dashboard**

**👨‍💻 Author
Yogesh Yadav**

Data Analytics | Python | SQL | Power BI
