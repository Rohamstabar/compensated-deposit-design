# Supporting information

**Compensated deposit design for geometry assurance of additively remanufactured metal components**

Roham Sadeghi Tabar, Adam Lindkvist, Stefan Cedergren, Kristina Wärmefjord, Omid Nejadseyfi, Can Ayas, Matthijs Langelaar, Rikard Söderberg

Numbers in brackets refer to the reference list of the paper; the two references cited here are listed at the end. All results were computed with the simulations reported in the paper. The tables are also provided as CSV files in [`data/`](data/).


## S1. Inherent strain simulation

The inherent strains follow the two-level procedure of Lindkvist et al. [19], which does not calibrate the strains on test builds (Lorin et al. [21]). (1) A mesoscale transient thermomechanical simulation deposits five layers of 0.25 mm, each in a straight line along a block substrate of 40 × 12 mm and 6.3 mm height, with nominal process settings. (2) The plastic strain is averaged over a set of representative elements in the centre of the deposited material. (3) The thermal strain between the solidus and room temperature is added. (4) The resulting inherent strain is assigned to the elements of every layer when the layer is activated in the part-scale model of RD&T. In [19], the part-scale result of this procedure was verified against a transient thermo-elasto-plastic simulation of a compressor blade repair; in [21], the procedure predicted measured distortions of strain bridges without calibration, with practically equal results for mean and layer-wise inherent strains. No experimental data of the present blades were used for calibration; the scans of the leading-edge repair (Section 3 of the paper) are an independent check.

**Table S1.** Mesoscale model and inherent strain of the Ti-6Al-4V deposit (normal components; x and y in the layer plane, z along the build direction).

| Item | Value |
|---|---|
| Mesoscale substrate | block 40 × 12 × 6.3 mm |
| Deposited layers | 5 layers of 0.25 mm, each deposited in a straight line along the block |
| Averaging | plastic strain of representative elements in the centre of the deposit |
| Inherent strain ε<sub>i</sub> (x, y, z) | -0.023875, -0.023558, -0.010650 |
| Thermal strain θΔT (isotropic) | -0.01936 (solidus to room temperature) |
| Plastic part ε<sub>p</sub> = ε<sub>i</sub> − θΔT (x, y, z) | -0.004515, -0.004198, +0.008710 (sum -0.000003, i.e., volume-preserving) |
| Material data | Ti-6Al-4V from JMatPro: temperature-dependent elasticity (180 temperature points) and von Mises hardening (32 temperature points), isotropic |
| Application | same inherent strain in every layer and every design, applied at layer activation |

**Table S2.** Part-scale solver settings (RD&T inherent strain finite element solver, from the run logs).

| Item | Value |
|---|---|
| Analysis | quasi-static, one load step per deposited layer (12 steps for the compensated designs) |
| Equation solver | PARDISO (direct), 4 threads |
| Nonlinear iterations | Newton with line search, at most 90 iterations, absolute residual tolerance 10<sup>−3</sup> |
| Elements | linear tetrahedra; base 80,930, deposit 87,328 (refined first layer) |
| Joint | bonded contact found by proximity search: 1,707 pairs in all compensated runs (uncompensated 1,714) |
| Layers | elements assigned by the height of their centroids, 1 mm pitch |
| Boundary condition | root face clamped |
| Run time | 5–18 min per simulation on a Core i9, 2.2 GHz, 64 GB RAM |


## S2. Simulated designs

Table S3 lists all simulations of the compensation study on the refined model (deposit mesh M2). The design variables are those of Eq. (4) of the paper with <i>d</i><sub>b</sub> = 0.5 mm and <i>m</i> = 0.05 mm. The definitive screening design (DSD) uses the conference matrix of order 6 with one unused factor; the six Latin hypercube samples maximize the minimum distance to all earlier designs in the inner 80% of the box. <i>p</i><sub>0</sub> with thick transition (TS3f) and the linear compensation complete the 21 training runs; FO01 is the surrogate optimum. <i>J</i> is the RMS of |<b><i>d</i></b>| on the outer deposit surface, P95 its 95th percentile, and the missing material is the largest inward offset of the wall from a smooth blend at the joint.

**Table S3.** Design variables and results of all simulations on the refined model (lengths in mm; quality = normalized ratio of volume to cubed RMS edge length). Data: [`data/designs.csv`](data/designs.csv).

