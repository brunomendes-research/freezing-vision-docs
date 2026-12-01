# Scientific Methodology

## Segmentation

The documented model uses a U-Net with a ResNet18 encoder to estimate a binary mask of the mouse body core. The target is not necessarily the entire animal silhouette.

## Temporal measurements

Centroid velocity is the displacement of the mask centroid divided by elapsed time between valid measurements, expressed in pixels per second. Mask variation is defined as one minus intersection over union between successive masks.

Temporal smoothing is applied to support movement measurement. The displayed mask and the representation used for temporal calculations are distinct.

## Episode detection

Candidate immobility is identified when the available movement measures satisfy configured criteria. Sustained candidate intervals meeting the minimum duration are classified as computational freezing episodes; shorter candidates are not counted as confirmed episodes. Invalid measurements are handled separately and can interrupt continuity.

The configured thresholds are not presented as externally validated behavioral criteria. Pixel-based velocity depends on image scale and acquisition conditions.

## Interpretation

Behavioral freezing is an experimental construct requiring appropriate observation protocols. Low measured movement alone does not establish expert-confirmed freezing. The system is intended to support research review, not replace validated behavioral assessment.

[Back to project overview](../README.md)
