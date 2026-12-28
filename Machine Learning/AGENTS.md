# Machine Learning

## About
Notes for the Google Advanced Data Analytics course.

## Now
- The hub note is `Machine Learning notes`. It links to the level 1 indexes. See Graph layout.
- `data strategies`: the ways to work with a dataset (`Data strategies overview`, `Exploring data`, `Structuring data`). Its folder `cleaning data` has `Cleaning data` (the problems and the options) and `Cleaning strategies` (the process). Its folder `validating data` has `Input validation` (what, why and PACE), `Validating data` (the checklist) and `Joining data` (when to add data, and what to check first). Its folder `feature engineering` has `Encoding categorical data` (label and one-hot encoding).
- `statistics`: one note for each concept (`Choose a chart`, `Histogram`, `Box plot`, `Scatter plot`). Its folder `outliers` has `Outliers` (the types) and `Outlier strategies` (find, investigate and handle outliers, with code).
- `libraries`: one folder for each Python library.
  - `pandas`: `pandas basics` (lessons and practice) and `pandas functions` (tables).
  - `matplotlib`: `matplotlib basics` (lessons and practice) and `matplotlib functions` (tables).
  - `seaborn`, `numpy`, `plotly`, `scikit-learn`: one functions note each (tables).
- `labs`: one note for each course lab (`Lab - EDA structuring`, `Lab - Dealing with missing data`, `Lab - Categorical data`).
- The examples in the basics notes and in the matplotlib, seaborn and numpy functions notes use the practice data at the top of `pandas basics`.

## Graph layout
The graph shows the folder levels: `Machine Learning notes` > level 1 index > level 2 index > note. Keep it this way.

| Level 1 folder | Its index | Level 2 folders, each with its own index |
|---|---|---|
| `data strategies` | `Data strategies overview` | `cleaning data`, `validating data`, `feature engineering` |
| `statistics` | `Statistics overview` | `outliers` |
| `libraries` | `Libraries overview` | `pandas`, `matplotlib`, `seaborn`, `numpy`, `plotly`, `scikit-learn` |
| `labs` | `Labs overview` | None |

- The name of an index is the folder name and `overview`, for example `Cleaning data overview` or `pandas overview`. Save it in its folder.
- `Machine Learning notes` links only to the level 1 indexes. A level 1 index links to the notes directly in its folder and to its level 2 indexes. A level 2 index links to the notes in its folder.
- When you save a note, add one row for it to the index of the folder that holds it, in the same commit. Do not also add it to a higher index.
- If you make a new level 1 or level 2 folder, make its index, even for one note. Link it from the index one level up, and update the table above.
- Do not make an index for a folder below level 2. Link its notes from the level 2 index. If such a folder gets much bigger (more than about 10 notes), tell the user and suggest an index for it.
- Each index has one table for its links, with the columns `Note` and `What it holds`. Do not use bullet lists of links.
- Each note has exactly one parent. A normal note has no links to other notes, and no link back up. Write the name as plain text.

## Decisions
- The functions notes cover all the functions in the notes and labs so far. When a new lesson uses a new function, add it to the note of its library.
- Teach and write in simple English. Keep the notes very concise.
- `data strategies` and `statistics` are theory only: no code, functions or labs. Exception: `statistics/outliers` keeps theory, strategies and code together. Put a strategy or a process, in `data strategies`. If it is about how to clean data, put it in the folder `cleaning data`. If it is about how to validate or join data, put it in the folder `validating data`. If it is about how to make better columns for a model, put it in the folder `feature engineering`, with no subfolders. Put a concept in `statistics`, in its own note. Put a function in the functions note of its library, in `libraries/<library>`. Put a lab in its own note in `labs`, with a title that starts with `Lab - `. Do not add new material to the basics notes.