| Run | Role | a<sub>s</sub> | a<sub>t</sub> | a<sub>n</sub> | β | h<sub>T</sub> | J | P95 | Max | Missing | Min. quality | Volume [mm³] |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| FN0 | uncompensated | – | – | – | – | – | 0.4779 | 0.864 | 0.941 | 0.170 | 0.198 | 558.1 |
| FLin | linear | 1.000 | 1.000 | 1.000 | 0.000 | 3.000 | 0.2241 | 0.435 | 0.564 | 0.046 | 0.195 | 647.6 |
| TS3f | p0, thick transition | 1.117 | 1.357 | 0.959 | 0.524 | 3.000 | 0.1561 | 0.261 | 0.380 | 0.043 | 0.198 | 658.4 |
| FC00 | DSD centre | 1.130 | 1.600 | 0.850 | 0.640 | 2.750 | 0.1420 | 0.257 | 0.342 | 0.053 | 0.199 | 663.3 |
| FD01 | DSD | 1.130 | 1.850 | 0.970 | 1.040 | 3.500 | 0.1962 | 0.448 | 0.590 | 0.041 | 0.204 | 673.5 |
| FD02 | DSD | 1.330 | 1.600 | 0.970 | 0.240 | 2.000 | 0.1666 | 0.304 | 0.429 | 0.118 | 0.188 | 673.2 |
| FD03 | DSD | 1.330 | 1.850 | 0.850 | 1.040 | 2.000 | 0.1824 | 0.441 | 0.596 | 0.082 | 0.200 | 668.5 |
| FD04 | DSD | 1.330 | 1.350 | 0.970 | 0.640 | 3.500 | 0.1662 | 0.274 | 0.393 | 0.040 | 0.197 | 660.1 |
| FD05 | DSD | 1.330 | 1.350 | 0.730 | 1.040 | 2.750 | 0.1444 | 0.257 | 0.360 | 0.048 | 0.202 | 646.4 |
| FD06 | DSD | 1.330 | 1.850 | 0.730 | 0.240 | 3.500 | 0.1661 | 0.279 | 0.467 | 0.053 | 0.191 | 678.6 |
| FD07 | DSD | 1.130 | 1.350 | 0.730 | 0.240 | 2.000 | 0.1550 | 0.280 | 0.410 | 0.094 | 0.193 | 651.9 |
| FD08 | DSD | 0.930 | 1.600 | 0.730 | 1.040 | 3.500 | 0.1535 | 0.294 | 0.396 | 0.053 | 0.206 | 653.9 |
| FD09 | DSD | 0.930 | 1.350 | 0.850 | 0.240 | 3.500 | 0.1688 | 0.302 | 0.405 | 0.046 | 0.199 | 656.7 |
| FD10 | DSD | 0.930 | 1.850 | 0.730 | 0.640 | 2.000 | 0.1570 | 0.286 | 0.434 | 0.110 | 0.200 | 666.5 |
| FD11 | DSD | 0.930 | 1.850 | 0.970 | 0.240 | 2.750 | 0.1885 | 0.339 | 0.466 | 0.084 | 0.197 | 681.9 |
| FD12 | DSD | 0.930 | 1.350 | 0.970 | 1.040 | 2.000 | 0.1478 | 0.237 | 0.324 | 0.063 | 0.206 | 649.3 |
| FS01 | Latin hypercube | 1.065 | 1.725 | 0.797 | 0.823 | 2.264 | 0.1471 | 0.301 | 0.411 | 0.072 | 0.201 | 662.8 |
| FS02 | Latin hypercube | 1.178 | 1.403 | 0.774 | 0.538 | 2.575 | 0.1380 | 0.239 | 0.329 | 0.052 | 0.197 | 653.8 |
| FS03 | Latin hypercube | 1.219 | 1.761 | 0.914 | 0.684 | 3.236 | 0.1610 | 0.302 | 0.420 | 0.043 | 0.198 | 673.3 |
| FS04 | Latin hypercube | 0.997 | 1.541 | 0.842 | 0.955 | 2.755 | 0.1441 | 0.264 | 0.347 | 0.049 | 0.204 | 655.6 |
| FS05 | Latin hypercube | 1.286 | 1.611 | 0.881 | 0.353 | 3.049 | 0.1538 | 0.270 | 0.355 | 0.053 | 0.193 | 670.5 |
| FS06 | Latin hypercube | 1.088 | 1.496 | 0.936 | 0.428 | 2.351 | 0.1531 | 0.274 | 0.395 | 0.073 | 0.197 | 663.3 |
| FO01 | optimum | 1.101 | 1.430 | 0.743 | 0.867 | 2.693 | 0.1301 | 0.218 | 0.264 | 0.048 | 0.202 | 649.8 |

