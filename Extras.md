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