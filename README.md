# Weather and Electricity Demand in Israel (2022–2025)

How much does the weather drive Israel's national electricity load, and when does the grid have room to spare?
This project merges four years of national generation data with weather observations and looks for patterns by season, day of week and hour of day.

**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, `holidays`
**Context:** Python project, Data Research Analyst & AI program, NAYA College (2026)

## Key findings

- **Demand follows a parabola, not a line.** Using apparent ("feels like") temperature, consumption is lowest between about 14 and 20 °C and rises steeply above 24 °C (cooling) and below 14 °C (heating).
- **Clear low points:** the transition seasons (spring and autumn), weekends and holidays, and night hours.
- **Summer runs hot all day:** average load stays above 11,000 MW for most waking hours, while winter peaks in the afternoon and evening.

## Recommendations

- Shift load to the low points: discounted tariffs in the transition seasons and at night (for example EV charging, or factories moving production weeks).
- Schedule power-station maintenance for the transition seasons, and take some generating units offline on weekends.
- Plan generating capacity ahead of time from the temperature forecast.

## Method

1. **Merge:** 48 monthly generation files (2022–2025) from Noga, Israel's electricity system operator, combined into one national half-hourly series.
2. **Weather:** 3-hourly temperature, humidity and wind from the Beit Dagan station (Israel Meteorological Service), as a proxy for the Gush Dan region, home to about 45% of Israel's population.
3. **Align and enrich:** both series converted to UTC and joined on 3-hour intervals. Each row is tagged with season, time of day, and weekday / Friday or holiday eve / weekend or holiday.
4. **Apparent temperature:** Steadman's formula, because people react to how hot it feels, not to the thermometer.
5. **Analysis:** load by season and day type, load by hour per season, and a temperature × hour heatmap.

## Repository structure

```
notebooks/
  01_merge_noga_files.ipynb              merges the monthly Noga files
  02_electricity_weather_analysis.ipynb  cleaning, joins, features and charts
data/
  national_electricity_half_hourly_utc.csv   merged national generation, half-hourly (output of 01)
  weather_3hourly_utc_clean.csv              Beit Dagan weather, cleaned
  israel_electricity_and_weather_final.csv   final analysis table (3-hourly)
```

The raw monthly Noga files (about 1 GB in total) and the raw weather export are not included. They can be downloaded from [Noga](https://www.noga-iso.co.il/) and the [Israel Meteorological Service](https://ims.gov.il/). The notebooks read from `data/`.
