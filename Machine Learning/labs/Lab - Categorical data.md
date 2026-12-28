---
tags: [machine-learning, pandas, lab]
---
The lesson uses lightning strike data from NOAA for 2016 to 2018. It gives each month a strike level, changes the levels to numbers and draws a heatmap.

```mermaid
flowchart LR
    A[Strikes for each month] -->|pd.qcut| B[Strike level]
    B -->|.cat.codes| C[Label encoding: 0 to 3]
    B -->|pd.get_dummies| D[Dummy variables: 0 or 1]
    C -->|pivot, then sns.heatmap| E[Heatmap]
```

## 1. Prepare the data

Make one row for each month of each year.

```python
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

months = ["Jan", "Feb", "Mar", "Apr", "May", "Jun",
          "Jul", "Aug", "Sep", "Oct", "Nov", "Dec"]

df["date"] = pd.to_datetime(df["date"])
df["month"] = df["date"].dt.month_name().str.slice(stop=3)
df["month"] = pd.Categorical(df["month"], categories=months, ordered=True)
df["year"] = df["date"].dt.strftime("%Y")

df_by_month = df.groupby(["year", "month"])[["number_of_strikes"]].sum().reset_index()
```

`pd.Categorical()` keeps the months in calendar order. Without it, pandas sorts them by the alphabet.

## 2. Label encoding

```python
levels = ["Mild", "Scattered", "Heavy", "Severe"]
df_by_month["strike_level"] = pd.qcut(df_by_month["number_of_strikes"], 4, labels=levels)
df_by_month["strike_level_code"] = df_by_month["strike_level"].cat.codes
```

- `pd.qcut()` cuts the values into four groups of about the same size (**quantiles**).
- `.cat.codes` gives Mild 0, Scattered 1, Heavy 2 and Severe 3.

## 3. Dummy variables

```python
dummies = pd.get_dummies(df_by_month["strike_level"], dtype=int)
```

The result has four columns, one for each level. Each row has one 1 and three 0s.

**NOTE:** In new versions of pandas, the default result is `True` and `False`. `dtype=int` gives 1 and 0.

## 4. Heatmap

```python
df_by_month_plot = df_by_month.pivot(index="year", columns="month", values="strike_level_code")

ax = sns.heatmap(df_by_month_plot, cmap="Blues")
colorbar = ax.collections[0].colorbar
colorbar.set_ticks([0, 1, 2, 3])
colorbar.set_ticklabels(levels)
plt.show()
```

`pivot()` puts the years in the rows and the months in the columns. The color bar shows the names of the levels, not the codes.

![Strike level heatmap](../assets/lab-strike-level-heatmap.png)

**Result:** In all three years, July and August are Severe. November and December are Mild.
