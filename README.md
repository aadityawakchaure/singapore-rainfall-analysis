# Singapore Rainfall Analysis (1982–2026)

Analysis of the relationship between monthly total rainfall and number of rainy
days in Singapore, using Python.

**Key findings**
- Rainy days and total rainfall are positively correlated (r = 0.69).
- A simple linear regression (MAE ≈ 56 mm) performed as well as a random forest
  (MAE ≈ 57 mm) and beat a mean baseline (MAE ≈ 78 mm).
- Significantly higher average rainfall from November to January. Driest month was February followed by June to October.
**Tools:** Python, pandas, seaborn, SciPy, scikit-learn
**Data:** Singapore monthly rainfall datasets from [data.gov.sg](https://data.gov.sg)
**Notebook:** `rainfall_analysis.ipynb`
