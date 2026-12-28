# data-atlas

My notes on data analysis and machine learning, made for [Obsidian](https://obsidian.md). Each dot in the graph is a note, and each color is a topic.

![Graph of the notes, with one color for each topic](images/graph-colors.png)

## Open the notes in Obsidian

1. Install [Obsidian](https://obsidian.md/download). It is free.
2. Clone this repository:

   ```bash
   git clone https://github.com/syedalihashmi784/data-atlas.git
   ```

   If you do not use Git, select **Code > Download ZIP** on this page and unzip the file.
3. In Obsidian, select **Open folder as vault** and select the `data-atlas` folder.
4. To see all the notes as a graph, press `Cmd+G` (Mac) or `Ctrl+G` (Windows and Linux). Zoom in to see the names.
5. To read the notes, start at `Machine Learning notes` in the `Machine Learning` folder.

The theme and the graph colors are already set in the `.obsidian` folder.

## How the project is structured

The graph follows the folders. The main note links to one overview for each topic. Each overview links to its notes.

![Graph with the name of each note](images/graph-with-names.png)

```text
data-atlas/
├── Machine Learning/
│   ├── Machine Learning notes.md   the main note, start here
│   ├── data strategies/            explore, clean, structure and validate data
│   ├── statistics/                 charts and outliers
│   ├── libraries/                  pandas, matplotlib, seaborn, numpy, plotly, scikit-learn
│   ├── labs/                       worked examples from the course
│   └── assets/                     images in the notes
├── images/                         images in this README
└── .obsidian/                      theme and graph colors
```

| Color | Topic |
|---|---|
| Red | The main note |
| Yellow | Data strategies |
| Blue | Statistics |
| Green | Libraries |
| Purple | Labs |

## Acknowledgements

These notes are my own summaries. They are based on the Google Advanced Data Analytics course. The labs use lightning strike data from NOAA. This is not an official course resource.

The theme is [Minimal](https://github.com/kepano/obsidian-minimal) by Steph Ango (MIT License).
