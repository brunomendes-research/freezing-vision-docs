# Reporting and Reproducibility

## Structured outputs

| Output | Information |
| --- | --- |
| Per-minute summaries | Valid duration, invalid duration and estimated freezing |
| Episode records | Onset, end, duration and manual review fields |
| Sample logs | Temporal measurements and computational states |
| Diagnostics | Tracking and processing quality indicators |
| Execution metadata | Configuration, region of interest, software version and environment |
| Excel reports | Consolidated summaries and review-oriented tables |

The documented application exports CSV, JSON and Excel records. Metadata may include SHA-256 integrity identifiers for input and model artifacts when available.

## Software verification

The private source documentation records unit tests covering temporal episode handling, interruption by invalid masks and interval accounting. Their presence does not establish that they were executed during preparation of this public documentation or that behavioral validity has been demonstrated.

Software versions, recording conditions, configuration revisions and annotation protocols should be recorded for controlled experimental comparisons.

The public repository provides documentation only; independent execution or reproduction of the training and analysis pipeline is not possible from this repository alone.


[Back to project overview](../README.md)
