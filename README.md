# UK Financial Credit-Analyst Dashboard (Power BI)

An interactive Power BI dashboard summarising the same UK financial datasets
analysed in Projects 1–3, presented as the kind of multi-page view a credit
analyst or portfolio manager would actually use. Two pages: listed-supermarket
sector profitability and UK SME portfolio risk segmentation by sector risk band.

This is the fourth portfolio project in a series demonstrating the full junior
analyst stack — Python for analysis (Projects 1 and 2), SQL for structured
querying (Project 3), and Power BI for visual reporting (this project).
## Dashboard Preview

### Supermarket Sector page
![Supermarket Sector dashboard](dashboard_supermarket_page.png)

### SME Portfolio page
![SME Portfolio dashboard](dashboard_sme_page.png)
## Key Findings

- **Supermarket Sector page — margin and scale tell different stories.**
  Marks & Spencer leads on operating margin (~5%) despite being the smallest
  by revenue. Tesco's margin is mid-range (~3.7%) on the largest revenue base.
  Sainsbury's bottom on margin (~2.8%). The revenue trend line chart shows all
  three companies grew across FY2022–2025, with Tesco maintaining the largest
  absolute revenue throughout. **Lender takeaway:** M&S is a higher-margin but
  smaller business; Tesco is thinner-margin but vastly larger. Different risk
  profiles call for different credit products and pricing.

- **SME Portfolio page — adverse-selection pattern visible at a glance.**
  The Medium-High risk band has the largest revenue exposure (~£45K in the
  panel) but the lowest operating margin (~4.5%). Conversely, the Low band has
  the smallest exposure (~£17K) but the highest margin (~17%). **This is the
  textbook adverse-selection problem in lending:** the band where the most
  money has been lent is the band least able to service it from operating
  profit. A real risk officer seeing this would convene a portfolio review.

- **Risk-band classification predicts profitability.** Operating margin declines
  monotonically from Low (17%) to Medium (9.5%) to High (7.7%), with Medium-High
  at 4.5% — the latter dragged down by sector composition (Retail and Wholesale
  have structurally thin margins). The sector-to-risk-band mapping used here,
  applied as a DAX calculated column, validates the same finding from the SQL
  Project 3 analysis.

## Method

- **Source data:** Same CSV files used across Projects 1–3 — `uk_supermarkets.csv`
  (12 rows, FY2022–FY2025 for Tesco / Sainsbury's / M&S) and `uk_smes.csv` (20
  fictional UK SMEs)
- **Tool:** Power BI Desktop, with calculations written in DAX
- **DAX measures:**
  - `Operating Margin %` — `DIVIDE(SUM(operating_profit_m), SUM(revenue_m)) * 100`
  - `SME Operating Margin %` — `DIVIDE(SUM(operating_profit), SUM(revenue)) * 100`
- **DAX calculated column:**
  - `Risk Band` — `SWITCH` statement on sector, mapping each of 9 sectors to one
    of four risk tiers (Low / Medium / Medium-High / High), reproducing the
    sectors lookup table from the SQL project
- **Charts:** Clustered column charts and a multi-series line chart, all built
  with Power BI's native visuals
- **Structure:** Two-page dashboard — Supermarket Sector and SME Portfolio —
  using Power BI's page tabs for analytical separation

## Files

- `finance_dashboard.pbix` — the Power BI Desktop source file (open in Power BI
  Desktop to inspect or edit)
- `finance_dashboard.pdf` — exported PDF for viewing without Power BI installed
- `uk_supermarkets.csv` — source data for the supermarket page
- `uk_smes.csv` — source data for the SME page

## How to Open

Either:
- **PDF view:** Open `finance_dashboard.pdf` in any PDF viewer (free, no install)
- **Interactive view:** Install Power BI Desktop (free from Microsoft Store),
  open `finance_dashboard.pbix`, and explore the dashboard with hover tooltips,
  click filtering and page navigation

## Limitations

- This is a portfolio dashboard, not a production deployment. A production
  version would connect to a live data warehouse rather than static CSVs and
  would be published to Power BI Service for organisation-wide sharing rather
  than distributed as a `.pbix` file.
- The sector-to-risk-band mapping is intentionally simplified for portfolio
  purposes. A production version would use a sector risk model calibrated
  against historical default data — typically maintained by a credit-risk team
  rather than hard-coded in DAX.
- The dashboard has two pages; a real credit dashboard would have many more
  (portfolio concentration, vintage analysis, exposure by region, time-series
  default rates, etc.).
- No row-level security or user filtering implemented — a production
  dashboard would have these for different user roles (analyst vs portfolio
  manager vs auditor).

## Roadmap

- **v2 (planned):** Add a third page covering portfolio concentration by sector
  with a treemap visual, plus a "what-if" scenario slicer letting users flex
  thresholds for the Risk Band assignment interactively.
- **v3 (planned):** Connect the dashboard to a SQLite or PostgreSQL database
  rather than CSVs, so the data refreshes automatically when the underlying
  data changes.

## Related Projects

- [UK Supermarket Financial Analysis](https://github.com/prajwal-shet-fpa-ai/uk-supermarket-analysis) — pandas analysis of the same supermarket data (Project 1)
- [UK SME Credit-Readiness Analysis](https://github.com/prajwal-shet-fpa-ai/uk-sme-credit-readiness) — pandas-based two-layer credit-scoring model (Project 2)
- [UK Financial Portfolio Analytics in SQL](https://github.com/prajwal-shet-fpa-ai/uk-financial-portfolio-analytics-sql) — SQL queries answering credit-analyst questions over the same data (Project 3)
