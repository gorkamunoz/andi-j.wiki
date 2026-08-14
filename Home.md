**AnDi Fiji** is a [Fiji](https://fiji.sc/)/ImageJ plugin for **anomalous‑diffusion analysis of single‑particle tracking (SPT) data**. Given input trajectories, it provides state-of-the-art machinery to analyze them, combining statistical  and machine learning (ML) analysis. The plugin works at two scales: from single trajectory analysis, returning properties for each of the input trajectories to "*per-frame*" predictions, allowing for a fine grained analysis and the segmentation of trajectories with expected diffusion changes.

> This page is the project documentation, written to be published as the GitHub
> **Wiki Home** page. See [Publishing this documentation](#publishing-this-documentation)
> at the bottom for how to push it, and [Screenshots to capture](#screenshots-to-capture)
> for the figures still to be added.

---

## Contents

- [Overview](#overview)
- [Installation](#installation)
- [Input data](#input-data)
- [The Data Manager](#the-data-manager)
- [Trajectory Analysis](Trajectory-Analysis)
  - [tMSD Visualization](Trajectory-Analysis#tmsd-visualization)
  - [Diffusion coefficient](Trajectory-Analysis#diffusion-coefficient)
  - [Anomalous exponent](Trajectory-Analysis#anomalous-exponent)
  - [D vs α](Trajectory-Analysis#d-vs-α)
  - [Diffusion Model](Trajectory-Analysis#diffusion-model)
  - [Turning Angles](Trajectory-Analysis#turning-angles)
  - [PSD](Trajectory-Analysis#psd)
- [Trajectory Segmentation](Trajectory-Segmentation#trajectory-segmentation)
  - [Visualization](Trajectory-Segmentation#visualization)
  - [D vs α (density)](Trajectory-Segmentation#d-vs-α-density)
  - [Segment Stats](Trajectory-Segmentation#segment-stats)
- [Methods and definitions](#methods-and-definitions)
- [Machine‑learning models](#ML-Models)
- [Saved output files](#saved-output-files)


---

## Overview

AnDi Fiji is organised around two menu commands under **`Plugins ▸ AnDi`**:

| Command | Purpose |
|---|---|
| [**Trajectory Analysis**](Trajectory-Analysis) | Per‑trajectory observables: mean square displacement (MSD) analysis, diffusion coefficient *D*, anomalous exponent *α*, the *D*–*α* plane, diffusion‑model classification, and turning angles. |
| [**Trajectory Segmentation**](Trajectory-Segmentation) | Per‑frame predictions of *α* and *D* along each trajectory (STEP models) and change‑point detection that splits a trajectory into homogeneous segments. |

Both commands share the same **Data Manager** for loading and grouping data, and
both can analyse several experiments (conditions) at once, each with its own
colour, overlaid for comparison.

---

## Installation

**Requirements:** Fiji / ImageJ with Java 8+.

1. Build or download the plugin JAR `andi-fiji-0.0.2.jar` (see
   [Building from source](#building-from-source)).
2. Copy **both** of these into `Fiji.app/jars/`:
   - `andi-fiji-0.0.2.jar`
   - `onnxruntime-1.17.0.jar` (the ONNX Runtime dependency used for the
     machine‑learning predictions)
3. Restart Fiji. The commands appear under **`Plugins ▸ AnDi`**.

> The default deep‑learning models are bundled inside the plugin JAR as resources, so no extra download is required for ML predictions to work.

---

## Input data

AnDi Fiji gets as inputs `.csv` files containing the trajectories of a given experiment. To ease its combination with existing tools, the expected `.csv` must follow the standard layout of a [TrackMate](https://imagej.net/plugins/trackmate/) output: a header row, three further description/units rows, then one
row per spot. The required columns are:

| Column | Meaning |
|---|---|
| `TRACK_ID` | trajectory identifier |
| `POSITION_X`, `POSITION_Y` | spot coordinates (µm) |
| `FRAME` | frame index |
| `POSITION_T` | time (used to estimate the frame interval) |

Spots are grouped by `TRACK_ID` and sorted by frame; gaps in `FRAME` are handled
where relevant (e.g. MSD and eMSD lookups are gap‑aware).

> **Generating test data.** `pythons_helpers/andi_to_trackmate.py` use python and the library [`andi_datasets`](https://github.com/AnDiChallenge/andi_datasets) to produce example test `csv` files with trajectories in 1‑D or 2‑D, for any of the five diffusion models and a chosen anomalous exponent.


---

## The Data Manager

The Data Manager is the same for both Trajectory Analysis and Segmentation analysis, although each will open in different windows.

- **Load as Separate / Merge** — if the chosen files are all merged into a single experiment for analysis or loaded as different ones. Only applies if more than one file is selected.
- **Choose Files…** — choose the CSV files (multi‑select allowed).
- **Tag** — Name by which the experiment will tagged in the analysis. Blank set tag to file name.
- **Cut length** — per‑file trajectory‑length filter: trajectories shorter than
  *N* are dropped, longer ones are truncated to the first *N* points.
- The table shows, per file: colour, tag, file name, number of trajectories,
  min/max trajectory length, and cut length 
  > **Note**: Tag and cut length are editable!
- **Perform Analysis** — assembles the experiments and opens the analysis window.
  In the Segmentation command this first runs the STEP models (with a progress
  bar over the number of trajectories).

The Data Manager can be accesses at any time during analysis, allowing to remove or add experiments at will.

> **Example:** below we have loaded test experiments (see above). The first three experiments were loaded as separate ones. Then, the same three experiments were loaded as a merged experiment, with a cut length of 10. The later will appear as a single experiment in the analysis.
<!-- IMAGE: data_manager.png -->
![Data Manager window](images/data_manager.png)


---

## Citing AnDi-J

If you found this package useful and used it in your projects, you can
use the following to directly cite the package:

``` python
Muñoz-Gil, G., XXXX
```

## More resources

This package relies on previous work done in the context of the AnDi Challenge and related works. To learn more about them, you can use the following references:

- [`andi-dataset`](https://github.com/AnDiChallenge/andi_datasets): Python library used as backbone for may of the methods underlying AnDi-J.

- [Objective comparison of methods to decode anomalous diffusion, G. Muñoz-Gil et al. (2021)](https://www.nature.com/articles/s41467-021-26320-w): paper gathering the results of the 1st AnDi Challenge. Related to the analysis performed in the tab [Trajectory Analysis](Trajectory-Analysis).

- [Quantitative evaluation of methods to analyze motion changes in single-particle experiments, G. Muñoz-Gil et al. (2025)](https://www.nature.com/articles/s41467-025-61949-x): paper gathering the results of the 2nd Andi Challenge. Related to the analysis performed in the tab [Trajectory Segmentation](Trajectory-Segmentation).

- [Inferring pointwise diffusion properties of single trajectories with deep learning, B. Requena et al. (2023)](https://www.cell.com/biophysj/fulltext/S0006-3495(23)00651-3): paper proposing step-wise prediction of anomalous diffusion trajectories. The defaults ML models used in both tabs are based on the architecture develop for this paper and the [KISTEP](https://github.com/GabrielFernandezFernandez/kistep) extension by G. Fernández-Fernández.
