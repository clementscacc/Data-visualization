# Module 6 - Interactive Tableau Dashboard

**Clement Scaccia, Data Visualization**

**File:** [`Module6_Dashboard.twbx`](Module6_Dashboard.twbx), a Tableau packaged workbook with the data inside. Download it and open it in Tableau Desktop or Tableau Public.

![Dashboard](images/Module6_dashboard.png)

## Data

I combined my two cleaned data sets from Module 4 into one monthly table ([`data/market_monthly.csv`](data/market_monthly.csv), 441 months, Jan 1990 to Sep 2026):
- **US CPI** (BLS): year over year inflation for each month
- **Cboe VIX**: average and max VIX for each month, plus the number of days the VIX closed above 30 ("high fear days")

Oct 2025 CPI is the estimated value from my Module 4 repair (BLS didn't publish it because of the government shutdown).

## The focus

**How do inflation and market fear move together, and when was the market most scared?** The dashboard shows that the big fear spikes (2008, 2020) didn't line up with high inflation. In 2008-09 fear was at its highest while inflation went negative. The 2021-22 inflation spike came with only moderate fear.

## Worksheets

| Worksheet | Chart | What it shows |
|---|---|---|
| Inflation | Line chart by month | US inflation (year over year %), colored by decade |
| VIX | Area chart by month | average VIX each month, with spikes in 2008 and 2020 |
| Inflation vs Fear | Scatter plot, 1 dot = 1 month | inflation (x) vs average VIX (y). High-fear months are mostly at low inflation |
| High Fear Days | Bar chart by year | number of days the VIX closed above 30 each year |

## Interactivity

| Action | How to use it |
|---|---|
| **Filter by year** | Click a bar in "High Fear Days" and the other 3 charts zoom in on that year. Click it again to reset. |
| **Filter by months** | Select dots in the scatter plot and the line and area charts filter to just those months. |
| **Highlight decade** | Click the VIX chart or a decade in the legend to highlight that decade across all charts. |
| **Tooltips** | Hover over any mark to see the exact values. |

All 4 charts use the same decade colors, so the legend works for the whole dashboard.
