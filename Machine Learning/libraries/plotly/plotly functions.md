---
tags: [machine-learning, plotly]
---
plotly draws interactive charts. You can zoom, move and point at the data. In the course, it draws maps.

```python
import pandas as pd
import plotly.express as px

places = pd.DataFrame({"latitude": [40.7, 34.1], "longitude": [-74.0, -118.2],
                       "strikes": [300, 120]})
```

| Function | Main parameters | What it does | Example |
|---|---|---|---|
| `px.scatter_geo()` | `data_frame`, `lat`, `lon`, `size` | Draws points on a map. `size` makes a point larger for a larger value | `fig = px.scatter_geo(places, lat="latitude", lon="longitude", size="strikes")` |
| `fig.update_layout()` | `title_text`, `geo_scope` | Changes the title and the area of the map | `fig.update_layout(title_text="Strikes", geo_scope="usa")` |
| `fig.show()` | none necessary | Shows the chart | `fig.show()` |

**NOTE:** Too many points can break the map. Filter the rows or remove repeated locations first.
