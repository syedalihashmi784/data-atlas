# data-atlas

My notes on data analysis and machine learning, made for [Obsidian](https://obsidian.md). Each dot in the graph is a note, and each color is a topic.

<img src="images/graph-colors.png" alt="Graph of the notes, with one color for each topic" width="420">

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

The graph colors are already set in the `.obsidian` folder.

## How the project is structured

The graph follows the folders. The main note links to one overview for each topic. Each overview links to its notes.

<img src="images/graph-with-names.png" alt="Graph with the name of each note" width="520">

Select the picture to see it in full size.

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
└── .obsidian/                      Obsidian settings and graph colors
```

| Color | Topic |
|---|---|
| Red | The main note |
| Yellow | Data strategies |
| Blue | Statistics |
| Green | Libraries |
| Purple | Labs |

## How to learn from this repo

Focus on **statistics** and **data strategies** to understand what to do and why. You don't need to know all of the libraries, and you don't need to memorize code. Look up each function in the library cheat sheets when you need it, for example `libraries/pandas/pandas functions`.

## Acknowledgements

These notes are my own summaries. They are based on the Google Advanced Data Analytics course. The labs use lightning strike data from NOAA. This is not an official course resource.
