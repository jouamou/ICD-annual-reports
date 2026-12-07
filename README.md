# ICD, year on year

A one-page dashboard that puts every comparable figure from the annual reports of the
Islamic Corporation for the Development of the Private Sector (ICD) side by side, from
1421H (2000) to 2025.

Live page: https://jouamou.github.io/ICD-annual-reports/

- Pick a year on the year rail (or type it, e.g. 2019 or 1430H). A sentence sums up the year, and every figure is ranked by its change against the year before or a year you choose.
- Each year shows its CEO, member countries, countries reached, management team and staff where the reports give them. Loss years carry a red "Net loss" tag and a red dot on the year rail.
- Search finds a figure by name or by everyday words (profit, capital, debt), and a CEO's name lists the years they led ICD.
- Open any figure for its full history, its source page, and buttons to copy it, share a link or present it full screen.
- "Where approvals went" splits each year's approvals by region (from 1430H/2009) and by product (from 1432H/2011).
- The table view shows every figure and share for every year. `figures.csv` and `mix.csv` have the same data for Excel.

## Files

| File | What it is |
|---|---|
| `index.html` | The dashboard. One self-contained page, no outside files. |
| `figures.csv` | Every reported figure: `metric, year, value, source, page, note`. Amounts in USD million. |
| `mix.csv` | Approvals by region and by product: `dimension, year, category, share, source, page, note`. Shares in percent. |
| `ceo.csv` | The CEO(s) of each year, with appointment dates: `year, ceo, note, source, page`. |

Both files are made by a build script from the source data. Do not edit them by hand.
