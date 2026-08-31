# Post-Tax Reality Check

Internal sales tool for the TOP (Taste of Protein) FOCO franchise.

Enter a prospect's annual income and it compares the franchise's **post-tax IRR**
against the same Rs 15,00,000 in an equity mutual fund at a fixed 12%, after LTCG.

It is deliberately not part of the franchisee brochure: it reports the income
bands where the mutual fund is the better investment.

## What it models

- New tax regime, FY 2026-27 slabs, with Section 87A rebate **and surcharge marginal relief**
- Payout per the franchise agreement: Rs 15,000 floor, 8% of sales to Rs 6L plus
  4% of the Rs 6L-8L slice, capped at Rs 50,000/month, first three months nil
  unless sales cross Rs 4L
- Depreciation at 15% written-down value on the Rs 8L of owned kitchen equipment
- Exit at month 60: Rs 2,00,000 buyback floor plus Rs 1,25,000 deposit, both untaxed

## Source

`index.html` is generated from `post-tax-calculator.html` in the private
`top-franchise-brochure` repo by `build_calculator_site.py`. Edit it there, not here.

Illustration only, not tax advice.
