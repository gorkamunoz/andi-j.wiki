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
- [Building from source](#building-from-source)
- [Screenshots to capture](#screenshots-to-capture)
- [Publishing this documentation](#publishing-this-documentation)
- [References](#references)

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

## Methods and definitions

**Time‑averaged MSD (taMSD).** For one trajectory and lag Δ, the average squared
displacement over all time origins within that trajectory.

**Ensemble MSD (eMSD).** For lag Δ, the mean squared displacement from each
trajectory's first observed position, averaged across trajectories
(gap‑aware). The taMSD–eMSD comparison is an ergodicity diagnostic.

**Diffusion coefficient *D*.** Slope of a linear fit of taMSD vs lag time,
divided by `2·n_dim·Δt` (`n_dim` = 2 for 2D, 1 for X or Y).

**Anomalous exponent *α*.** Slope of a log–log fit of taMSD vs lag (TMSD method)
or the ML prediction (ML method). The averages table reports the α obtained by
fitting the **eMSD** curve, which is more robust for non‑ergodic processes.

**Turning angles.** Signed angle `atan2(cross, dot)` between successive
displacement vectors, mapped to [0, 2π); stationary steps are skipped.

**Change‑point detection.** A port of `ruptures.KernelCPD` with a *linear*
kernel: the linear‑kernel cost equals the within‑segment sum of squared
deviations from the mean, so detection reduces to multivariate change‑in‑mean.
We solve it exactly by dynamic programming minimising

```
Σ_segments cost(segment) + penalty · (number of change points)
```

on the stacked (rescaled log₁₀D, α) signal, with **minimum segment length** and
**jump** (candidate‑grid) constraints. Each segment stores its length, mean α
and mean log₁₀(D).



---

## Saved output files

All exports are CSV, with an extra leading `experiment` column when more than one
experiment is present.

| Where | Columns |
|---|---|
| Anomalous exponent → Save α | `traj_idx, alpha_2d, alpha_x, alpha_y` |
| Diffusion Model → Save models | `traj_idx, model` |
| Turning Angles → Save angles | `traj_idx, turning_angle_rad` (one row per angle) |
| Segmentation → Save segments | `track_id, segment, start_frame, length, alpha, D` |
| Segmentation D vs α → Save data | `track_id, frame, alpha, D` (per frame) |

---

## Building from source

```bash
# from the project root
mvn clean package
# → target/andi-fiji-0.0.2.jar
```

Deploy `andi-fiji-0.0.2.jar` **and** `onnxruntime-1.17.0.jar`
(`~/.m2/repository/com/microsoft/onnxruntime/onnxruntime/1.17.0/`) to
`Fiji.app/jars/`.

The project uses the standard `pom-scijava` parent (v36) and targets Java 8.

---

## Screenshots to capture

Images are referenced above as `images/<name>.png`. Capture each from the running
plugin and add it to the wiki (see [Publishing](#publishing-this-documentation)).
Suggested shots:

| File | What to show |
|---|---|
| `overview_menu.png` | The `Plugins ▸ AnDi` menu expanded. |
| `data_manager.png` | Data Manager with a few files loaded, tags/colours set. |
| `tmsd_tab.png` | tMSD tab with Avg (solid) + eMSD (dashed) for a non‑ergodic dataset, a drawn slope line. |
| `diffusion_coeff_tab.png` | *D* histogram for 2D, two experiments overlaid. |
| `anomalous_exponent_tab.png` | α histogram with **Method = ML**; show the Bins control near the plot. |
| `d_vs_alpha_tab.png` | *D*–α scatter with marginal KDEs **and** one tagged population (management table visible). |
| `diffusion_model_tab.png` | Diffusion‑model bar chart after **Compute models**, two experiments. |
| `turning_angles_tab.png` | Polar rose for one or two experiments. |
| `psd_tab.png` | PSD tab in log–log with a drawn slope line over the averaged curve. |
| `seg_visualization_tab.png` | 4×4 grid with α/D lines + segmentation step‑lines and change‑point markers. |
| `seg_parameters_dialog.png` | The Segmentation Parameters dialog. |
| `seg_dvsa_tab.png` | Per‑frame *D*–α density heatmap with colour bar + marginals. |
| `seg_stats_tab.png` | Segment‑length histogram + the two length‑vs‑(α,D) heatmaps. |

Optional: a **workflow figure** (TrackMate CSV → Data Manager → results) for the
Home page banner.

---

## Publishing this documentation

GitHub wikis are a separate Git repository. To publish this page as the wiki
**Home**:

1. On GitHub, open the repo's **Wiki** tab and create the first page (this
   creates the `*.wiki.git` repository).
2. Clone it and add this content as `Home.md`:
   ```bash
   git clone https://github.com/<user>/<repo>.wiki.git
   cp PAPER_NOTES.md <repo>.wiki/Home.md
   mkdir -p <repo>.wiki/images   # add the screenshots here
   cd <repo>.wiki && git add . && git commit -m "Add documentation" && git push
   ```
3. The in‑page links use heading anchors, so they work as a single page. If you
   prefer multiple pages, split the top‑level sections into separate `.md` files
   and add a `_Sidebar.md`.

> Image links use the relative path `images/<name>.png`; commit the screenshots
> to an `images/` folder in the wiki repository so they render.

---

## References

- AnDi Challenge & `andi_datasets`: <https://github.com/AnDiChallenge/andi_datasets>
- TrackMate: <https://imagej.net/plugins/trackmate/>
- `ruptures` (change‑point detection): <https://centre-borelli.github.io/ruptures-docs/>
- ONNX Runtime: <https://onnxruntime.ai/>
