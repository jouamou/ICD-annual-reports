# ICD, year on year

A one-page dashboard that puts every comparable figure from the annual reports of the
Islamic Corporation for the Development of the Private Sector (ICD) side by side, from
1421H (2000) to 2025.

Live page: https://jouamou.github.io/ICD-annual-reports/

- Pick two years to compare, or use the quick choices (last year, 5 years, 10 years, first to last).
- Open any figure for its full history, the change on each previous year, and the report and PDF page it comes from.
- "Where approvals went" splits each year's approvals by region (from 1430H/2009) and by product (from 1432H/2011).
- The table view shows every figure and share for every year. `figures.csv` and `mix.csv` have the same data for Excel.

## Files

| File | What it is |
|---|---|
| `index.html` | The dashboard. One self-contained page, no outside files. |
| `figures.csv` | Every reported figure: `metric, year, value, source, page, note`. Amounts in USD million. |
| `mix.csv` | Approvals by region and by product: `dimension, year, category, share, source, page, note`. Shares in percent. |

Both files are made by a build script from the source data. Do not edit them by hand.
