# Northbridge Health Network: Workforce Analytics Dashboard

A three-page Power BI dashboard that analyses headcount, turnover, vacancies, overtime and sick time for a fictional health organisation, and turns the results into recommendations for leaders.

> **Note:** Northbridge Health Network is a fictional organisation. All data is synthetic, created for this portfolio project. It does not represent any real employer.

![Workforce Overview](screenshots/01_workforce_overview.png)

---

## The business question

Health systems spend heavily on overtime to cover staffing gaps, and turnover in some roles and regions runs far above average. This dashboard is built to answer three questions a workforce planning team would be asked:

1. **Where is turnover highest, and is it getting better or worse?**
2. **Which roles and regions are losing people fastest, and how early?**
3. **Are vacancies driving overtime cost, and when is pressure on staff greatest?**

## Key findings (2026)

| Metric | 2026 | Change vs 2025 |
|---|---|---|
| Headcount (December) | 76,833 | stable |
| Turnover rate | 12.2% | down 0.6 points (from 12.8%) |
| Vacancy rate | 7.4% | stable |
| Overtime cost | $253M | down 0.4% |
| Overtime as % of regular hours | 3.0% | stable |
| Sick hours per employee | 84.1 | stable |
| Leavers who left within their first year | 25.4% | down 1.0 point |

**1. Northern Lakes is the outlier, and it is getting worse.** Turnover in Northern Lakes rose from 17.5% to 20.0%, while every other region improved (Metro West fell from 11.9% to 10.7%). Northern Lakes also has the highest vacancy rate (13.7%) and the highest overtime (4.7% of hours).

**2. Northern care aides are the biggest retention risk.** Health Care Aides in Northern Lakes have 29.7% turnover, nearly 1 in 3 leaving each year, against 17.4% for care aides across the network. A quarter of all leavers exit within their first year.

**3. Vacancies drive overtime.** Regions with more empty positions use more overtime. Metro West has the lowest vacancy rate (5.8%) and lowest overtime (2.7%); Northern Lakes has the highest of both.

**4. Sick time nearly doubles in winter.** Sick hours per employee fall from 8.8 in January to 5.3 in June, then climb to 9.6 in December, following flu season. Hiring peaks in June.

### Recommendations

- **Target Northern Lakes recruitment before flu season.** Filling vacancies ahead of the winter rise in sick time would reduce overtime cost and pressure on staff.
- **Invest in onboarding and early retention for care aides,** especially in the north, where first-year losses are highest.
- **Use the early-summer hiring peak** to close regional gaps rather than only replacing leavers.

---

## Dashboard pages

| Page | What it shows |
|---|---|
| **1. Workforce Overview** | KPI cards (headcount, turnover, vacancy, overtime), hires vs exits by month, turnover and vacancy rate by region |
| **2. Turnover & Retention** | Turnover year over year by region, heat map of turnover by region and job family, first-year exit share |
| **3. Overtime & Sick Time** | Vacancy rate vs overtime by region (scatter with average lines), sick hours per employee by month |

All pages share synced slicers for **Year**, **Zone** (region) and **Job Family**.

![Turnover & Retention](screenshots/02_turnover_retention.png)

![Overtime & Sick Time](screenshots/03_overtime_sick_time.png)

---

## How it was built

### Data
24 months (January 2025 to December 2026) across 5 zones (regions) and 5 job families: 600 monthly records covering budgeted positions, headcount, hires, exits, first-year exits, vacancies, and regular, overtime and sick hours and costs. The data was generated in Python with realistic patterns built in (winter sick-time peaks, summer hiring, a region that deteriorates in 2026, and a link between vacancies and overtime) so the dashboard had real insights to find.

### Data preparation (Power Query)
- Loaded three tables from Excel: a monthly workforce fact table and two lookup tables (Zone, Job Family).
- Corrected data types: dates stored as Excel serial numbers converted to dates, cost and rate columns set to fixed decimal.

### Data model
A **star schema** with the workforce table at the centre, linked one-to-many to:
- a **Date table** built in DAX and marked as the model's date table
- a **Zone** lookup table
- a **Job Family** lookup table

Slicers use the lookup tables so filters flow correctly through the relationships. Month names are sorted by month number so charts display in calendar order.

### DAX measures
All measures are stored in a dedicated `_Measures` table.

| Measure | Purpose |
|---|---|
| `Headcount` | Headcount at the end of the latest month in the selected period (point-in-time, not summed) |
| `Avg Headcount` | Average monthly headcount over the period |
| `Turnover Rate` | Exits ÷ average headcount, annualised so it reads as a yearly rate for any time period |
| `Turnover Rate PY` / `Turnover YoY` | Same period last year (`SAMEPERIODLASTYEAR`) and the change in points |
| `Vacancy Rate` | Vacancies ÷ budgeted positions |
| `First-Year Exit Share` | Share of leavers with under 12 months' service |
| `Overtime Cost`, `Overtime Cost PY`, `Overtime YoY %` | Overtime spend and year-over-year change |
| `OT % of Hours` | Overtime hours ÷ regular hours |
| `Sick Hrs per FTE` | Sick hours ÷ average headcount |

Example, annualised turnover:

```DAX
Turnover Rate =
DIVIDE([Exits], [Avg Headcount]) * 12 / DISTINCTCOUNT(tblWorkforce[Month])
```

### Validation
Before designing the pages, every measure was tested in a check table, and the results were compared with totals calculated independently from the source data. All values matched.

---

## Skills demonstrated

- Power Query data cleaning and type correction
- Star-schema data modelling with a custom Date table
- DAX: time intelligence, point-in-time vs period measures, annualised rates, `CALCULATE`, `DIVIDE`
- Visual design: KPI cards, conditional-format heat map, scatter with reference lines, synced slicers
- Turning analysis into plain-language insights and recommendations for leaders

## Repository structure

```
├── data/
│   └── Northbridge_Health_Workforce_Data_SYNTHETIC.xlsx
├── powerbi/
│   └── Northbridge_Workforce_Dashboard.pbix
├── screenshots/
│   ├── 01_workforce_overview.png
│   ├── 02_turnover_retention.png
│   └── 03_overtime_sick_time.png
└── README.md
```

## How to open it

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).
2. Download this repository and open `powerbi/Northbridge_Workforce_Dashboard.pbix`.
3. If prompted that the data source can't be found, go to **Transform data → Data source settings → Change source** and point it to the Excel file in the `data` folder.

## Limitations

- The data is synthetic, so findings illustrate the method rather than real workforce trends.
- Monthly data only; daily scheduling and shift-level patterns are not modelled.
- Overtime cost uses an average hourly rate per job family rather than individual pay.

---

**Author:** Ese Okposio · [LinkedIn](https://linkedin.com/in/eseoghenewokposio) · Also see my [Erlang C Staffing Model](https://github.com/Eseoluwafunmilola/erlang-c-staffing-model)
