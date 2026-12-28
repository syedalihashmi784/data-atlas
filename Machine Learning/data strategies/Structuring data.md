---
tags: [machine-learning, data-strategies]
---
Structuring puts a dataset in order, so that you can analyze it.

## Six methods

| Method | What it does | Example |
|---|---|---|
| **Sort** | Puts the rows in a meaningful order | Tail length, ascending or descending |
| **Extract** | Takes specific columns | Volume and tail length |
| **Filter** | Keeps the rows that meet a condition | Tails shorter than 1 meter |
| **Slice** | Takes a smaller part of the rows, the columns, or both | Body length for one region |
| **Group** | Puts the rows into categories, then summarizes them | Average tails and long tails |
| **Merge** | Combines datasets with a matching column | Two tables that share `animal` |

The functions are in the note "pandas functions".

## Diagrams

**Sort**

![Sort|300](../assets/structuring-sort.png)

**Extract**

![Extract|450](../assets/structuring-extract.png)

**Filter**

![Filter|450](../assets/structuring-filter.png)

**Merge**

![Merge|450](../assets/structuring-merge.png)

## Combine tables safely

```mermaid
flowchart LR
    A[Choose the matching columns] --> B[Keep all rows of the main table]
    B --> C[Count the rows with no match]
    C --> D[Find out why they have no match]
```

- **Choose the matching columns:** together, they must identify one row, for example the date and the location. If they do not, the merge can repeat rows.
- **Keep all rows of the main table:** no data is lost, and the gaps become visible.
- **Count the rows:** compare the number of rows before and after the merge.

## Turn numbers into categories

```mermaid
flowchart LR
    A[Many different numbers] --> B["Levels: low, medium, high"]
    B --> C["Codes: 0, 1, 2"]
    C --> D[Chart or model]
```

- **Why:** a small number of levels is easy to compare, and a chart or a model can use the codes.
- **Order:** give the codes in the order of the levels. If the categories have no order, use one yes/no column for each category.
- **Limit:** you lose detail. Two different numbers can be in the same level, so keep the original column.
