# SMART OSH – POWER PLANT

**Occupational Safety & Health Monitoring and Analysis Dashboard**  
**DEPI – Junior Data Analyst Track**

---

## Project Team

| Team Member | Role |
|---|---|
| **Alshimaa Mohamed** | Team Leader |
| **Mahmoud Mohamed** | Team Member |
| **Nesma Mohamed** | Team Member |

## Project Overview

**SMART OSH – POWER PLANT** is an interactive Microsoft Power BI project designed to organize and analyze historical occupational safety and health (OSH) records from a power-plant environment. The project transforms safety data into clear performance indicators, incident and hazard analysis, and indicator-based risk classifications to help safety teams and decision-makers monitor safety performance and identify areas that require attention.

## Project Problem

Power plants generate safety records, incident reports, and working-condition data. When these records are not cleaned, organized, and analyzed systematically, it becomes difficult to identify recurring incident patterns, monitor OSH indicators, and recognize departments or risk areas that may require follow-up.

This project addresses that problem by preparing the data, structuring it for analysis, calculating KPIs, and presenting the results through an interactive Power BI dashboard.

## Project Objectives

- Prepare and clean historical power-plant safety data for analysis.
- Build a structured data model using fact and dimension tables.
- Calculate OSH KPIs using DAX measures and calculated columns.
- Analyze incidents, risk categories, working-safety indicators, and performance across departments and time.
- Present the findings through interactive Power BI dashboard pages.
- Provide practical, data-informed recommendations to support safety monitoring and decision-making.

## Scope and Methodology

The implementation follows the **Revised Project Proposal** and uses indicator-based analysis in Power BI.

1. **Data Preparation – Power Query**  
   Reviewed the source data, handled duplicate records, checked missing values, corrected data types, and prepared the dataset for analysis.

2. **Data Modeling – Star-Schema Approach**  
   Organized the model around the `Fact_Safety` table and related dimension tables, including date, department, and risk dimensions. Relationships support filtering and analysis across the dashboard.

3. **KPI and Risk Classification – DAX**  
   Created calculated columns and measures for incident status, risk classification, incident rate, near misses, risk indicators, PPE compliance, and training performance.

4. **Dashboard Development – Power BI**  
   Built interactive report pages with KPI cards, charts, department and date filters, and consistent visual formatting.

> **Risk-classification clarification:** Risk categories are assigned using defined indicators and DAX-based rules. This project does not use a trained machine-learning model.

## Tools and Technologies

- **Microsoft Power BI Desktop** – dashboard development, data modeling, and reporting.
- **Power Query** – data cleaning and transformation.
- **DAX (Data Analysis Expressions)** – KPI measures and calculated columns.
- **Microsoft Excel / CSV** – source data handling and initial review.
- **Star Schema / Relationships** – organizing fact and dimension tables for analysis.

## Dataset at a Glance

| Dataset Attribute | Value |
|---|---:|
| Total records | 5,000 |
| Number of columns | 18 |
| Reporting period | January–December 2025 |
| Departments | 5 |
| Recorded incidents | 365 |
| Incident rate | 7.30% of records |
| Duplicate records after cleaning | 0 |
| Near-miss reports | 1,468 |

Blank `Incident_Type` values correspond to records with no reported incident; they do not represent missing incident descriptions for actual incidents.

## Key Performance Indicators

| KPI | Result |
|---|---:|
| Total Records | 5,000 |
| Total Incidents | 365 |
| Incident Rate | 7.30% |
| Total Near Misses | 1,468 |
| High & Critical Risk Records | 94 |
| Average Risk Index | 37.33 |
| Average PPE Compliance | 84.28% |
| Average Training Score | 81.86 |

## Risk Distribution

| Risk Category | Records | Percentage |
|---|---:|---:|
| Low | 3,112 | 62.24% |
| Medium | 1,794 | 35.88% |
| High | 85 | 1.70% |
| Critical | 9 | 0.18% |

The dashboard retains the four categories present in the implemented dataset-based classification. The thresholds were derived from the available data and are not official regulatory limits.

## Power BI Dashboard Pages

1. **Safety Overview** – presents the main OSH KPIs, incident status, and overall risk distribution.
2. **Risk Analysis** – explores risk categories, average risk index, and risk indicators by department.
3. **Incident Analysis** – reviews incident volume, incident types, incidents by department, and the monthly incident trend.
4. **Safety Compliance** – compares PPE compliance and training scores across departments.

Department and date-range slicers support interactive filtering across the report.

## Selected Analytical Findings

- **Maintenance** recorded the highest department incident rate at approximately **8.03%**. Instrumentation followed at **7.82%**.
- **Thermal Burn** was the most frequent incident type, with **88 cases**.
- The average Risk Predictive Index was **50.87** in records with incidents, compared with **36.26** in records without incidents.
- Average PPE compliance was approximately **80%** in incident records, compared with **85%** in non-incident records.
- **July** recorded the highest monthly incident count (**37**), while **December** recorded the lowest (**24**).

These comparisons are descriptive and do not, by themselves, establish causal relationships.

## Recommendations

- Investigate the reasons behind the higher incident rate in the Maintenance department.
- Strengthen preventive measures against thermal burns.
- Improve PPE compliance monitoring and follow-up.
- Monitor gas-leak readings regularly.
- Establish an immediate escalation process for Critical risk records.

## Important Interpretation Notes

- The **7.30% incident rate** is calculated as incident records divided by all records. It is not a standardized hours-worked indicator such as TRIR.
- Risk thresholds are derived from the available dataset and should be reviewed by HSE management before operational use.
- Descriptive differences between incident and non-incident records do not prove cause and effect.
- The overall PPE compliance and training figures are dataset averages, not proof of compliance with a specific legal or regulatory standard.

## Suggested Repository Structure

Use the following structure for the GitHub repository. Replace the example dataset filename with the exact name of the dataset file you upload.

```text
SMART-OSH-POWER-PLANT/
├── README.md
├── Proposal/
│   └── Smart_OSH_Project_Proposal_Revised_Final_Team.pdf
├── Documentation/
│   └── SMART_OSH_Project_Documentation.pdf
├── Presentation/
│   └── SMART_OSH_Graduation_Presentation.pptx
├── PowerBI/
│   └── SMART_OSH_POWER_PLANT.pbix
└── Data/
    └── <your-approved-dataset-file>
```

## How to View the Project

1. Open `PowerBI/SMART_OSH_POWER_PLANT.pbix` using Microsoft Power BI Desktop.
2. If Power BI asks for a data source location, update the source path to the dataset file in the `Data` folder.
3. Open the report pages and use the Department and Date Range slicers to explore the results.
4. Refer to the **Project Documentation** for the detailed methodology, measures, validation, findings, and recommendations.

## Repository Files

- **Revised Project Proposal** – defines the project objective, scope, tools, and expected outcomes.
- **Project Documentation** – provides the detailed written record of the work completed.
- **Graduation Presentation** – summarizes the project for the DEPI evaluation committee.
- **Power BI PBIX** – contains the interactive dashboard and its data model.
- **Dataset** – contains the source data used in the analysis, subject to permission to share.

---

**SMART OSH – POWER PLANT | DEPI – Junior Data Analyst Track**