**Table S4.** Mesh study: first deposit layer refined at the walls (M2 is the model of FO01). Data: [`data/mesh_study.csv`](data/mesh_study.csv).

| Level | Design | First layer [mm] | Deposit tetrahedra | J | P95 | Max | Missing |
|---|---|---|---|---|---|---|---|
| M0 | FO01 | 1.04 | 4741 | 0.1315 | 0.211 | 0.282 | 0.096 |
| M0 | uncompensated | 1.04 | 4741 | 0.4753 | 0.857 | 0.946 | 0.235 |
| M0 | p0, no transition | 1.04 | 4741 | 0.0815 | 0.154 | 0.235 | 0.213 |
| M1 | uncompensated | 0.5 | 40739 | 0.4742 | 0.866 | 0.947 | 0.159 |
| M1 | p0, no transition | 0.5 | 40739 | 0.1338 | 0.251 | 0.369 | 0.218 |
| M1 | FO01 | 0.5 | 40739 | 0.1247 | 0.211 | 0.262 | 0.043 |
| M2 | uncompensated | 0.35 | 87328 | 0.4779 | 0.864 | 0.941 | 0.170 |
| M2 | p0, no transition | 0.35 | 87328 | 0.1439 | 0.264 | 0.385 | 0.206 |
| M2 | FO01 | 0.35 | 87328 | 0.1301 | 0.218 | 0.263 | 0.048 |
| M3 | uncompensated | 0.25 | 198500 | 0.4152 | 0.724 | 0.810 | 0.139 |
| M3 | p0, no transition | 0.25 | 198500 | 0.1502 | 0.273 | 0.396 | 0.200 |
| M3 | FO01 | 0.25 | 198500 | 0.1333 | 0.223 | 0.266 | 0.049 |


## S3. Surrogate validation and optimizer

The surrogate of Eq. (7) of the paper uses the proper orthogonal decomposition of the 21 correction fields with the modes that retain 99.9% of their variance, and a quadratic polynomial without interaction terms per modal coefficient, fitted by least squares with a ridge term of 10<sup>−6</sup>. With 21 runs, a full quadratic model with all ten interactions has 21 coefficients and would interpolate the data; adding interaction terms increased the leave-one-out (LOO) error to 0.004–0.017 mm. The missing material at the joint is modeled by a second quadratic response (LOO error 0.016 mm). Table S5 gives the LOO predictions of the scalar metrics and the RMS error of the predicted deviation field for every training run, and Table S6 a hold-out test in which the surrogate is trained on the 15 runs of the DSD, the linear compensation and <i>p</i><sub>0</sub> only and predicts the seven later runs.

**Table S5.** Leave-one-out validation of the 21-run surrogate: simulated and predicted J, P95 and maximum of |<b><i>d</i></b>| on the deposit surface, and RMS error of the predicted deviation field (mm). FLin lies outside the design box; without it, the J error is 0.0027 mm. Data: [`data/surrogate_loo.csv`](data/surrogate_loo.csv).

