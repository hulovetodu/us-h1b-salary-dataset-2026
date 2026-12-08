# U.S. H-1B Employer & Occupation Salary Dataset (FY2026 / BLS 2025)

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Live Explorer](https://img.shields.io/badge/Live_Explorer-salarydata.info-2563eb.svg)](https://salarydata.info/h1b-report)

Clean, analysis-ready CSV datasets combining official **U.S. Department of Labor (DOL) H-1B LCA disclosures (FY2026)**, **Bureau of Labor Statistics (BLS) OEWS national occupation wages (May 2025)**, and **Bureau of Economic Analysis (BEA) Regional Price Parities (2024)**.

Curated and maintained by **[SalaryData.info](https://salarydata.info)** — an independent, paywall-free U.S. salary reference with interactive employer lookups, state cost-of-living adjustments, and **76 free downloadable PDF salary reports**.

- **Interactive H-1B Report:** [https://salarydata.info/h1b-report](https://salarydata.info/h1b-report)
- **Search All 447 H-1B Employers:** [https://salarydata.info/companies](https://salarydata.info/companies)
- **Free Occupation Salary Reports (PDF):** [https://salarydata.info/reports](https://salarydata.info/reports)
- **Full Data Methodology:** [https://salarydata.info/methodology](https://salarydata.info/methodology)

---

## Dataset Files

| File | Rows | Description | Official Source |
|---|---:|---|---|
| [`data/h1b_employers_fy2026.csv`](data/h1b_employers_fy2026.csv) | 447 | Consolidated parent-company H-1B filing volume, median base wage, role count, and top filing state | DOL OFLC LCA (FY2026) |
| [`data/h1b_employer_roles_fy2026.csv`](data/h1b_employer_roles_fy2026.csv) | 3,511 | Employer × SOC occupation salary breakdown (filings and median certified base wage per role) | DOL OFLC LCA (FY2026) |
| [`data/h1b_wage_levels_by_state_fy2026.csv`](data/h1b_wage_levels_by_state_fy2026.csv) | 1,192 | Prevailing Wage Levels I–IV (entry → expert seniority) by occupation and U.S. state | DOL OFLC LCA (FY2026) |
| [`data/us_occupation_salaries_bls_2025.csv`](data/us_occupation_salaries_bls_2025.csv) | 199 | Official U.S. national median, mean, P10–P90 wage percentiles, and employment across 199 occupations | BLS OEWS (May 2025) |
| [`data/state_cost_of_living_bea_rpp_2024.csv`](data/state_cost_of_living_bea_rpp_2024.csv) | 51 | State-level cost-of-living index (`US average = 100`) for real purchasing-power adjustment | BEA RPP (2024) |

---

## Key Findings (FY2026 H-1B LCA Disclosures)

Across **447 consolidated employers** representing **106,922+ certified H-1B LCA filings**:

### Top 10 H-1B Sponsors by Certified Filing Volume

| Rank | Employer | Certified Filings | Median Base Wage | Roles Tracked | Top State |
|---:|---|---:|---:|---:|---|
| 1 | [Amazon](https://salarydata.info/companies/amazon) | 7,841 | $153,600 | 60 | Washington |
| 2 | [Ernst & Young](https://salarydata.info/companies/ernst-young) | 4,197 | $151,743 | 27 | Texas |
| 3 | [Apple](https://salarydata.info/companies/apple) | 3,987 | $171,600 | 59 | California |
| 4 | [Cognizant](https://salarydata.info/companies/cognizant) | 3,465 | $113,797 | 24 | Texas |
| 5 | [Google](https://salarydata.info/companies/google) | 3,048 | $194,000 | 46 | California |
| 6 | [Microsoft](https://salarydata.info/companies/microsoft) | 2,914 | $180,710 | 33 | Washington |
| 7 | [Meta](https://salarydata.info/companies/meta) | 2,629 | $214,032 | 51 | California |
| 8 | [Infosys](https://salarydata.info/companies/infosys) | 2,546 | $92,581 | 20 | Texas |
| 9 | [Deloitte](https://salarydata.info/companies/deloitte) | 2,403 | $144,680 | 23 | Texas |
| 10 | [JPMorgan Chase](https://salarydata.info/companies/jpmorgan-chase) | 1,837 | $160,000 | 35 | New York |

### Top 10 Highest-Paying H-1B Employers (200+ Certified Filings)

| Rank | Employer | Median Base Wage | Certified Filings | Roles Tracked | Top State |
|---:|---|---:|---:|---:|---|
| 1 | [Meta](https://salarydata.info/companies/meta) | $214,032 | 2,629 | 51 | California |
| 2 | [TikTok](https://salarydata.info/companies/tiktok) | $210,000 | 378 | 35 | California |
| 3 | [Salesforce](https://salarydata.info/companies/salesforce) | $201,047 | 906 | 27 | California |
| 4 | [Uber](https://salarydata.info/companies/uber) | $199,800 | 356 | 23 | California |
| 5 | [TT Commerce & Global Services](https://salarydata.info/companies/tt-commerce-global-services) | $195,686 | 905 | 47 | California |
| 6 | [Google](https://salarydata.info/companies/google) | $194,000 | 3,048 | 46 | California |
| 7 | [eBay](https://salarydata.info/companies/ebay) | $193,190 | 496 | 26 | California |
| 8 | [McKinsey & Company](https://salarydata.info/companies/mckinsey-united-states) | $192,000 | 303 | 14 | New York |
| 9 | [Boston Consulting Group](https://salarydata.info/companies/boston-consulting-group) | $190,000 | 213 | 11 | New York |
| 10 | [NVIDIA](https://salarydata.info/companies/nvidia) | $188,293 | 1,265 | 32 | California |

> Explore interactive breakdowns by role and state at **[salarydata.info/h1b-report](https://salarydata.info/h1b-report)** and **[salarydata.info/companies](https://salarydata.info/companies)**.

---

## Quick Start (Python / pandas)

```python
import pandas as pd

employers = pd.read_csv("data/h1b_employers_fy2026.csv")
roles = pd.read_csv("data/h1b_employer_roles_fy2026.csv")
bls = pd.read_csv("data/us_occupation_salaries_bls_2025.csv")
rpp = pd.read_csv("data/state_cost_of_living_bea_rpp_2024.csv")

# Highest-paying employers with at least 200 certified H-1B filings
print(
    employers[employers["certified_lca_filings"] >= 200]
    .sort_values("median_base_wage_usd", ascending=False)
    .head(10)[["company_name", "median_base_wage_usd", "certified_lca_filings"]]
)

# Software Developer (SOC 15-1252) pay across top H-1B employers
swe = roles[roles["soc_code"] == "15-1252"].sort_values("certified_lca_filings", ascending=False)
print(swe.head(10)[["company_name", "median_base_wage_usd", "certified_lca_filings"]])
```

---

## Data Dictionary

### `h1b_employers_fy2026.csv`
- `company_name`: Canonical employer display name (legal entity variants consolidated, e.g. Amazon.com Services LLC + AWS → Amazon)
- `company_slug`: URL slug on SalaryData.info
- `fiscal_year`: DOL fiscal year (2026)
- `certified_lca_filings`: Count of certified H-1B Labor Condition Applications
- `median_base_wage_usd`: Annualized median certified base wage in USD (excludes equity/RSUs and bonuses)
- `top_state_abbr` / `top_state_name`: State with the highest filing volume for this employer
- `distinct_soc_roles`: Count of distinct SOC occupation codes sponsored
- `salarydata_url`: Direct link to the employer's interactive role breakdown page

### `h1b_wage_levels_by_state_fy2026.csv`
- `pw_wage_level`: DOL Prevailing Wage Level — `I` (Entry), `II` (Qualified), `III` (Experienced), `IV` (Fully Competent / Senior)

### `state_cost_of_living_bea_rpp_2024.csv`
- `rpp_all_items`: Regional Price Parity index where `100.0` = U.S. national average. Real purchasing power formula: `real_salary = nominal_salary * (100 / rpp_all_items)`.

---

## Methodology & Important Limitations

1. **Certified LCAs ≠ Approved Visas or Hires:** An LCA is a mandatory prerequisite before filing an H-1B petition; counts include renewals/amendments and overstate net new hires.
2. **Base Salary Only:** DOL LCA disclosures report offered base wage (annualized from hourly/monthly where applicable) and exclude stock grants (RSUs), sign-on bonuses, and performance bonuses — total compensation at large tech firms is typically higher.
3. **True BLS National Estimates:** Figures in `us_occupation_salaries_bls_2025.csv` are direct BLS OEWS national estimates (`O_GROUP='detailed'`), **not** averages of state medians.
4. **Employer Name Normalization:** Raw DOL filings split a single company across dozens of LLC/Inc subsidiaries and spelling variations; our pipeline consolidates known subsidiaries under canonical parent employers.

For full documentation of SOC mappings and edge cases, see **[salarydata.info/methodology](https://salarydata.info/methodology)**.

---

## License & Citation

This curated dataset is released under **[CC BY 4.0](LICENSE)** (Creative Commons Attribution 4.0 International). Underlying raw disclosures are U.S. federal public-domain data (DOL OFLC, BLS OEWS, BEA).

You are free to share, analyze, visualize, and publish using this dataset — please credit **SalaryData.info** with a link:

**APA**
> SalaryData. (2026). *U.S. H-1B Employer & Occupation Salary Dataset (FY2026 / BLS 2025)*. Retrieved 2026-12-07, from https://salarydata.info/h1b-report

**BibTeX**
```bibtex
@dataset{salarydata_h1b_2026,
  author       = {SalaryData},
  title        = {U.S. H-1B Employer and Occupation Salary Dataset (FY2026 / BLS 2025)},
  year         = {2026},
  publisher    = {SalaryData.info},
  url          = {https://salarydata.info/h1b-report}
}
```
