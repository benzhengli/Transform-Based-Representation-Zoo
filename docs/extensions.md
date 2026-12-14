# Extensions and open questions

[Zoo](../README.md) / Sections IV and VI · [Latent tensor structure](latent-structure.md) · [Benchmarks →](benchmarks.md)

[Multiple directions](#multiple-directions) · [Higher orders](#higher-orders) · [Machine learning](#machine-learning) · [Open questions](#open-questions)

## Multiple directions

A mode-3 transform treats the third axis differently from the first two. In a video, that axis is often time. Reorienting the tensor can expose correlations along a spatial axis. Some methods aggregate penalties across orientations, while others couple the transforms or model gradients to encourage smoothness.

| Ref. | Paper | Venue | Year |
| --- | --- | --- | ---: |
| 134 | [The Twist Tensor Nuclear Norm for Video Completion](https://doi.org/10.1109/TNNLS.2016.2611525) | IEEE TNNLS | 2017 |
| 135 | [Tensor completion based on triple tubal nuclear norm](https://www.mdpi.com/1999-4893/11/7/94) | Algorithms | 2018 |
| 57 | [Mixed noise removal in hyperspectral image via low-fibered-rank regularization](https://doi.org/10.1109/TGRS.2019.2940534) | IEEE TGRS | 2020 |
| 133 | [Tensor Recovery With Weighted Tensor Average Rank](https://doi.org/10.1109/TNNLS.2022.3182541) | IEEE TNNLS | 2024 |
| 14, 136 | [Robust tensor decomposition via orientation invariant tubal nuclear norms](https://doi.org/10.1007/s11431-021-1976-2) | Science China Technological Sciences | 2022 |
| 137 | [Guaranteed Tensor Recovery Fused Low-rankness and Smoothness](https://ieeexplore.ieee.org/document/10078018) · [Code](https://github.com/wanghailin97/Guaranteed-Tensor-Recovery-Fused-Low-rankness-and-Smoothness) | IEEE TPAMI | 2023 |
| 138 | [Hyperspectral Image Denoising via Transformed Tensor Nuclear Norm and Nonconvex Regularization in Spatial-Spectral Gradient Domains](https://ieeexplore.ieee.org/document/11262236) | IEEE TGRS | 2025 |
| 139 | [Exponential-Family Tensor Completion via Nonconvex Dual Total-Variation Regularization](https://doi.org/10.1109/TSP.2026.3716059) | IEEE TSP | 2026 |
| 140 | [Multi-Dimensional Visual Data Completion via Low-Rank Tensor Representation Under Coupled Transform](https://ieeexplore.ieee.org/document/9372832) | IEEE TIP | 2021 |
| 141 | [Multiplex Transformed Tensor Decomposition for Multidimensional Image Recovery](https://ieeexplore.ieee.org/document/10153488/) · [Code](https://github.com/yipengliu/mttd) | IEEE TIP | 2023 |
| 131 | [CoNoT: Coupled Nonlinear Transform-Based Low-Rank Tensor Representation for Multidimensional Image Completion](https://ieeexplore.ieee.org/document/9946011) | IEEE TNNLS | 2024 |

## Higher orders

Consider a color video with height, width, channel, and time axes. An **unfolding** can keep two axes as the matrix dimensions and combine the others into a tube index. The choice of axes determines which variables share a matrix. **Recursive and multi-mode constructions** instead define products or apply transforms along several modes.

### Unfoldings

WSTNN [142] combines penalties over mode pairs. Balanced unfoldings [143] lead to overlapped and latent norms. The [multispectral experiment](benchmarks.md#multispectral-images) uses the overlapped variant, OTNN.

| Ref. | Paper | Venue | Year |
| --- | --- | --- | ---: |
| 142 | [Tensor N-tubal rank and its convex relaxation for low-rank tensor recovery](https://www.sciencedirect.com/science/article/pii/S0020025520303923) · [Code](https://github.com/YuBangZheng/code_WSTNN) | Information Sciences | 2020 |
| 143 | [Balanced Unfolding Induced Tensor Nuclear Norms for High-Order Tensor Completion](https://doi.org/10.1109/TNNLS.2024.3373384) | IEEE TNNLS | 2025 |

### Recursive products and multi-mode transforms

| Ref. | Paper | Venue | Year |
| --- | --- | --- | ---: |
| 144 | [An order-p tensor factorization with applications in imaging](https://doi.org/10.1137/110841229) | SIAM J. Sci. Comput. | 2013 |
| 145 | [Low-rank high-order tensor completion with applications in visual data](https://ieeexplore.ieee.org/document/9730793) · [Code](https://github.com/Qinwenjinswu/TIP-Code) | IEEE TIP | 2022 |
| 146 | [Nonconvex Robust High-Order Tensor Completion Using Randomized Low-Rank Approximation](https://ieeexplore.ieee.org/document/10496551) | IEEE TIP | 2024 |
| 147 | [HOT-SVD: Higher order t-singular value decomposition for tensors based on tensor-tensor product](https://doi.org/10.1007/s40314-022-02107-7) | Computational and Applied Mathematics | 2022 |
| 148 | [Multi-Dimensional Visual Data Restoration: Uncovering the Global Discrepancy in Transformed High-Order Tensor Singular Values](https://doi.org/10.1109/TIP.2024.3475738) | IEEE TIP | 2024 |
| 149 | [Dual-Enhanced High-Order Self-Learning Tensor Singular Value Decomposition for Robust Principal Component Analysis](https://doi.org/10.1109/TAI.2024.3373388) | IEEE TAI | 2024 |
| 150 | [Revisiting high-order tensor singular value decomposition from basic element perspective](https://ieeexplore.ieee.org/document/10665981) · [Code](https://github.com/liu-sheng/code_METNN) | IEEE TSP | 2024 |

## Machine learning

### Regression and multitask learning

A transform may act on the model parameters. For example, a tensor of regression coefficients can share a small set of latent directions across responses or related tasks. LoRT [153] studies how to transfer information between regression problems.

| Ref. | Paper | Venue | Year |
| --- | --- | --- | ---: |
| 151 | [Tensor Regression](https://doi.org/10.1561/2200000087) | Found. Trends Mach. Learn. | 2021 |
| 152 | [Regularized high dimension low tubal-rank tensor regression](https://doi.org/10.1214/22-EJS2004) | Electronic Journal of Statistics | 2022 |
| 153 | [Low-Rank Tensor Transitions (LoRT) for Transferable Tensor Regression](https://openreview.net/forum?id=huu5JErrT1) · [Code](https://github.com/pingzaiwang/LoRT) | ICML | 2025 |
| 154 | [Multilinear multitask learning by transformed tensor singular value decomposition](https://doi.org/10.1016/j.mlwa.2023.100479) · [Code](https://github.com/xjzhang008/MLMTL) | Machine Learning with Applications | 2023 |

### Multi-view learning and clustering

Each view contributes a representation, affinity matrix, or alignment matrix. Stacking these matrices makes the view index a candidate transform axis. Low-rank structure can then capture agreement between views.

| Ref. | Paper | Venue | Year |
| --- | --- | --- | ---: |
| 155 | [Tensor Multi-Rank Constraint Guided Anchor-Wise Adaptive Alignment for Multi-View Clustering](https://doi.org/10.1109/TKDE.2026.3656199) | IEEE TKDE | 2026 |
| 156 | [Essential tensor learning for multi-view spectral clustering](https://ieeexplore.ieee.org/document/8736495) · [Code](https://github.com/sikid/Code-for-ETLMSC) | IEEE TIP | 2019 |
| 157 | [TPpred-ATMV: therapeutic peptide prediction by adaptive multi-view tensor learning model](https://academic.oup.com/bioinformatics/article/38/10/2712/6564690?login=false) · [Code](https://github.com/cokeyk/TPpred-ATMV) | Bioinformatics | 2022 |
| 158 | [Data-Adaptive Transformed Bilateral Tensor Low-Rank Representation for Clustering](https://arxiv.org/abs/2510.20077) · [Code](https://github.com/xianchaoxiu/TBTLRR) | arXiv | 2025 |
| 159 | [Robust Corrupted Data Recovery and Clustering via Generalized Transformed Tensor Low-Rank Representation](https://doi.org/10.1109/TNNLS.2022.3215983) | IEEE TNNLS | 2024 |
| 160 | [Nonconvex Low-Rank Tensor Representation for Multi-View Subspace Clustering With Insufficient Observed Samples](https://ieeexplore.ieee.org/document/10938849) | IEEE TKDE | 2025 |

## Further reading

These related papers extend the collection beyond the survey's numbered references.

| Paper | Venue | Year |
| --- | --- | ---: |
| [Infrared small target detection based on partial sum of the tensor nuclear norm](https://www.mdpi.com/2072-4292/11/4/382) | Remote Sensing | 2019 |
| [Attention-guided low-rank tensor completion](https://ieeexplore.ieee.org/document/10601492) · [Code](https://github.com/mtntruong/AGTC) | IEEE TPAMI | 2024 |
| [Advanced High-Order Graph Convolutional Networks with Assorted Time-Frequency Transforms](https://ieeexplore.ieee.org/document/11429643) | IEEE/CAA Journal of Automatica Sinica | 2026 |
| [ReFTA: Breaking the weight reconstruction bottleneck in tensorized parameter-efficient fine-tuning](https://cvpr.thecvf.com/virtual/2026/poster/38595) | CVPR | 2026 |
| [Quadratic Tensor Nuclear Norm for Multi-Dimensional Data Recovery](https://doi.org/10.1088/1361-6420/aecd1b) | Inverse Problems (accepted manuscript) | 2026 |

## Open questions

- **Streaming data.** When does a change in temporal structure justify updating the transform as well as the factors? [Incremental t-SVD](https://doi.org/10.1109/TNNLS.2025.3578117) [172] provides a starting point for basis updates.
- **Pretrained priors.** Which features of a latent tensor transfer when the sensor, spectral bands, or spatial resolution change?
- **Optimization.** How can one control the cost and stability of joint updates to a learned transform and a deep latent model?
- **Model selection.** How do sampling geometry and data coherence affect the choice of transform and latent structure? The [three experiments](benchmarks.md) illustrate distinct observation patterns.

[Survey bibliography](../references.bib) · [Recovery and benchmarks](benchmarks.md)
