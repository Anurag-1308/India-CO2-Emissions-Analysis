# India CO2 Emissions & Carbon Intensity Analysis

A beginner-friendly data analysis project that explores how India's CO2 emissions have changed since 1990 and how India compares with China, the USA, Germany and Brazil.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Anurag-1308/India-CO2-Emissions-Analysis/blob/main/India_CO2_Emissions_Analysis.ipynb)

## Questions answered
- How have total CO2 emissions changed in India and peer countries?
- How do emissions per person compare?
- Is India's economy getting cleaner per dollar of GDP (carbon intensity)?
- Which fuels contribute most to India's emissions?

## Dataset
- Source: [Our World in Data - CO2 and Greenhouse Gas Emissions](https://github.com/owid/co2-data)
- Licence: CC BY 4.0
- Scope used: India, China, United States, Germany, Brazil, 1990-2025

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn, Google Colab

## Approach
1. Loaded the dataset directly from GitHub with Pandas.
2. Explored columns, data types and missing values.
3. Filtered to 5 countries from 1990 and selected the relevant columns.
4. Sorted the data and calculated year-on-year growth with `pct_change()`.
5. Built 4 charts: total emissions, emissions per person, carbon intensity, and India's emissions by fuel.
6. Summarised the changes between 1990 and 2025.

## Key findings
- India's total CO2 emissions grew about 448% between 1990 and 2025 (584 to 3,203 million tonnes), faster than China (399%).
- Per person, India emits the least of the five countries (2.19 tonnes in 2025, compared with 14.50 for the USA).
- India's carbon intensity fell about 19% between 1990 and 2022 (0.334 to 0.269 kg CO2 per dollar of GDP).
- Coal is about 66.6% of India's emissions in 2025, followed by oil (22.6%).

## Limitations
- GDP data is missing for 2023-2025, so the carbon-intensity chart ends in 2022.
- The analysis covers only five countries and does not explain the causes of the trends.

## Charts

![Total emissions](total_emissions.png.png)

![Emissions per person](per_capita.png.png)

![Top emitters](top_emitters.png.png)

![Emissions trend](emissions_trend.png.png)

## How to run
Open the notebook in Google Colab and run all cells. No files need to be downloaded.

## Author
Anurag Singh Bhadauriya
