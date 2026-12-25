# World Population Charts, 1960 to 2022

Histograms and bar charts of World Bank population data, made with pandas, Matplotlib and Seaborn.

## What's in the notebook

- How population is spread across countries, with one histogram per year
- The total for each year
- The 25 smallest populations in 1960 and in 2022, charted for every year

## Known issues

- **The yearly totals are about 11 times too high.** The World Bank file lists regions, income groups and the world alongside countries, and the notebook adds them all up. Read that chart for its trend, not its values. The fix is to keep only countries before summing.
- **Gaps are filled from the row above.** This gives the West Bank and Gaza the figures for Paraguay from 1960 to 1989. Those years should be left empty instead.

## Run it

```bash
pip install "pandas<3" numpy matplotlib seaborn jupyter
jupyter notebook world_population_charts.ipynb
```

Data: [Total population](https://data.worldbank.org/indicator/SP.POP.TOTL), World Bank (CC BY 4.0). A learning project from 2023.
