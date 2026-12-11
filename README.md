# Macro Snapshot

A Python tool that automates the collection of key macroeconomic data for major developed and emerging economies, producing a clean dataset, comparison charts and a simple macro risk screen.

## What it does

1. **Gathers data** from the World Bank API for the United States, United Kingdom, Germany, Japan, China, India, Brazil and South Africa (2015 onwards):
   - Real GDP growth (%)
   - CPI inflation (%)
   - Current account balance (% of GDP)
2. **Cleans and combines** the indicators into a single country-by-year dataset (`data/macro_data.csv`).
3. **Visualises** each indicator over time across all countries (`charts/`).
4. **Screens for macro risks** using each country's latest available data:
   - High inflation: CPI above 5%
   - External vulnerability: current account deficit wider than 3% of GDP
   - Weak growth: GDP growth below 1%

Countries and indicators can be changed by editing the `COUNTRIES` and `INDICATORS` dictionaries at the top of the script.

## How to run

```bash
pip install -r requirements.txt
python macro_snapshot.py
```

## Why these indicators

Growth, inflation and the external balance are core inputs when assessing a country's macro outlook and sovereign risk. High inflation constrains monetary policy, while large current account deficits increase reliance on foreign financing and exposure to currency pressure.

## Possible extensions

- Add government debt, FX reserves and policy rates
- Pull additional sources such as IMF data
- Generate an automated weekly PDF briefing
