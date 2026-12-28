---
tags: [pandas]
---
Basic pandas in one place. Run the practice data first. Then do the sections in order.

## Practice data

Run this first. It makes the table `df` that the examples use.

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

rng = np.random.default_rng(42)
n = 200
price_list = {"Latte": 4.5, "Espresso": 3.0, "Tea": 2.5, "Mocha": 5.0}

df = pd.DataFrame({
    "date": rng.choice(pd.date_range("2026-01-01", "2026-06-30").strftime("%Y-%m-%d"), n),
    "branch": rng.choice(["North", "South", "East"], n, p=[0.5, 0.3, 0.2]),
    "drink": rng.choice(list(price_list), n),
    "quantity": rng.integers(1, 6, n),
    "rating": rng.integers(1, 6, n).astype(float),
})
df["price"] = df["drink"].map(price_list)
df.loc[[5, 20, 77, 130], "rating"] = np.nan        # missing values
df = pd.concat([df, df.iloc[[0, 1]]], ignore_index=True)  # duplicate rows
```

Then run the steps in the "Clean the data" section before the group and chart examples.

## Look at the data first

Do this each time you get new data. In the course, this is the start of exploratory data analysis (EDA).

| Code | What it shows |
|---|---|
| `df.head()` | The first 5 rows |
| `df.shape` | The number of rows and columns |
| `df.info()` | The column types and the counts of non-missing values |
| `df.describe()` | The mean, the minimum, the maximum and the quartiles |

To read a real file, use `df = pd.read_csv("file.csv")`.

```python
print(df.shape)
df.head()
```

```python
df.info()
```

```python
df.describe()
```

**Practice 1.** Show the last 3 rows. Then count how many times each branch occurs. (Hint: `value_counts`)

## Select columns and rows

- `df["drink"]` gives one column as a Series.
- `df[["drink", "price"]]` gives two columns as a DataFrame.
- `df.loc[row label, column name]` selects by **label**.
- `df.iloc[row position, column position]` selects by **position**.

**NOTE:** `loc[0:2]` includes row 2. `iloc[0:2]` does not include row 2.

```python
df.loc[0:2, ["drink", "price"]]
```

```python
df.iloc[0:2, 0:3]
```

## Filter rows

A condition gives `True` or `False` for each row. The table keeps the rows that are `True`.

Use `&` for "and", `|` for "or", and `~` for "not". Put each condition in parentheses.

```python
mask = (df["branch"] == "North") & (df["quantity"] >= 4)
df[mask].head()
```

```python
df[df["drink"].isin(["Latte", "Mocha"])].head(3)
```

**Practice 2.** Find the sales of Tea that have a rating of 5. How many rows are there?

## Clean the data

Three problems are common: duplicate rows, missing values and incorrect types.
In `df`, the dates are text, some ratings are missing, and three rows are duplicates.

```python
print("Duplicate rows:", df.duplicated().sum())
df.isna().sum()
```

```python
df = df.drop_duplicates()
df["date"] = pd.to_datetime(df["date"])
df["rating"] = df["rating"].fillna(df["rating"].median())
df["revenue"] = df["quantity"] * df["price"]

print("Duplicate rows:", df.duplicated().sum())
print("Missing ratings:", df["rating"].isna().sum())
df.dtypes
```

**NOTE:**
- `fillna` puts a value in the empty cells. `dropna` removes the rows that have empty cells.
- Think before you fill or drop. Each choice can change your result.
- Most methods return a new table. Save the result: `df = df.drop_duplicates()`.

## Make new columns

The cell above made `revenue` from two columns. pandas does the calculation for all rows at the same time, so a loop is not necessary.

For dates, use `.dt`. For text, use `.str`.

```python
df["month"] = df["date"].dt.month
df["is_large"] = df["quantity"] >= 4
df[["date", "month", "quantity", "is_large", "revenue"]].head()
```

**Practice 3.** Make a column `weekday` that contains the name of the day. (Hint: `.dt.day_name()`)

## Sort

Use `sort_values`. The default order is from small to large.

```python
df.sort_values("revenue", ascending=False).head()
```

## Group and summarize

`groupby` has three steps:

1. **Split** the rows into groups.
2. **Apply** a calculation to each group.
3. **Combine** the results into one table.

```python
df.groupby("branch")["revenue"].sum()
```

```python
df.groupby("branch").agg(
    total_revenue=("revenue", "sum"),
    mean_rating=("rating", "mean"),
    sales=("revenue", "count"),
).round(2)
```

A **pivot table** groups by two columns. One goes in the rows and the other goes in the columns.

```python
df.pivot_table(values="revenue", index="drink", columns="branch", aggfunc="sum")
```

**Practice 4.** Find the mean quantity for each drink. Sort the result from large to small.

## Join tables

- `merge` joins two tables **side by side** with a shared column.
- `concat` puts tables **on top of each other**.

| `how=` | Rows that it keeps |
|---|---|
| `"inner"` | Only the rows that match in both tables (default) |
| `"left"` | All rows of the left table |
| `"right"` | All rows of the right table |
| `"outer"` | All rows of both tables |

```python
managers = pd.DataFrame({"branch": ["North", "South", "West"],
                         "manager": ["Sara", "Omar", "Lina"]})
branches = pd.DataFrame({"branch": ["North", "South", "East"]})

branches.merge(managers, on="branch", how="left")
```

East has no manager in the second table, so the result shows a missing value.

**Practice 5.** Do the same merge with `how="inner"` and then with `how="outer"`. How many rows does each result have? Say your answer before you run the code.
