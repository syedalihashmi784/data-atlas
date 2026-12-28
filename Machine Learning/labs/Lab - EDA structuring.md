---
tags: [machine-learning, pandas, lab]
---
The lab uses lightning strike data from NOAA. One row is one location on one day.

| Step                   | Code                                                      | What it tells you                                  |
| ---------------------- | --------------------------------------------------------- | -------------------------------------------------- |
| 1. Convert the dates   | `df["date"] = pd.to_datetime(df["date"])`                 | You can now use `.dt`                              |
| 2. Look for duplicates | `df.drop_duplicates().shape`                              | If the shape is the same, there are no duplicates  |
| 3. Sort                | `df.sort_values(by="number_of_strikes", ascending=False)` | The days with the most strikes                     |
| 4. Count               | `df["center_point_geom"].value_counts()`                  | The number of days with lightning at each location |
| 5. Group               | `df.groupby("weekday")["number_of_strikes"].mean()`       | The mean strikes for each weekday                  |
| 6. Add more years      | `union_df = pd.concat([df, df_2], ignore_index=True)`     | One table for 2016 to 2018                         |

**Date parts:** `.dt.year`, `.dt.month`, `.dt.month_name()`, `.dt.day_name()` and `.dt.isocalendar().week`. Make the `weekday` column before step 5. Make `year` and `month_txt` (the month name) in `union_df` after step 6.

## Box plot for each weekday

```python
import seaborn as sns
sns.boxplot(data=df, x="weekday", y="number_of_strikes", order=weekday_order, showfliers=False)
```

**Result:** The median is the same each day. Saturday and Sunday have lower values. The chart is in the note "Box plot".

## Percent of the yearly total

```mermaid
flowchart LR
    A[Strikes for each month] --> C[Merge on year]
    B[Strikes for each year] --> C
    C --> D["month / year * 100"]
```

```python
by_month = union_df.groupby(["month_txt", "year"]).agg(strikes=("number_of_strikes", "sum")).reset_index()
by_year = union_df.groupby("year").agg(year_strikes=("number_of_strikes", "sum")).reset_index()

pct = by_month.merge(by_year, on="year")
pct["percent"] = pct["strikes"] / pct["year_strikes"] * 100
```

![Lab bar chart|480](../assets/lab-bar-chart-month.png)

**Result:** More than one third of the strikes in 2018 occurred in August.
