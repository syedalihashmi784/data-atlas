---
tags: [machine-learning, data-strategies]
---
There are four main strategies for work with data: explore, clean, structure and feature engineering. Start with a question that you want to answer.

```mermaid
flowchart LR
    Q[Question] --> E[Explore]
    E --> C[Clean]
    C --> S[Structure]
    S --> F[Feature engineering]
    S -.->|New findings| E
```

| Strategy | Goal | What you do |
|---|---|---|
| **Explore** | Understand the data | Look at the size, the columns, the distributions, the outliers and the missing values |
| **Clean** | Trust the data | Correct duplicates, incorrect types, outliers and missing values |
| **Structure** | Organize the data to answer the question | Sort, extract, filter, slice, group and merge |
| **Feature engineering** | Make the columns more useful for a model | Select columns, transform values (for example, encode categories) and extract new columns |

**NOTE:** You need feature engineering only when you build a model. The order is not fixed. Each step can show you something new, so you go back and do a step again.

**Validate** the data during all the strategies, not only one time. If the data is not sufficient to answer the question, **join** more data.

## Notes

| Note | What it holds |
|---|---|
| [[Exploring data]] | The steps of exploratory data analysis (EDA) |
| [[Cleaning data overview]] | How to find and correct problems in the data |
| [[Structuring data]] | Six methods to put a dataset in order |
| [[Validating data overview]] | How to check the data, and when to add more data |
| [[Feature engineering overview]] | How to make better columns for a model |
