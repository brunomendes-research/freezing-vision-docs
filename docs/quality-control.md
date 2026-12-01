# Quality Control and Tracking

Mask validity checks identify unsuitable segmentation outputs before temporal calculations. Missing or invalid detections are distinguished from valid measurements.

- Record invalid tracking intervals separately.
- Avoid interpreting missing detections as immobility.
- Require continuous candidate measurements for episode confirmation.
- Display tracking coverage alongside freezing summaries.
- Preserve records that support subsequent review.

```mermaid
flowchart TD
    A[Mask estimate] --> B{Valid detection?}
    B -->|No| C[Invalid interval]
    B -->|Yes| D[Movement measurements]
    D --> E{Candidate criteria met?}
    E -->|No| F[Movement state]
    E -->|Yes| G[Temporal confirmation]
    G --> H[Episode or short candidate]
```

A valid mask or a computationally confirmed episode does not establish expert agreement. Quality checks address software and measurement conditions rather than independent behavioral validity.

[Back to project overview](../README.md)
