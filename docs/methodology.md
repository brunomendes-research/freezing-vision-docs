# Behavioral Analysis Methodology

## Body segmentation

The documented model uses a U-Net with a ResNet18 encoder to estimate a binary mask of the central body region. This target is not a full pose or skeletal representation of the animal.

## Temporal measurements

Centroid velocity is calculated from the displacement of the estimated mask centroid divided by the elapsed time between valid measurements. It is expressed in pixels per second, so it depends on video scale and resolution.

Mask variation is defined as:

```text
Mask variation = 1 - IoU(previous mask, current mask)
```

IoU is the intersection area divided by the union area of the two masks. This temporal overlap measurement is different from IoU calculated against manual reference annotations for segmentation evaluation.

The documented workflow applies temporal smoothing before movement classification.

## Episode detection

Candidate immobility requires both low centroid movement and low mask variation. Sustained candidate intervals are classified computationally as freezing episodes after a minimum-duration criterion. Shorter candidates are not counted as confirmed episodes. Invalid observations can interrupt episode continuity.

The criteria are configurable research parameters, not independently validated behavioral thresholds. Numerical settings and unpublished results remain private.


[Back to project overview](../README.md)
