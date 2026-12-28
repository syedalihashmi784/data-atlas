---
tags: [machine-learning, statistics]
---
An outlier is a value that is far from the other values, or that does not follow the general pattern.

## Types

![Types of outliers|640](../../assets/outlier-types.png)

The numbers in the diagrams are examples.

| Type | What it is | What to do |
|---|---|---|
| **Global** | One value that is far from all the others. It can be a typing error | Usually, remove it before you build a model |
| **Contextual** | A value that is normal in one condition, but not in another. It is common in time-series data | Compare it with the same time or category |
| **Collective** | A group of abnormal values that follow a similar pattern, away from the other values | Look for one shared cause, for example a local event |

## Find outliers

- **Line graph or bar chart:** a sudden peak or drop.
- **Box plot:** the points beyond the whiskers.
- **Histogram:** a bar that is far from the other bars.
- **IQR rule:** a value below Q1 - 1.5 × IQR or above Q3 + 1.5 × IQR.

## Key points

- An outlier can be an error or a real value. Find the cause before you remove it.
- Outliers move the mean more than the median. They can also skew a model.
- Do not remove an outlier only to get a better result. Ask: "Does this change the story of the data?"

## Example: a drop in sales

The sales of a popular item are very low for one month. It looks like a typing error, but the cause is real: top salespeople were on leave, and a new product took the attention. If you delete the month, the managers cannot prevent the next drop.