| Run | J sim. | J pred. | P95 sim. | P95 pred. | Max sim. | Max pred. | Field error |
|---|---|---|---|---|---|---|---|
| FLin | 0.2241 | 0.2362 | 0.435 | 0.480 | 0.564 | 0.619 | 0.0383 |
| FC00 | 0.1420 | 0.1400 | 0.257 | 0.254 | 0.342 | 0.334 | 0.0071 |
| TS3f | 0.1561 | 0.1585 | 0.261 | 0.268 | 0.380 | 0.396 | 0.0089 |
| FD01 | 0.1962 | 0.2030 | 0.448 | 0.478 | 0.589 | 0.631 | 0.0177 |
| FD02 | 0.1666 | 0.1677 | 0.304 | 0.308 | 0.429 | 0.430 | 0.0145 |
| FD03 | 0.1824 | 0.1801 | 0.441 | 0.434 | 0.596 | 0.582 | 0.0143 |
| FD04 | 0.1662 | 0.1646 | 0.274 | 0.275 | 0.393 | 0.366 | 0.0194 |
| FD05 | 0.1444 | 0.1484 | 0.257 | 0.263 | 0.360 | 0.382 | 0.0227 |
| FD06 | 0.1660 | 0.1668 | 0.279 | 0.279 | 0.467 | 0.457 | 0.0156 |
| FD07 | 0.1550 | 0.1523 | 0.280 | 0.278 | 0.410 | 0.372 | 0.0141 |
| FD08 | 0.1535 | 0.1491 | 0.294 | 0.271 | 0.396 | 0.376 | 0.0162 |
| FD09 | 0.1688 | 0.1667 | 0.302 | 0.294 | 0.405 | 0.464 | 0.0218 |
| FD10 | 0.1570 | 0.1569 | 0.286 | 0.293 | 0.434 | 0.458 | 0.0219 |
| FD11 | 0.1885 | 0.1895 | 0.339 | 0.338 | 0.466 | 0.466 | 0.0148 |
| FD12 | 0.1478 | 0.1508 | 0.237 | 0.248 | 0.324 | 0.336 | 0.0171 |
| FS01 | 0.1471 | 0.1455 | 0.301 | 0.290 | 0.412 | 0.399 | 0.0112 |
| FS02 | 0.1380 | 0.1376 | 0.239 | 0.239 | 0.329 | 0.314 | 0.0086 |
| FS03 | 0.1609 | 0.1630 | 0.302 | 0.310 | 0.420 | 0.432 | 0.0089 |
| FS04 | 0.1441 | 0.1414 | 0.264 | 0.259 | 0.347 | 0.354 | 0.0103 |
| FS05 | 0.1538 | 0.1547 | 0.270 | 0.276 | 0.355 | 0.351 | 0.0091 |
| FS06 | 0.1531 | 0.1509 | 0.274 | 0.271 | 0.395 | 0.387 | 0.0087 |
| RMS error |  | 0.0037 |  | 0.014 |  | 0.025 | 0.0153 (mean) |

**Table S6.** Hold-out validation: surrogate trained on 15 runs (FLin, TS3f, FC00, FD01–FD12) predicting runs that were not used for training (mm). Linear superposition alone is given for comparison. Data: [`data/surrogate_holdout.csv`](data/surrogate_holdout.csv).

| Run | J sim. | J pred. | J linear | P95 sim. | P95 pred. | Max sim. | Max pred. | Field error |
|---|---|---|---|---|---|---|---|---|
| FS01 | 0.1471 | 0.1454 | 0.2921 | 0.301 | 0.289 | 0.412 | 0.404 | 0.0128 |
| FS02 | 0.1380 | 0.1382 | 0.1711 | 0.239 | 0.240 | 0.329 | 0.319 | 0.0102 |
| FS03 | 0.1609 | 0.1628 | 0.2971 | 0.302 | 0.310 | 0.420 | 0.434 | 0.0094 |
| FS04 | 0.1441 | 0.1415 | 0.2414 | 0.264 | 0.258 | 0.347 | 0.358 | 0.0108 |
| FS05 | 0.1538 | 0.1547 | 0.2245 | 0.270 | 0.276 | 0.355 | 0.351 | 0.0099 |
| FS06 | 0.1531 | 0.1514 | 0.1843 | 0.274 | 0.270 | 0.395 | 0.388 | 0.0084 |
| FO01 | 0.1301 | 0.1297 | 0.2045 | 0.218 | 0.215 | 0.263 | 0.263 | 0.0070 |
| RMS error |  | 0.0015 |  |  | 0.007 |  | 0.009 | 0.0098 (mean) |

For FO01, predicted with the 21-run surrogate before it was simulated, the predicted field deviates from the simulated one by 0.0063 mm RMS and 0.032 mm at most; the predicted P95 and maximum are 0.216 and 0.263 mm against 0.218 and 0.263 mm simulated. Fig. S1 and Table S7 show where the field error occurs: it grows with the height above the cut and is largest near the tip, where the deposit deforms most.

![Figure S1](figures/FigureS1_field_validation_FO01.png)

*Figure S1. Field-level validation for FO01: (a) predicted against simulated deviation magnitude at the 709 deposit surface nodes; (b) nodal prediction error over the height above the cut.*

