---
tags: [machine-learning, data-strategies]
---
Input validation is a careful check that the data is complete, free of errors and of high quality. It is one of the six practices of EDA, and you do it again and again.

```mermaid
flowchart TD
    V((Validate))
    V <--> A[Discover]
    V <--> B[Structure]
    V <--> C[Clean]
    V <--> D[Join]
    V <--> E[Present]
```

**Think of a chef:** the chef checks the vegetables at the market, at home and again before cooking. Do the same with your data.

## Why

- Business decisions are more accurate.
- Models make better predictions.
- You prevent crashes and code problems later.

## Questions to ask

| Question | Problem example |
|---|---|
| Do all the entries have the same **format**? | Some ages are one number (23), and others are a range (18 to 35) |
| Do all the entries use the same **scale**? | Some values are in thousands of euros, and others are in millions |
| Do all the entries have the same **data type**? | Some dates are stored as dates, and others are stored as text |

No two datasets are the same, so there is no fixed process. Use your own logic and experience. The note "Validating data" has the full checklist.

## Validation in PACE

Validation is mainly in the **Analyze** phase, but use it in all four phases (Plan, Analyze, Construct, Execute). Your checks must agree with the plan.

**Example:** the plan is to find the most profitable week of a month. Make sure that you grouped the revenue by week, and not by day or month.

## Peer review

Ask a colleague or a manager to review the data. A review helps you find bias, stay ethical and follow the plan.
