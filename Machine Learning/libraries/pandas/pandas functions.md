---
tags: [machine-learning, pandas]
---
A short list of the pandas functions in the course. The examples use two tables:

- A table of animals with the columns `animal`, `class`, `color` and `legs`.
- The practice data in the note "pandas basics" (`date`, `branch`, `drink`, `quantity`, `revenue`).

## Get and look at the data

| Function | Main parameters | What it does | Example |
|---|---|---|---|
| `pd.read_csv()` | file path | Reads a CSV file into a table | `pd.read_csv("file.csv")` |
| `pd.DataFrame()` | `data` | Makes a table | `pd.DataFrame({"name": ["Sara", "Omar"]})` |
| `df.head()`, `df.tail()` | `n` (default 5) | Shows the first or the last rows | `df.head(10)` |
| `df.shape` | no parentheses | Gives the number of rows and columns | `df.shape` |
| `df.dtypes` | no parentheses | Shows the type of each column | `df.dtypes` |
| `df.info()` | none necessary | Shows the column types and the non-missing counts | `df.info()` |
| `df.describe()` | `include` | Shows the count, the mean, the quartiles, the minimum and the maximum | `df.describe(include="all")` |

## Clean

| Function | Main parameters | What it does | Example |
|---|---|---|---|
| `df.isna()`, `df.isnull()` | none | Finds the missing values. Add `.sum()` to count them | `df.isna().sum()` |
| `df.notna()`, `df.notnull()` | none | Finds the values that are not missing | `df[df["legs"].notna()]` |
| `df.fillna()` | `value` | Fills the missing values | `df["legs"].fillna(0)` |
| `df.dropna()` | `subset`, `axis` | Removes the rows (`axis=0`) or the columns (`axis=1`) that have missing values | `df.dropna(subset=["legs"])` |
| `df.replace()` | old value, new value | Changes a value to a different value | `df.replace("Aves", "bird")` |
| `df.duplicated()` | `subset`, `keep` | Marks each duplicate row as `True` | `df.duplicated(subset=["class"], keep="last")` |
| `df.drop_duplicates()` | `subset`, `keep` | Removes duplicate rows | `df.drop_duplicates(subset=["class"])` |
| `df.astype()` | `dtype` | Changes the type of a column | `df["class"].astype("category")` |
| `df.copy()` | none necessary | Makes a copy, so that the original does not change | `df_new = df.copy()` |

- `isna()` and `isnull()` are the same function. `pd.isnull(df)` also gives the same result.
- `subset` sets the columns to compare. Without it, pandas compares the full rows.
- `keep` sets the copy that stays: `"first"` (default) or `"last"`. `keep=False` marks or removes all the copies.

## Select and filter

| Function | Main parameters | What it does | Example |
|---|---|---|---|
| `df[[columns]]` | list of column names | Extracts columns by name | `df[["animal", "legs"]]` |
| `df.select_dtypes()` | `include`, `exclude` | Extracts columns by data type | `df.select_dtypes(include="int64")` |
| `df[condition]` | a True/False condition | Filters the rows | `df[df["class"] == "Aves"]` |
| `isin()` | list of values | Finds the rows that have a value in the list | `df[df["class"].isin(["Aves", "Reptilia"])]` |
| `df.iloc[]` | row positions, column positions | Slices by position (the end is not included) | `df.iloc[5:10, 2:]` |
| `df.loc[]` | row labels or condition, column names | Slices by label (the end is included) | `df.loc[:, ["color", "class"]]` |

## Make and change columns

| Function | Main parameters | What it does | Example |
|---|---|---|---|
| `map()` | a dictionary | Changes each value to its pair in the dictionary | `df["class"].map({"Aves": "bird"})` |
| `apply()` | a function | Runs a function on each value of a column | `df["legs"].apply(lambda x: x * 2)` |
| `.str.slice()` | `start`, `stop` | Takes a part of the text | `df["animal"].str.slice(stop=3)` |

**NOTE:** `map()` gives `NaN` for a value that is not in the dictionary.

## Dates

| Function | Main parameters | What it does | Example |
|---|---|---|---|
| `pd.to_datetime()` | `arg`, `format` | Changes text to dates. Do this before you use `.dt` | `pd.to_datetime(df["date"])` |
| `.dt.year`, `.dt.month` | no parentheses | Gives the year or the month as a number | `df["date"].dt.month` |
| `.dt.month_name()`, `.dt.day_name()` | none necessary | Gives the name of the month or the day | `df["date"].dt.day_name()` |
| `.dt.isocalendar()` | none | Gives the year, the week and the day | `df["date"].dt.isocalendar().week` |
| `.dt.strftime()` | format text | Changes dates to text | `df["date"].dt.strftime("%Y-%m")` |
| `pd.date_range()` | `start`, `end` | Makes a list of all the dates in a period | `pd.date_range("2026-01-01", "2026-06-30")` |
| `.difference()` | a list of dates | Finds the dates that are not in the list | `pd.date_range("2026-01-01", "2026-06-30").difference(df["date"])` |

Format codes: `%Y` is the year (2026), `%m` is the month (01 to 12) and `%d` is the day (01 to 31).

## Calculate