**Table S7.** Prediction error of the FO01 field per height band and face (mm). Data: [`data/fo01_field_error_by_region.csv`](data/fo01_field_error_by_region.csv).

| Region | Nodes | RMS | Max |
|---|---|---|---|
| 0-1 mm | 70 | 0.0013 | 0.006 |
| 1-3 mm | 191 | 0.0019 | 0.009 |
| 3-6 mm | 246 | 0.0060 | 0.030 |
| 6-20 mm | 202 | 0.0095 | 0.032 |
| +t face | 291 | 0.0052 | 0.021 |
| −t face | 260 | 0.0066 | 0.030 |
| top | 158 | 0.0075 | 0.032 |

**Table S8.** Optimizer settings and convergence.

| Item | Value |
|---|---|
| Algorithm | differential evolution (SciPy), followed by a bounded quasi-Newton polish (L-BFGS-B) |
| Population, generations | 20 per variable, i.e., 100 candidates; at most 300 generations; tolerance 10<sup>−8</sup> |
| Bounds | coded design box of Table 3 of the paper |
| Joint constraint | penalty 50·max(0, predicted missing material − 0.05 mm) |
| Repeatability | 5 seeds: predicted J = 0.12974–0.12974 mm |
| Stopping | after adding FO01 to the data, the re-optimized J is 0.1297 mm at a coded distance of 0.019 from FO01 |
| Cost | 23 simulations of 5–18 min each, plus manual preparation of each model; fitting, cross-validation and optimization of the surrogate take less than a minute |


## S4. Sensitivity and uncertainty

<b>Amplitude.</b> The deviation for an amplitude factor κ is <b><i>d</i></b> = <b><i>c</i></b> + κ<b><i>u</i></b><sub>c</sub>. Table S9 and Fig. S2 compare fixed designs with the surrogate optimum for each κ and with two robust designs optimized on the surrogate for the mean and for the maximum of J over κ = 0.65–1.35. An amplitude error leaves (1 − κ)<b><i>u</i></b><sub>c</sub>, so no fixed design is accurate over the whole range: the robust designs lower J at κ = 0.65 at the cost of a higher J near κ = 1 or for κ > 1. At κ = 0.65, the largest deviation of FO01 occurs 8.8 mm above the cut on the +t face, where FO01 predeforms by 1.37 mm along <b><i>t</i></b>.

**Table S9.** J (mm) for the simulated displacement scaled by κ: uncompensated, linear and FO01 from the simulated fields; maximum |<b><i>d</i></b>| of FO01 and of the uncompensated repair; surrogate predictions for the re-optimized and the two robust designs. Data: [`data/kappa_sensitivity.csv`](data/kappa_sensitivity.csv).

| κ | Uncomp. | Linear | FO01 | FO01 max | Uncomp. max | Re-optimized | Robust (mean) | Robust (min–max) |
|---|---|---|---|---|---|---|---|---|
| 0.65 | 0.311 | 0.157 | 0.213 | 0.643 | 0.611 | 0.158 | 0.187 | 0.273 |
| 0.80 | 0.382 | 0.156 | 0.143 | 0.442 | 0.753 | 0.110 | 0.123 | 0.196 |
| 0.90 | 0.430 | 0.183 | 0.121 | 0.330 | 0.847 | 0.108 | 0.111 | 0.158 |
| 1.00 | 0.478 | 0.224 | 0.130 | 0.263 | 0.941 | 0.130 | 0.132 | 0.143 |
| 1.10 | 0.526 | 0.273 | 0.167 | 0.343 | 1.035 | 0.157 | 0.176 | 0.158 |
| 1.20 | 0.573 | 0.325 | 0.217 | 0.446 | 1.129 | 0.188 | 0.229 | 0.196 |
| 1.35 | 0.645 | 0.409 | 0.303 | 0.615 | 1.270 | 0.249 | 0.317 | 0.273 |

![Figure S2](figures/FigureS2_kappa_robustness.png)

*Figure S2. J over the amplitude factor κ; the shaded band is the range of the scan comparison.*

