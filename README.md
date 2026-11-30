<img src="MY UCI DIABETES PROJECT DASHBOARD.png" width="800">
Diabetes Patient Analysis (Excel)

Business problem: 
"Which diabetes patients are most likely to return to hospital within 30 days, and where should a hospital focus its follow-up?"

Data:

UCI "Diabetes 130-US Hospitals" dataset: 101,766 hospital encounters, 1999 to 2008.

DA Process
1. Cleaned in Power Query: replaced ? placeholders, removed columns with heavy missing data (weight 97%, payer code 40%), and excluded patients discharged to death or hospice, who cannot be readmitted.
2. Kept one visit per patient to avoid double-counting, leaving 69,990 patients.
3. Decoded admission and discharge ID codes using the mapping file, grouped ICD-9 diagnosis codes into 9 categories, and banded age and length of stay.
4. Built Pivot tables and a one-page dashboard with important KPI cards and five charts.


Key findings:
1. Overall readmission rate: 9.0%
2. Prior admissions are the strongest signal. Patients with 3 or more prior inpatient visits were readmitted at 26.5%, against 8.1% for those with none.
3. Discharge destination matters most. 6.9% for patients sent home, 13.4% to skilled nursing, 26.4% to rehab.
4. Moderate signals: stays of 7 or more days (11% to 12%), insulin dose changes (10.5% down, 9.8% up), age 80+ (10.6%), and injury diagnoses (10.8%).
5. Little effect: A1C result and admission source. Notably, 82% of patients had no A1C test recorded.


Recommendation:

Flag patients with 2 or more prior inpatient visits, or a discharge to rehab or a nursing facility, for structured follow-up at discharge.

Limitations
1. Findings show association, not cause: sicker patients are more likely to be admitted often and sent to care facilities. 
2. Groups under 500 patients were excluded from charts because their rates are unreliable. The data covers 1999 to 2008 and US hospitals only.


Tools: Excel, Power Query, PivotTables, charts, dashboard design

Data Source:UCI Diabetes 130-US Hospitals dataset   https://archive.ics.uci.edu/static/public/296/diabetes+130-us+hospitals+for+years+1999-2008.zip
