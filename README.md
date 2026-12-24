# Mutua Eli

I build models for water, climate and natural hazards, from rainfall-runoff and climate projections to debris-flow runout, and I test them against observations.

## Flagship projects

### Climate and hydrology

**[Climate projections for Nairobi](https://github.com/Eli-M-tech/nairobi-cordex-climate-projection)** · R
Rainfall, heat, extremes and drought at Nairobi's JKIA airport to 2100, from two CORDEX-Africa models with bias correction. The full analysis reruns in about a minute and is checked against the published tables.

**[Regional LSTM for streamflow](https://github.com/Eli-M-tech/RNN)** · Python, TensorFlow
One neural network trained on German CAMELS-DE catchments, tested on 492 of them and applied to 10 treated as ungauged. Median NSE is 0.60, compared openly with stronger published benchmarks.

### Natural hazards

**[Debris-flow runout at La Guingueta](https://github.com/Eli-M-tech/la-guingueta-debris-flow-runout)** · Python, NumPy, SciPy
A two-parameter runout model rebuilt from an Excel workbook and tested against it value by value. It shows that one observed runout cannot fix both parameters.

### Decision support

**[MCDM dashboard](https://github.com/Eli-M-tech/mcdm-streamlit-dashboard-Mutua)** · Python, Streamlit
Ranks project alternatives with TOPSIS, SAW, MABAC and ARAS side by side.

## Tools I use

| | |
|---|---|
| Languages | Python, R |
| Modelling | NumPy, SciPy, pandas, TensorFlow/Keras |
| Climate and hydrology | CORDEX, NetCDF, quantile delta mapping, GEV and IDF analysis, SPI/SPEI |
| Apps and figures | Streamlit, Matplotlib |
| Testing | pytest, testthat, GitHub Actions |
