# Mutua Eli

**Hydrology, climate and natural-hazard modelling**

I develop reproducible models for water, climate and natural hazards, from streamflow prediction and climate projections to debris-flow runout, and evaluate them against observations and published benchmarks.

## Selected projects

### Climate and hydrology

**[Climate Projections for Nairobi to 2100](https://github.com/Eli-M-tech/nairobi-cordex-climate-projection)** · R
Rainfall, heat, extremes and drought at Nairobi's JKIA airport to 2100, from two CORDEX-Africa models with bias correction. The full analysis reruns in about a minute and is checked against the published tables.

**[Regional LSTM for Streamflow Prediction](https://github.com/Eli-M-tech/Camels-De_Regional-LSTM)** · Python, TensorFlow
A single neural network trained on German CAMELS-DE catchments, evaluated on 492 and on 10 more left out of training, two from each of five hydrological regimes. Median NSE is 0.60, against 0.75 (HBV) and 0.86 (LSTM) for the published benchmarks, and 0.54 in the catchments left out.

### Natural hazards

**[Debris-Flow Runout Model: La Guingueta](https://github.com/Eli-M-tech/la-guingueta-debris-flow-runout)** · Python, NumPy, SciPy
A two-parameter runout model rebuilt from an Excel workbook and tested against it value by value. It shows that one observed runout cannot fix both parameters.

### Decision support

**[Multi-Criteria Decision-Making Dashboard](https://github.com/Eli-M-tech/MCDM-dashboard)** · Python, Streamlit
Ranks project alternatives with TOPSIS, SAW, MABAC and ARAS side by side.

## Technical skills

| | |
|---|---|
| Languages | Python, R |
| Modelling | NumPy, SciPy, pandas, TensorFlow/Keras |
| Climate and hydrology | CORDEX, NetCDF, quantile delta mapping, GEV and IDF analysis, SPI/SPEI |
| Apps and figures | Streamlit, Matplotlib |
| Testing | pytest, testthat, GitHub Actions |
