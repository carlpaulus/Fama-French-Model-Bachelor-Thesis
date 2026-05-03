# Fama & French Model – Bachelor Thesis

## Overview

This repository contains the Python implementation and supporting material for my **Bachelor thesis at EDHEC Business School**, completed in **2021**.

The thesis, titled **“Fama & French: à la recherche de facteurs plus significatifs”**, investigates whether technical-analysis-based factors can improve traditional asset pricing models inspired by Fama and French.

The project combines financial theory, factor investing, portfolio construction, technical indicators and linear regression analysis. It is kept here as part of my academic and technical portfolio and reflects my work at the end of my Bachelor in Financial Markets.

## Academic context

- **Institution:** EDHEC Business School
- **Program:** International BBA – Financial Markets
- **Year:** 2021
- **Project type:** Bachelor thesis
- **Thesis topic:** Extension of Fama-French-style asset pricing models using technical indicators
- **Language of thesis:** French

## Research objective

The objective of this thesis was to test whether technical indicators could be transformed into systematic explanatory factors and used alongside traditional Fama-French factors.

The research starts from standard asset pricing frameworks such as CAPM and Fama-French models, then explores whether additional factors derived from technical analysis can improve the explanatory power of factor models across different equity markets.

The analysis focuses on three geographical markets:

- Europe
- North America
- Japan

For each market, the project constructs portfolios and tests combinations of traditional and newly created factors using linear regression.

## Methodology

The project follows four main steps.

### 1. Market data collection

Market data is collected with Python, mainly using `yfinance`. The project works with benchmark indices and equity index constituents across Europe, North America and Japan.

The implemented market universes include:

- Euro Stoxx 50 constituents for Europe;
- Nasdaq 100 constituents for North America;
- Nikkei 225 constituents for Japan.

### 2. Portfolio construction

The project builds several portfolio types in order to compare market behavior and estimate factor exposures.

Implemented portfolio constructions include:

- equally weighted portfolios;
- return momentum portfolios;
- low-volatility momentum portfolios;
- benchmark comparison logic.

### 3. Technical factor construction

Several technical indicators were implemented and tested as potential sources of new explanatory factors.

The indicator research includes:

- simple, exponential and weighted moving averages;
- MACD;
- RSI;
- Bollinger Bands;
- Directional Movement Index;
- On-Balance Volume;
- stochastic oscillator;
- Williams %R;
- Fibonacci retracements.

The goal was not simply to apply technical indicators as trading rules, but to investigate whether they could be formalized into systematic factors for asset pricing analysis.

### 4. Regression analysis

The project estimates linear regression models combining traditional Fama-French factors and newly constructed technical factors.

The regression framework includes:

- coefficient estimation;
- t-statistics;
- p-values;
- fitted values;
- residuals;
- diagnostic testing;
- comparison of factor combinations.

Regression outputs are generated locally in a `regression_results/` folder when running the regression script. This output folder is excluded from version control to keep the repository lightweight.

## Repository structure

```text
.
├── README.md
├── .gitignore
├── .gitattributes
├── BACHELOR_THESIS.pdf
│
├── input_data.py
├── portfolios.py
├── factors.py
├── regression.py
│
├── factors_data/
│   ├── Europe_5_Factors_Daily.csv
│   ├── Europe_MOM_Factor_Daily.csv
│   ├── Japan_5_Factors_Daily.csv
│   ├── Japan_MOM_Factor_Daily.csv
│   ├── North_America_5_Factors_Daily.csv
│   └── North_America_MOM_Factor_Daily.csv
│
└── indicator_visualization/
    ├── bollinger_bands.py
    ├── dmi.py
    ├── fibonacci.py
    ├── macd.py
    ├── obv.py
    ├── oscillator.py
    ├── rsi.py
    ├── sma-ema-wma.py
    ├── sma-ema-wma_Volume.py
    └── williamR.py