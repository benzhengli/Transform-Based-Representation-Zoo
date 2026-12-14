# Recovery and benchmarks

[Zoo](../README.md) / Section V · [Multispectral images](#multispectral-images) · [Traffic speeds](#traffic-speeds) · [Spatial transcriptomics](#spatial-transcriptomics)

The survey compares three ways measurements can be missing. The scores below come from the revised manuscript. Dataset links lead to the original sources. For MATLAB examples of DFT, unitary, framelet, and nonlinear transforms, see [Trans-TNN-Toolbox](https://github.com/benzhengli/Trans-TNN-Toolbox). We plan to release the survey scripts and adapted data after peer review.

## Multispectral images

**[CAVE](https://cave.cs.columbia.edu/repository/Multispectral) · 32 scenes · 95% missing entries · five independent masks per scene**

Each tube contains a pixel's spectrum. The experiment masks individual entries at random. It evaluates PSNR and [SSIM](https://doi.org/10.1109/TIP.2003.819861) over all pixels in each band, then averages across bands. Intensities are scaled to [0, 1], so the peak value for PSNR is 1.

| Model family | Methods in Figure 7 |
| --- | --- |
| Fixed linear transforms | [TNN](https://doi.org/10.1109/TPAMI.2019.2891655), [DCTTNN](https://ieeexplore.ieee.org/document/8953215) |
| Data-dependent linear transforms | [UTNN](https://doi.org/10.1002/nla.2299), [DTNN](https://ieeexplore.ieee.org/document/9525838) |
| Nonlinear and group-tube transforms | [NTTNN](https://doi.org/10.1007/s10915-022-01937-1), [NTNN](https://doi.org/10.1088/1361-6420/ae2ef7), [DELTA](https://doi.org/10.1109/TPAMI.2025.3630339) |
| Balanced unfoldings and continuous factorization | [OTNN](https://doi.org/10.1109/TNNLS.2024.3373384), [LRTFR](https://doi.org/10.1109/TPAMI.2023.3341688) |

On the *Balloons* scene, mean PSNR across the five masks was **41.42 dB for DELTA**, 40.34 dB for LRTFR, 38.40 dB for NTNN, and 36.05 dB for OTNN. Figure 7 in the survey compares all 32 scenes.

## Traffic speeds

**[Guangzhou Urban Traffic Speed](https://zenodo.org/records/1205229) · 214 road segments × 61 days × 144 ten-minute intervals**

A frontal slice fixes the time of day across all roads and days. Each test removes a contiguous block of slices. The methods are TNN, DCTTNN, UTNN, DTNN, and [FunTNN](https://doi.org/10.1137/24M1644687). Evaluation covers the masked entries whose reference speed is nonzero. Lower mean absolute percentage error (MAPE) and root mean square error (RMSE) indicate better recovery.

[Functional transforms](transform-design.md#functional-transforms) can evaluate a slice at an unobserved time coordinate. FunTNN had the lowest mean error on both metrics in all three cases. Table III gives the following comparison with DTNN, the runner-up by mean error.

| Slices missing | FunTNN MAPE (%) | DTNN MAPE (%) | FunTNN RMSE | DTNN RMSE |
| --- | ---: | ---: | ---: | ---: |
| 15 (≈10%) | 12.02 ± 6.77 | 12.68 ± 6.63 | 4.90 ± 1.44 | 5.01 ± 1.08 |
| 22 (≈15%) | 14.14 ± 6.36 | 16.57 ± 4.34 | 5.68 ± 1.30 | 6.61 ± 0.68 |
| 36 (25%) | 14.89 ± 3.49 | 20.25 ± 1.18 | 7.53 ± 1.62 | 9.70 ± 1.69 |

Values are means ± sample standard deviations over ten runs. UTNN and DTNN use the TNN reconstruction to construct a basis or initialize the dictionary, respectively.

![Five reconstructions and the reference traffic speeds for the 40th frontal slice of the Guangzhou tensor.](../figures/traffic-slice.png)

*Figure 9.* The 40th frontal slice when 22 time intervals are missing. Columns correspond to road segments and rows to days. The color scale shows speed in km/h. Compare the narrow vertical bands of low speeds in the FunTNN reconstruction (e) and the reference (f).

### Related traffic models

These papers study other uses of tensor representations for traffic data, including graph regularization and event detection.

| Ref. | Paper | Venue | Year |
| --- | --- | --- | ---: |
| 54 | [Scalable low-rank tensor learning for spatiotemporal traffic data imputation](https://doi.org/10.1016/j.trc.2021.103226) | Transp. Res. C | 2021 |
| 55 | [Graph Spectral Regularized Tensor Completion for Traffic Data Imputation](https://doi.org/10.1109/TITS.2021.3098637) | IEEE TITS | 2022 |
| 56 | [A Unified Spatio-Temporal and Coupled Multi-View Tensor Framework for Simultaneous Traffic Data Reconstruction and Event Detection](https://doi.org/10.1016/j.trc.2026.105967) · [Code](https://github.com/quanyumath/USCMT) | Transp. Res. C | 2026 |

## Spatial transcriptomics

**[10x Genomics Mouse Brain Section (Coronal)](https://www.10xgenomics.com/datasets/mouse-brain-section-coronal-1-standard-1-1-0) · 2,702 valid spots · 50 genes · 74 × 49 enclosing grid**

Each valid spot has a tube of 50 measurements. Locations outside the tissue are excluded. The experiment randomly masks measured nonzero entries at valid spots and evaluates both relative error and PSNR on the masked set. The PSNR peak is the largest reference value in that set.

The comparison includes [nonnegative matrix factorization](https://proceedings.neurips.cc/paper/2000/hash/f9d1152547c0bde01830b7e8bd60024c-Abstract.html) (non-LRMF), TNN with zero padding (TNN-ZP), interpolation (TNN-Inter) or weighting (TNN-W), and [SIR-LRTC](https://doi.org/10.1145/3701235). SIR-LRTC learns a regular latent grid from the irregular support and uses the best TNN-ZP reconstruction as a warm start.

| Missing | SIR-LRTC RelErr ↓ | TNN-ZP RelErr ↓ | SIR-LRTC PSNR (dB) ↑ | TNN-ZP PSNR (dB) ↑ |
| --- | ---: | ---: | ---: | ---: |
| 50% | 0.1793 ± 0.0010 | 0.2152 ± 0.0011 | 25.15 ± 0.05 | 23.57 ± 0.05 |
| 70% | 0.2058 ± 0.0011 | 0.2326 ± 0.0008 | 23.96 ± 0.04 | 22.90 ± 0.03 |
| 90% | 0.2601 ± 0.0015 | 0.2752 ± 0.0015 | 21.94 ± 0.05 | 21.45 ± 0.05 |

Table IV reports means ± sample standard deviations over ten runs. SIR-LRTC had the lowest mean relative error and the highest mean PSNR among the five methods at each missing rate.

## Recovery guarantees

For a set of observed entries $\Omega$, completion asks for a tensor that agrees with the data on $\Omega$ and satisfies a structural prior. With a fixed transform, a common choice is to minimize the sum of nuclear norms of transformed frontal slices.

The DFT-based exact recovery result [65] assumes incoherence and Bernoulli sampling. Other analyses use unitary transforms [70], leverage-score sampling [162], or factorized optimization [163, 164]. Removing a block of time slices violates the independent-entry sampling model. The traffic results therefore measure behavior outside that guarantee.

| Ref. | Paper | Venue | Year |
| --- | --- | --- | ---: |
| 161 | [The power of convex relaxation: Near-optimal matrix completion](https://doi.org/10.1109/TIT.2010.2044061) | IEEE TIT | 2010 |
| 162 | [Adaptive sampling with tensor leverage scores for exact low-rank third-order tensor completion](https://doi.org/10.1016/j.apm.2024.115744) | Applied Mathematical Modelling | 2025 |
| 163 | [Guaranteed Nonconvex Low-Rank Tensor Estimation via Scaled Gradient Descent](https://www.jmlr.org/papers/v27/25-0012.html) | JMLR | 2026 |
| 164 | [Low-Tubal-Rank Tensor Recovery via Factorized Gradient Descent](https://doi.org/10.1109/TSP.2024.3504292) | IEEE TSP | 2024 |
| 165 | [Non-Convex Tensor Recovery from Local Measurements](https://doi.org/10.1609/aaai.v39i20.35462) | AAAI | 2025 |

## Optimization

| Algorithm | Examples | What happens at each step? |
| --- | --- | --- |
| ADMM | TNN, DCTTNN | Split the data constraint from slice-wise singular value thresholding. |
| Proximal alternating minimization | DTNN, NTTNN, NTNN | Alternate updates to the transform and the other variable blocks with proximal terms. |
| Adam | S2NTNN, DTR | Update network parameters using gradients of the fitting objective. |
| ADMM with inner Adam updates | S2NTNN-TV, H2TF | Alternate outer constraint updates with inner network optimization. |

Repeated slice decompositions, transform applications, and network updates contribute different costs. The standard ergodic rate for convex two-block ADMM [168] depends on assumptions that generally fail for jointly trained neural models.

| Ref. | Paper | Venue | Year |
| --- | --- | --- | ---: |
| 166 | [Distributed Optimization and Statistical Learning via the Alternating Direction Method of Multipliers](https://doi.org/10.1561/2200000016) | Found. Trends Mach. Learn. | 2011 |
| 94 | [Proximal Alternating Minimization and Projection Methods for Nonconvex Problems: An Approach Based on the Kurdyka-Łojasiewicz Inequality](https://doi.org/10.1287/moor.1100.0449) | Mathematics of Operations Research | 2010 |
| 167 | [Adam: A Method for Stochastic Optimization](https://arxiv.org/abs/1412.6980) | ICLR | 2015 |
| 168 | [On the O(1/n) Convergence Rate of the Douglas-Rachford Alternating Direction Method](https://doi.org/10.1137/110836936) | SIAM J. Numer. Anal. | 2012 |

[Survey bibliography](../references.bib) · [Back to the Zoo](../README.md)