| Function                      | Main parameters | What it does                                                                    | Example                        |
| ----------------------------- | --------------- | ------------------------------------------------------------------------------- | ------------------------------ |
| `sum()`, `mean()`, `median()` | none necessary  | Gives the total, the mean or the median                                         | `df["revenue"].mean()`         |
| `min()`, `max()`, `count()`   | none necessary  | Gives the smallest value, the largest value or the number of non-missing values | `df["revenue"].max()`          |
| `quantile()`                  | `q` (0 to 1)    | Gives the value at a percentile                                                 | `df["revenue"].quantile(0.25)` |
| `idxmax()`                    | none necessary  | Gives the row label of the largest value                                        | `df["revenue"].idxmax()`       |
| `round()`                     | `decimals`      | Rounds the numbers                                                              | `df["revenue"].round(1)`       |

## Sort, count and group

| Function | Main parameters | What it does | Example |
|---|---|---|---|
| `df.sort_values()` | `by`, `ascending` | Sorts the rows | `df.sort_values(by="legs", ascending=False)` |
| `value_counts()` | `normalize` | Counts each value in a column | `df["class"].value_counts()` |
| `df.groupby()` | `by` | Groups the rows | `df.groupby("class")["legs"].mean()` |
| `agg()` | new name = (column, calculation) | Does more than one calculation for each group | `df.groupby("class").agg(mean_legs=("legs", "mean"), rows=("legs", "count"))` |
| `reset_index()` | `drop` | Changes the index back to a normal column | `df.groupby("class")["legs"].sum().reset_index()` |
| `set_index()` | `keys` | Makes a column the index | `df.set_index("animal")` |

## Change the shape



| Function                          | Main parameters                         | What it does                                                                    | Example                                                                                                                               |
| --------------------------------- | --------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| ![[pandas-pivot.png]]`df.pivot()` | `index`, `columns`, `values`            | Makes a wide table. Each pair of `index` and `columns` must occur only one time | `totals.pivot(index="branch", columns="drink", values="revenue")`<br><br>`df.pivot(index='month', columns='year', values='strikes')`, |
| `df.pivot_table()`                | `index`, `columns`, `values`, `aggfunc` | Does the same, but a pair can repeat. `aggfunc` combines the values             | `df.pivot_table(index="branch", columns="drink", values="revenue", aggfunc="sum")`                                                    |

In the first example, `totals` has one row for each branch and drink:

```python
totals = df.groupby(["branch", "drink"])["revenue"].sum().reset_index()
```

## Categories to numbers

The note "Encoding categorical data" explains when to use each method.

| Function                            | Main parameters                   | What it does                                         | Example                                                                             |
| ----------------------------------- | --------------------------------- | ---------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `pd.qcut()`![[pandas-cut-qcut.png]] | `x`, `q`, `labels`                | Cuts numbers into `q` groups of about the same size  | `pd.qcut(df["revenue"], 4, labels=["Low", "Medium", "High", "Top"])`                |
| `pd.cut()`                          | `x`, `bins`, `labels`             | Cuts numbers into ranges of the same width           | `pd.cut(df["revenue"], 4, labels=["Low", "Medium", "High", "Top"])`                 |
| `pd.Categorical()`                  | `values`, `categories`, `ordered` | Makes categories in the order that you set           | `pd.Categorical(df["branch"], categories=["North", "South", "East"], ordered=True)` |
| `.cat.codes`                        | no parentheses                    | Label encoding: gives each category a number         | `df["class"].astype("category").cat.codes`                                          |
| `pd.get_dummies()`                  | `data`, `dtype`                   | One-hot encoding: makes one column for each category | `pd.get_dummies(df["class"], dtype=int)`                                            |


- `pd.qcut()` sets the limits so that each group has about the same number of rows. `pd.cut()` ignores the number of rows, so one large value can make very uneven groups.
- For `pd.cut()`, `bins` can also be a list of limits, for example `[0, 10, 20, 30]`.
- `.cat.codes` works only on a category column. The codes start at 0, and a missing value gets -1.
- `astype("category")` sorts text categories by the alphabet. To set the order, use `pd.Categorical()`.

## Combine

| Function | Main parameters | What it does | Example |
|---|---|---|---|
| `df.merge()` | `right`, `on`, `how` | Combines two tables on matching columns | `df1.merge(df2, on="animal", how="inner")` |
| `df.join()` | `other`, `on`, `how` | Combines tables on the index | `df1.join(df2.set_index("animal"), on="animal")` |
| `pd.concat()` | `objs`, `axis`, `ignore_index` | Stacks tables: `axis=0` adds rows, `axis=1` adds columns | `pd.concat([df1, df2], ignore_index=True)` |

- `how` sets the rows that stay: `"inner"`, `"left"`, `"right"` or `"outer"`.
- `ignore_index=True` numbers the rows again from 0.

## Find outliers with the IQR rule

This example uses the `revenue` column from the note "pandas basics".

```python
q1, q3 = df["revenue"].quantile([0.25, 0.75])
iqr = q3 - q1
outliers = df[(df["revenue"] < q1 - 1.5 * iqr) | (df["revenue"] > q3 + 1.5 * iqr)]
```
