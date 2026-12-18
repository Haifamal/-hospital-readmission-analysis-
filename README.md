# Diabetes Hospital Readmission Analysis


Business Problem
 Hospital readmissions within 30 days can increase healthcare costs and lead to financial penalties. This project analyzes patient encounters from 130 U.S. hospitals (1999–2008) to identify factors associated with  readmission and highlight opportunities for better discharge planning and follow-up care.

Data & Tools
- Dataset: Diabetes 130-US Hospitals (UCI Machine Learning Repository)
- Database: MySQL Workbench
- Techniques: Data cleaning, CTEs, window functions, CASE statements, sub-queries, and joins

Methodology
- Cleaned missing and placeholder values and removed records outside the analysis scope.
- Analyzed readmission patterns by age, admission type, diagnosis, medication use, and discharge disposition.
- Built a reusable high-risk patient cohort and used SQL window functions to examine risk patterns.
- Compared diagnosis-specific readmission rates with the overall average.

Key Findings
- Circulatory and diabetes diagnoses had above-average readmission rates.
- Patients with more prior inpatient visits had substantially higher readmission risk.
- Readmission rates varied by discharge disposition.
- Medication changes and A1C testing provided additional context for the clinical research question.

Recommendations
- Prioritize follow-up for patients with frequent prior hospitalizations.
- Strengthen care coordination for patients with circulatory conditions and diabetes.
- Review discharge processes to identify opportunities to reduce avoidable readmissions.
