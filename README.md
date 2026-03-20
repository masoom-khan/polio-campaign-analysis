# Polio Campaign Data Analysis

Pakistan is one of the last countries in the world with endemic poliovirus transmission. Fixing that depends heavily on getting accurate data from hundreds of immunisation campaigns running simultaneously across the country. During my time as a Data Quality Officer at Micromerger, I spent most of my time on exactly this problem — finding errors in campaign data before they made it into official coverage reports.

---

## What this covers

- Automated data quality checks: impossible values, duplicates, missing tally sheets
- Union Council-level coverage rate analysis across 4 campaign rounds
- Identification of chronic underperformers (3+ rounds below 80% target)
- District-level summary for programme review meetings

## Data

Synthetic dataset modelled on real PEI campaign tally sheet structure (850 Union Councils across 4 rounds). Real government data is restricted — the validation logic here is identical to what I ran in production.

## Tools

Python, Pandas, Matplotlib, SQL (validation queries in `data_validation.sql`)

## How to run

```bash
git clone https://github.com/masoom-khan/polio-campaign-analysis.git
cd polio-campaign-analysis
pip install -r requirements.txt
jupyter notebook polio_analysis.ipynb
```

## Key findings

- ~3% of records had data quality flags requiring investigation
- Average campaign coverage: 87.3% (target is 95%)
- 68 Union Councils showed consistent coverage below 80% across 3+ rounds
- Refusal hotspots concentrated in specific districts

---

**Muhammad Masoom Khan** — Data Analyst | MSF Holland  
[Portfolio](https://masoom-khan.github.io) · [LinkedIn](https://www.linkedin.com/in/muhammadmasoomkhan/)