Robust designs: mean over κ: <i>a</i><sub>s</sub> = 1.041, <i>a</i><sub>t</sub> = 1.350, <i>a</i><sub>n</sub> = 0.732, β = 0.860, <i>h</i><sub>T</sub> = 2.659; min–max over κ: <i>a</i><sub>s</sub> = 1.194, <i>a</i><sub>t</sub> = 1.580, <i>a</i><sub>n</sub> = 0.764, β = 1.040, <i>h</i><sub>T</sub> = 2.699. The re-optimized designs for κ = 0.8 and 0.9 reach the lower bounds of <i>a</i><sub>t</sub> and <i>a</i><sub>n</sub>.

**Table S10.** Combined effect of core variation and amplitude: J (mm) of FO01 on the nominal core and the ten non-ideal cores for κ = 0.8–1.2 (simulated fields scaled by κ). Range 0.118–0.245 mm, i.e., 57–74% below the uncompensated repair at the same κ. Data: [`data/cores_kappa.csv`](data/cores_kappa.csv).

| Core | κ = 0.80 | κ = 0.90 | κ = 1.00 | κ = 1.10 | κ = 1.20 |
|---|---|---|---|---|---|
| nominal | 0.143 | 0.121 | 0.130 | 0.167 | 0.217 |
| V01 | 0.144 | 0.119 | 0.126 | 0.160 | 0.209 |
| V02 | 0.142 | 0.118 | 0.126 | 0.162 | 0.213 |
| V03 | 0.142 | 0.118 | 0.127 | 0.164 | 0.214 |
| V04 | 0.139 | 0.121 | 0.136 | 0.176 | 0.229 |
| V05 | 0.139 | 0.121 | 0.137 | 0.177 | 0.230 |
| V06 | 0.146 | 0.122 | 0.130 | 0.164 | 0.213 |
| V07 | 0.143 | 0.130 | 0.149 | 0.192 | 0.245 |
| V08 | 0.148 | 0.120 | 0.123 | 0.154 | 0.202 |
| V09 | 0.138 | 0.123 | 0.142 | 0.184 | 0.238 |
| V10 | 0.145 | 0.121 | 0.129 | 0.165 | 0.214 |

**Table S11.** Sensitivity of the FO01 design to the decomposition of <b><i>u</i></b><sub>0</sub>, the allowance <i>m</i> and the blend length <i>d</i><sub>b</sub> (surrogate, correction δ unchanged, first-order estimate): change of the compensation field on the deposit surface and predicted J (mm). The compensation differs only below <i>h</i><sub>T</sub>; the interface motion is 0.160 mm RMS, of which a rigid-body motion with a rotation of 0.57° explains 90%. Data: [`data/decomposition_allowance_sensitivity.csv`](data/decomposition_allowance_sensitivity.csv).

| Variant | Δc RMS | Δc max | Predicted J |
|---|---|---|---|
| harmonic extension (paper) | – | – | 0.1297 |
| rigid-body fit + harmonic residual | 0.0027 | 0.0099 | 0.1296 |
| extrusion along n | 0.0060 | 0.0325 | 0.1311 |
| m = 0.0 mm, d<sub>b</sub> = 0.25 mm | – | – | 0.1299 |
| m = 0.0 mm, d<sub>b</sub> = 0.5 mm | – | – | 0.1299 |
| m = 0.0 mm, d<sub>b</sub> = 1.0 mm | – | – | 0.1299 |
| m = 0.025 mm, d<sub>b</sub> = 0.25 mm | – | – | 0.1296 |
| m = 0.025 mm, d<sub>b</sub> = 0.5 mm | – | – | 0.1296 |
| m = 0.025 mm, d<sub>b</sub> = 1.0 mm | – | – | 0.1296 |
| m = 0.05 mm, d<sub>b</sub> = 0.25 mm | – | – | 0.1297 |
| m = 0.05 mm, d<sub>b</sub> = 1.0 mm | – | – | 0.1297 |
| m = 0.1 mm, d<sub>b</sub> = 0.25 mm | – | – | 0.1315 |
| m = 0.1 mm, d<sub>b</sub> = 0.5 mm | – | – | 0.1315 |
| m = 0.1 mm, d<sub>b</sub> = 1.0 mm | – | – | 0.1307 |

**Table S12.** Deposited volume per layer (mm³), nominal deposit and FO01, elements assigned by centroid height. The twelfth layer of FO01 is the raised tip. Data: [`data/layer_volumes.csv`](data/layer_volumes.csv).

