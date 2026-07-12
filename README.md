\# Chicago Hardship \& Income Analysis



Exploratory analysis of Chicago's community-level socioeconomic indicators, 

looking at how per-capita income relates to hardship, poverty, and unemployment 

across the city's community areas.



\## What this covers

\- Loaded Chicago's public socioeconomic dataset into a local SQLite database

\- Answered the core dataset questions using SQL (row counts, hardship extremes, 

&#x20; income thresholds, highest/lowest hardship areas)

\- Extended the analysis with three of my own questions: the lowest-hardship area, 

&#x20; the income gap between high- and low-hardship areas, and how often poverty and 

&#x20; unemployment overlap

\- Visualized income vs. hardship with a scatter plot, then layered in poverty rate 

&#x20; as a third variable using color



\## Key findings

\- Per-capita income and hardship index are strongly negatively correlated, but 

&#x20; the relationship isn't linear — income matters most for lower-income areas, 

&#x20; and the effect flattens out above roughly $50,000

\- Areas with hardship index above 70 average about $13,400 in per-capita income, 

&#x20; versus about $43,500 for areas with hardship index below 30 — over a 3x gap

\- 30 of Chicago's 78 community areas (about 38%) face both high poverty and 

&#x20; high unemployment at once, suggesting these factors tend to compound rather 

&#x20; than occur independently



\## Tools

Python, pandas, SQLite, seaborn, matplotlib, Jupyter (via `ipython-sql`)



\## Notes

Originally written for IBM Db2 on Cloud; adapted to run locally using SQLite, 

since it requires no server or paid credentials.



\## Credit

Dataset: \[City of Chicago Open Data Portal](https://data.cityofchicago.org/Health-Human-Services/Census-Data-Selected-socioeconomic-indicators-in-C/kn9c-c2s2)

Exercise structure adapted from IBM/Coursera's SQL \& Python for Data Science course

