# Multiverse Credit Desk

A public credit monitor for 24 companies and lenders in India, Australia, Singapore and Indonesia.

Live site: https://multiversecreditdesk.netlify.app

## What it shows

- Published ratings from Indian agencies and from S&P, Moody's and Fitch
- Company-reported leverage next to the agency's stated downgrade trigger
- Bad-loan ratio, capital adequacy and return on assets for lenders
- Three-year financials, ownership, and cash and debt notes where published
- A dated log of rating actions
- The period and a source link for each figure

## What it leaves out

Forecasts, internal credit grades, default probabilities, mock exposures and stress scenarios. The one calculated ratio is BHP's leverage: reported net debt divided by reported underlying EBITDA.

## Updating it

The data is in the `ISSUERS` and `ACTIONS` lists in `index.html`. Change the figure, its period and its source together, then update `AS_OF`.

Figures are as of 23 December 2026. Independent project, not affiliated with any bank or rating agency.
