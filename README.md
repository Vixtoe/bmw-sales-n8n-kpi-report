# BMW Sales KPI Report: n8n Workflow
 
![n8n](https://img.shields.io/badge/n8n-workflow-EA4B71?logo=n8n&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-LLM%20summary-412991?logo=openai&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google%20Sheets-data%20%26%20log-34A853?logo=googlesheets&logoColor=white)
![Gmail](https://img.shields.io/badge/Gmail-delivery-EA4335?logo=gmail&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-blue)
 
An n8n workflow that reads a 50,000-record BMW sales dataset from Google Sheets, validates each row, builds a Region + Year KPI table, asks an LLM for a schema-checked summary, and emails an HTML report through Gmail. Each run is also logged to a separate History tab.
 
> **Status:** tested with manual runs. The workflow includes a Schedule Trigger for recurring runs, but this repo does not claim a production schedule.
 
This workflow reads the processed CSV from the [Power BI dashboard repo](https://github.com/Vixtoe/bmw-global-sales-dashboard), which defines the metrics used here.
 
To see the combined version of this project, with the Pandas pipeline, Power BI dashboard, and this workflow in one repo, click [here](https://github.com/Vixtoe/bmw-sales-reporting-kpi-automation).
 
## Data
 
Dataset by Youssef Kandil, licensed CC0 (public domain), from [Kaggle](https://www.kaggle.com/datasets/y0ussefkandil/bmw-sales2010-2024).
 
The dataset appears to be synthetic, with near-uniform distributions across regions, models, and price ranges. Results describe this file, not BMW's actual sales.
 
## Sample output
 
![BMW Weekly Sales KPI Report](report_preview.png)
 
[`weekly_summary_sample.html`](weekly_summary_sample.html) is the email body from a test run on the 2010–2024 dataset. GitHub displays HTML files as source code, so view the rendered version here: [Rendered sample report](https://htmlpreview.github.io/?https://github.com/Vixtoe/bmw-sales-n8n-kpi-report/blob/main/weekly_summary_sample.html)
 
The report contains:
 
- Date range, total batch revenue ($19,012,242,534,459), and rejected row count (0 in this run)
- Three insights, each traced to a single Region + Year row
- A recommended action with a target region, year, and value
- The full KPI table: 6 regions × 15 years = 90 rows
 
## How it works
 
```
Schedule / Manual Trigger
  → Google Sheets Read (data tab)
  → Validate Data          (valid rows → output 0, rejects → output 1)
  → Aggregate KPI Table    (total revenue, units, and simple average price per Region + Year)
  → AI Summary LLM         (OpenAI, JSON output, temperature 0)
  → Parse & Fallback       (JSON parse + schema check; falls back to "insufficient data")
  → Build Email            (Code node: builds HTML from the KPI table)
  → Send Gmail             (HTML body)
 
Parse & Fallback → Google Sheets Log (History tab, one row per run)
```
 
## Design decisions
 
- **Validation before aggregation.** Rows with missing fields, or with non-numeric revenue, units, or price, are routed to a reject output and counted. They do not silently skew totals.
- **LLM for wording, not arithmetic.** The model receives the computed KPI table and must copy numbers from it. Every value in its output is checked against the table.
- **Schema check with fallback.** If the LLM response is not valid JSON or does not match the expected structure, the email still goes out with the KPI table and an "insufficient data" message instead of failing silently.
- **Separate log tab.** Run summaries go to a History tab, so they cannot be read back in as sales records.
 
## Verification
 
- The expected totals below were computed from the full source file.
- Each record's `Total_Revenue` equals `Price_USD × Sales_Volume`.
 
| Check | Expected value |
| :--- | :--- |
| Total batch revenue | $19,012,242,534,459 |
| Highest-revenue Region + Year | Europe 2022 ($235,580,072,926) |
| Lowest-revenue Region + Year | North America 2012 ($180,204,716,918) |
| Highest average listed price (Region + Year) | North America 2015 ($77,465.06) |
 
Total revenue here is batch revenue in this dataset. It is not BMW's reported revenue, and it is not comparable to the figures in the Power BI dashboard repo, which uses different aggregations.
 
## Setup
 
1. **Google Sheets:** create a data tab named `Sheet1` with the columns `Model`, `Year`, `Region`, `Price_USD`, `Sales_Volume`, and `Revenue`. Create a second tab named `History`.
2. **Import the workflow:** in n8n, choose **Import from File** and select `workflow/bmw_sales_kpi_report.json`.
3. **Credentials:** connect Google Sheets, OpenAI, and Gmail. Replace the placeholders `YOUR_SHEET_ID` and `you@example.com`.
4. **Test:** run the workflow manually. Check that the email total matches the sum of the KPI table's revenue column.
5. **Schedule:** set the Schedule Trigger interval to the frequency you want.
 
## Known limitations
 
- The data is a static 50,000-row export, not a live feed. Each run uses whatever is in the data tab.
- Average price is a simple average of listed prices, not revenue-weighted.
- The recommended action is generated by the LLM from a validated table. Treat it as a suggestion to investigate, not a verified business decision.
- The dataset appears synthetic, so the insights describe this file, not the real market.
 
## License
 
MIT. See [LICENSE](LICENSE).
 
