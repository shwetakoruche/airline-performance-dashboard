# ✈️ Airline Performance Dashboard (July–September 2026)

An interactive Excel dashboard analysing on-time performance, delays and cancellations across 18.1 lakh flights and 12 airlines.

[![Airline Performance Dashboard](dashboard.png)](dashboard-demo.mp4)

▶️ **[Watch the demo](dashboard-demo.mp4)** (click the image or this link)

## Objective
To find out when flights are most likely to be on time, how airlines and airports compare, and what causes most delays.

## Key metrics
| Metric | Value |
|---|---|
| Total flights | 18,10,625 |
| On-time % | 73.9% |
| Delay rate | 26.1% |
| Cancellation rate | 1.8% |
| Average arrival delay | 12.7 min |

## Dashboard features
- KPI cards
- Airline slicer that filters the dashboard
- On-time % by airline, time of day and weekday
- 10 busiest airports: flight volume and on-time %
- Delay minutes by cause
- Weekday × time of day heatmap

## Key insights
1. **Time of day:** on-time performance falls from 91.4% in the early morning to 60.9% in the evening.
2. **Weekday:** Wednesday is best (79.2%) and Sunday is worst (70.1%). Sunday evening is the weakest slot (55%).
3. **Airlines:** MQ leads at 80.5%, while B6 is lowest at 66.4%.
4. **Airports:** among the 10 busiest, LAX is the most punctual and SFO the least (67.1%).
5. **Delay causes:** late aircraft (41.4%) and carrier issues (30%) make up about 71% of delay minutes. Weather is 5.9%.

## Recommendations
- Passengers with tight connections should prefer early morning flights.
- Airlines can add turnaround buffer later in the day to limit knock-on delays.
- Sunday and Friday evening operations need a closer review.

## Tools
Microsoft Excel: Power Query, Data Model (Power Pivot), PivotTables, PivotCharts, slicers and conditional formatting.

## Data
- Source: US BTS TranStats, Reporting Carrier On-Time Performance.
- Coverage: US domestic flights, July–September 2026.
- On-time definition: arrival within 15 minutes of the scheduled time.

## How to use
Download the workbook, open it in desktop Excel and use the Airline slicer. The slicer does not work in the browser viewer.

## Author
SHWETA KORUCHE
