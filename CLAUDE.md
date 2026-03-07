# CLAUDE.md — TelecomX Churn Analysis

## Project Overview

**TelecomX LATAM** — Customer churn (cancellation) analysis using Python and Jupyter Notebooks.
This is a Data Science / EDA project with a ~26.5% churn rate across ~7,043 customer records.

The project follows a full **ETL pipeline**:
1. **Extract** — Load nested JSON from remote API
2. **Transform** — Normalize, clean, encode, engineer features
3. **Load / Analyze** — EDA with visualizations and correlation analysis

---

## Repository Layout

```
TelecomX/
├── TelecomX_LATAM.ipynb       # Main notebook — all ETL + EDA logic lives here
├── TelecomX_Data.json          # Local copy of the source dataset (~7,043 records)
├── TelecomX_diccionario.md     # Data dictionary (21 columns explained)
├── Readme.md                   # Project summary and setup guide
├── CLAUDE.md                   # This file
└── .github/
    └── copilot-instructions.md # GitHub Copilot context file
```

---

## Essential Commands

```bash
# Install Python dependencies
pip install pandas numpy matplotlib seaborn jupyter

# Launch the notebook
jupyter notebook TelecomX_LATAM.ipynb

# Or use JupyterLab
jupyter lab TelecomX_LATAM.ipynb
```

No build system or test runner — this is a notebook-only project.

---

## Best Claude Code Skills for This Project

### Understand the Data Model First

Before writing any transformation code, consult `TelecomX_diccionario.md` to understand
the 21 columns. Key column groups:

| Group | Columns |
|---|---|
| Demographics | `gender`, `SeniorCitizen`, `Partner`, `Dependents` |
| Contract | `tenure`, `Contract`, `PaperlessBilling`, `PaymentMethod` |
| Services | `PhoneService`, `MultipleLines`, `InternetService`, `OnlineSecurity`, `OnlineBackup`, `DeviceProtection`, `TechSupport`, `StreamingTV`, `StreamingMovies` |
| Charges | `Charges.Monthly`, `Charges.Total` |
| Target | `Churn` |

### Data Loading Pattern

```python
import urllib.request
import json
import pandas as pd

url = "https://raw.githubusercontent.com/ingridcristh/challenge2-data-science-LATAM/main/TelecomX_Data.json"
with urllib.request.urlopen(url) as resp:
    raw = json.loads(resp.read())

df = pd.json_normalize(raw)
```

When renaming columns after `json_normalize`, use a dictionary mapping:
```python
df.rename(columns={
    "customer.gender": "gender",
    "customer.SeniorCitizen": "SeniorCitizen",
    "customer.Partner": "Partner",
    "customer.Dependents": "Dependents",
    "customer.tenure": "tenure",
    "phone.PhoneService": "PhoneService",
    "phone.MultipleLines": "MultipleLines",
    "internet.InternetService": "InternetService",
    "internet.OnlineSecurity": "OnlineSecurity",
    "internet.OnlineBackup": "OnlineBackup",
    "internet.DeviceProtection": "DeviceProtection",
    "internet.TechSupport": "TechSupport",
    "internet.StreamingTV": "StreamingTV",
    "internet.StreamingMovies": "StreamingMovies",
    "account.Contract": "Contract",
    "account.PaperlessBilling": "PaperlessBilling",
    "account.PaymentMethod": "PaymentMethod",
    "account.Charges.Monthly": "Charges.Monthly",
    "account.Charges.Total": "Charges.Total",
}, inplace=True)
```

### Cleaning Rules

1. **Duplicates** — always remove with `df.drop_duplicates(inplace=True)`
2. **`Charges.Total`** — stored as string in JSON; cast with `pd.to_numeric(..., errors="coerce")`
3. **NaN imputation** — use column mean for numeric; document every imputation decision
4. **No silent drops** — always `print(df.shape)` before and after major cleaning steps

### Encoding Rules

```python
# Boolean-like string columns → int 0/1
yes_no_cols = [
    "Churn", "Partner", "Dependents", "PhoneService",
    "PaperlessBilling", "OnlineSecurity", "OnlineBackup",
    "DeviceProtection", "TechSupport", "StreamingTV", "StreamingMovies",
]
for col in yes_no_cols:
    df[col] = df[col].replace({
        "Yes": 1, "No": 0,
        "No phone service": 0, "No internet service": 0,
    })
```

- Never use `map()` for this — `replace()` is safer for mixed-type columns.
- Do NOT encode `Contract`, `InternetService`, `PaymentMethod`, or `MultipleLines` to
  integers unless building an ML model — keep them as category strings for EDA.

### Visualization Standards

```python
import matplotlib.pyplot as plt
import seaborn as sns

# Always set figure size before plotting
fig, ax = plt.subplots(figsize=(10, 5))

# Use descriptive Spanish titles to match the project's language
ax.set_title("Tasa de Churn por Tipo de Contrato", fontsize=14)
ax.set_xlabel("Tipo de Contrato")
ax.set_ylabel("Tasa de Churn (%)")

plt.tight_layout()
plt.show()
```

- Spanish labels and titles are preferred (matches the project language).
- Use `figsize=(10, 5)` or `figsize=(12, 6)` for bar/line charts.
- Use `figsize=(10, 8)` for heatmaps.
- Color scheme: `"steelblue"` for non-churn, `"tomato"` for churn.

### Analysis Patterns

**Churn rate by categorical variable:**
```python
def churn_rate_by(df, col):
    return (
        df.groupby(col)["Churn"]
        .agg(["sum", "count"])
        .assign(churn_rate=lambda x: (x["sum"] / x["count"] * 100).round(2))
        .rename(columns={"sum": "churned", "count": "total"})
        .reset_index()
    )
```

**Correlation with target:**
```python
numeric_corr = df.select_dtypes("number").corr()["Churn"].drop("Churn").sort_values()
```

### Adding New Features

When adding derived columns, follow the existing naming conventions:
- Use **PascalCase** for column names that mirror raw data (`Charges.Monthly`, `Cuentas_Diarias`)
- Use **snake_case** for intermediate helper variables

Example:
```python
df["Cuentas_Diarias"] = df["Charges.Monthly"] / 30
df["tenure_group"] = pd.cut(df["tenure"], bins=[0, 6, 12, 24, 72],
                             labels=["0-6m", "6-12m", "12-24m", "24m+"])
```

---

## Common Pitfalls to Avoid

| Pitfall | Solution |
|---|---|
| `SettingWithCopyWarning` | Use `.copy()` when slicing, then transform |
| `Charges.Total` stays as `object` | Always cast with `pd.to_numeric(..., errors="coerce")` |
| Missing `plt.show()` | Always call `plt.tight_layout(); plt.show()` after plots |
| Encoding `MultipleLines` as 0/1 prematurely | Keep as string; it has 3 values including `"No phone service"` |
| Forgetting `json_normalize` for nested JSON | The source JSON is 4-level nested; always normalize |

---

## Key Business Context

- **Churn rate**: ~26.5% overall
- **Highest risk segment**: month-to-month contract + low tenure (< 6 months) + electronic check payment
- **Protective factors**: annual/biannual contracts, add-on services (security, backup, tech support)
- **Strategic goal**: reduce churn through targeted retention and bundling strategies
