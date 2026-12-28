---
tags: [machine-learning, seaborn]
---
seaborn draws charts directly from a pandas table. It uses matplotlib, so the matplotlib functions for titles and axes also work. The examples use the practice data in the note "pandas basics".

```python
import seaborn as sns
import matplotlib.pyplot as plt
```

## Charts

![seaborn charts|640](../../assets/seaborn-charts.png)

| Function | Main parameters | What it does | Example |
|---|---|---|---|
| `sns.histplot()` | `x`, `bins`, `binrange`, `binwidth` | Draws a histogram | `sns.histplot(x=df["revenue"], binrange=(0, 25), binwidth=5)` |
| `sns.boxplot()` | `data`, `x`, `y`, `order`, `showfliers` | Draws one box for each group | `sns.boxplot(data=df, x="branch", y="revenue", showfliers=False)` |
| `sns.barplot()` | `data`, `x`, `y`, `hue`, `order` | Draws bars of the mean of each group | `sns.barplot(data=df, x="branch", y="revenue")` |
| `sns.scatterplot()` | `data`, `x`, `y`, `hue`, `alpha` | Draws one point for each row | `sns.scatterplot(data=df, x="quantity", y="revenue", hue="branch")` |
| `sns.heatmap()` | `data`, `cmap` | Draws a table as colors. A different color shows a different value | `sns.heatmap(table, cmap="Blues")` |

The heatmap must have a wide table. Make it with `pivot()` or `pivot_table()`:

```python
table = df.pivot_table(index="branch", columns="drink", values="revenue", aggfunc="sum")
```

## Options

- `binrange` sets the lowest and the highest edge. `binwidth` sets the width of each bin, and it replaces `bins`.
- `order` is a list that sets the order of the groups, for example Monday to Sunday.
- `hue` gives each value of a column its own color, for example each branch.
- `errorbar=None` removes the line that `sns.barplot()` puts on each bar. The line shows how uncertain the mean is. The picture above uses this option.
- `showfliers=False` hides the outliers. It does not delete them from the data.
- `cmap="Blues"` goes from white (low) to dark blue (high).

## Names on the color bar of a heatmap

Use this when the numbers are codes for categories. This example is for a table with the codes 0 to 3, as in the note "Lab - Categorical data".

```python
ax = sns.heatmap(df_by_month_plot, cmap="Blues")
colorbar = ax.collections[0].colorbar
colorbar.set_ticks([0, 1, 2, 3])
colorbar.set_ticklabels(["Mild", "Scattered", "Heavy", "Severe"])
```
