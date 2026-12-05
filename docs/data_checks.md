# Data checks against annual reports

Spot-check of Yahoo Finance figures (as pulled on 28 November 2026) against each company's own results. Revenue and operating margin are compared in the company's reporting currency, in billions. Gap is Yahoo minus report.

| Company | Year | Item | Yahoo | Annual report | Gap | Match? | Notes |
|---|---|---|---|---|---|---|---|
| Michelin | 2025 | Revenue (€bn) | 25.99 | 25.992 | 0.00 | Yes | |
| Michelin | 2025 | Operating margin (%) | 10.1 | 9.1 | +1.0 | No | Reported operating income is 9.1% of sales and segment operating income is 10.5%. Yahoo matches neither. Cause not identified. |
| Michelin | 2025 | ROE (%) | 9.2 | 9.2 | 0.0 | Yes | Report equity is implied by 13.0% gearing and net debt of €2,345m, about €18.0bn. |
| AstraZeneca | 2025 | Revenue ($bn) | 58.74 | 58.739 | 0.00 | Yes | |
| AstraZeneca | 2025 | Operating margin (%) | 22.69 | 23.40 | -0.71 | No | Yahoo implies operating income of about $13.3bn against $13.7bn reported. Definition difference suspected, not verified. |
| Sainsbury's | FY to Feb 2026 | Revenue (£bn) | 33.65 | 33.647 | 0.00 | Yes | |
| Sainsbury's | FY to Feb 2026 | Operating margin (%) | 2.83 | 3.05 | -0.22 | No | Report figure is underlying operating profit (excludes one-off items). Yahoo's is probably statutory. Not verified. |
| Sainsbury's | FY to Feb 2026 | Net debt incl. leases (£bn) | 5.53 | 5.743 | -0.21 | Roughly | Yahoo's Net Debt row is empty, so this is Yahoo total debt (6.60) minus cash (1.07). Yahoo's debt includes lease liabilities. Debt excluding leases was £0.203bn in the report. About 3.7% below the reported figure, cause not identified. |
| Lloyds | 2025 | Revenue (£bn) | 20.03 | 19.422 | +0.61 | No | Report figure is statutory total income. Definition of a bank's revenue differs between sources. Operating margin not compared for banks. |
| Costco | FY2026 | Revenue ($bn) | 303.15 | 303.154 | 0.00 | Yes | Total revenue including membership fees. Net sales were $297.2bn. |
| Costco | FY2026 | Operating margin (%) | 3.85 | 3.85 | 0.00 | Yes | |
| Costco | FY2026 | ROE (%) | 25.77 | 25.77 | 0.00 | Yes | |
| Costco | FY2025 | Revenue ($bn) | 275.24 | 275.235 | 0.00 | Yes | |
| Costco | FY2025 | Operating margin (%) | 3.77 | 3.77 | 0.00 | Yes | |
| Costco | FY2025 | ROE (%) | 27.77 | 27.77 | 0.00 | Yes | |

## Conclusions

- Revenue matched the report within 0.1% for every non-financial company checked.
- ROE matched for both companies where it was checked.
- Operating margin differed from reported figures by 0.2 to 1.0 percentage points for three of four non-financial companies. Treat it as approximate, and rely on how it changes over time within a company rather than on its exact level.
- Bank revenue and operating margin are not comparable across sources. Use P/B and ROE for financials.
- Yahoo's own valuation fields are unreliable for some companies (Michelin's P/E was 3.0 against about 13 from the company's own earnings), so valuation is calculated from the financial statements.

## Not yet checked

- AstraZeneca's market value after converting from pounds to dollars.

## Estimated inputs

Where Yahoo has no net debt, the screener estimates it as total debt minus cash. For Sainsbury's this came within about 4% of the reported lease-inclusive net debt, so the estimate is reasonable, but it includes lease liabilities. Retail multiples should only be compared with other retailers calculated the same way.
