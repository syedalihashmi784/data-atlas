---
tags: [machine-learning, matplotlib]
---
A short list of the matplotlib functions in the course. The examples use the practice data in the note "pandas basics". The seaborn charts are in the note "seaborn functions".

```python
import matplotlib.pyplot as plt
```

## Charts

| Function | Main parameters | What it does | Example |
|---|---|---|---|
| `plt.plot()` | `x`, `y`, `marker`, `color` | Draws a line | `plt.plot([1, 2, 3], [4, 6, 5], marker="o")` |
| `plt.bar()` | `x`, `height`, `width` | Draws bars | `plt.bar(["A", "B"], [3, 5])` |
| `plt.hist()` | `x`, `bins` (default 10), `edgecolor` | Draws a histogram | `plt.hist(df["revenue"], bins=8, edgecolor="white")` |
| `plt.scatter()` | `x`, `y`, `alpha`, `c` | Draws points | `plt.scatter(df["quantity"], df["revenue"], alpha=0.6)` |
| `plt.boxplot()` | `x`, `showfliers` | Draws a box plot | `plt.boxplot(df["revenue"])` |

- `alpha` sets how transparent the color is, from 0 (you cannot see it) to 1 (solid).
- `c` can be a list with one color for each point.

## Figure

| Function | Main parameters | What it does | Example |
|---|---|---|---|
| `plt.subplots()` | `nrows`, `ncols`, `figsize` | Makes a figure and its charts | `fig, axes = plt.subplots(1, 2, figsize=(11, 4))` |
| `fig.tight_layout()` | none necessary | Prevents text that overlaps | `fig.tight_layout()` |
| `plt.savefig()` | `fname`, `dpi` | Saves the figure. Use it before `plt.show()` | `plt.savefig("chart.png")` |
| `plt.show()` | none necessary | Shows the figure | `plt.show()` |

## Titles, axes and text

`plt` changes the current chart. `ax` changes one specific chart, so use it when a figure has more than one chart.

| With `plt` | With `ax` | What it does | Example |
|---|---|---|---|
| `plt.title()` | `ax.set_title()` | Adds a title | `ax.set_title("Revenue")` |
| `plt.xlabel()`, `plt.ylabel()` | `ax.set_xlabel()`, `ax.set_ylabel()` | Adds axis names | `ax.set_xlabel("Month")` |
| `plt.xticks()`, `plt.yticks()` | `ax.set_xticks()`, `ax.set_yticks()` | Sets the marks on an axis, and their labels | `ax.set_xticks([1, 2, 3], ["Jan", "Feb", "Mar"])` |
| `plt.ylim()` | `ax.set_ylim()` | Sets the start and the end of the y axis | `ax.set_ylim(bottom=0)` |
| `plt.tick_params()` | `ax.tick_params()` | Changes how the marks look, for example their rotation | `ax.tick_params(axis="x", rotation=45)` |
| `plt.text()` | `ax.text()` | Writes text at a point | `ax.text(1, 20, "Highest")` |

## Bins

- `bins` is the number of bins or a list of the edges. For example, `[1, 3, 5, 7]` makes three bins.
- Each bin includes its left edge but not its right edge. Only the last bin includes the two edges.
