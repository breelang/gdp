# Measuring Well-Being

A one-page activity for Econ 2 (Principles of Macroeconomics), Discussion Activity 2. Students compare GDP per capita
with the UN Human Development Index, then build their own well-being index from 26 country indicators and see how the
country rankings change.

Open `index.html` in a browser; everything (page, data and code) is in that one file.

## Data

- Country averages of World Bank and United Nations indicators, adapted from the Econ 2 well-being activity built by
  Matt Lang.
- Corrections: HDI values for New Zealand, Niger, Nicaragua and Togo were fixed (they had been matched to the wrong
  country codes).
- CO2 emissions and patent applications are converted to per person using World Bank population (indicator
  SP.POP.TOTL), averaged over 2015–2022 (`population_worldbank_SP.POP.TOTL_avg2015-2022.csv`).
- Each variable is converted to a z-score (distance from the average of countries with data, in standard deviations),
  flipped where lower is better. An index is the weighted average of the chosen z-scores. Countries missing any chosen
  variable are left out of the ranking.
