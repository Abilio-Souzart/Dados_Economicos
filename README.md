# Economic Data Analysis — Brazil

This project provides a structured analysis of key Brazilian macroeconomic indicators using Python. The focus is on data collection, visualization, and reproducibility, following a research-oriented workflow.

---
## Overview

The analysis covers three core macroeconomic variables:

- **Interest Rate (Selic Target Rate)**
- **Inflation (IPCA and IGP-M)**
- **Exchange Rate (USD/BRL and EUR/BRL — PTAX)**

Data is sourced directly from the **Brazilian Central Bank (BCB)** using the `python-bcb` library.

---
## Methodology

- Data is retrieved via the SGS (Sistema Gerenciador de Séries Temporais)
- A retry mechanism is implemented to handle API instability
- Local caching ensures reproducibility and offline capability
- Visualization uses `matplotlib` with a stylized theme


