# Toronto Labour Market Dashboard

Analysis of employment, unemployment, participation, and employment-rate trends for the official Toronto Census Metropolitan Area (CMA), using Statistics Canada data.

## Dashboard Preview

![Toronto CMA Labour Market Dashboard](outputs/figures/toronto_labour_market_dashboard.png)

## Business Question

How have Toronto CMA employment, unemployment, labour-force participation, and employment rates changed over time, and how does Toronto compare with Montréal and Vancouver?

## Latest Results

Latest reporting period: **May 2026**

| Metric | Toronto CMA |
|---|---:|
| Employment | 3.768 million |
| Unemployment | 273,800 |
| Unemployment rate | 6.8% |
| Participation rate | 66.2% |
| Employment rate | 61.7% |

Toronto's unemployment rate was 6.8%, compared with 6.5% in Montréal and 6.4% in Vancouver.

## Data Source

Statistics Canada Table 14-10-0460-01: Labour force characteristics by Montréal, Toronto and Vancouver census metropolitan areas, monthly, seasonally adjusted.

https://www150.statcan.gc.ca/t1/tbl1/en/tv.action?pid=1410046001

## Tools

- Python
- pandas
- NumPy
- Matplotlib
- Seaborn
- Power BI
- Statistics Canada public data

## Project Files

- `Toronto_Labour_Market_Dashboard.ipynb` — reproducible Python analysis
- `Toronto_CMA_Labour_Market_Dashboard.pbix` — interactive Power BI dashboard
- `outputs/` — cleaned data, KPI outputs, and visualizations

## Scope and Limitations

This project uses the official Toronto CMA geography, not the informal GTA. Labour Force Survey estimates are seasonally adjusted and may be revised. The analysis describes published trends and does not establish causes.
