# Week 7: Remote Work Intelligence, Employee Productivity and Workplace Experience Analysis (2020–2021)

**Intern:** Kukoyi Zainab Omotola
**Track:** A (Data Analytics)
**Programme:** AnalystLab Africa Experience Lab Internship Programme

## 1. Project purpose

Build an interactive Power BI dashboard that helps stakeholders understand remote-working participation, preferences, self-reported productivity, organisational support, barriers and employer policies across two survey samples (2020 and 2021).

## 2. Data

| File | Records | Columns |
|---|---|---|
| `2020_rws.csv` | 1,507 | 73 |
| `2021_rws.csv` | 1,512 | 109 |

The two files are separate samples. Response ID is not a person identifier and does not link respondents across years.

## 3. Tools

Power BI Desktop, Power Query (M), DAX, Microsoft Excel (independent validation).

## 4. Folder structure

```
Week 7 – Kukoyi Zainab Omotola – Track A Data Analytics/
├── 01_Data/            2020_rws.csv, 2021_rws.csv
├── 02_Power_BI/        Remote_Work_Dashboard.pbix
├── 03_Screenshots/     page and validation screenshots
├── 04_Docs/            Executive Summary, Data-Quality Assessment,
│                       KPI Definition Sheet, Business Problem and
│                       Success Criteria, Validation Evidence
└── README.md
```

## 5. How to open and reproduce

1. Open `Remote_Work_Dashboard.pbix` in Power BI Desktop.
2. If asked, point the data source to the files in `01_Data` (Home → Transform data → Data source settings).
3. Both CSV files must be imported with **File Origin: 65001 UTF-8**.
4. Click **Refresh**. The cleaning steps are recorded in Power Query under Applied Steps.

## 6. Method

1. **Inspect:** record counts, columns, duplicates, blanks and inconsistent categories.
2. **Clean:** trim text, rename columns, add `Survey_Year` and `Respondent_Key`, standardise categories (gender, organisation size, industry, occupation group).
3. **Convert:** turn text answers into numeric columns (for example "50% – About half of my time" becomes 50). Blanks stay blank.
4. **Align:** create `Remote_Actual_Pct`, `Remote_Pref_Pct` and `Remote_Period` so both years can be shown together with the correct reference period.
5. **Model:** `Fact_Common` (questions comparable across years), `Fact_2020`, `Fact_2021`, `Barriers_2020`, `Barriers_2021`.
6. **Measure:** DAX measures defined in the KPI Definition Sheet.
7. **Visualise:** five dashboard pages with survey-year and respondent-category filters.
8. **Validate:** compare dashboard values with independent Excel calculations.

## 7. Dashboard pages

1. Remote Work Overview
2. Remote Work Preferences
3. Productivity and Employee Experience
4. Remote Work Barriers
5. Employer Policies and Hybrid Work

## 8. Assumptions

- "Less than 10% of my time" is treated as 5%. "Rarely or never" and "I would prefer not to work remotely" are treated as 0%.
- Productivity text is converted to a signed percentage change (for example "20% less productive" = −20).
- Blank and "NA" answers mean "not answered" or "not applicable", never "No".
- Reported and preferred remote time use different reference periods (2020: last 3 months; 2021: this year so far). They are labelled and not treated as identical.

## 9. Limitations

- Findings are self-reported survey responses. They show **self-reported productivity**, not measured output.
- The two years are separate samples, so no claim is made that the same people changed their views.
- Different question wording and reference periods limit direct comparison. Only comparable questions are compared.
- Results show association, not cause.
- The samples are not assumed to be nationally representative.
- Barrier questions differ by year (2020 most/least significant; 2021 improved/worsened) and are not compared directly.

## 10. Privacy

Only grouped demographic information is shown. No individual respondent is identified.

## 11. Sources and tools

Survey data supplied by AnalystLab Africa. Analysis built in Power BI Desktop and Excel. Documentation drafted with assistance from Claude (Anthropic).
