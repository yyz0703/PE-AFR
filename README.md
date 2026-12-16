<h1 align="center">PE-AFR</h1>

<p align="center">
  <b>Physics-guided Energy Adaptive Flow Regularization for Multi-focus Image Fusion</b>
</p>

<p align="center">
  <a href="https://yyz0703.github.io/PE-AFR/">Interactive Demo</a> |
  <a href="#network-architecture">Network Architecture</a> |
  <a href="#fusion-results">Fusion Results</a> |
  <a href="#evaluation-logs">Evaluation Logs</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.9-3776AB?logo=python&logoColor=white" alt="Python 3.9">
  <img src="https://img.shields.io/badge/Framework-PyTorch-EE4C2C?logo=pytorch&logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/Paper-Under_Review-lightgrey" alt="Paper under review">
</p>

---

## Introduction

**PE-AFR** is a multi-focus image fusion framework that combines a learned residual velocity with explicit Push and Pull guidance during flow evolution.

- **Residual flow:** learns the evolution from an initial source-image average toward a fused image.
- **Push and Pull guidance:** modulates the velocity field using source-derived information and a channel-space direction mapping.
- **GuideNet:** estimates source-image focus preferences to guide fusion.

The manuscript is currently under review. This repository provides the model architecture code, fusion results, per-image evaluation logs, and an interactive visual demonstration.

## Network Architecture

<p align="center">
  <img src="docs/assets/1.png" alt="Overview of the PE-AFR framework" width="960">
</p>

<p align="center"><b>Figure 1.</b> Overview of the PE-AFR framework.</p>

## Interactive Visual Demonstration

### [Open the Interactive Demo](https://yyz0703.github.io/PE-AFR/)

The browser-based interface offers a **visual demonstration** of the evaluation workflow using three representative examples with aligned all-in-focus references and four precomputed outputs: **Direct Regression, Flow Baseline, PE-AFR, and PE-AFR with mild smoothing**.

- **Inspect images:** switch between full images and enlarged regions to examine boundaries and fine details.
- **Explore ranking:** assess boundary-transition fidelity, halo quality, and texture preservation, with configuration names hidden during ranking and ties permitted.
- **Export judgments:** save rankings as CSV or JSON files locally.

This demonstration provides a convenient visual reference for the evaluation procedure. Demonstration judgments are separate from the formal study reported in the manuscript.

For local viewing, open `docs/index.html` in a browser. The demonstration runs without Python.

## Repository Structure

```text
PE-AFR/
├── README.md
├── models/
│   └── models.py
├── results/
│   ├── Lytro/
│   ├── MFFW/
│   └── Grayscale/
├── evaluation_logs/
│   ├── README.md
│   ├── t2_per_image_log.csv
│   ├── t5_per_image_log.csv
│   └── t6_per_image_log.csv
└── docs/
    ├── index.html
    ├── app.js
    ├── style.css
    ├── data.js
    └── assets/
        ├── 1.png
        └── ...
```

- [Model architecture](./models/): network implementation.
- [Fusion results](./results/): outputs organized by dataset.
- [Evaluation logs](./evaluation_logs/): per-image evaluation results for Tables 2, 5, and 6.
- [Demo source files](./docs/): HTML interface, scripts, and example images.

## Fusion Results

The `results/` directory stores PE-AFR fusion outputs in separate dataset folders.

| Folder | Contents |
| --- | --- |
| `results/Lytro/` | Fusion outputs for the Lytro dataset. |
| `results/MFFW/` | Fusion outputs for the MFFW dataset. |
| `results/Grayscale/` | Fusion outputs for the grayscale dataset. |

Each image represents the fused output of one source-image pair. Match outputs to their source pairs by sample identifier. The images under `docs/assets/` are used by the interactive demonstration, while the dataset results are stored under `results/`.

## Evaluation Logs

Per-image evaluation results for Tables 2, 5, and 6 are available in the [evaluation_logs](./evaluation_logs/) directory. These logs cover retrained network structure ablations, inference-time guidance interventions, and direct regression and ODE inference comparisons.

| File | Experiment |
| --- | --- |
| [t2_per_image_log.csv](./evaluation_logs/t2_per_image_log.csv) | Network structure ablations |
| [t5_per_image_log.csv](./evaluation_logs/t5_per_image_log.csv) | Inference-time guidance interventions |
| [t6_per_image_log.csv](./evaluation_logs/t6_per_image_log.csv) | Direct regression and ODE inference comparisons |

Further details on the evaluation settings and shared configurations are provided in the [evaluation log documentation](./evaluation_logs/README.md).

## Release Plan

- [x] Release the model architecture code.
- [x] Provide fusion results.
- [x] Provide the interactive visual demonstration interface.
- [x] Release per-image evaluation logs for Tables 2, 5, and 6.
- [ ] Release pretrained weights and inference code upon acceptance.
- [ ] Release the complete training code, preprocessing scripts, and experimental evaluation code upon acceptance.

The complete code and pretrained weights will be made publicly available upon acceptance.
