# GitHub Copilot Instructions — TelecomX Churn Analysis

## Project Context

This is a **Data Science / EDA project** for telecom customer churn analysis (TelecomX LATAM).
It contains a single Jupyter Notebook (`TelecomX_LATAM.ipynb`) that performs a full ETL +
exploratory data analysis pipeline on ~7,043 customer records loaded from a remote JSON API.

---

## Tech Stack

- **Python 3.10+**
- **Pandas 2.x** — data manipulation, `json_normalize`, groupby, value counts
- **NumPy 2.x** — numeric operations
- **Matplotlib 3.x** — bar charts, pie charts, scatter plots
- **Seaborn 0.13+** — correlation heatmaps
- **Jupyter Notebook** — primary execution environment

---

## Best Copilot Skills for This Project

### 1. Data Loading & Normalization

```python
# Preferred pattern for loading the nested JSON from the API
import urllib.request, json
import pandas as pd

url = "https://raw.githubusercontent.com/ingridcristh/challenge2-data-science-LATAM/main/TelecomX_Data.json"
with urllib.request.urlopen(url) as response:
    data = json.loads(response.read())

df = pd.json_normalize(data)
```

- Always use `pd.json_normalize()` to flatten nested JSON (4 levels deep).
- Rename columns after normalization to remove prefixes
  (e.g., `customer.gender` → `gender`, `account.Charges.Monthly` → `Charges.Monthly`).

### 2. Data Cleaning

```python
# Remove duplicates
df.drop_duplicates(inplace=True)

# Convert Charges.Total from object to float
df["Charges.Total"] = pd.to_numeric(df["Charges.Total"], errors="coerce")

# Impute NaN with column mean
df["Charges.Total"].fillna(df["Charges.Total"].mean(), inplace=True)
```

- Cast mixed-type numeric columns with `pd.to_numeric(..., errors="coerce")`.
- Impute missing numerics with `mean`; never drop rows without justification.

### 3. Binary Encoding

```python
# Encode Yes/No and service-absent values to 1/0
binary_cols = ["Churn", "Partner", "Dependents", "PhoneService",
               "PaperlessBilling", "OnlineSecurity", "OnlineBackup",
               "DeviceProtection", "TechSupport", "StreamingTV", "StreamingMovies"]

for col in binary_cols:
    df[col] = df[col].replace({"Yes": 1, "No": 0,
                               "No phone service": 0,
                               "No internet service": 0})
```

- Map `"No phone service"` and `"No internet service"` to `0`, not NaN.

### 4. Feature Engineering

```python
df["Cuentas_Diarias"] = df["Charges.Monthly"] / 30
```

- Add derived columns like `Cuentas_Diarias` for finer granularity.

### 5. EDA Visualizations

```python
import matplotlib.pyplot as plt
import seaborn as sns

# Churn distribution bar chart
df["Churn"].value_counts().plot(kind="bar", color=["steelblue", "tomato"])
plt.title("Distribución de Churn")
plt.tight_layout()
plt.show()

# Correlation heatmap
corr = df.select_dtypes(include="number").corr()
sns.heatmap(corr, annot=True, fmt=".2f", cmap="coolwarm")
plt.title("Matriz de Correlación")
plt.tight_layout()
plt.show()
```

- Use `select_dtypes(include="number")` before computing correlation matrices.
- Always call `plt.tight_layout()` and `plt.show()` at the end of each plot block.

### 6. Groupby & Churn Rate Analysis

```python
churn_by_contract = (
    df.groupby("Contract")["Churn"]
    .mean()
    .mul(100)
    .round(2)
    .reset_index()
    .rename(columns={"Churn": "Churn_Rate_%"})
)
```

- Prefer `.groupby().mean()` multiplied by 100 to get percentage churn rates.
- Chain `.round(2).reset_index().rename()` for clean output.

---

## Column Reference (21 variables)

| Column | Type | Description |
|---|---|---|
| `customerID` | str | Unique customer identifier |
| `Churn` | int (0/1) | Whether the customer cancelled |
| `gender` | str | Customer gender |
| `SeniorCitizen` | int | Age ≥ 65 flag |
| `Partner` | int | Has partner |
| `Dependents` | int | Has dependents |
| `tenure` | int | Months as customer |
| `PhoneService` | int | Phone subscription |
| `MultipleLines` | str/int | Multiple phone lines |
| `InternetService` | str | DSL / Fiber optic / No |
| `OnlineSecurity` | int | Online security add-on |
| `OnlineBackup` | int | Online backup add-on |
| `DeviceProtection` | int | Device protection add-on |
| `TechSupport` | int | Tech support add-on |
| `StreamingTV` | int | TV streaming add-on |
| `StreamingMovies` | int | Movie streaming add-on |
| `Contract` | str | Month-to-month / One year / Two year |
| `PaperlessBilling` | int | Paperless billing flag |
| `PaymentMethod` | str | Payment method |
| `Charges.Monthly` | float | Monthly charges |
| `Charges.Total` | float | Total charges |

---

## Code Style Guidelines

- Use **snake_case** for variable and function names.
- Prefer **method chaining** on Pandas DataFrames for transformations.
- Add a **Markdown cell** before each notebook section describing its purpose.
- Keep visualizations in their own cells, one chart per cell when possible.
- Do not hardcode file paths — always load data from the API URL or a variable.
- Avoid inplace operations on slices; use `.copy()` to prevent `SettingWithCopyWarning`.

---

## Key Insights to Keep in Mind

- Customers on **month-to-month contracts** have ~42% churn rate (highest).
- **Fiber optic internet** customers churn more than DSL.
- **Electronic check** payment method correlates with higher cancellation.
- **Low tenure** (< 6 months) is strongly associated with churn.
- **Add-on services** (security, backup, tech support) are protective against churn.
