---
tags: [machine-learning, pandas, lab]
---
The lab uses lightning strike data from NOAA. It has four parts: missing data, outliers, label encoding and input validation.

## 1. Missing data

The first table has 717,530 rows. The second table adds the zip code, the city and the state, but it has only 323,700 rows.

```mermaid
flowchart LR
    A[Table 1: all strikes] --> C[Left join on date and location]
    B[Table 2: zip code, city, state] --> C
    C --> D[Keep the rows with no state]
    D --> E[Show them on a map]
```

| Step | Code | What it tells you |
|---|---|---|
| 1. Join | `df_joined = df.merge(df_zip, how="left", on=["date", "center_point_geom"])` | All rows of table 1 stay. Rows with no match get `NaN` |
| 2. Count | `df_joined.info()` | The non-missing values in each column |
| 3. Isolate | `df_null_geo = df_joined[pd.isnull(df_joined["state_code"])]` | The 393,830 rows with no state |

Then find the total strikes at each location, and draw the map:

```python
import plotly.express as px

top_missing = (df_null_geo[["latitude", "longitude", "number_of_strikes_x"]]
               .groupby(["latitude", "longitude"]).sum()
               .sort_values("number_of_strikes_x", ascending=False)
               .reset_index())

fig = px.scatter_geo(top_missing[top_missing["number_of_strikes_x"] >= 300],
                     lat="latitude", lon="longitude", size="number_of_strikes_x")
fig.update_layout(title_text="Missing data", geo_scope="usa")
fig.show()
```

- `>= 300` keeps only the locations with many strikes. Too many points can break the map.
- `geo_scope="usa"` shows only the USA.

**NOTE:** The two tables have a `number_of_strikes` column that is not a key. Thus pandas adds `_x` (left table) and `_y` (right table) to the names.

**Result:** Most of the rows are over water or outside the USA, so they have no US zip code. Some are in the USA. Ask the data owner about those rows.

### Merge types

`how` sets the rows that stay. The lab shows this with two tables of planets.

![Merge types|640](../assets/lab-merge-types.png)

| `how` | Rows that stay | Rows in the lab example |
|---|---|---|
| `"left"` | All rows of the left table | 8 |
| `"right"` | All rows of the right table | 5 |
| `"inner"` | Only the rows that are in both tables | 3 |
| `"outer"` | All rows of both tables | 10 |

Part 1 uses `"left"`, so that no strikes are lost and the gaps show as `NaN`.

## 2. Outliers

The table has the total strikes for each year, from 1987 to 2020. First, make the numbers easy to read, for example 3,000,000 as 3.0M:

```python
def readable_numbers(x):
    if x >= 1e6:
        return "{:1.1f}M".format(x * 1e-6)
    return "{:1.0f}K".format(x * 1e-3)

df["number_of_strikes_readable"] = df["number_of_strikes"].apply(readable_numbers)
```

`apply()` runs the function on each value. Then use the IQR rule to find the outliers:

```python
q1 = df["number_of_strikes"].quantile(0.25)
q3 = df["number_of_strikes"].quantile(0.75)
iqr = q3 - q1
lower_limit = q1 - 1.5 * iqr                          # 8.6M

df[df["number_of_strikes"] < lower_limit]             # 2019 and 1987
colors = np.where(df["number_of_strikes"] < lower_limit, "r", "b")
```

![Strikes for each year|640](../assets/lab-outliers-by-year.png)

To find the cause, load the full data for each of the two years. Then group it by month:

```python
df_2019["date"] = pd.to_datetime(df_2019["date"])
df_2019["month"] = df_2019["date"].dt.month
df_2019["month_txt"] = df_2019["date"].dt.month_name().str.slice(stop=3)

df_2019.groupby(["month", "month_txt"])["number_of_strikes"].sum().reset_index()
```

Do the same for 1987.

