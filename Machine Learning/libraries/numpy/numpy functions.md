---
tags: [machine-learning, numpy]
---
numpy does fast calculations on lists of numbers. pandas uses it for its columns. The examples use the practice data in the note "pandas basics".

```python
import numpy as np
```

## Calculate

| Function | Main parameters | What it does | Example |
|---|---|---|---|
| `np.mean()` | the values | Gives the mean | `np.mean(df["revenue"])` |
| `np.median()` | the values | Gives the median | `np.median(df["revenue"])` |
| `np.percentile()` | the values, `q` (0 to 100) | Gives the value at a percentile | `np.percentile(df["revenue"], 90)` |

**NOTE:** `np.percentile()` uses 0 to 100, but `quantile()` in pandas uses 0 to 1.

## Conditions and missing values

| Function | Main parameters | What it does | Example |
|---|---|---|---|
| `np.where()` | condition, value if true, value if false | Chooses one of two values for each row | `np.where(df["revenue"] < 5, "r", "b")` |
| `np.nan` | no parentheses | Is a missing value | `df["rating"].replace(5, np.nan)` |

## Random numbers

These functions make practice data.

| Function | Main parameters | What it does | Example |
|---|---|---|---|
| `np.random.default_rng()` | `seed` | Makes a random generator. The same seed gives the same numbers | `rng = np.random.default_rng(42)` |
| `rng.choice()` | list, `size`, `p` | Takes random values from a list. `p` sets the probability of each value | `rng.choice(["North", "South"], 10, p=[0.7, 0.3])` |
| `rng.integers()` | `low`, `high`, `size` | Makes random whole numbers (`high` is not included) | `rng.integers(1, 6, 10)` |
