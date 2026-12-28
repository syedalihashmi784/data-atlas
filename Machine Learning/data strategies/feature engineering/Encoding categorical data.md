---
tags: [machine-learning, data-strategies]
---
Categorical data puts values into a limited number of groups, for example occupation or type of mushroom. It usually uses words. Many models work better with numbers, so you change the categories to numbers (**encoding**).

## Two methods

![Label encoding and one-hot encoding|640](../../assets/categorical-encoding.png)

- **Label encoding:** each category gets its own number. The result is one column.
- **One-hot encoding:** each category gets its own column of 0 and 1. 1 means "yes" and 0 means "no". These columns are called **dummy variables**.

## Which one to use

| | Label encoding | One-hot encoding |
|---|---|---|
| **Number of categories** | Large | Small |
| **Order** | The categories have an order, for example age groups | The categories have no order, for example music genres |
| **Model** | Decision tree or random forest | A model that you use with dimensionality reduction, for example PCA |
| **Problem** | The model can see an order that is not real | It uses more data, and can cause problems in linear and logistic regression |

These are guidelines, not fixed rules. Make the decision for each dataset.

## Example: an order that is not real

You encode Blues as 1, EDM as 2 and Jazz as 4. A model can then think that Blues is closer to EDM than to Jazz. The numbers say this, but the music does not. One-hot encoding prevents this problem.

## Key points

- Numbers are easier to clean, join and group, and they use less storage space.
- Some models, for example decision trees, can work with categories as words. Do a check of your model before you encode.
