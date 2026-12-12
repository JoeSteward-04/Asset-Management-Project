# Factor notes: quality and value

Scores are percentile ranks (0 to 1) within a scoring group, averaged across components. Data: Yahoo Finance, pulled 28 November 2026.

## Quality
**Idea:** companies that earn high returns on capital, keep margins steady and carry little debt are more likely to compound and to survive downturns.

**Components:** ROIC, standard deviation of operating margin over up to four years, and debt to equity (financials use ROE, ROE stability and ROA instead).

**Where it breaks down:**
- Four years is a short window. For carmakers it runs from a peak to a trough, and for energy companies it includes the 2022 price spike, so "stable" partly reflects those years.
- ROIC for REITs includes property revaluation gains and isn't comparable with other sectors.
- Negative equity (McDonald's, InterContinental Hotels) makes debt to equity meaningless. These companies are ranked last on leverage, which is a crude fix.
- Financials mix very different business models (banks, insurers, exchanges, payment networks, asset managers) in one group of 22.
- Equal weights across components are a choice, not a finding.

## Value
**Idea:** a company that is cheap relative to its cash flow and earnings may offer a higher return if the market is too pessimistic.

**Components:** free cash flow yield, EV/EBITDA and P/E (financials use P/E and P/B).

**Where it breaks down:**
- Cheap often means the market expects profits to fall (value trap). BMW is an example: a P/E of about 5 reflects weak 2026 trading.
- Under IFRS, lease repayments sit outside operating cash flow, so free cash flow yield flatters lease-heavy companies (retailers, airlines, telecoms) relative to US companies.
- Group free cash flow is distorted for companies with finance arms (BMW, Toyota, GM). BMW's group yield is about −8% against about +9% for its Automotive segment.
- Net debt and EBITDA are estimated for 12 companies, and retailers' include leases.
- Multiples for cyclical companies look cheapest at the top of the cycle.

## Scoring groups
Small sectors were merged: Technology with Communication Services, Energy with Basic Materials, and Utilities with Real Estate. My own 11 car-related companies make up nearly half of the 25-company Consumer Cyclical group, so that group is not a neutral benchmark.

## Open questions
- Whether to exclude 3i (an investment company whose earnings reflect changes in the value of its holdings).
- Whether to score real estate on a separate recipe.
- Whether to measure leverage with net debt to EBITDA instead of debt to equity.
**Found in the sanity check (Week 6):**
- Three of the top 10 were artefacts: 3i (an investment company) and two property companies (British Land, LondonMetric), whose profits include revaluation gains.
- Companies with captive finance arms (Deere, and probably GM, Toyota, Caterpillar and BMW) look low quality because group debt is high.
- The screen has no growth factor, so high-quality expensive growers (Eli Lilly, Coca-Cola) rank low.
- Quadrant counts are roughly equal by construction, because scores are percentiles within groups.
- Estimated inputs (Kia, Balfour Beatty) need checking before any of these names is taken seriously.
