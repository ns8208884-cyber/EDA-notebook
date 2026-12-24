# Assignment 2 – Explore Churn Drivers

## 1. Objective
Explore the supplied fictional customer dataset and compare churn rates by tenure and support tickets.

## 2. Input files
- `practice-data.csv` – supplied practice dataset.
- `data-dictionary.csv` – field meanings and units.
- `validation-template.csv` – required validation test cases.

## 3. Dataset overview
- Total records: 160
- Columns: 6
- Missing values: 0
- Exact duplicate rows: 0
- Distinct customer IDs: 8
- Churned records: 32
- Non-churned records: 128
- Overall record-level churn rate: 20.0%

The `churn` field is treated as the outcome: 1 = churn and 0 = not churn. Other columns are used for descriptive comparisons.

## 4. Churn by tenure
Tenure is grouped into 1–12, 13–24, 25–36, 37–48, and 49–60 months.
- Highest observed band: 1–12 months, 34.3% (n=35).
- Lowest observed band: 25–36 months, 11.1% (n=27).
- The 1–12 month group has a churn rate of 34.3% (n=35).

See `churn_by_tenure.csv` and `plots/churn_by_tenure.png`.

## 5. Churn by support tickets
Ticket counts are grouped into 0–2, 3–4, 5–6, and 7+.
- The highest observed ticket band is 5–6 tickets, 28.6% (n=35).
- The 5–6 ticket group has a churn rate of 28.6% (n=35).

See `churn_by_support_tickets.csv` and `plots/churn_by_support_tickets.png`.

## 6. Additional observation
The contract-level summary is provided in `churn_by_contract.csv` as supplementary EDA. It is not a replacement for the required tenure and support-ticket comparisons.

## 7. Validation evidence
The three supplied template cases (T01, T02, T03) are completed in `validation_evidence.csv`. T02 and T03 use clearly labelled synthetic test fixtures only. They are not inserted into the original practice dataset.

## 8. Original-to-output workflow
1. Read the three supplied CSV files.
2. Inspect dataset shape, columns, data types, missing values, duplicate rows, value ranges, and category counts.
3. Treat churn as a binary outcome (0/1).
4. Create tenure and support-ticket groups.
5. Calculate record counts, churned counts, and churn percentages for each group.
6. Create bar charts and distribution histograms.
7. Validate normal, missing-value, and constraint-violation cases.
8. Save grouped CSV outputs, charts, notebook, and documentation.

## 9. Assumptions and limitations
- The data is a fictional practice case, not a real client engagement.
- Churn value 1 means churn; 0 means not churn.
- Tenure and ticket bands are analysis choices for readable comparisons.
- There are 8 distinct customer IDs across 160 records. IDs repeat, but there is no event date or row-level event key. Therefore, it is not possible to determine whether repeated IDs represent repeated observations over time or another data structure.
- The reported percentages are record-level descriptive rates. They must not be interpreted as independent-customer churn probabilities.
- The dataset is small; band sizes vary and estimates may be unstable.
- Associations do not establish causation. More support tickets may be associated with churn, but this analysis cannot prove tickets cause churn.
- No temporal analysis or predictive model is included because the task asks for exploratory comparisons and no time field is supplied.

## 10. Setup and reproduction
Install the dependencies:
```bash
pip install -r requirements.txt
```
Open `eda_churn_drivers.ipynb` in Jupyter Notebook/JupyterLab. Keep the three CSV input files in the same folder and run all cells from top to bottom.

## 11. Deliverables
- EDA notebook: `eda_churn_drivers.ipynb`
- Plots: `plots/`
- Grouped churn summaries: three CSV files
- Validation: `validation_evidence.csv`
- Documentation: `README.md` and `report.md`
- Reproduction dependencies: `requirements.txt`
