<p align="center">
<img width="100" src="images/logo.png">
</p>

**AnDi-J** is a [Fiji](https://fiji.sc/)/ImageJ plugin for **anomalous-diffusion analysis of single-particle tracking (SPT) data**. Given input trajectories, it provides state-of-the-art machinery to analyse them, combining statistical and machine learning (ML) analysis. The plugin works at two scales: from single-trajectory analysis, returning properties for each of the input trajectories, to "*per-frame*" predictions, allowing for a fine-grained analysis and the segmentation of trajectories with expected diffusion changes.

---

## Contents

- [Overview](#overview)
- [Installation](#installation)
- [Input data](Input-data)
  - [Data Manager](Input-data#data-manager)
    - [Loading trajectories](Input-data#loading-trajectories)
    - [Units](Input-data#units)
  - [Selecting the segmentation model](Input-data#selecting-the-segmentation-model)
- [Trajectory Analysis](Trajectory-Analysis)
  - [tMSD Visualization](Trajectory-Analysis#tmsd-visualization)
  - [Diffusion coefficient](Trajectory-Analysis#diffusion-coefficient)
  - [Anomalous exponent](Trajectory-Analysis#anomalous-exponent)
  - [D vs α](Trajectory-Analysis#d-vs-α)
  - [Diffusion Model](Trajectory-Analysis#diffusion-model)
  - [Turning Angles](Trajectory-Analysis#turning-angles)
  - [PSD](Trajectory-Analysis#psd)
- [Trajectory Segmentation](Trajectory-Segmentation)
  - [Visualization](Trajectory-Segmentation#visualization)
  - [D vs α (density)](Trajectory-Segmentation#d-vs-α-density)
  - [Segment Stats](Trajectory-Segmentation#segment-stats)
  - [Diffusive state](Trajectory-Segmentation#diffusive-state)
- [Machine learning models](ML-Models)
- [Citing AnDi-J](#citing-andi-j)
- [More resources](#more-resources)

---

## Overview

AnDi-J is organised around two menu commands under **`Plugins ▸ AnDi-J`**:

| Command | Purpose |
|---|---|
| [**Trajectory Analysis**](Trajectory-Analysis) | Per-trajectory observables: mean squared displacement (MSD) analysis, diffusion coefficient *D*, anomalous exponent *α*, the *D*–*α* plane, diffusion-model classification, turning angles and PSD. |
| [**Trajectory Segmentation**](Trajectory-Segmentation) | Per-frame predictions of *α* and *D* along each trajectory, change-point detection that splits it into homogeneous segments, and the diffusive state (immobile, confined, free diffusion, or directed) of each segment. |

Both commands share the same **Data Manager** for loading and grouping data, and
both can analyse several experiments (conditions) at once, each with its own
colour, overlaid for comparison.

---

## Installation

### From the update site

The easiest way to install AnDi-J, and to keep it up to date, is to [follow](https://imagej.net/update-sites/following) the **AnDi-J** [update site](https://imagej.net/list-of-update-sites/):

1. Start **Fiji** (or [download and install it](https://imagej.net/software/fiji/downloads) first).
2. Select **Help › Update...** from the menu bar.
3. Click on the **Manage update sites** button.
4. Scroll down the list and tick the checkbox for the **AnDi-J** update site, then click **Close**. If **AnDi-J** is not in the list, click **Add unlisted site** and enter the name `AnDi-J` and the URL `https://sites.imagej.net/AnDi-J/`.
5. Click **Apply changes** to install the plugin.
6. Restart Fiji.

The plugin is then available under **Plugins › AnDi-J**.

> The update site installs AnDi-J together with the **CPU** build of ONNX Runtime. For GPU (CUDA) acceleration, available only on Windows and Linux, replace `onnxruntime-1.26.0.jar` with `onnxruntime_gpu-1.26.0.jar` ([link](https://repo1.maven.org/maven2/com/microsoft/onnxruntime/onnxruntime_gpu/1.26.0/onnxruntime_gpu-1.26.0.jar)) in the `Fiji.app/jars/` folder (see the requirements below).

### Manual installation

1. Go to the [**Releases**](https://github.com/gorkamunoz/andi-j/releases) page of this repository.
2. Under the latest plugin release, download the file **`andi-j-X.Y.Z.jar`**. It already contains the two default ML models.
3. AnDi-J uses **ONNX Runtime** for its machine-learning predictions, on **CPU** or **GPU** (CUDA). The GPU is much faster, and needs CUDA Toolkit 12.x and cuDNN 9.x for CUDA 12 (see [Other CUDA versions](#other-cuda-versions) otherwise). Download **one** of the two ONNX Runtime jars from Maven Central:
   - CPU: [`onnxruntime-1.26.0.jar`](https://repo1.maven.org/maven2/com/microsoft/onnxruntime/onnxruntime/1.26.0/onnxruntime-1.26.0.jar)
   - GPU/CUDA (Windows and Linux only): [`onnxruntime_gpu-1.26.0.jar`](https://repo1.maven.org/maven2/com/microsoft/onnxruntime/onnxruntime_gpu/1.26.0/onnxruntime_gpu-1.26.0.jar)
4. Copy the `andi-j` jar and the ONNX Runtime jar into the **`Fiji.app/jars/`** folder. Keep a single ONNX Runtime jar in that folder.
5. **Restart Fiji.**
6. The plugin is now available under **Plugins › AnDi-J**.

With the GPU jar, AnDi-J runs the models on the GPU when CUDA is available and on the CPU otherwise. Without CUDA, Fiji's console shows an error line such as `[E:onnxruntime…] Failed to load library libonnxruntime_providers_cuda.so` when a model loads; it is harmless, and the models then run on the CPU.

### Build from source

```bash
git clone https://github.com/gorkamunoz/andi-j.git
```

Download the two default ML models from the latest model release on the [Releases](https://github.com/gorkamunoz/andi-j/releases) page and place them in `andi-j/src/main/resources/models/`. The plugin loads them by name, so rename the files, if needed, to exactly:

- `andi-j-analysis-latest.onnx` (Trajectory Analysis model)
- `andi-j-seg-latest.onnx` (Trajectory Segmentation model)

Then:

```bash
cd andi-j
mvn clean package
cp target/andi-j-X.Y.Z.jar Fiji.app/jars/   # not the -sources.jar
```

The build downloads the **GPU** build of ONNX Runtime (Windows and Linux only) into your local Maven cache, so you can copy it from there:

```bash
cp ~/.m2/repository/com/microsoft/onnxruntime/onnxruntime_gpu/1.26.0/onnxruntime_gpu-1.26.0.jar Fiji.app/jars/
```

For the CPU build, download `onnxruntime-1.26.0.jar` as in [Manual installation](#manual-installation).

Requires Java 8+ and Maven. The build uses the [pom-scijava](https://github.com/scijava/pom-scijava) parent POM.

**Debug mode:** AnDi-J keeps its diagnostics quiet by default. To see them, enable ImageJ's debug mode:

**`Edit ▸ Options ▸ Misc… ▸ Debug mode`**

and open **`Window ▸ Console`**. With debug mode on, the plugin prints information about the ML-models (ONNX model input/output tensor shapes and CPU/GPU usage). Genuine anomalies (e.g. a custom model returning an unexpected output type) are always reported, debug mode or not.

### Other CUDA versions

If your machine has a different CUDA toolkit than the one ONNX Runtime 1.26.0 needs, use the matching `onnxruntime_gpu` release instead:

1. Check your installed CUDA version: `nvcc --version`.
2. Look up which `onnxruntime_gpu` release supports that CUDA version in the
   [ONNX Runtime CUDA Execution Provider compatibility table](https://onnxruntime.ai/docs/execution-providers/CUDA-ExecutionProvider.html).
3. Download the matching jar from Maven Central:
   `https://repo1.maven.org/maven2/com/microsoft/onnxruntime/onnxruntime_gpu/<version>/onnxruntime_gpu-<version>.jar`
4. Put it in `Fiji.app/jars/` in place of the ONNX Runtime jar that is there.
5. Restart Fiji.

The plugin uses whichever ONNX Runtime jar is in `Fiji.app/jars/`, so no rebuild is needed. AnDi-J is tested with ONNX Runtime 1.26.0.


---

## Citing AnDi-J

If you use AnDi-J in your work, please cite:

> G. Muñoz-Gil, *AnDi-J: diffusion analysis of single-particle tracking data in Fiji*, bioRxiv (2026). [https://doi.org/10.64898/2026.10.14.756868](https://doi.org/10.64898/2026.10.14.756868)

```bibtex
@article{andij_paper,
  author    = {Mu{\~n}oz-Gil, Gorka},
  title     = {{AnDi-J}: diffusion analysis of single-particle tracking data in Fiji},
  year      = {2026},
  doi       = {10.64898/2026.10.14.756868},
  publisher = {Cold Spring Harbor Laboratory},
  url       = {https://www.biorxiv.org/content/early/2026/10/14/2026.10.14.756868},
  journal   = {bioRxiv}
}
```

---

## More resources

This package relies on previous work done in the context of the AnDi Challenge and related projects. To learn more about them, you can use the following references:

- [`andi_datasets`](https://github.com/AnDiChallenge/andi_datasets): Python library used as backbone for many of the methods underlying AnDi-J.

- [Objective comparison of methods to decode anomalous diffusion, G. Muñoz-Gil et al. (2021)](https://www.nature.com/articles/s41467-021-26320-w): paper gathering the results of the 1st AnDi Challenge. Related to the analysis performed in [Trajectory Analysis](Trajectory-Analysis).

- [Quantitative evaluation of methods to analyze motion changes in single-particle experiments, G. Muñoz-Gil et al. (2025)](https://www.nature.com/articles/s41467-025-61949-x): paper gathering the results of the 2nd AnDi Challenge. Related to the analysis performed in [Trajectory Segmentation](Trajectory-Segmentation).

- [Single-particle diffusion characterization by deep learning, N. Granik et al. (2019)](https://doi.org/10.1016/j.bpj.2019.06.015): convolutional networks for single-trajectory analysis. The default model of the Trajectory Analysis tab is built on their architecture.

- [Inferring pointwise diffusion properties of single trajectories with deep learning, B. Requena et al. (2023)](https://www.cell.com/biophysj/fulltext/S0006-3495(23)00651-3): paper proposing step-wise prediction of anomalous diffusion trajectories.

- [U-Net 3+ for anomalous diffusion analysis enhanced with mixture estimates (U-AnD-ME) in particle-tracking data, S. Asghar et al. (2025)](https://iopscience.iop.org/article/10.1088/2515-7647/adf9aa): paper of the winners of the 2nd AnDi challenge. The default model of the segmentation tab is a direct update of their model.