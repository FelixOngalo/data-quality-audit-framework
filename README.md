# Data Quality Audit Framework in R

## Question
Which automated checks catch which data defects in an orders table, how much do they miss or wrongly flag, and how far do the business KPIs move once flagged rows are quarantined?

## Key findings
*(Fill in from your own run — see `reports/report.qmd`.)*

## What is in it
- Simulated orders, customers and products tables with 12 kinds of KNOWN injected defects, plus an outage and a distribution drift
- A library of 13 row-level checks (duplicates, nulls, referential integrity, date logic, ranges, price and total consistency, formats, labels, naive outlier rule)
- Table-level checks: daily volume and weekly population stability index (drift)
- Precision and recall of every check against the injected truth, and coverage by defect type
- Threshold sweeps for the two price checks (small vs large errors, false alarms)
- Quarantine of flagged rows and comparison of raw, quarantined and true KPIs; a daily data-quality score

## Tools
R, dplyr, tidyr, tibble, Quarto.

## Reproduce
```r
install.packages(c("dplyr", "tidyr", "tibble", "knitr"))
source("R/00_simulate_data.R"); source("R/01_profile.R")
source("R/02_run_checks.R"); source("R/03_thresholds_and_quarantine.R")
# then render reports/report.qmd
```

## Project structure
```
R/            functions and numbered scripts 00-03
data/raw/     orders, customers, products (simulated)
data/clean/   truth and results (.rds)
reports/      report.qmd
```

## Limitations
Simulated defects with known labels; thresholds tuned on the scoring data; reference tables assumed correct.
