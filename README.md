# PerfectPetClub churn analysis
## Group Members
- ** Prakash Kumar ** (Student ID: 25103990) — [@prakashkumar1999](https://github.com/prakashkumar1999)
- ** vinay singh Doddapaneni ** (Student ID: 25116447) — [@vd26aao](https://github.com/vd26aao)
- ** Narendhar Reddy Chilumula ** (Student ID: 25115770) — [@Narendharreddy529](https://github.com/Narendharreddy529)
- ** Uday Sriram Kumar Kunta ** (Student ID: 25110095) — [@RAM24072003](https://github.com/RAM24072003)



## Project files
- `ETL.ipynb`: extracts the supplied SQLite/CSV sources, validates keys and score ranges, aggregates customer-level features, and writes `data/processed/customer_churn_features.parquet`.
- `Dashboard.ipynb`: reads the Parquet output and creates a Matplotlib churn dashboard.
- `data/raw/`: the five provided assignment files.

## Run order
1. Open this directory in JupyterLab.
2. Run every cell in `ETL.ipynb`.
3. Run every cell in `Dashboard.ipynb`.
4. Export each executed notebook to HTML with outputs visible. The team leader submits the two HTML files as required by the brief.

## Python packages
Use an environment with Python 3, pandas, numpy, matplotlib, pyarrow, and JupyterLab.

## Outcome and privacy notes
The target is a non-renewal proxy: `churned = 1` when the source `auto_renew` field is 0. It is not a verified cancellation event. Output features are descriptive aggregates; no prediction or causal claim is made. Direct identifiers, password hashes, IPs, raw session IDs and user-agent values are excluded. The survey income field is not used. The supplied data is synthetic and must stay within this assignment context.

## Reproducibility check

Verified on 15 November 2026 using Python 3.13.5, with the five supplied files in `data/raw/` and dependencies installed from `requirements.txt`.

Running `ETL.ipynb` completed successfully and created `data/processed/customer_churn_features.parquet` with 221 rows and 30 columns. The four validation checks passed; unmatched login, survey, and CRM records were all 0. Running `Dashboard.ipynb` rendered all six charts.

The outcome is a non-renewal proxy based on the current `auto_renew` flag, not a confirmed cancellation or a prediction of future churn.