| Layer | Nominal | FO01 | Ratio |
|---|---|---|---|
| 1 | 1.5 | 1.7 | 1.124 |
| 2 | 6.6 | 7.5 | 1.133 |
| 3 | 14.4 | 16.2 | 1.126 |
| 4 | 24.3 | 26.7 | 1.099 |
| 5 | 36.7 | 39.5 | 1.078 |
| 6 | 48.8 | 54.6 | 1.120 |
| 7 | 62.2 | 69.8 | 1.122 |
| 8 | 77.0 | 84.6 | 1.099 |
| 9 | 89.8 | 97.7 | 1.089 |
| 10 | 97.9 | 111.0 | 1.133 |
| 11 | 98.9 | 116.4 | 1.177 |
| 12 | 0.1 | 24.0 | – |
| total | 558.1 | 649.8 | 1.164 |

<b>Local frame.</b> The frame <b><i>E</i></b> is fixed. The outward normals of the deposit side walls deviate from <b><i>t</i></b> by 5.3° in the median and 21.2° at the 95th percentile (58° at most, at the leading and trailing edges). For a wall normal inclined by φ, the effective scale factor along the normal is <i>a</i><sub>t</sub>cos²φ + <i>a</i><sub>s</sub>sin²φ, which for FO01 differs from <i>a</i><sub>t</sub> by less than 3% at φ = 21°.

<b>Objective variants.</b> With area weighting of the surface nodes or with the normal component of <b><i>d</i></b>, FO01 reduces the RMS deviation by 72–76%; including the interface nodes, by 68%.


## S5. Scan comparison and non-ideal cores

**Table S13.** Measured normal deviation of the scanned leading-edge repair and its error against the simulation (mm), second reconstruction of the as-built deposit (Table 1 of the paper). Ratio: least-squares factor of measured on simulated deviation; it was 0.87 with the first reconstruction and 2.7 with the nominal edge. Data: [`data/scan_comparison.csv`](data/scan_comparison.csv).

| Region | Meas. RMS | Error RMS | Mean error | P95 |error| | r | Ratio |
|---|---|---|---|---|---|---|
| Deposit | 1.33 | 0.55 | +0.06 | 0.59 | 0.85 | 0.89 |
| Blade 0–3 mm | 0.71 | 0.41 | +0.09 | 0.40 | 0.86 | 0.78 |
| Blade 3–25 mm | 0.31 | 0.18 | −0.01 | 0.31 | 0.98 | 0.65 |
| Base > 25 mm | 0.08 | 0.06 | +0.01 | 0.10 | 0.70 | 0.68 |

**Table S14.** Parameters of the synthetic cores (skin model shapes). The values are assumptions of plausible size, not derived from a measured population. Data: [`data/core_variation_model.csv`](data/core_variation_model.csv).

| Component | Model | Parameter |
|---|---|---|
| Bow (along t), lean (along s) | cantilever shape ξ²(3 − ξ)/2 over the span ξ | standard deviation at the tip 0.12 mm and 0.08 mm |
| Twist about the stacking line | same shape | standard deviation 0.2° at the tip |
| Waviness along t | stationary Gaussian random field, squared exponential covariance | σ = 0.03 mm, correlation length 15 mm |
| Thickness | Gaussian random field as normal offset | σ = 0.02 mm, correlation length 10 mm |
| Leading-edge erosion | band of width 2.5 mm, growing with ξ² | depth up to 0.12 mm at the tip |
| Sampling | Latin hypercube of the mode amplitudes | 10 cores, truncated at ±2.5σ |
| Constraints | root block nominal (locating frame), cut face on the nominal plane | local deviations faded in over 4 mm above the airfoil root |
| Resulting deviation | on the blade | 0.03–0.11 mm RMS, at most 0.36 mm |


## References

[19] Lindkvist A, Lorin S, Lindkvist L, Wärmefjord K, Cedergren S, Söderberg R (2024) Simulating the Geometric Distortion of Remanufactured Parts Using the Inherent Strain Method. Procedia CIRP 129:169–174.

[21] Lorin S, Ramesh Sagar V, Cromvik C, Edelvik F, Wärmefjord K, Söderberg R (2024) Geometry Prediction Simulation for Metal Additive Manufacturing: A Calibration-free Approach. Proceedings of the ASME 2024 International Mechanical Engineering Congress and Exposition, IMECE2024-145272.
