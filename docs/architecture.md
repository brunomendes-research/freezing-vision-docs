# Computational Architecture

Freezing Vision integrates local video analysis and behavioral research reporting within a desktop application.

| Component | Responsibility |
| --- | --- |
| Video input and ROI | Load the recording and define the analysis region |
| Segmentation | Estimate the central body region of the mouse |
| Mask processing | Assess mask validity and prepare temporal measurements |
| Motion analysis | Estimate centroid velocity and changes in mask overlap |
| Episode engine | Evaluate candidate immobility and temporal continuity |
| Desktop interface | Display overlays, binary masks, timelines and summaries |
| Reporting | Record observations, events, quality diagnostics and execution metadata |

The raw visualization mask and temporally smoothed measurements have different roles. The interface provides monitoring during video processing, but this is not a claim of a guaranteed real-time throughput.

The application is documented for local Windows execution, using Python, PyTorch and PySide6, with optional CUDA acceleration. Performance on other environments has not been independently reproduced in this documentation.


[Back to project overview](../README.md)
