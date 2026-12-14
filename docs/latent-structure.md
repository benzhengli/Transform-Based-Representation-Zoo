# Latent tensor structure

[Zoo](../README.md) / Sections III-F and III-G · [Transform design](transform-design.md) · [Extensions →](extensions.md)

Write the reconstruction as $\mathcal{X}=f_\xi(\mathcal{Z})$. The map $f_\xi$ converts latent coefficients into measurements. The model for $\mathcal{Z}$ determines which coefficients are allowed or preferred. For instance, a Fourier reconstruction can use either a nuclear-norm penalty on the slices of $\mathcal{Z}$ or an explicit rank bound on their factors.

## Slice-wise factorizations

<p align="center">
  <img src="../figures/tsvd-framework.png" alt="The product of three matrix factors gives each latent slice. A mode-3 transform then reconstructs the data tensor." width="700">
</p>

In classical t-SVD, each latent slice has the form $Z_k=U_k S_k V_k^H$. The inverse DFT recombines the slices. If repeated SVDs dominate the computation, one option is to write $Z_k=A_k B_k$ with inner dimension $r$. This bounds each slice rank by $r$. Another option is to use a reduced QR factorization and apply regularization to a smaller matrix.

| Ref. | Paper | Venue | Year |
| --- | --- | --- | ---: |
| 112 | [Tensor factorization for low-rank tensor completion](https://ieeexplore.ieee.org/document/8066348) · [Author page](https://panzhous.github.io/publication/) | IEEE TIP | 2018 |
| 113 | [A Fast Tensor Completion Method Based on Tensor QR Decomposition and Tensor Nuclear Norm Minimization](https://ieeexplore.ieee.org/abstract/document/9627784) | IEEE TCI | 2021 |
| 114 | [Tensor completion via tensor QR decomposition and ℓ₂,₁-norm minimization](https://www.sciencedirect.com/science/article/abs/pii/S0165168421002772) | Signal Processing | 2021 |
| 115 | [Tensor LU and QR decompositions and their randomized algorithms](https://doi.org/10.52547/CMCMA.1.1.1) | Comput. Math. Comput. Model. Appl. | 2022 |
| 116 | [An efficient algorithm for computing the approximate t-URV and its applications](https://doi.org/10.1007/s10915-022-01956-y) | J. Sci. Comput. | 2022 |
| 117 | [Randomized QLP decomposition for third-order tensors with unitary transform](https://doi.org/10.1007/s10915-026-03390-w) · [Code](https://github.com/YoungukKwon/RTQLP) | J. Sci. Comput. | 2026 |

## Sampling and streaming

In t-CUR, the same row and column indices select submatrices in each transformed slice. Selecting these indices commutes with the mode-3 DFT, so the model can work with sampled horizontal and lateral slices of the original tensor. For a stream of observations, a sketch or incrementally updated basis can reduce the need to revisit earlier data.

| Ref. | Paper | Venue | Year |
| --- | --- | --- | ---: |
| 118 | [Fast randomized algorithms for t-product based tensor operations and decompositions with applications to imaging data](https://doi.org/10.1137/17M1159932) | SIAM J. Imaging Sci. | 2018 |
| 119 | [Tensor CUR decomposition under T-product and its perturbation](https://doi.org/10.1080/01630563.2022.2056198) | Numer. Funct. Anal. Optim. | 2022 |
| 120 | [Fast cross tensor approximation for image and video completion](https://doi.org/10.1016/j.sigpro.2023.109121) | Signal Processing | 2023 |
| 121 | [SR-TCUR: Scalable and robust tubal CUR decomposition for large-scale multidimensional tensors](https://doi.org/10.1016/j.neucom.2025.131826) | Neurocomputing | 2026 |
| 123 | [Coseparable nonnegative tensor factorization with t-CUR decomposition](https://doi.org/10.1137/23M1625998) | SIAM J. Matrix Anal. Appl. | 2024 |
| 124 | [Linear-map-based tensor CUR decomposition for robust video foreground-background separation](https://doi.org/10.1109/LSP.2026.3711540) | IEEE SPL | 2026 |
| 122 | [Effective Streaming Low-Tubal-Rank Tensor Approximation via Frequent Directions](https://doi.org/10.1109/TNNLS.2022.3181097) | IEEE TNNLS | 2024 |
| 128 | [Grassmannian Optimization for Online Tensor Completion and Tracking With the t-SVD](https://doi.org/10.1109/TSP.2022.3164837) | IEEE TSP | 2022 |
| 172 | [IncTSVD: Incremental Tensor Singular Value Decomposition of Multidimensional Streaming Data](https://doi.org/10.1109/TNNLS.2025.3578117) | IEEE TNNLS | 2025 |

## Tensor networks

![Six fourth-order examples. The upper row shows CP, Tucker, and block term models. The lower row shows tensor train, tensor ring, and a fully connected tensor network.](../figures/tensor-networks.png)

An open edge denotes a data index. An edge connecting factors denotes an index summed over in a contraction. The slashed nodes enforce equal indices. The diagrams use fourth-order tensors. For third-order tensors, the following connections let us identify the reconstruction transform and the structure of the latent slices.

- **Tucker** · The third factor matrix plays the role of the reconstruction transform. The latent slices share the first and second factor matrices, with a different core slice between them.
- **Block term** · Expand a linear dictionary reconstruction as a sum of outer products between latent matrices and dictionary columns. Factoring each matrix gives the rank-$(L_r,L_r,1)$ block term form, with a separate pair of factors per block.
- **Tensor train** · The last core supplies the dictionary. The first core supplies a left factor shared across the latent slices.
- **Tensor ring** · A two-factor t-product under a fixed invertible transform has a ring representation. The transform and its inverse determine the third core, leaving two factors to learn.

| Ref. | Paper | Venue | Year |
| --- | --- | --- | ---: |
| 2 | [Tensor decompositions and applications](https://doi.org/10.1137/07070111X) | SIAM Review | 2009 |
| 21 | [The expression of a tensor or a polyadic as a sum of products](https://doi.org/10.1002/sapm192761164) | Stud. Appl. Math. | 1927 |
| 22 | [Some mathematical notes on three-mode factor analysis](https://doi.org/10.1007/BF02289464) | Psychometrika | 1966 |
| 23 | [Decompositions of a Higher-Order Tensor in Block Terms—Part II: Definitions and Uniqueness](https://doi.org/10.1137/070690729) | SIAM J. Matrix Anal. Appl. | 2008 |
| 25 | [Functional Block-Term Decomposition for Multi-Dimensional Time-Series Signal Recovery](https://doi.org/10.1109/TSP.2026.3732864) | IEEE TSP | 2026 |
| 26 | [Tensor-Train Decomposition](https://doi.org/10.1137/090752286) | SIAM J. Sci. Comput. | 2011 |
| 27 | [Tensor ring decomposition](https://arxiv.org/abs/1606.05535) | arXiv | 2016 |
| 28 | [Fully-Connected Tensor Network Decomposition and Its Application to Higher-Order Tensor Completion](https://doi.org/10.1609/aaai.v35i12.17321) | AAAI | 2021 |
| 29 | [A Structure-Revealing Tensor Network Paradigm and Its Applications](https://doi.org/10.1109/TPAMI.2026.3735826) | IEEE TPAMI | 2026 |
| 129 | [Block tensor ring decomposition: Theory and application](https://doi.org/10.1109/TSP.2025.3589059) | IEEE TSP | 2025 |

## Neural representations

![Two neural reconstructions. The first factors latent slices separately. The second generates a latent tensor from a fixed noise input. Both use a learned transform to reconstruct the data.](../figures/neural-tensor-representations.png)

| Model | How is the latent tensor specified? | What reconstructs the data? |
| --- | --- | --- |
| HLRTF [130] | Two factors per slice | A hierarchical nonlinear transform |
| H2TF [125] | A hierarchy of matrix products and nonlinear layers per slice | A learned hierarchical transform |
| DTR [126] | A generator maps fixed noise to the whole tensor, coupling its slices | A second network |
| 3DeepRep [127] | Three directional latent tensors with slice-wise nuclear-norm penalties | Three learned transforms whose outputs are fused |

The two panels show why the location of the network matters. In (a), the factor widths directly bound the rank of each latent slice. In (b), the generator couples the slices without an explicit rank bound.

| Ref. | Paper | Venue | Year |
| --- | --- | --- | ---: |
| 130 | [HLRTF: Hierarchical Low-Rank Tensor Factorization for Inverse Problems in Multi-Dimensional Imaging](https://doi.org/10.1109/CVPR52688.2022.01870) · [Code](https://github.com/YisiLuo/HLRTF) | CVPR | 2022 |
| 125 | [H2TF for hyperspectral image denoising: Where hierarchical nonlinear transform meets hierarchical matrix factorization](https://ieeexplore.ieee.org/abstract/document/10181304) | IEEE GRSL | 2023 |
| 126 | [DTR: A Unified Deep Tensor Representation Framework for Multimedia Data Recovery](https://ieeexplore.ieee.org/document/11045408) | IEEE TMM | 2025 |
| 127 | [3DeepRep: 3D deep low-rank tensor representation for hyperspectral image inpainting](https://doi.org/10.1016/j.neucom.2026.133160) | Neurocomputing | 2026 |
| 132 | [DeepTensor: Low-Rank Tensor Decomposition With Deep Network Priors](https://doi.org/10.1109/TPAMI.2024.3450575) | IEEE TPAMI | 2024 |

For learned transforms with explicit penalties, see [nonlinear transforms](transform-design.md#nonlinear-transforms) and [group-tube transforms](transform-design.md#group-tube-transforms). For broader surveys of tensor networks and neural representations, see [40], [45], and [46].

| Ref. | Paper | Venue | Year |
| --- | --- | --- | ---: |
| 40 | [Tensor network decomposition for data recovery: Recent advancements and future prospects](https://doi.org/10.1016/j.neunet.2025.107808) | Neural Networks | 2025 |
| 45 | [Tensor Networks Meet Neural Networks: A Survey and Future Perspectives](https://arxiv.org/abs/2302.09019) | arXiv | 2025 |
| 46 | [Deep tensor decomposition: A survey](https://doi.org/10.1016/j.neucom.2025.132074) | Neurocomputing | 2026 |

[Survey bibliography](../references.bib) · [Extensions and open questions](extensions.md)
