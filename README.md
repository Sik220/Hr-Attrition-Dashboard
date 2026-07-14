# 👥 HR Attrition Dashboard (Power BI)

An interactive Power BI dashboard analyzing employee attrition across a 1,470-person workforce — breaking down who is leaving, from which departments, at what age, salary level, and tenure, to help HR identify retention risk factors.

![Platform](https://img.shields.io/badge/Platform-Power%20BI-yellow)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

---

## 📊 Dashboard Preview

![HR Attrition Dashboard](pbp1.png)

---

## 🔢 Key Metrics

| Metric | Value |
|---|---|
| Total Employees | 1,470 |
| Total Attrition (employees who left) | 237 |
| Attrition Rate | 16.1% |
| Average Age | 37 |
| Average Salary | 6.5K |
| Average Years at Company | 7.0 |

---

## 🔍 Key Insights

**1. Attrition by Education Field**
Life Sciences employees make up the largest share of attrition (38%), followed by Medical (27%), Marketing (15%), and Technical Degree holders (14%) — reflecting the overall workforce composition as much as risk concentration.

**2. Attrition by Age**
Employees aged **26–35** account for the highest attrition count (116), more than double the next closest group (18–25 and 36–45, at 44 and 43 respectively). Attrition drops off sharply after age 45.

**3. Attrition by Salary Slab**
The **"Upto 5K"** salary band accounts for the vast majority of attrition (163 of 237 — roughly 69%), strongly suggesting compensation is a major driver of turnover at the lower end of the pay scale.

**4. Attrition by Time at Company**
Attrition spikes sharply at **year 1** (59 employees), suggesting onboarding/early-tenure experience is a critical retention risk window. A smaller secondary spike appears around year 10.

**5. Attrition by Job Role**
**Laboratory Technician** (62) and **Sales Executive** (57) have the highest attrition counts, followed by Research Scientist (47) and Sales Representative (33).

**6. Attrition by Age × Job Role Matrix**
A detailed pivot table cross-tabs attrition by job role against age brackets (1–4, mapped to age ranges), showing Laboratory Technicians and Sales Executives skew toward younger age brackets, while Research Director and Manager roles show minimal attrition overall.

**7. Attrition by Gender**
Male employees account for 140 of the attrition cases vs. 79 for female employees.

---

## 🎛️ Interactivity

- **Department filter:** Human Resources / Research & Development / Sales
- Cross-filtering across all visuals — clicking any chart segment filters the rest of the dashboard
- KPI cards for at-a-glance headline metrics

---

## 🧱 Data Model

| Field | Description |
|---|---|
| `EmpID` | Unique employee identifier |
| `Age` / `AgeGroup` | Employee age and bucketed age range |
| `Attrition` / `AttritionCount` / `AttritionRate` | Whether the employee left, and aggregated attrition measures |
| `Department` | HR / R&D / Sales |
| `EducationField` | Field of study |
| `Gender` | Male / Female |
| `JobRole` | Specific role held |
| `JobSatisfaction` | Self-reported satisfaction score |
| `MonthlyIncome` / `SalarySlab` | Compensation and bucketed salary band |
| `YearsAtCompany` | Tenure in years |

*(The full source dataset also includes additional HR fields — business travel frequency, distance from home, education level, job involvement, overtime status, performance rating, work-life balance, and more — available in `HR_Analytics.csv`.)*

---

## 📁 Repository Contents

| File | Description |
|---|---|
| `pbproject.pbix` | Power BI source file (open in Power BI Desktop) |
| `HR_Analytics.csv` | Source dataset |
| `pbp1.png` | Dashboard screenshot |
| `README.md` | This file |

---

## 🚀 How to Use

1. Download `pbproject.pbix`
2. Open in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free)
3. Use the Department slicer or click any chart element to cross-filter the dashboard
4. Refresh the data connection if needed (point to `HR_Analytics.csv` or your own updated source)

---

## ✅ Takeaways & Recommendations

- **Compensation is a leading attrition driver** — employees earning "Upto 5K" account for the large majority of departures; a compensation review for entry-level bands could meaningfully reduce turnover
- **Year 1 is the highest-risk period** — strengthening onboarding and early-tenure engagement could reduce the sharp first-year attrition spike
- **Younger employees (26–35) and specific roles** (Laboratory Technician, Sales Executive) warrant targeted retention strategies, such as clearer career progression paths or role-specific engagement programs

---

## 🛠️ Tools Used

- **Power BI Desktop** — data modeling, DAX measures, dashboard design

---

*Feel free to fork this project or reach out with questions/suggestions.*
