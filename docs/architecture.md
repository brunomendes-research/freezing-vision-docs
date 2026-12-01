# Computational Architecture

Freezing Vision is a local desktop application for recorded mouse video analysis. The documented v1.0.0 architecture integrates video input, manual region-of-interest selection, segmentation, temporal analysis, episode classification and reporting.

| Component | Responsibility |
| --- | --- |
| Video input and ROI | Define the recording and analysis region |
| Segmentation | Estimate a binary mask of the central body region |
| Mask processing | Check validity and prepare temporal measurements |
| Temporal analysis | Estimate centroid velocity and mask variation |
| Episode engine | Evaluate continuity of candidate immobility |
| Desktop interface | Display masks, movement traces, states and summaries |
| Reporting | Export events, samples, diagnostics and metadata |

```mermaid
flowchart LR
    A[Video and ROI] --> B[Segmentation]
    B --> C[Temporal measurements]
    C --> D[Episode engine]
    D --> E[Reports]
    B --> F[Monitoring interface]
    D --> F
```

The documented environment uses Python, PyTorch and PySide6 with optional CUDA acceleration. This is a logical architecture, not a description of private implementation interfaces or an installable distribution.

[Back to project overview](../README.md)
