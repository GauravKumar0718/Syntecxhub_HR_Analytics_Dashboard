# HR Analytics Dashboard

An interactive **Power BI** dashboard that explores employee attrition and the factors associated with it, such as age, salary, education, job role, gender and tenure.

## Project Files

| File | Description |
|------|-------------|
| `HR_Analytics_Dashboard.pbix` | Power BI report (open with Power BI Desktop) |
| `HR_Analytics.csv` | Source dataset (1,480 employee records, 38 columns) |

## Dataset Overview

Each row represents one employee. Key columns include:

- **Demographics:** `Age`, `AgeGroup`, `Gender`, `MaritalStatus`, `Education`, `EducationField`
- **Job details:** `Department`, `JobRole`, `JobLevel`, `BusinessTravel`, `OverTime`, `DistanceFromHome`
- **Compensation:** `MonthlyIncome`, `SalarySlab`, `PercentSalaryHike`, `StockOptionLevel`
- **Satisfaction & performance:** `JobSatisfaction`, `EnvironmentSatisfaction`, `WorkLifeBalance`, `PerformanceRating`
- **Tenure:** `TotalWorkingYears`, `YearsAtCompany`, `YearsInCurrentRole`, `YearsSinceLastPromotion`
- **Target:** `Attrition` (Yes / No)

## Dashboard Features

**KPI cards**
- Total employees
- Attrition count
- Attrition rate
- Average age
- Average salary
- Average years at company

**Visuals**
- Attrition by Education (donut chart)
- Attrition by Age (column chart)
- Attrition by Salary slab (bar chart)
- Attrition by Job Role (bar chart)
- Attrition by Years at Company (area chart)
- Attrition by Gender (treemap)
- Detail table and slicer filters for interactive exploration

## How to Use

1. Clone or download this repository.
2. Open `HR_Analytics_Dashboard.pbix` in [Power BI Desktop](https://powerbi.microsoft.com/desktop/).
3. If prompted, refresh the data or point the data source to your local `HR_Analytics.csv`.
4. Use the slicers and click on charts to filter and explore the data.

## Tools Used

- Power BI Desktop (data modeling, DAX, visualization)
- CSV dataset

## Key Takeaways

- Overall attrition rate in the dataset is about **16%**.
- Use the dashboard to see which age groups, salary bands, roles and tenure ranges have the highest attrition, and where retention efforts could be focused.
