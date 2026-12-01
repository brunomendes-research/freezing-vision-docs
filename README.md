<h1 align="center">Freezing Vision</h1>
<p align="center"><strong>AI-Driven Behavioral Freezing Analysis</strong></p>
<p align="center">Computer Vision · Behavioral Neuroscience · Deep Learning</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&amp;logo=python&amp;logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&amp;logo=pytorch&amp;logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/PySide6-41CD52?style=flat-square&amp;logo=qt&amp;logoColor=white" alt="PySide6">
  <img src="https://img.shields.io/badge/Status-Research%20Software-2563EB?style=flat-square" alt="Research software">
  <img src="https://img.shields.io/badge/Access-Public%20Documentation-64748B?style=flat-square" alt="Public documentation">
</p>

## Overview

Freezing Vision is a desktop research application designed to identify periods of immobility consistent with behavioral freezing in experimental mouse videos. It integrates deep learning-based body segmentation, temporal movement analysis, tracking quality assessment and structured reporting.

The software addresses behavioral immobility, not physical freezing or cryopreservation. Its automated behavioral outputs are preliminary estimates intended for research review.

## Core Capabilities

| Capability | Purpose |
| --- | --- |
| Region of interest selection | Restrict analysis to a defined video area |
| Body segmentation | Estimate the central body region of the animal |
| Temporal movement analysis | Quantify centroid displacement and changes in mask overlap |
| Episode detection | Identify sustained candidate immobility |
| Tracking quality monitoring | Distinguish valid measurements from invalid intervals |
| Visual monitoring | Inspect video overlays, masks, movement signals and the episode timeline |
| Structured reporting | Export temporal observations, events, summaries and metadata |

## Computational Workflow

```mermaid
flowchart TD
    A[Experimental video] --> B[Region of interest]
    B --> C[Mouse body segmentation]
    C --> D{Valid mask?}
    D -->|Yes| E[Temporal smoothing]
    D -->|No| X[Record invalid interval]
    E --> F[Centroid velocity]
    E --> G[Mask variation]
    F --> H[Candidate immobility]
    G --> H
    H --> I[Temporal episode confirmation]
    I --> J[Structured research reports]
    X --> J
```

## Scientific Methodology

The documented pipeline uses a U-Net with a ResNet18 encoder to estimate binary masks of the central body region. Temporal analysis combines centroid velocity with changes in mask overlap, expressed as one minus Intersection over Union (IoU). A duration criterion distinguishes sustained episodes from shorter candidate intervals.

These are computational criteria for immobility, not independently established ethological ground truth. Segmentation quality and behavioral classification accuracy are distinct evaluation objectives.

## Software Interface

The desktop interface supports local video processing, mask and overlay visualization, current analysis state, tracking coverage, a temporal episode timeline and per-minute summaries. Numerical outputs are intended for researcher inspection.

## Research Outputs

- Per-minute valid tracking duration, invalid duration and estimated freezing percentage.
- Candidate and confirmed episode records.
- Sample-level temporal measurements and diagnostic logs.
- CSV, JSON and Excel reports, including fields for manual episode review.

Freezing percentage is calculated relative to valid measured time. Invalid tracking periods are reported separately and must be considered when interpreting the results.

## Technical Documentation

| Document | Scope |
| --- | --- |
| [Computational architecture](docs/architecture.md) | Logical components and data flow |
| [Behavioral analysis methodology](docs/methodology.md) | Segmentation, movement measurements and episode detection |
| [Tracking quality and review](docs/quality-control.md) | Invalid observations and researcher review |
| [Scientific validation](docs/validation.md) | Distinction between segmentation and behavioral validation |
| [Reporting and reproducibility](docs/reproducibility.md) | Exports, metadata, verification and limitations |
| [Development roadmap](docs/roadmap.md) | Documented release and research directions |

## Technology Stack

| Domain | Technologies and methods |
| --- | --- |
| Programming | Python |
| Deep learning | PyTorch, U-Net, ResNet18 |
| Computer vision | Binary segmentation, centroid tracking, temporal mask overlap |
| Desktop interface | PySide6 (Qt) |
| Acceleration | Optional CUDA support |
| Reporting | CSV, JSON, Excel |

## Project Status and Access

The documented v1.0.0 release is research software under scientific evaluation. Segmentation has been evaluated on a reserved test subset, but formal behavioral validation against qualified human annotations remains pending in the available documentation.

This repository contains public documentation only. Source code, trained weights, experimental videos, proprietary settings and unpublished performance metrics are not distributed. No independently validated behavioral measurement or generalization claim is made.

## Author

**Bruno Gomes Mendes**  
Biotechnology Engineer · AI & Computer Vision Researcher  
São Paulo State University (UNESP), Brazil

[GitHub](https://github.com/brunomendes-research) · [ORCID](https://orcid.org/0009-0007-9590-6196) · [Google Scholar](https://scholar.google.com/citations?user=Y5M4ZEwAAAAJ&hl=en) · [LinkedIn](https://www.linkedin.com/in/bruno-mendes-ai/)
