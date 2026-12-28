---
tags: [machine-learning, scikit-learn]
---
scikit-learn is the library for machine learning models. The course has used only its label encoder so far.

```python
from sklearn.preprocessing import LabelEncoder

encoder = LabelEncoder()
data = ["paris", "paris", "tokyo", "amsterdam"]
```

Do the steps in this order:

| Function | Main parameters | What it does | Example | Result |
|---|---|---|---|---|
| `encoder.fit()` | the categories | Learns the categories and sorts them | `encoder.fit(data)` | The encoder is ready |
| `encoder.classes_` | no parentheses | Shows the categories. The position is the code | `list(encoder.classes_)` | amsterdam, paris, tokyo |
| `encoder.transform()` | the categories | Changes categories to codes | `encoder.transform(data)` | 1, 1, 2, 0 |
| `encoder.inverse_transform()` | the codes | Changes codes back to categories | `encoder.inverse_transform([0, 2])` | amsterdam, tokyo |

**CAUTION:** For a model, use `LabelEncoder` only on the target (`y`), which is the value that the model predicts. Do not use it on the input columns.

The note "Encoding categorical data" explains label encoding.
