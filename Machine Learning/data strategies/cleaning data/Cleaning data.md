---
tags: [machine-learning, data-strategies]
---
Cleaning finds and corrects problems in a dataset, so that you can trust the results.

## Common problems

| Problem | What to do |
|---|---|
| Duplicates | Drop them or keep them (see below) |
| Incorrect types, for example dates as text | Convert them |
| Outliers | Find the cause before you remove them |
| Missing values | Use one of the four strategies below |

## Duplicates

Duplicates are repeated values or rows. Find them first. Then decide if you must remove them (**deduplication**).

| Strategy | When to use it | Example |
|---|---|---|
| **Drop** | The copies are mistakes, or they distort the results | The same house is in the list two times |
| **Keep** | The repeated values are real | An athlete throws the same distance two times |

## Missing data

Missing data is a value that was not stored (`N/A`, `NaN` or blank). It is not the same as zero. The cause can be a technical error or a person who did not enter the value.

| Strategy | What you do | When to use it |
|---|---|---|
| **Request** | Ask the data owner for the values | The owner can supply them |
| **Delete** | Remove the rows or the columns | Only a small quantity is missing |
| **New category** | Label the values as "Missing" | The data is categorical |
| **Impute** | Fill with an estimate, for example the mean or the median | The data is numeric, and an estimate is acceptable |

## Before you choose

- Find how much data is missing, and why.
- Make sure that your choice does not skew the results or misrepresent the population.
- Tell the stakeholders what you did.

The code is in the note "pandas functions".
