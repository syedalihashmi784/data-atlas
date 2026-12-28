---
tags: [machine-learning, data-strategies]
---
Validation makes sure that the data is complete and correct before you use it. Do it when you get the data, and again after you change it.

```mermaid
flowchart LR
    A[Types] --> B[Empty cells] --> C[Missing rows] --> D[Possible values] --> E[Places] --> F{All correct?}
    F -->|Yes| G[Use the data]
    F -->|No| H[Find the cause]
```

## Checklist

| Check | Question | Why |
|---|---|---|
| **Types** | Is each column the correct type, for example dates as dates? | Other checks do not work on an incorrect type |
| **Empty cells** | How many cells are empty in each column? | Empty cells can change the results |
| **Missing rows** | Is the data there for the full period and for all the groups? | A missing row has no empty cell, so you do not see it |
| **Possible values** | Are the smallest and the largest values possible? | An impossible value shows an error |
| **Places** | Are the locations where you expect them? | A map quickly shows an incorrect location |
| **Row count** | Did you lose or repeat rows after you combined two tables? | An incorrect merge changes the totals |

If a check fails, use the process in the note "Cleaning strategies".
