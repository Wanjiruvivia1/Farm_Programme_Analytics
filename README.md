# Farm Programme Performance Analytics

SQL (MySQL 8) and Power BI analysis of a **synthetic** smallholder agriculture
programme dataset (not real company data).

## Business question
How effectively is the programme recruiting, training, retaining and supporting
farmers, and what is associated with better participation and performance?

## Workflow
1. `sql/01_create_staging_tables.sql`: staging tables (raw text columns)
2. `sql/02_profiling.sql`: data-quality checks
3. `sql/03_cleaning.sql`: clean tables with documented rules
4. `sql/04_analysis.sql`: KPIs and views
5. `docs/kpi_definitions.md`: how each KPI is defined

## Dashboard
![Programme Overview](images/dashboard_overview.png)
![Data Quality](images/dashboard_data_quality.png)

## Key results
- 250 registered farmers; 90.8% trained at least once
- Overall practice adoption rate 48.0% (highest: crop rotation, 53.3%)
- Total sales KES 2,327,320, reconciled to the raw total less one duplicate

## Data quality findings
- 3 exact duplicate records (farmers, sales, attendance). Left in, the
  duplicate farmer inflated a sales join from 901 to 906 rows.
- Mixed county spellings, non-standard status values, blanks and one
  placeholder date
- 1 sales total that does not match quantity x price (flagged, not changed)
- 1 blank quantity recovered as total / price
- 93 attendance records marked Absent but with a feedback score (flagged)
- Adoption dates stored as DD/MM/YYYY text, converted to dates

## Assumptions
- `Present` treated as `Attended`; `complete` treated as `Paid`
- Late counts as attending; "In progress" is not counted as adopted
- Recorded sales totals are kept; mismatches are flagged, not overwritten
- The Year slicer affects sales visuals only

## Status
Complete: staging, profiling, cleaning, KPI views, and a two-page Power BI
dashboard (Programme Overview, Data Quality). A Farmer Performance page
(cohorts and retention) is planned.
