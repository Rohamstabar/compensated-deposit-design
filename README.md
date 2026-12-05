# Compensated deposit design for geometry assurance of additively remanufactured metal components — supporting information

This repository holds the supporting information of the paper

> Roham Sadeghi Tabar, Adam Lindkvist, Stefan Cedergren, Kristina Wärmefjord, Omid Nejadseyfi, Can Ayas, Matthijs Langelaar, Rikard Söderberg. *Compensated deposit design for geometry assurance of additively remanufactured metal components*. Submitted to CIRP Annals – Manufacturing Technology (STC Dn), manuscript CIRP-S-26-00537.


## Contents

| Path | Content |
|---|---|
| [`SUPPORTING_INFORMATION.md`](SUPPORTING_INFORMATION.md) | Sections S1–S5: inherent strain simulation, simulated designs, surrogate validation and optimizer, sensitivity and uncertainty, scan comparison and non-ideal cores (Tables S1–S14, Figures S1–S2) |
| [`docs/Supporting_Information.pdf`](docs/Supporting_Information.pdf) | the same content as PDF |
| [`data/core_variation_model.csv`](data/core_variation_model.csv) | variation model of the synthetic cores (Table S14) |
| [`data/cores_kappa.csv`](data/cores_kappa.csv) | ten non-ideal cores combined with amplitude errors (Table S10) |
| [`data/decomposition_allowance_sensitivity.csv`](data/decomposition_allowance_sensitivity.csv) | decomposition, allowance and blend length (Table S11) |
| [`data/designs.csv`](data/designs.csv) | design variables and results of all 23 simulations (Table S3) |
| [`data/fo01_field_error_by_region.csv`](data/fo01_field_error_by_region.csv) | prediction error of the FO01 field per region (Table S7) |
| [`data/inherent_strain.csv`](data/inherent_strain.csv) | inherent, thermal and plastic strain components of the deposit (Table S1) |
| [`data/kappa_sensitivity.csv`](data/kappa_sensitivity.csv) | amplitude sensitivity and robust designs (Table S9) |
| [`data/layer_volumes.csv`](data/layer_volumes.csv) | deposited volume per layer (Table S12) |
| [`data/mesh_study.csv`](data/mesh_study.csv) | mesh study M0–M3 (Table S4) |
| [`data/scan_comparison.csv`](data/scan_comparison.csv) | comparison with the scanned leading-edge repair (Table S13) |
| [`data/surrogate_holdout.csv`](data/surrogate_holdout.csv) | hold-out validation on runs not used for training (Table S6) |
| [`data/surrogate_loo.csv`](data/surrogate_loo.csv) | leave-one-out validation of the surrogate (Table S5) |
| [`figures/`](figures/) | Figures S1 and S2 |

## Notation

Lengths are in mm. *J* is the RMS of the deviation magnitude |**d**| from the target geometry on the outer surface of the deposit, P95 its 95th percentile. The design variables are the scale factors *a*<sub>s</sub>, *a*<sub>t</sub>, *a*<sub>n</sub> along the chord **s**, the thickness **t** and the interface normal **n**, the height gradient β and the transition height *h*<sub>T</sub>. Runs: FN0 uncompensated, FLin linear compensation, TS3f preliminary design *p*<sub>0</sub> with thick transition, FC00 centre and FD01–FD12 definitive screening design, FS01–FS06 Latin hypercube samples, FO01 surrogate optimum.

## Availability

The process simulations use the proprietary RD&T solver, and the blade geometry cannot be shared, so meshes and deviation fields are not included.
