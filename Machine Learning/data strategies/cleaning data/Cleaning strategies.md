---
tags: [machine-learning, data-strategies]
---
This is a general process to find and correct problems in a dataset. The main rule: do not correct a problem before you know its cause.

## The process

```mermaid
flowchart TD
    A[1: Say what you expect] --> B[2: Compare the data with it]
    B --> C{Is there a difference?}
    C -->|No| G[Use the data]
    C -->|Yes| D[3: Isolate the problem rows]
    D --> E[4: Draw them and find the cause]
    E --> F[5: Decide what to do]
    F --> H[6: Measure the effect and record it]
    H --> B
```

| Step | What you do | Why |
|---|---|---|
| **1. Expect** | Write what complete and correct data looks like: the number of rows, the dates, the types and the ranges | You can see a gap only if you know what must be there |
| **2. Compare** | Do a check of the data against each expectation | Quick checks show you where to look |
| **3. Isolate** | Put the problem rows in a separate table | A pattern is easier to see, and the original data does not change |
| **4. Find the cause** | Draw the rows on a chart or a map. Get more detail if necessary | The same problem can have different causes |
| **5. Decide** | Choose an action that agrees with the cause | An incorrect action can remove real data |
| **6. Measure** | Compare the results before and after | You know how much your choice changed the results |

You do not always use all the steps. For example, if the cause shows that a gap is normal, you can stop at step 5.

## The cause sets the action

```mermaid
flowchart LR
    P[Problem] --> M[Missing value]
    P --> O[Outlier]
    M -->|The value cannot exist| M1[Keep the gap and explain it]
    M -->|The value must exist| M2[Ask the data owner]
    M -->|Nobody can supply it| M3[Delete, label or impute]
    O -->|The data is incomplete or incorrect| O1[Correct it or exclude it]
    O -->|The value is real| O2[Keep it and tell the reader]
    O -->|The cause is not known| O3[Do not assume that it is an error]
```

The note "Cleaning data" tells you when to delete, label or impute.

## Two types of missing data

| Type | What you see | How to find it |
|---|---|---|
| **Missing value** | The row is there, but a cell is empty | Count the empty cells |
| **Missing row** | Nothing, because the full row is not there | Compare with a full list, for example all the dates in a year |

The note "Validating data" has a checklist to find problems.
