---
tags: [matplotlib]
---
Basic matplotlib in one place. The examples use the table from the practice data in the note "pandas basics". Run that note first, then the sections here in order.

## Line chart: a change over time

```python
monthly = df.groupby("month")["revenue"].sum()

fig, ax = plt.subplots(figsize=(7, 4))
ax.plot(monthly.index, monthly.values, marker="o", color="#2a78d6")
ax.set_title("Revenue for each month")
ax.set_xlabel("Month")
ax.set_ylabel("Revenue")
ax.set_ylim(bottom=0)
plt.show()
```

## Bar chart: a comparison of groups

Sort the bars, so that the reader can compare them quickly.

```python
by_drink = df.groupby("drink")["revenue"].sum().sort_values(ascending=False)

fig, ax = plt.subplots(figsize=(7, 4))
ax.bar(by_drink.index, by_drink.values, color="#2a78d6", width=0.6)
ax.set_title("Revenue for each drink")
ax.set_ylabel("Revenue")
plt.show()
```

**Practice 6.** Make a bar chart of the total revenue for each branch. Add a title and a y label.

## Histogram: how one number spreads

The note "Histogram" explains how to read this chart.

```python
fig, ax = plt.subplots(figsize=(7, 4))
ax.hist(df["revenue"], bins=8, color="#2a78d6", edgecolor="white")
ax.set_title("Distribution of the revenue of each sale")
ax.set_xlabel("Revenue")
ax.set_ylabel("Number of sales")
plt.show()
```

## Scatter plot: the relation between two numbers

Each point is one day.

```python
daily = df.groupby("date").agg(cups=("quantity", "sum"), revenue=("revenue", "sum"))

fig, ax = plt.subplots(figsize=(7, 4))
ax.scatter(daily["cups"], daily["revenue"], color="#2a78d6", alpha=0.6)
ax.set_title("Cups and revenue for each day")
ax.set_xlabel("Cups")
ax.set_ylabel("Revenue")
plt.show()
```

## Box plot: the spread and the outliers

The note "Box plot" explains how to read this chart.

```python
names = ["North", "South", "East"]
groups = [df.loc[df["branch"] == b, "revenue"] for b in names]

fig, ax = plt.subplots(figsize=(7, 4))
ax.boxplot(groups)
ax.set_xticks([1, 2, 3], names)
ax.set_title("Revenue of each sale by branch")
ax.set_ylabel("Revenue")
plt.show()
```

## Two charts in one figure

`plt.subplots(1, 2)` makes 1 row and 2 columns. `axes[0]` is the left chart and `axes[1]` is the right chart.

To save a figure, use `fig.savefig("chart.png")` before `plt.show()`.

```python
fig, axes = plt.subplots(1, 2, figsize=(11, 4))

axes[0].plot(monthly.index, monthly.values, marker="o", color="#2a78d6")
axes[0].set_title("Revenue for each month")
axes[0].set_xlabel("Month")
axes[0].set_ylim(bottom=0)

axes[1].bar(by_drink.index, by_drink.values, color="#2a78d6", width=0.6)
axes[1].set_title("Revenue for each drink")

fig.tight_layout()
plt.show()
```

**Practice 7.** Make one figure with two charts. Put a histogram of `rating` on the left. Put a bar chart of the number of sales for each branch on the right.
