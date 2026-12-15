# Workforce Composition and Absenteeism Analysis

**RDAMP Case Study | Task 1 | Mega Supermart**

## Project Overview

This project analyses workforce composition and employee absenteeism at Mega Supermart, a simulated retail organisation.

The analysis examines employee demographics, job characteristics, length of service, and absence patterns to identify workforce trends and provide management with insights that can support informed workforce planning and decision-making.

The project uses **Microsoft Power BI** for data analysis, visualisation, and reporting.

## Project Objectives

The analysis was designed to:

- Examine workforce composition across stores, departments, business units, and employment types.
- Assess employee age distribution and length-of-service patterns.
- Evaluate employee absenteeism using absent hours and absence rates.
- Identify workforce segments and locations with relatively high absence levels.
- Examine relationships between employee characteristics and absenteeism.
- Develop evidence-based recommendations to support workforce planning and management decisions.

## Tools and Technologies

- **Microsoft Power BI Desktop:** Primary tool used for data analysis, data modelling, interactive dashboard development, and reporting.
- **Power Query:** Data cleaning, preparation, and transformation.
- **DAX (Data Analysis Expressions):** Creation of calculated columns and measures for workforce and absenteeism analysis.

## Dataset Description

The project used an anonymised employee dataset representing **1,198 employees across 11 stores** of a simulated Western Canadian retail organisation.

The dataset contained information relating to:

- Employee demographics, including age and gender.
- Organisational structure, including stores, departments, divisions, and business units.
- Employment details, including job titles, employment types, and hire dates.
- Workforce scheduling, including scheduled working hours.
- Absenteeism, including absent hours and absence rates.

The analysis focused on the 2025 calendar year, with employee age and length of service assessed as at 31 December 2025.,

## Key Business Questions

The analysis sought to answer the following questions:

1. How is the workforce distributed across stores, departments, divisions, and employment types?
2. What does the age and length-of-service distribution reveal about the workforce?
3. Which stores, departments, and employee groups record the highest absenteeism?
4. How concentrated are absent hours among employees?
5. Is there a relationship between employee age, length of service, and absenteeism?
6. What workforce patterns should management investigate to improve workforce planning and absence management?

## Dashboard Structure

The Power BI report consists of three interactive analytical pages and one tooltip page:

1. **Workforce Overview:** Examines overall workforce composition, headcount distribution, and organisational structure.
2. **Age and Tenure:** Explores employee age groups, length of service, and workforce experience patterns.
3. **Absenteeism:** Analyses absent hours and absence rates across stores, departments, divisions, and employee groups.
4. **Tooltip Page:** Provides additional contextual information when interacting with selected dashboard visuals.

## Key Findings

- **Workforce size:** The organisation had 1,198 employees across 11 stores, with an average employee age of 38.6 years and average length of service of 4.5 years.
- **Workforce composition:** Sales, Inventory, and Customer Service accounted for approximately 72% of the workforce.
- **Employee tenure:** Approximately 20.5% of employees had less than one year of service, while 66% had fewer than five years.
- **Absenteeism:** The organisation recorded 55,908 absent hours, with an overall absence rate of 2.52%.
- **Store-level absenteeism:** ST10 (Regina) recorded the highest absence rate at 5.09%, followed by ST09 (Brandon) at 3.33%.
- **Department-level absenteeism:** Customer Service and Sales recorded relatively high absence rates of 3.38% and 3.08%, respectively.
- **Employment type:** Part-time employees recorded a higher absence rate (3.76%) than full-time employees (2.23%).
- **Correlation analysis:** Age and length of service showed weak negative correlations with absent hours, indicating that neither variable alone strongly explained absenteeism.

## Recommendations

Based on the analysis, the following actions were proposed:

- **Improve early-tenure support:** Strengthen onboarding, employee engagement, and retention support, particularly in Sales and Customer Service.
- **Investigate high-absence locations:** Review absence patterns and workplace conditions at ST10, ST09, and ST08 to understand the factors contributing to their relatively high absence rates.
- **Strengthen workforce planning:** Consider succession planning and knowledge transfer in departments with a relatively high proportion of older employees.
- **Review operational coverage:** Assess staffing arrangements in smaller stores to understand whether workforce distribution aligns with operational demands.
- **Improve workforce data collection:** Capture absence reasons, employee exit information, and workload indicators to support more detailed future analysis.

## Limitations

The analysis had the following limitations:

- The analysis covered only the 2025 calendar year, limiting the ability to assess long-term workforce trends.
- Employee exit data was unavailable, so short length of service could not be used to establish employee turnover.
- Workload and productivity data were unavailable, limiting conclusions about whether store headcount was adequate.
- Reasons for employee absence were not provided, making it difficult to determine the underlying causes of absenteeism.
- Some employee groups had relatively small populations, requiring caution when interpreting their absence rates.
- Correlation findings indicate associations, not causation.
- Some analytical thresholds and groupings were defined by the analyst and should be interpreted as exploratory indicators rather than established organisational standards.

## Dashboard Preview

### 1. Workforce Overview

![Workforce Overview](images/Image%201.png)

### 2. Age and Tenure

![Age and Tenure](images/image%202.png)

### 3. Absenteeism

![Absenteeism](images/image%203.png)
