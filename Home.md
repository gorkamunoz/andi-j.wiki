**AnDi-J** is a [Fiji](https://fiji.sc/)/ImageJ plugin for **anomalous-diffusion analysis of single-particle tracking (SPT) data**. Given input trajectories, it provides state-of-the-art machinery to analyse them, combining statistical and machine learning (ML) analysis. The plugin works at two scales: from single-trajectory analysis, returning properties for each of the input trajectories, to "*per-frame*" predictions, allowing for a fine-grained analysis and the segmentation of trajectories with expected diffusion changes.

---

## Contents

- [Overview](#overview)
- [Installation](#installation)
- [Input data](Input-data)
  - [Data Manager](Input-data#data-manager)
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

AnDi-J is organised around two menu commands under **`Plugins ▸ AnDi`**:

| Command | Purpose |
|---|---|
| [**Trajectory Analysis**](Trajectory-Analysis) | Per-trajectory observables: mean squared displacement (MSD) analysis, diffusion coefficient *D*, anomalous exponent *α*, the *D*–*α* plane, diffusion-model classification, and turning angles. |
| [**Trajectory Segmentation**](Trajectory-Segmentation) | Per-frame predictions of *α* and *D* along each trajectory, change-point detection that splits it into homogeneous segments, and the diffusive state (immobile, confined, free diffusion, or directed) of each segment. |

Both commands share the same **Data Manager** for loading and grouping data, and
both can analyse several experiments (conditions) at once, each with its own
colour, overlaid for comparison.

---

## Installation

**Requirements:** Fiji / ImageJ with Java 8+.

1. Build or download the plugin JAR `andi-fiji-0.0.2.jar`.
2. Copy **both** of these into `Fiji.app/jars/`:
   - `andi-fiji-0.0.2.jar`
   - `onnxruntime-1.17.0.jar` (the ONNX Runtime dependency used for the
     machine-learning predictions)
3. Restart Fiji. The commands appear under **`Plugins ▸ AnDi`**.

> The default deep-learning models are bundled inside the plugin JAR as resources, so no extra download is required for ML predictions to work.

---

## Citing AnDi-J

If you found this package useful and used it in your projects, you can
use the following to directly cite the package:

```
Muñoz-Gil, G., XXXX
```

---

## More resources

This package relies on previous work done in the context of the AnDi Challenge and related projects. To learn more about them, you can use the following references:

- [`andi_datasets`](https://github.com/AnDiChallenge/andi_datasets): Python library used as backbone for many of the methods underlying AnDi-J.

- [Objective comparison of methods to decode anomalous diffusion, G. Muñoz-Gil et al. (2021)](https://www.nature.com/articles/s41467-021-26320-w): paper gathering the results of the 1st AnDi Challenge. Related to the analysis performed in [Trajectory Analysis](Trajectory-Analysis).

- [Quantitative evaluation of methods to analyze motion changes in single-particle experiments, G. Muñoz-Gil et al. (2025)](https://www.nature.com/articles/s41467-025-61949-x): paper gathering the results of the 2nd AnDi Challenge. Related to the analysis performed in [Trajectory Segmentation](Trajectory-Segmentation).

- [Inferring pointwise diffusion properties of single trajectories with deep learning, B. Requena et al. (2023)](https://www.cell.com/biophysj/fulltext/S0006-3495(23)00651-3): paper proposing step-wise prediction of anomalous diffusion trajectories. The default ML models used in both tabs are based on the architecture developed for this paper and the [KISTEP](https://github.com/GabrielFernandezFernandez/kistep) extension by G. Fernández-Fernández.
