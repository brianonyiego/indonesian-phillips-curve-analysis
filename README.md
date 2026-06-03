# Indonesian Phillips Curve Analysis

## Overview

This project investigates the Phillips Curve relationship in Indonesia using annual inflation and unemployment data obtained from the World Bank API. The analysis evaluates whether an inverse relationship exists between inflation and unemployment, as suggested by traditional macroeconomic theory.

The project performs:

- Automated data collection from the World Bank API
- Data cleaning and preprocessing
- Summary statistical analysis
- Correlation analysis
- Linear regression estimation
- Phillips Curve visualization
- Residual diagnostics
- Economic interpretation of results

---

## Research Objective

The Phillips Curve proposes an inverse relationship between unemployment and inflation, implying that lower unemployment is often associated with higher inflation.

This project seeks to answer:

> Does Indonesia exhibit a Phillips Curve relationship between inflation and unemployment over the period 2000–2023?

---

## Data Source

Data are retrieved directly from the World Bank Open Data API.

### Indicators

| Variable | World Bank Code | Description |
|-----------|----------------|-------------|
| Unemployment Rate | SL.UEM.TOTL.ZS | Unemployment (% of total labor force) |
| Inflation Rate | FP.CPI.TOTL.ZG | Consumer Price Inflation (Annual %) |

### Country

- Indonesia (IDN)

### Period

- 2000–2023

---

## Methodology

### 1. Data Collection

The script connects to the World Bank API and downloads:

- Annual unemployment rates
- Annual inflation rates

The datasets are merged by year to create a single analysis dataset.

### 2. Descriptive Statistics

The project computes:

- Mean
- Standard deviation
- Minimum
- Maximum
- Quartiles

for both inflation and unemployment.

### 3. Correlation Analysis

The Pearson correlation coefficient is calculated to assess the strength and direction of the relationship between inflation and unemployment.

### 4. Linear Regression

A simple Ordinary Least Squares (OLS) regression is estimated:

\[
Inflation_t = \alpha + \beta Unemployment_t + \varepsilon_t
\]

where:

- Inflation is the dependent variable
- Unemployment is the independent variable

### 5. Visualization

Four visualizations are produced:

#### Phillips Curve Scatter Plot
Shows inflation versus unemployment with a fitted regression line.

#### Time Series Plot
Displays inflation and unemployment over time.

#### Residual Plot
Evaluates regression assumptions.

#### Distribution Plot
Illustrates the distributions of inflation and unemployment.

---

## Required Libraries

Install dependencies using:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn requests
```

### Imported Packages

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.linear_model import LinearRegression
from sklearn.metrics import r2_score
import requests
```

---

## Running the Project

Clone the repository:

```bash
git clone https://github.com/yourusername/indonesian-phillips-curve-analysis.git
```

Move into the project directory:

```bash
cd indonesian-phillips-curve-analysis
```

Run the script:

```bash
python indonesian_phillips_curve.py
```

---

## Example Output

### Summary Statistics

```text
SUMMARY STATISTICS

       unemployment  inflation
count         24.00      24.00
mean           5.36       5.97
std            1.54       3.22
min            3.31       1.56
25%            4.20       3.68
50%            4.83       5.25
75%            6.62       6.50
max            8.06      13.11
```

### Regression Results

```text
Correlation coefficient: 0.6963

R-squared: 0.4849

Regression equation:

Inflation = -1.86 + 1.46 × Unemployment
```

---

## Key Findings

The empirical results indicate:

- A positive correlation between unemployment and inflation.
- A regression slope of approximately 1.46.
- An R² value of approximately 0.48.

These findings do not support the traditional Phillips Curve hypothesis.

Instead of an inverse relationship, the data suggest that periods of higher unemployment were often accompanied by higher inflation.

---

## Economic Interpretation

Several explanations may account for this result:

### Supply-Side Shocks

Indonesia has experienced periods of:

- Fuel price adjustments
- Commodity price fluctuations
- Exchange rate pressures

which can simultaneously increase inflation and unemployment.

### Structural Economic Changes

Changes in labor market conditions and economic reforms may weaken the traditional Phillips Curve relationship.

### External Economic Factors

Global crises and international economic conditions have influenced Indonesia's macroeconomic performance.

### COVID-19 Pandemic

The pandemic disrupted labor markets and inflation dynamics, contributing to unusual macroeconomic outcomes.

---

## Project Structure

```text
indonesian-phillips-curve-analysis/
│
├── indonesian_phillips_curve.py
├── README.md
├── requirements.txt
└── figures/
    ├── phillips_curve.png
    ├── time_series.png
    ├── residuals.png
    └── distributions.png
```

---

## Future Improvements

Potential extensions include:

- Multiple regression models
- Phillips Curve with lagged unemployment
- Expectations-augmented Phillips Curve
- Structural break analysis
- Vector Autoregression (VAR)
- ARIMA inflation forecasting
- Comparison with other ASEAN economies

---

## Educational Relevance

This project demonstrates practical applications of:

- Macroeconomic theory
- Econometrics
- Data analysis
- Statistical modeling
- Python programming
- Data visualization

The repository is suitable for undergraduate coursework in:

- Macroeconomics
- Econometrics
- Applied Economics
- Data Science
- Quantitative Methods

---

## Author

Brian John

Economics and Data Analysis Portfolio Project

---

## License

This project is licensed under the MIT License.

You are free to use, modify, and distribute this project with appropriate attribution.
