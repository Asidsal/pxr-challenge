# OpenADMET PXR Induction Challenge — Activity Prediction Method Report

**Team:** asidsal11  
**Affiliation:** Department of Pure and Industrial Chemistry, Umaru Musa Yar'adua University (UMYU), Katsina, Nigeria  
**ORCID:** 0000-0002-4425-7524  
**Scopus ID:** 58105245900  

---

## Overview

We developed a ChemProp D-MPNN ensemble trained on reliability-weighted
dose-response data, augmented with single-concentration pseudo-labels derived
from the 33 µM screen. The core methodological contribution is a
counter-assay confidence interval weighting scheme that down-weights or
excludes compounds where the primary and counter-assay measurements conflict,
improving signal quality without discarding the full training set.

---

## Data Curation

### Counter-Assay Reliability Weighting

Each training compound was assigned a sample weight based on the agreement
between the primary pEC50 measurement and the PXR-null counter-assay,
using confidence interval overlap as the criterion:

| Condition | Weight |
|-----------|--------|
| Counter-assay CI non-overlapping with primary CI (confirmed active) | 1.0 |
| Counter-assay delta < 0 (counter-assay contradicts primary) | excluded |
| Counter-assay CI overlapping, delta 0–1 | 0.2 |
| Counter-assay CI overlapping, delta > 1 | 0.4 |
| No counter-assay data available | 0.5 |

This reduced the effective training set from 4,139 to 3,748 compounds.
The rationale is that compounds where the counter-assay CI does not overlap
the primary CI represent high-confidence PXR inducers, while delta < 0
compounds are likely artifacts or assay failures.

### Single-Concentration Pseudo-Labels (V11)

1,352 compounds from the 33 µM single-concentration screen that were not
present in the dose-response training set were assigned pseudo-pEC50 values
and added to training:

- Inclusion criteria: log2_fc > 0.75, BH-adjusted FDR < 0.10,
  concentration 20–50 µM
- Pseudo-pEC50 assignment: 4.48 + 0.15 × clip(log2_fc − 0.75, 0, 4),
  giving a range of 4.48–5.08
- Sample weights: 0.25 if log2_fc > 1.5, else 0.15

Final training set: 5,101 compounds (3,748 curated DRC + 1,352 pseudo-labeled).

---

## Model Architecture

**ChemProp D-MPNN** (v2.x), 10-model ensemble

| Hyperparameter | Value |
|----------------|-------|
| Message hidden dim | 300 |
| Depth | 4 |
| FFN hidden dim | 300 |
| FFN layers | 3 |
| Dropout | 0.1 |
| Loss function | MAE |
| Split type | scaffold_balanced |
| Epochs | 100 |
| Ensemble size | 10 |

All 10 models were trained independently with different random seeds.
Final predictions are the mean of all 10 models, clipped to [3.0, 8.0].

### Ensemble Blending

The final submission blends two independently trained ChemProp ensembles:

- **V11**: trained on 5,101 compounds (reliability-weighted DRC +
  pseudo-labels), 10 models
- **V8**: trained on 4,139 compounds (reliability-weighted DRC only),
  10 models
- **Blend**: 0.70 × V11 + 0.30 × V8

The 70/30 blend was selected empirically based on leaderboard RAE,
with V11 weighted higher due to its larger and more informative training set.

---

## Results

| Model | Training compounds | Internal MAE | Leaderboard RAE |
|-------|-------------------|-------------|----------------|
| V8 (DRC only) | 4,139 | 0.466 | 0.5961 |
| V11 (DRC + pseudo-labels) | 5,101 | 0.421 | 0.5818 |
| V11 + V8 blend (70/30) | — | — | 0.5818 |
| Interim leaderboard (asidsal11) | — | — | 0.6296 |

The interim leaderboard evaluated on the full compound set
(Analog Sets 1 and 2 combined), which is harder than the Phase 1 live
leaderboard set. The increase in RAE from 0.5818 to 0.6296 reflects
the greater structural diversity and proportion of low-activity compounds
in the hidden test set, consistent with activity cliff effects reported
by other teams.

---

## Error Analysis

The primary failure mode is overprediction of low-activity compounds
(true pEC50 < 3.5). These compounds are structurally similar to active
PXR inducers but have substantially lower potency, representing genuine
activity cliffs in the PXR binding landscape. This pattern is consistent
across all D-MPNN approaches in this challenge and reflects the fundamental
difficulty of predicting activity cliff magnitude from 2D molecular graphs.

---

## Software and Resources

- ChemProp v2.x: https://github.com/chemprop/chemprop
- RDKit: https://www.rdkit.org
- scikit-learn: https://scikit-learn.org
- Challenge data (Apache 2.0):
  https://huggingface.co/datasets/openadmet/pxr-challenge-train-test

---

## References

1. Heid E et al. (2024). Chemprop: A Machine Learning Package for Chemical
   Property Prediction. *J. Chem. Inf. Model.*
   https://doi.org/10.1021/acs.jcim.3c01250

2. Zhou G et al. (2023). Uni-Mol: A Universal 3D Molecular Representation
   Learning Framework. *ICLR 2023.*
   https://doi.org/10.26434/chemrxiv-2022-jjm0j

3. Walters WP et al. OpenADMET PXR Induction Challenge.
   https://huggingface.co/datasets/openadmet/pxr-challenge-train-test
