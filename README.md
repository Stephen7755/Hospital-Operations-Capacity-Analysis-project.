# Hospital Operations & Capacity Analysis

## Project Overview
This project analyzes **hospital operations and bed capacity utilization** to identify congestion risks, department-level bottlenecks, 
and potential capacity shortfalls. The analysis focuses on bed occupancy, admissions versus discharges, and operational pressure across departments.

The goal is to support **hospital capacity planning and operational decision-making** using data-driven insights.

-----------------------------------------------------------------

## Business / Operational Problem
Hospitals must balance patient demand with limited resources such as beds and staff. Poor capacity management can lead to:
- Bed shortages
- Treatment delays
- Overcrowded departments
- Reduced quality of care

**Key questions addressed:**
- Which departments experience the highest bed occupancy?
- Are admissions outpacing discharges?
- Is capacity pressure temporary or sustained over time?

-------------------------------------------------------------------

## Dataset Description
This project uses a simulated hospital operations dataset (no real patient data).

| Column | Description |
|------|------------|
| `date` | Daily operational date |
| `department` | Hospital department |
| `region` | Hospital region |
| `beds_available` | Total beds available |
| `beds_occupied` | Beds currently occupied |
| `avg_length_of_stay` | Average patient stay (days) |
| `admissions` | Daily patient admissions |
| `discharges` | Daily patient discharges |
| `occupancy_rate` | Beds occupied ÷ beds available |

---------------------------------------------------------------------

## Tools Used
- **Python**
  - Pandas
  - Data cleaning & KPI creation
- **Tableau Public**
  - KPI dashboards
  - Trend analysis
  - Operational storytelling
- **GitHub**
  - Version control and documentation

----------------------------------------------------------------------

## Key Metrics
- **Bed Occupancy Rate**
- **Admissions vs Discharges**
- **Average Length of Stay**
- **Department-Level Capacity Utilization**

-----------------------------------------------------------------------

## Key Insights

### Department Capacity Pressure
- The **Surgery department** has the **highest average bed occupancy rate**.
- Longer post-operative recovery times reduce bed turnover.

### Admissions vs Discharges Imbalance
- Surgical admissions consistently **outpace discharges**.
- This creates sustained congestion and backlog risk.

### Sustained Capacity Strain
- Occupancy trends show **persistent pressure**, not isolated spikes.
- Without intervention, bed shortages are likely.

------------------------------------------------------------------------

## Tableau Dashboard
An interactive Tableau dashboard was built to visualize:
- Average hospital bed occupancy rate (KPI)
- Occupancy rate by department
- Admissions vs discharges by department
- Occupancy trends over time

 **Tableau Dashboard Link:**  
*https://public.tableau.com/app/profile/stephen.sefa/viz/HospitalOperationsCapacityAnalysisproject_/Dashboard1?publish=yes*

-----------------------------------------------------------------------------

## Key Takeaways
- Capacity pressure in Surgery is **structural**, not random.
- High admissions combined with long recovery times reduce bed availability.
- Hospitals should consider:
  - Improved discharge planning
  - Surgical scheduling optimization
  - Capacity expansion or redistribution

-----------------------------------------------------------------------------

## Future Improvements
- Add staffing and nurse-to-patient ratios
- Include emergency wait times
- Track peak-hour congestion
- Extend analysis to predictive capacity forecasting

------------------------------------------------------------------

## Author
**Stephen Sefa**  
Aspiring Data Analyst | Healthcare Analytics  
Python • Pandas • Tableau
