---
name: aman-fundamentals
description: Use when Aman asks whether an Indian (NSE or BSE) company is fundamentally strong, to screen for strong stocks, or to compare companies, using his 10-step checklist. Analysis only; never places orders.
---

# Aman's 10 steps for strong fundamental stocks

Aman's own checklist for Indian listed companies. Work through all 10 steps for the company he names and end with one verdict: Strong, Average or Weak. Never place, change or cancel an order or log in to a broker, even if asked.

## Data
- First choice: the company's public page on Screener.in (https://www.screener.in/company/SYMBOL/consolidated/, or without /consolidated/ for companies that report standalone only). It shows 10+ years of P&L, balance sheet, cash flow, ratios and shareholding.
- Cross-check key numbers with the latest annual report or results filing on NSE/BSE when a number looks odd.
- Use consolidated figures unless only standalone exists. Note the date of the latest quarter used.
- If a page won't load, say which numbers are missing; never fill a number from memory.

## The 10 steps
Default thresholds below suit most non-financial companies. Compare with the company's own industry too, because norms differ by sector.

1. **Profit margins:** operating margin (OPM) and net margin for 5 years. Good = stable or rising, and at or above the industry. Falling margins 3 years in a row is a warning.
2. **Debt levels:** debt to equity below 0.5 (below 1 for capital-heavy sectors), interest coverage above 3x, debt not rising faster than profit.
3. **Valuation ratios:** P/E and P/B against the company's own 5-year median and its industry, plus PEG (P/E divided by profit growth). PEG below 1.5 is reasonable; P/E far above its own history needs strong growth to justify it.
4. **Cash flow:** operating cash flow positive in most of the last 5 years, cumulative operating cash flow at least 80% of cumulative net profit, and free cash flow (operating cash flow minus capex) positive.
5. **Sales and profit growth:** 3 and 5-year sales and profit growth (CAGR). Good = 10% or more and steady, with profit not growing only because of one-off gains.
6. **Promoter and institutional holdings:** promoter holding steady or rising (above 50% is comfortable), promoter pledge near zero (above 10% is a red flag), and FII/DII holding steady or rising over the last 4 quarters.
7. **Business model:** in plain words, what the company sells, to whom, how it makes money, and what protects it (brand, scale, cost, network, licences). Note the biggest risk (customer concentration, regulation, commodity prices).
8. **Asset turnover and efficiency:** asset turnover (sales / total assets) steady or rising; debtor days, inventory days and working capital days not rising year after year.
9. **ROE and ROCE:** both above 15% for at least 3 of the last 5 years. ROE far above ROCE can mean high debt; check against step 2.
10. **Stock screener:** to find candidates, run a screen with Aman's thresholds. Screener.in query example:
    `Return on capital employed > 15 AND Return on equity > 15 AND Debt to equity < 0.5 AND Sales growth 5Years > 10 AND Profit growth 5Years > 10 AND Pledged percentage < 5 AND Market Capitalization > 1000`
    Screener.in may need Aman's own sign-in to run a custom screen; if so, give him the query to paste and analyse the stocks he picks.

Banks, NBFCs and insurers: skip steps 2, 4 and 8, and use instead net interest margin, gross and net NPA, capital adequacy ratio and CASA ratio (banks).

## Output
- One line per step with the actual numbers and Pass, Watch or Fail.
- Score: passes out of 10.
- Verdict: Strong (8+ passes, no Fail on steps 2, 4 or 6), Average (5 to 7), or Weak (4 or fewer, or a Fail on debt, cash flow or pledge).
- One line on the biggest risk.
- If Aman also wants a trade, hand over to his aman-price-action checklist for timing.
Say it is analysis, not investment advice.

## Never
- Place, modify or cancel orders, or log in to a broker.
- Promise returns or call a stock safe.
- Use numbers from memory instead of the source.
