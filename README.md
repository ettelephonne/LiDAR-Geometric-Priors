# Geometric Priors for Airborne LiDAR Semantic Segmentation

## Research project

**Mitigating the Context–Density Trade-Off in Airborne LiDAR Semantic Segmentation through Non-Local Geometric Priors**

Étienne Clabaut and Samuel Foucher  
Université de Sherbrooke, Québec, Canada

## Overview

Airborne LiDAR semantic segmentation involves a fundamental trade-off between spatial context and local point density. Large observation windows provide broader contextual information but require substantial point subsampling, whereas smaller windows preserve local geometric details while limiting the perception of extensive structures.

This research investigates the integration of non-local geometric priors into Point Transformer V3 (PTv3) to mitigate this trade-off.

Geometric descriptors are extracted from complete LiDAR tiles through unsupervised geometric segmentation and surface merging, independently of semantic annotations. These descriptors provide information about geometric structures extending beyond the local observation window of the neural network.

The proposed approach is evaluated using airborne LiDAR data from the French national LiDAR HD program (IGN).

## Experimental framework

Two input representations are compared:

- **SC:** Spatial coordinates only (XYZ).
- **SC+GP:** Spatial coordinates combined with 40 geometric descriptors.

| Column dimensions | Point budget |
|---|---:|
| 50 × 50 m | 16,384 |
| 200 × 200 m | 16,384 |
| 200 × 200 m | 32,768 |

## Geographical footprints

The geographical footprints of the training, validation, and independent test datasets will be provided in GeoPackage format to ensure transparency and reproducibility.

The independent test dataset comprises 100 LiDAR tiles covering 100 km².

All geographical footprints use the Lambert-93 coordinate reference system (EPSG:2154).

## Source code availability

The source code will be made publicly available upon acceptance of the manuscript, including:

- Unsupervised geometric segmentation and surface merging.
- Non-local geometric descriptor extraction.
- PTv3 training.
- Full-tile inference.
- Quantitative evaluation and statistical analysis.

## Publication

Manuscript in preparation. The bibliographic reference and DOI will be added upon publication.
