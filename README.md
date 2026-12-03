# Hi, I am Kemi 👋🏾

I have an MPH in Epidemiology and Biostatistics from the University of Southern California. At Keck Medicine of USC, I prepared analysis datasets, conducted survival analyses, validated results, and created tables and figures for clinical outcomes research.

My background also includes healthcare operations and residential care administration. I use SAS, R, SQL, Stata, and Excel to prepare and check data, analyze outcomes, and report findings. I also use Tableau Public to turn SQL results into interactive charts.

## Skills

- **Data preparation and validation** - Cleaning data, joining tables, building analysis cohorts, creating variables, and checking results.
- **Statistical analysis** - Descriptive statistics, survival analysis, Cox regression, and analysis of covariance.
- **Clinical trial programming practice** - SDTM and ADaM dataset development, mapping specifications, analysis populations, and traceability.
- **Reporting and visualization** - R figures, SAS tables and graphics, PDF reports, and Tableau Public charts.
- **Tools** — SAS, R, SQL, SQLite, Stata, Excel, and Tableau Public.

## Featured Projects

All project previews below use synthetic data created for portfolio demonstration.

### [SBP-101 | Clinical Trial Programming in R and SQL](https://github.com/oayeni5/SBP-101-clinical-trial-r-sql)

Built five practice Study Data Tabulation Model (SDTM) datasets and two Analysis Data Model (ADaM) datasets for a synthetic randomized trial. Ran a baseline-adjusted efficacy analysis in R and independently verified the Week 12 endpoint in SQL for all 120 participants.

The adjusted treatment difference was **−6.69 mmHg**, with a **95% confidence interval of −8.83 to −4.55 mmHg**, for Study Drug A minus placebo.

[![Synthetic trial showing the adjusted Week 12 treatment difference and 95% confidence interval](https://github.com/oayeni5/SBP-101-clinical-trial-r-sql/blob/main/outputs/week12_treatment_effect.png?raw=true)](https://github.com/oayeni5/SBP-101-clinical-trial-r-sql)

### [Liver Transplant Outcomes | Original R Survival Analysis](https://github.com/oayeni5/liver-transplant-survival-analysis#r-analysis-figures)

Built and checked an analysis cohort using synthetic transplant data. Used descriptive statistics, Kaplan–Meier curves, log-rank testing, and Cox regression to examine late graft loss after a first liver transplant.

The adult Kaplan–Meier analysis included **201 patients**. The figure shows estimated graft loss over time, confidence intervals, and numbers at risk.

[![Original R Kaplan–Meier graph of late graft loss in the synthetic adult cohort](https://github.com/oayeni5/liver-transplant-survival-analysis/blob/main/outputs/kaplan_meier_curve.png?raw=true)](https://github.com/oayeni5/liver-transplant-survival-analysis#r-analysis-figures)

### [Liver Transplant Outcomes | SAS Survival Analysis](https://github.com/oayeni5/liver-transplant-survival-analysis#sas-analysis-figures)

Built an adult cohort of 201 patients in SAS. Used `PROC LIFETEST` for Kaplan–Meier curves and numbers at risk, `PROC PHREG` for Cox models, and the Output Delivery System (ODS) to produce a PDF report and PNG figures.

The autoimmune hazard ratio was **1.010 before adjustment** and **1.067 after adjustment for age and body mass index**. Both confidence intervals included 1. The model counts and autoimmune hazard ratios matched when I refit the same models in R.

[![SAS plot comparing unadjusted and adjusted hazard ratios in the synthetic cohort](https://github.com/oayeni5/liver-transplant-survival-analysis/blob/main/outputs/sas_hazard_ratio_plot.png?raw=true)](https://github.com/oayeni5/liver-transplant-survival-analysis#sas-analysis-figures)

### [Healthcare Utilization Analysis | SQL and Tableau](https://github.com/oayeni5/healthcare-sql-data-analysis)

Summarized visits for **109 synthetic adult patients**, including those with no recorded visits. Used SQL window functions to examine visit history and verified that joining condition records preserved all **265 distinct visits**.

Built three interactive Tableau Public charts covering recorded visits, emergency visits, and recorded conditions by age group.

[![Tableau heatmap showing recorded conditions by age group in synthetic healthcare data](https://github.com/oayeni5/healthcare-sql-data-analysis/blob/main/outputs/tableau_conditions_by_age.png?raw=true)](https://github.com/oayeni5/healthcare-sql-data-analysis)

[Explore the interactive heatmap](https://public.tableau.com/app/profile/oluwakemi.ayeni/viz/HealthcareUtilizationbyAgeSyntheticData/Sheet3)

### [Residential Care Operations | SQL and R](https://github.com/oayeni5/residential-care-operations-sql)

Built reports an administrator could use to review shift documentation, incident rates, and appointment follow-ups. Used SQL to distinguish missing logs from incomplete logs and R to create charts from the reports.

Across **1,338 expected logs**, **87.22% were complete**. The afternoon shift had the lowest completion rate and the most missing logs.

[![Stacked bar chart showing complete, incomplete, and missing logs by shift in synthetic residential care data](https://github.com/oayeni5/residential-care-operations-sql/blob/main/outputs/shift_documentation.png?raw=true)](https://github.com/oayeni5/residential-care-operations-sql)

## 📫 Connect With Me

[LinkedIn](https://www.linkedin.com/in/kemia26) · [Tableau Public](https://public.tableau.com/app/profile/oluwakemi.ayeni)
