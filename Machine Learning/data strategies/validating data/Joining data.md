---
tags: [machine-learning, data-strategies]
---
Joining adds values from other datasets to your data. Use it when your data is not sufficient to answer the business question.

```mermaid
flowchart LR
    A{Is the data sufficient?} -->|Yes| B[Continue the analysis]
    A -->|No| C[Find more data]
    C --> D[Validate the new data]
    D --> E[Join]
    E --> F[Validate the result]
    F --> A
```

**Think of a chef:** the chef has too few vegetables and buys more. The new vegetables must match the first ones, or the dish changes.

## Before you join

Make sure that the two datasets agree:

- **Format:** for example, the dates are all month, day, year.
- **Data type:** for example, the dates are not text in one dataset.
- **Meaning:** for example, the revenue is in the same unit.

The course treats joining and merging as different practices. Merging is a structuring method. The note "Structuring data" tells you how to combine tables safely.
