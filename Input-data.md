AnDi-J takes as input `.csv` files containing the trajectories of a given experiment. To ease integration with existing tools, the expected `.csv` must follow the standard layout of a [TrackMate](https://imagej.net/plugins/trackmate/) output: a header row, three further description/units rows, then one
row per spot. The required columns are:

| Column | Meaning |
|---|---|
| `TRACK_ID` | trajectory identifier |
| `POSITION_X`, `POSITION_Y` | spot coordinates |
| `FRAME` | frame index |
| `POSITION_T` | time (used to estimate the frame interval) |

Spots are grouped by `TRACK_ID` and sorted by frame; gaps in `FRAME` are handled
where relevant (e.g. MSD and eMSD lookups are gap-aware).

> **Generating test data.** [Here](https://github.com/gorkamunoz/andi_fiji/tree/main/pythons_helpers) we provide scripts that use Python and the [`andi_datasets`](https://github.com/AnDiChallenge/andi_datasets) library to produce example test `csv` files.

---

## The Data Manager

The Data Manager is the same for both Trajectory Analysis and Trajectory Segmentation, although each opens in its own window.

- **Load as Separate / Merge** — whether the chosen files are merged into a single experiment for analysis or loaded as separate ones. Only applies if more than one file is selected.
- **Choose Files…** — choose the CSV files (multi-select allowed).
- **Tag** — the name by which the experiment will be tagged in the analysis. If left blank, the tag is set to the file name.
- **Cut length** — per-file trajectory-length filter: trajectories shorter than
  *N* are dropped, longer ones are truncated to the first *N* points.
- The table shows, per file: colour, tag, file name, number of trajectories,
  min/max trajectory length, and cut length.
  > **Note**: Tag and cut length are editable!
- **Perform Analysis** — assembles the experiments and opens the analysis window.
  In the Segmentation command this first runs the ML models for segmentation (with a progress bar over the number of trajectories).

The Data Manager can be accessed at any time during analysis, allowing you to add or remove experiments at will.

> **Example:** below we have loaded test experiments. The first three experiments were loaded as separate ones. Then, the same three experiments were loaded as a merged experiment, with a cut length of 10. The latter will appear as a single experiment in the analysis.

![Data Manager window](images/data_manager.png)