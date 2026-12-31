# Roof Design MIS Reporting — Google Sheets, Power BI & Fabric Lakehouse

An MIS reporting project based on a roof-design operations process, built in
Google Sheets. Employees recorded their work through Google Forms at each
process stage, and the form responses were collected in Google Sheets for
daily and monthly reporting.

> **Note:** This project uses anonymized sample data with dummy file IDs and
> dummy employee names. No real client or employee data is included. All
> numbers below are from the sample data.

## Business Process

```text
Designing → Stage 1 (design check + roof slope) → Stage 2 (final check) → Client
```

1. **Designing** — The designer selects house-roof imagery and prepares the design.
2. **Stage 1** — The design is checked and the roof pitch/slope is added.
3. **Stage 2** — The design and slope are checked again. After final
   confirmation, the file is sent to the client.

At every stage, the employee fills a Google Form to record the work. Files can
pass, fail, go on hold, or need rework.

## My Role as an MIS Analyst

- Prepared a daily work report for the manager
- Prepared a monthly report for the manager and CEO
- Tracked productivity, pass/fail quality, hold and pending files
- Validated data before reporting — duplicates, missing reasons and mismatches

## What I Built

- **Data quality checks** — duplicate File IDs, blank failed/hold reasons, and
  imagery mismatch between stages
- **File Tracker** — one row per file with stage-wise status and current stage
  (Sent to Client / Hold / Rework / Pending)
- **Daily Report** — date-wise stage summary and employee-wise productivity
- **Monthly Report** — month-wise summary, pass percentage and key KPIs
- **Quality Analysis** — designer-wise fail %, failed reasons, hold reasons
  and imagery mix
- **Dashboard** — KPI cards and charts: current stage, process funnel, failed
  reasons, designer fail %, imagery mix, reviewer/checker productivity and
  daily trend

## Tools and Functions Used

- Google Sheets and Google Forms (process recreation)
- `COUNTIF` / `COUNTIFS` for report calculations
- `XLOOKUP` to connect the three process stages by File ID
- `UNIQUE` and `SORT` for the file list
- `IF`, `AND`, `OR` and `IFERROR` for status logic and data-quality flags
- `DATE`, `EOMONTH` and `INT` for date handling
- Charts: bar, column, stacked bar, doughnut and line

## Sample Data

- `designing_sample_data.csv` — 422 rows
- `stage1_sample_data.csv` — 373 rows
- `stage2_sample_data.csv` — 313 rows

## Key Findings from the Sample Data

- 420 unique files tracked; 289 sent to the client
- 35 files on hold, 41 in rework and 55 pending
- Stage 1 pass rate: 93.4%; Stage 2 pass rate: 94.4%
- Most common failed reason in the sample: imagery mismatch
- Imagery mix: Nearmap 226 files, Vexcel 196 files

## Dashboard

![Dashboard](dashboard.png)

## Power BI Extension

I later extended the same project into Power BI as an interactive reporting
layer over the Google Sheets data. The original MIS work was done in Google
Sheets; the Power BI version is my own extension to demonstrate dashboarding,
data modelling and DAX.

- Connected the three raw Google Sheets tabs through the Power BI Google
  Sheets connector and cleaned them in Power Query
- Built a star-schema model with Date and File dimension tables and
  single-direction one-to-many relationships
- Created DAX measures for total files, sent to client, hold, rework,
  pending, completion % and stage-wise pass %
- Added a Current Stage calculated column using `RELATEDTABLE` and `SWITCH`
- Built four report pages: Overview, Productivity, Quality and
  Hold & Pending, with date and current-stage slicers
- Published the report to Microsoft Fabric / Power BI Service and configured
  cloud refresh from Google Sheets

The Power BI file is included in this repository:
`Roof_Design_MIS_PowerBI.pbix`

### Power BI Dashboard

![Power BI Overview](powerbi-overview.png)

![Power BI Productivity](powerbi-productivity.png)

![Power BI Quality](powerbi-quality.png)

## Fabric Lakehouse Extension

At production scale the process receives roughly 800–900 files a day, which
means close to 60,000 stage entries a month in Google Sheets. A sheet-only
setup slows down at that volume and old data has to be archived manually,
which risks losing reporting history. To solve this, I extended the project
into Microsoft Fabric with a full automated data pipeline:

```text
Google Form → Google Sheet → Dataflow Gen2 → Staging Tables
            → MERGE Notebook → Lakehouse → Semantic Model → Power BI
```

- **Dataflow Gen2** loads the three Google Sheets tabs into staging tables
  (`stg_designing`, `stg_stage1`, `stg_stage2`) in a Fabric Lakehouse
- A **Spark SQL notebook** runs `MERGE` statements that insert only new
  entries and update changed ones, matched on File ID + stage timestamp —
  an incremental load with watermark logic, so re-running never creates
  duplicates
- A **Data Pipeline** runs the Dataflow first and the MERGE notebook after
  it, on a daily 8:00 AM (Asia/Kolkata) schedule
- The **semantic model** is built directly on the Lakehouse tables with
  Date and File dimension tables, single-direction one-to-many
  relationships and DAX measures for the same KPIs as the Sheets dashboard
  (total, sent, hold, rework, pending, completion %)
- Because history lives in the Lakehouse, old rows can be archived out of
  the Google Sheet without losing them from reporting

The duplicate test was verified by running the MERGE twice: row counts
stayed unchanged at 422 / 373 / 313.

> The Lakehouse pipeline is my own extension built on sample data to
> demonstrate scalable architecture. The original MIS work was done in
> Google Sheets.

## Live Google Sheet

[Open the live Google Sheet](https://docs.google.com/spreadsheets/d/1LyZ1uOMzkGpZ9fogeRPrQm4r7xR9FYGMNLs1HBtj2zI/edit?usp=sharing) — view-only. Every tab and formula can be inspected.

An Excel copy of the workbook is also included in this repository:
`Roof_Design_MIS_Reporting.xlsx`

## What I Learned

- Validating data before reporting prevents wrong numbers in management reports
- A file tracker makes pending and hold files visible at any time
- Fail percentage is a fairer quality comparison than fail count alone

## Author

**Mukul** — Data Analyst  
GitHub: [Mukul02singh](https://github.com/Mukul02singh)  
LinkedIn: [mukul-singh-59b167149](https://www.linkedin.com/in/mukul-singh-59b167149)
