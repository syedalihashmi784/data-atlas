---
tags: [machine-learning, statistics, outliers]
---
This note shows how to find outliers, find their cause and handle them. The example uses the total lightning strikes in the USA for each year, from 1987 to 2020 (NOAA data).

```mermaid
flowchart LR
    A[1: Find the outliers] --> B[2: Find the cause]
    B --> C[3: Choose a strategy]
    C --> D[4: Compare before and after]
```

```python
import pandas as pd
import numpy as np
import seaborn as sns
import matplotlib.pyplot as plt
```

## 1. Find the outliers

### Make the numbers easy to read

```python
def readable_numbers(x):
    """Change a large number to short text, for example 3,000,000 to 3.0M."""
    if x >= 1e6:
        return "{:1.1f}M".format(x * 1e-6)
    return "{:1.0f}K".format(x * 1e-3)

df["number_of_strikes_readable"] = df["number_of_strikes"].apply(readable_numbers)
```

The text in `"""` is a **docstring**. It tells other people what the function does.

### Compare the mean and the median

```python
print(readable_numbers(np.mean(df["number_of_strikes"])))      # 26.8M
print(readable_numbers(np.median(df["number_of_strikes"])))    # 28.3M
```

The mean is less than the median. Thus some very low values possibly pull the mean down (**left skew**). Look for outliers on the left.

### Use the IQR rule

A value outside the two limits is an outlier.

**Example:** Q1 is 40 and Q3 is 60.

![IQR example|640](../../assets/outlier-iqr-example.png)

1. Find the IQR: 60 - 40 = 20.
2. Multiply it by 1.5: 1.5 × 20 = 30.
3. Subtract 30 from Q1: the lower limit is 10.
4. Add 30 to Q3: the upper limit is 90.

The lightning strike data uses the same rule:

![IQR limits|640](../../assets/outlier-iqr-limits.png)

```python
box = sns.boxplot(x=df["number_of_strikes"])           # shows two points on the left

percentile25 = df["number_of_strikes"].quantile(0.25)
percentile75 = df["number_of_strikes"].quantile(0.75)
iqr = percentile75 - percentile25

upper_limit = percentile75 + 1.5 * iqr                 # 47.4M
lower_limit = percentile25 - 1.5 * iqr                 # 8.6M

print(df[df["number_of_strikes"] < lower_limit])       # 2019 and 1987
```

### Show the outliers in red

```python
colors = np.where(df["number_of_strikes"] < lower_limit, "r", "b")

fig, ax = plt.subplots(figsize=(16, 8))
ax.scatter(df["year"], df["number_of_strikes"], c=colors)
ax.set_xlabel("Year")
ax.set_ylabel("Number of strikes")
ax.set_title("Number of lightning strikes by year")
ax.tick_params(axis="x", rotation=45)

for x, y in zip(df["year"], df["number_of_strikes"]):
    plt.text(x - 0.5, y + 500000, readable_numbers(y))  # a label above each point
plt.show()
```

![Strikes for each year|640](../../assets/lab-outliers-by-year.png)

## 2. Find the cause

Load the full data for each outlier year. Then add up the strikes for each month.

```python
df_2019["date"] = pd.to_datetime(df_2019["date"])
df_2019["month"] = df_2019["date"].dt.month
df_2019["month_txt"] = df_2019["date"].dt.month_name().str.slice(stop=3)

df_2019.groupby(["month", "month_txt"])["number_of_strikes"].sum().reset_index()
```

![Months with data|640](../../assets/outlier-months.png)

| Year | Cause | Decision |
|---|---|---|
| **2019** | Only December has data | Exclude it. Read the NOAA documents, or ask NOAA why the data is missing |
| **1987** | All 12 months have data, so the total is real | Keep it |

## 3. Choose a strategy

There are three main strategies. The correct one depends on the dataset.

```mermaid
flowchart TD
    A{Are you sure that it is an error?} -->|Yes, and the data is for a model| D[Delete]
    A -->|No, or the data is not for a model| B{What is the data for?}
    B -->|Only analysis, or a model that resists outliers| L[Leave]
    B -->|A different model, or the dataset is small| R[Reassign]
```

This diagram is a guide, not a fixed rule. Usually, you delete the least.

![Strategies for outliers|640](../../assets/outlier-options.png)

**CAUTION:** Delete and Reassign change the data. Do each one on a copy, and use only one of them.

### Delete

Keep only the rows between the two limits:

```python
mask = (df["number_of_strikes"] >= lower_limit) & (df["number_of_strikes"] <= upper_limit)
df_deleted = df[mask].copy()
```

This deletes the two years. To delete only 2019, use `df[df["year"] != 2019]`.

### Reassign: floor and ceiling

Values below the 10th percentile move up to it. Values above the 90th percentile move down to it.

```python
df_walls = df.copy()
tenth_percentile = np.percentile(df["number_of_strikes"], 10)       # 14.7M
ninetieth_percentile = np.percentile(df["number_of_strikes"], 90)   # 38.8M

df_walls["number_of_strikes"] = df["number_of_strikes"].apply(lambda x: (
    tenth_percentile if x < tenth_percentile
    else ninetieth_percentile if x > ninetieth_percentile
    else x))
```

**NOTE:** This also changes normal values. Here it changes eight years, but only two are outliers.

### Reassign: median

Find the median without the outliers. Then put it in the place of each outlier.

```python
df_median = df.copy()
median = np.median(df["number_of_strikes"][df["number_of_strikes"] >= lower_limit])   # 28.8M

df_median["number_of_strikes"] = np.where(df["number_of_strikes"] < lower_limit,
                                          median, df["number_of_strikes"])
```

This code changes only the low outliers. The data has no high outliers.

## 4. Compare before and after

![Mean and median|640](../../assets/outlier-mean-median.png)

Without the two outliers, the mean and the median are closer. Thus the distribution is more even. The mean moves more (1.4M) than the median (0.5M).
