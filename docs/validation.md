# Validation and Reproducibility

## Separate evaluation tasks

Animal segmentation has documented internal evaluation on a reserved test subset. The complete behavioral freezing classification has not undergone formal comparison with specialist manual annotations in the documented release.

Intersection over union measures spatial mask agreement; it is not a measure of behavioral classification sensitivity, specificity or episode agreement.

Independent animal- or video-level partitioning and cross-laboratory generalization are not established by the available public documentation.

## Research validation priorities

- Compare automated episode classifications with qualified human annotations.
- Evaluate agreement in episode timing, duration and session summaries.
- Document acquisition conditions and the effect of tracking coverage.
- Assess generalization using appropriate independent biological and recording units.

These are proposed evaluation priorities, not completed experiments.

## Traceability

The documented software records execution metadata, configuration information and SHA-256 hashes of video or model artifacts when applicable. Automated tests are documented for temporal episode logic and invalid tracking handling.

The presence of tests and integrity records is not evidence that tests were independently executed here, that experiments were reproduced, or that behavioral validity has been established.

[Back to project overview](../README.md)
