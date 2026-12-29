# Roof Design MIS Reporting — Google Sheets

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

- `data/designing_sample_data.csv` — 422 rows
- `data/stage1_sample_data.csv` — 373 rows
- `data/stage2_sample_data.csv` — 313 rows

## Key Findings from the Sample Data

- 420 unique files tracked; 289 sent to the client
- 35 files on hold, 41 in rework and 55 pending
- Stage 1 pass rate: 93.4%; Stage 2 pass rate: 94.4%
- Most common failed reason in the sample: imagery mismatch
- Imagery mix: Nearmap 226 files, Vexcel 196 files

## Dashboard

![Dashboard](images/dashboard.png)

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
