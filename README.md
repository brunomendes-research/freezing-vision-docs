<p align="center">
  <img src="assets/banner.png" alt="Freezing Vision scientific project banner" width="100%">
</p>

<h1 align="center">Freezing Vision</h1>
<p align="center"><strong>AI-Driven Behavioral Freezing Analysis</strong></p>
<p align="center">Computer Vision · Behavioral Neuroscience · Deep Learning</p>
<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/Qt-PySide6-41CD52?style=flat-square" alt="PySide6">
  <img src="https://img.shields.io/badge/Status-Research%20Software-2563EB?style=flat-square" alt="Research software">
  <img src="https://img.shields.io/badge/Access-Public%20Documentation-64748B?style=flat-square" alt="Public documentation">
</p>

## Overview

Freezing Vision is a local desktop research application for identifying periods of immobility compatible with behavioral freezing in recorded mouse videos. It combines deep learning-based body segmentation with temporal movement analysis to produce candidate and confirmed computational episodes and structured research reports.

The system supports behavioral research; it does not measure physical freezing or cryopreservation.

## Core Capabilities

- Manual region-of-interest selection and video processing.
- Binary segmentation of the central body region of the mouse.
- Mask quality checks and temporal movement measurements.
- Identification of candidate immobility and sustained computational freezing episodes.
- Interactive monitoring of masks, behavioral states and temporal indicators.
- Per-minute summaries, episode records and structured report export.

## Computational Workflow

```mermaid
flowchart TD
    A[Recorded video] --> B[Region of interest]
    B --> C[Mouse body segmentation]
    C --> D{Valid mask?}
    D -->|No| E[Record invalid tracking]
    D -->|Yes| F[Temporal filtering]
    F --> G[Centroid velocity]
    F --> H[Mask variation]
    G --> I[Candidate immobility]
    H --> I
    I --> J[Temporal episode confirmation]
    E --> K[Structured reports]
    J --> K
```

## Scientific Methodology

Movement analysis combines centroid displacement over time and mask variation based on intersection over union (IoU). Candidate immobility must persist for a configured minimum duration to qualify as a computational freezing episode. Invalid tracking is recorded separately and can interrupt episode continuity.

Freezing percentages are calculated relative to valid measured time, not automatically to the entire recording duration. Tracking coverage is therefore essential to interpretation.

## Software Interface

The desktop application includes video playback with segmentation overlays, a binary mask preview, behavioral-state indicators, a temporal event display, movement traces and per-minute summaries. These elements support monitoring and review of the processing workflow.

<p align="center">
  <img src="assets/freezing-interface-verification.png" alt="Freezing Vision candidate immobility verification with body mask" width="100%">
</p>

*Candidate verification state. Research values and configuration thresholds are obscured.*

<p align="center">
  <img src="assets/freezing-interface-movement.png" alt="Freezing Vision movement state with body segmentation overlay" width="100%">
</p>

*Movement state. Screenshots demonstrate the interface, not validated behavioral results.*

## Scientific Validation Status

| Component | Evidence status |
| --- | --- |
| Animal body segmentation | Evaluated on a reserved test subset in internal research |
| Behavioral freezing classification | Formal comparison with specialist human annotations pending |
| Generalization across animals, cameras and laboratories | Not established |
| Software verification | Automated tests documented; not a substitute for behavioral validation |

Segmentation accuracy does not establish the accuracy of behavioral episode classification. Computationally confirmed episodes are not equivalent to expert-validated behavioral observations.

## Technical Documentation

| Document | Scope |
| --- | --- |
| [Computational architecture](docs/architecture.md) | Video processing and system components |
| [Scientific methodology](docs/methodology.md) | Segmentation and temporal movement analysis |
| [Quality control](docs/quality-control.md) | Tracking validity and episode handling |
| [Reporting and outputs](docs/reporting.md) | Temporal summaries, event records and metadata |
| [Validation and reproducibility](docs/validation.md) | Evidence boundaries and traceability |
| [Development roadmap](docs/roadmap.md) | Documented release and research directions |

## Technology Stack

| Domain | Technologies |
| --- | --- |
| Programming | Python |
| Deep learning | PyTorch, U-Net, ResNet18 |
| Desktop interface | PySide6 |
| Acceleration | CUDA when available |
| Data reporting | CSV, JSON, Excel |

## Project Status and Access

The documented research release is v1.0.0. Behavioral validation remains pending. This repository provides public documentation only; source code, trained model weights, restricted experimental recordings, proprietary configuration values and unpublished results are not distributed.

## Author

**Bruno Gomes Mendes**  
Biotechnology Engineer · AI & Computer Vision Researcher  
São Paulo State University (UNESP), Brazil

[GitHub](https://github.com/brunomendes-research) · [ORCID](https://orcid.org/0009-0007-9590-6196) · [Google Scholar](https://scholar.google.com/citations?user=Y5M4ZEwAAAAJ&hl=en) · [LinkedIn](https://www.linkedin.com/in/bruno-mendes-ai/)
