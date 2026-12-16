# Credit Health Analyzer

Enter a company's financials and get leverage and coverage
ratios, Altman Z-score, debt capacity, covenant-style headroom,
and stress tests. Built to show how a credit analyst looks at a
borrower: what breaks first, and how much room is left before
it does.

Live demo: https://dylanquick.github.io/credit-health-analyzer/

## What it does

- Ratio dashboard: total and net leverage, EBITDA and EBIT
  interest coverage, current ratio, debt to capital, EBITDA
  margin, and a free cash flow proxy. Each ratio carries a
  plain-language read and a healthy, watch, or stressed band,
  labeled as rules of thumb, not rating agency criteria.
- Altman Z-score with the formula shown, component breakdown,
  and safe, grey, and distress zones.
- Debt capacity at 2x to 5x EBITDA leverage, plus the EBITDA
  decline the company can absorb before reaching each level.
- Covenant-style headroom to 4x leverage and 2x coverage, in
  dollars and percent decline.
- Stress tests: EBITDA down 20 and 40 percent, rates up 200bp
  on floating-rate debt, and a combined case, with charts.
- Three sample borrowers: healthy industrial, leveraged
  retailer, distressed manufacturer.

## How it works

Plain HTML, CSS, and vanilla JavaScript in one file. No build
step, no dependencies, no tracking. Results update live as
inputs change.

## Honest limits

Ratios are a snapshot, not a credit rating. The Z-score was
built for public manufacturers and reads poorly for some
sectors. Cash flow detail beyond the proxy inputs is not
modeled. Educational only, not credit advice.
