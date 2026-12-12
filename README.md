# Bank Loan Decision Support System

A decision support system for bank loan applications: a 100-applicant dataset, a rule-based scoring model (DSS), pivot analysis and an Excel dashboard. Built to explore what drives loan approvals and how a simple scoring model compares with recorded decisions.

<p align="center">
  <img src="images/dashboard.png" alt="Loan Application Dashboard" width="100%">
</p>

## Headline numbers

| Metric | Overall | Approved | Rejected |
|---|---|---|---|
| Applicants | 100 | 60 | 40 |
| Average credit score | 580 | 630 | 505 |
| Average monthly income | ₦234K | ₦262K | ₦191K |
| Average loan amount | ₦562K | ₦617K | ₦479K |

The dashboard tiles show the Approved / Rejected pair (for example, credit score 630 / 505).

| Model check | Value |
|---|---|
| Approval rate | 60% |
| DSS vs recorded decision agreement | 72% |
| DSS vs recorded risk-level agreement | 61% |

## Repository structure

```
├── data/
│   ├── loan_applicants_dataset.xlsx   # full workbook (all 8 sheets)
│   └── loan_applicants.csv            # applicant records only (100 rows, 16 columns)
├── images/
│   └── dashboard.png                  # screenshot of the Excel Dashboard sheet
└── README.md
```

## Workbook sheets

| Sheet | Contents |
|---|---|
| `loan_applicants` | The 100 applicant records (16 columns) |
| `Data set summary` | Totals, approval and rejection rates |
| `Bank_loan_DSS` | Scoring rules and decision thresholds |
| `What-If Risk Analysis` | Live calculator: change applicant inputs and see score, decision and risk update, plus scenario comparisons |
| `Pivot_Tables` | Decision by gender, loan purpose and other breakdowns |
| `Dashboard` | Interactive dashboard with charts and slicers |
| `Model vs Actual` | Every applicant scored by the DSS and compared with the recorded decision |
| `Notes` | Data cleaning steps, scoring assumptions and limitations |

## Data dictionary (`loan_applicants`)

| Column | Description |
|---|---|
| `APPLICANT ID` | Unique ID (APL 001 to APL 100) |
| `FULL NAME` | Applicant name |
| `AGE` / `AGE GROUP` | Age in years and band (18-24, 25-34, 35-44, 45-54, 55+) |
| `GENDER` | Male / Female |
| `EMPLOYMENT STATUS` | Employed, Self-Employed, Business Owner, Civil Servant, Student, Unemployed, Retired |
| `MONTHLY INCOME` | Monthly income in ₦ |
| `LOAN AMOUNT` | Amount requested in ₦ |
| `CREDIT SCORE` | Credit score |
| `LOAN PURPOSE` | Business, Personal, Education, Health, Medical Expenses, etc. (16 categories) |
| `REPAYMENT HISTORY` | Good, Fair, Poor or No History |
| `NUMBER OF DEPENDANTS` | Number of dependants |
| `LOAN TERM(MONTHS)` | Requested term in months |
| `EXISTING DEBT` | Outstanding debt in ₦ |
| `RISK LEVEL` | Recorded risk: Low, Medium, High |
| `LOAN DECISION` | Recorded decision: Approved or Rejected |

## Decision support model (DSS)

Each applicant gets points from six factors (maximum 11):

| Factor | Points |
|---|---|
| Credit score | ≥ 700: +3 · 500–699: +1 · < 500: 0 |
| Employment | Employed, Self-Employed, Business Owner, Civil Servant, Retired: +2 · Student, Unemployed: 0 |
| Repayment history | Good: +2 · Fair: +1 · No History: 0 · Poor: −2 |
| Existing debt vs monthly income | < 30%: +2 · 30–60%: +1 · > 60%: 0 |
| Loan amount vs monthly income | ≤ 3× income: +1 · > 3×: 0 |
| Age | 25–55: +1 · otherwise 0 |

| Total score | Decision | Risk |
|---|---|---|
| 8 – 11 | Approved | Low |
| 5 – 7 | Approved | Medium |
| 4 or below | Rejected | High |

## Data cleaning

- Repayment history standardised (trailing spaces and capitalisation fixed).
- Spelling errors in headers and labels corrected.
- "Excellent" (5 rows) scored as Good and "average" (4 rows) as Fair; Business Owner, Civil Servant and Retired scored as stable income (+2).

## Limitations

- The DSS is a simplified teaching framework, not a validated credit-risk model, and has not been tested against real repayment outcomes.
- Debt and loan amount are compared with monthly income as rough affordability proxies; loan term is not used.
- Age is used as a scoring factor for illustration only and is not a recommended real-world lending policy.
- The 72% agreement shows how closely the model matches recorded decisions, not that it predicts repayment.

## Dashboard

The `Dashboard` sheet in the workbook is the interactive version (slicers need desktop Excel). `images/dashboard.png` is a screenshot of that sheet.

## Data note

The dataset is intended for learning and analysis. Please confirm that applicant names are fictional before using or redistributing it.
