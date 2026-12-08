# Diet Quality and Health Outcomes Across Countries

A Python analysis of whether *what* countries eat, not just *how much*, is linked to obesity and life expectancy. It combines data from the UN Food and Agriculture Organization (FAOSTAT), the World Health Organization (WHO), and the Global Diet Quality Project.

*Group final project for INFO 2950 (Introduction to Data Science), Cornell University (Fall 2026).*

## Research questions

**Main question:** How are calorie availability and diet quality associated with life expectancy and noncommunicable-disease (NCD) outcomes across countries?

1. **Hypothesis 1:** Countries that eat more unhealthy and ultra-processed foods (higher **NCD-Risk** score) have higher adult obesity, even after accounting for healthy-food consumption (**NCD-Protect** score).
2. **Hypothesis 2:** The link between healthy-food consumption and life expectancy is stronger in countries with lower protein supply.

Both hypotheses and their analysis plans were **preregistered** before the models were fit.

## Data

| Source | What it provides |
|---|---|
| [FAOSTAT](https://www.fao.org/faostat/en/#data/FS) | Dietary energy supply, protein supply, energy adequacy, undernourishment |
| [WHO](https://www.who.int/data/gho) | Life expectancy (2019–2022), adult obesity, blood glucose, hypertension, premature NCD mortality |
| [Global Diet Quality Project](https://doi.org/10.7910/DVN/KY3W8A) | NCD-Protect and NCD-Risk scores (0–9) for 91 countries |

The datasets were cleaned, reshaped, and merged on ISO country codes and years.

## Methods

- **Hypothesis 1:** multiple OLS regression, `Adult_Obesity ~ NCD_Risk + NCD_Protect` (91 countries)
- **Hypothesis 2:** OLS with an interaction term and region controls, `Life_Expectancy ~ NCD_Protect × Protein_Supply + WHO_Region` (62 countries), with mean-centered predictors
- **Diagnostics:** residual analysis, the largest prediction errors by country, Breusch–Pagan tests for heteroscedasticity, and HC3 robust standard errors as a robustness check

## Key findings

- **Hypothesis 1 was supported.** Each one-point increase in NCD-Risk was associated with **7.3 percentage points higher adult obesity** (95% CI [5.2, 9.4], p < 0.001), holding NCD-Protect constant. The model explains about 41% of the cross-country variation in obesity.
- **Hypothesis 2 was not supported.** Higher NCD-Protect scores were linked to longer life expectancy (β = 2.35 years per point, p = 0.002), but protein supply did **not** significantly change that relationship (interaction p = 0.79). The result held under robust standard errors.
- In exploratory analysis, calorie availability was strongly correlated with life expectancy (r = 0.79), likely reflecting broader differences in economic development.
- All results are associations between countries, not evidence of cause and effect.

## Repository contents

```
├── analysis.ipynb         # Main notebook: hypotheses, regressions, diagnostics, conclusions
├── data_cleaning.ipynb    # Cleaning and merging of FAOSTAT, WHO, and GDQP data
├── eda.ipynb              # Exploratory data analysis
└── data/
    ├── FAOSTAT.csv, FAOSTAT_WorldData.csv,         # Raw downloads
    │   life_expectancy.csv, DQQ_Results_2021-2024.csv,
    │   who_health_indicators_source.csv
    ├── FAOSTAT_clean.csv, life_expectancy_clean.csv # Cleaned
    ├── clean_diet_health_merged.csv                 # Used for Hypothesis 1
    ├── fao_life_expectancy_merged.csv
    └── hypothesis2_analysis.csv                     # Used for Hypothesis 2
```

## How to run

```bash
pip install pandas numpy seaborn matplotlib statsmodels jupyter
jupyter notebook analysis.ipynb
```
Run the notebook from the repository's top folder so the `data/` paths resolve. You can also open it in Google Colab and upload the `data/` folder.

## Tools

Python · pandas · NumPy · statsmodels · seaborn · Matplotlib · Jupyter / Google Colab

## Limitations

- The data are at the country level, so they can't show differences between people within a country.
- Years differ across the data sources, and matching them left only 62 countries for Hypothesis 2.
- Income, healthcare access, and physical activity weren't controlled for.

## Team

Eric Yu · Nia Jikia · Christina Zhang

**My contributions:** <!-- e.g., "Led the Hypothesis 2 interaction analysis and robustness checks; wrote the data description." -->

## Data license

Diet quality data from the Global Diet Quality Project are licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).
