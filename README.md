# Hospital Analytics (MySQL)

Intermediate MySQL analysis of hospital encounters, payer coverage, procedure costs, and 30-day patient readmission behavior.

## Project Objective
To analyze hospital patient records across three core areas:
1. **Encounters Overview:** Annual encounter volume, class distribution (`ambulatory`, `outpatient`, `wellness`, `urgent care`, `emergency`, `inpatient`), and length of stay (over vs. under 24 hours).
2. **Cost & Coverage Insights:** Zero-coverage encounters, top 10 most frequent and highest-cost procedures, and average total claim cost by payer.
3. **Patient Behavior Analysis:** Quarterly unique patient admissions, 30-day readmission counts, and patients with the highest readmission frequency.

## Dataset
The database (`hospital_db`) consists of three primary tables queried in this analysis:
- **`encounters`**: Patient visits, start/stop timestamps, encounter class, total claim cost, payer coverage, and payer ID.
- **`payers`**: Insurance providers and payer identifiers.
- **`procedures`**: Medical procedure codes, descriptions, and base costs.

## SQL Skills Demonstrated
- **Conditional Aggregation & Pivoting:** `SUM(CASE WHEN ... THEN 1 ELSE 0 END)` to calculate percentages by encounter class, duration, and payer coverage in a single query.
- **Window Functions & CTEs:** `WITH cte AS (...)` combined with `LEAD(START) OVER (PARTITION BY PATIENT ORDER BY START)` to detect consecutive encounters per patient.
- **Date & Time Functions:** `YEAR()`, `QUARTER()`, `TIMESTAMPDIFF(HOUR, START, STOP)`, and `DATE_ADD(STOP, INTERVAL 30 DAY)`.
- **Table Joins & Grouping:** `LEFT JOIN`, `COUNT(DISTINCT ...)`, `AVG()`, `ROUND()`, `GROUP BY`, `ORDER BY`, and `LIMIT`.

## Key Findings & Insights
- **30-Day Readmissions:** Using window functions (`LEAD`) and CTEs, encounters occurring within 30 days of a patient's previous discharge were isolated and ranked.
- **Highest Readmission Patients:** Patient `1712d26d-822d-1e3a-2267-0a9dba31d7c8` recorded the highest number of 30-day readmissions (**1,375**), followed by `3de74169-7f67-9304-91d4-757e0f3a14d2` (**871**) and `5e055638-0dad-dfd5-005d-1e74b6fd29ac` (**871**).

## Repository Files
- `hospital_analytics_questions.sql` — Complete SQL script covering all three analytical objectives.
