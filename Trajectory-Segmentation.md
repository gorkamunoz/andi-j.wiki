# Trajectory Segmentation

This tool first runs the **STEP** models to predict, **for every frame** of every trajectory, the local anomalous exponent *α* and diffusion coefficient *D*. Due to the wide range of values *D* can take, we show here log₁₀(*D*). It then applies **change‑point detection** to split each trajectory into homogeneous segments. The window has three tabs.

> ℹ️ **Note:** an improved STEP model is in preparation and will replace the current per‑frame predictor; the workflow and outputs described here are unaffected.

## Visualization

A **4 × 4 grid** of prediction plots. Each plot shows the per‑frame predictions as two time series, **α** (red, right axis, range [0, 2]) and **log₁₀(D)** (blue, left axis, auto‑scaled). The plots show, for each variable:
- **Light color:** Per-frame raw prediction.
- **Horizontal lines:** predicted change‑point.
- **Dark color:** resulting segment, with value being the average of each variable in that segment.

You have access to the following tools:

- **Sample random 16** picks 16 random trajectories; **Show trajectories…** opens a popup to enter specific TRACK_IDs.
- Independent toggles for **α**, **D**, **α_seg**, **D_seg** (e.g. hide the raw per‑frame lines and show only the segmentation).
- **Save raw preds...** exports the prediction of α abd D for every trajectory and frame into a `csv` file.
- **Save segments…** exports the predicted segment, with starting point, length and average α and D.

<!-- IMAGE: seg_visualization_tab.png -->
![Segmentation visualization grid with overlay](images/seg_visualization_tab.png)


## D vs α (density)

Because there is one (α, log₁₀D) prediction **per frame**, the joint
distribution is shown as a **2‑D density heatmap** rather than a scatter:

- α on X (fixed [0, 2]), log₁₀(D) on Y (auto‑ranged), colour = frame count
  (linear or **log count scale**), with a colour‑scale bar.
- Per‑experiment **marginal KDEs** (α top, log₁₀D right).
- Experiment multi‑select, configurable **Bins**.
- **Save data…** exports the per‑frame predictions (`track_id, frame, alpha, D`).

<!-- IMAGE: seg_dvsa_tab.png -->
![Segmentation D vs α density heatmap](images/seg_dvsa_tab.png)

## Segment Stats

Statistics computed from the change‑point segments, one point per segment:

- **Segment‑length histogram** (per experiment, overlaid outlines).
- **Segment length vs α** and **Segment length vs D** 2‑D density heatmaps,
  each with a side marginal KDE of the *y* variable (α on the left, *D* on the
  right). All three plots share the segment‑length *x* axis.

<!-- IMAGE: seg_stats_tab.png -->
![Segment statistics tab](images/seg_stats_tab.png)