```mermaid
flowchart LR
    O[Outlier year] --> Q{Does it have all 12 months?}
    Q -->|"No: 2019 has only December"| M[Missing data: exclude the year]
    Q -->|"Yes: 1987"| R[Complete data: do not treat it like 2019]
```

| | Mean | Median |
|---|---|---|
| With the outliers | 26.8M | 28.3M |
| Without the two outliers | 28.2M | 28.8M |

`df[df["number_of_strikes"] >= lower_limit]` removes the outliers.

**Result:** The outliers move the mean more than the median.

## 3. Label encoding

Label encoding changes categories to numbers. Here, each month from 2016 to 2018 gets a strike level.

```mermaid
flowchart LR
    A[Strikes for each month] -->|pd.qcut| B[Mild, Scattered, Heavy, Severe]
    B -->|.cat.codes| C[0, 1, 2, 3]
    C -->|pivot| D[Years as rows, months as columns]
    D -->|sns.heatmap| E[Heatmap]
```

First, make one row for each month of each year:

```python
months = ["Jan", "Feb", "Mar", "Apr", "May", "Jun",
          "Jul", "Aug", "Sep", "Oct", "Nov", "Dec"]

df["date"] = pd.to_datetime(df["date"])
df["month"] = df["date"].dt.month_name().str.slice(stop=3)
df["month"] = pd.Categorical(df["month"], categories=months, ordered=True)
df["year"] = df["date"].dt.strftime("%Y")

df_by_month = df.groupby(["year", "month"]).sum(numeric_only=True).reset_index()
```

`pd.Categorical()` keeps the months in order from January to December. Without it, pandas sorts them by the alphabet.

| Step | Code | What it does |
|---|---|---|
| 1. Make the levels | `df_by_month["strike_level"] = pd.qcut(df_by_month["number_of_strikes"], 4, labels=["Mild", "Scattered", "Heavy", "Severe"])` | Puts the values in four groups of equal size |
| 2. Get the numbers | `df_by_month["strike_level_code"] = df_by_month["strike_level"].cat.codes` | Gives each level a number from 0 to 3 |
| 3. Change the shape | `df_by_month_plot = df_by_month.pivot(index="year", columns="month", values="strike_level_code")` | Makes the table for the heatmap |
| 4. Draw | `sns.heatmap(df_by_month_plot, cmap="Blues")` | A darker color is a higher level |

`pd.get_dummies(df_by_month["strike_level"])` is a different method. It makes one column for each level, which is useful for a model. It does not change the table unless you save the result.

![Strike level heatmap](../assets/lab-strike-level-heatmap.png)

**Result:** In all three years, the most strikes occur in the summer.

## 4. Input validation

Input validation makes sure that the data is complete and correct. This part uses the data for 2018.

| Check | Code | Result |
|---|---|---|
| Types | `df.dtypes` | `date` is text, so convert it with `pd.to_datetime()` |
| Missing values | `df.isnull().sum()` | None |
| Ranges | `df.describe(include="all")` | Only 357 different dates, but 2018 has 365 days |
| Missing dates | `pd.date_range(start="2018-01-01", end="2018-12-31").difference(df["date"])` | Eight dates in June, September and December |
| Number of strikes | `sns.boxplot(y=df["number_of_strikes"], showfliers=False)` | Half of the values are between 2 and 12 |
| Locations | `df[["latitude", "longitude"]].drop_duplicates()`, then `px.scatter_geo()` | The USA, Canada, Mexico and the Caribbean |

**Missing dates:** `isnull()` finds only empty cells. It cannot find a day that has no row, so compare the dates with a full calendar.

![Missing dates|640](../assets/lab-missing-dates.png)

**Number of strikes:** With all the values, the outliers (up to 2,211) make the box too small to read. `showfliers=False` hides them, but it does not delete them.

![Box plot with and without outliers|640](../assets/lab-box-plot-showfliers.png)

**Locations:** `drop_duplicates()` keeps each location one time. Thus the map has fewer points to draw.
