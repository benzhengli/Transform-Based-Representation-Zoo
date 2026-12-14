# Transform design

[Zoo](../README.md) / Sections II and III-A–E · [Latent tensor structure →](latent-structure.md)

A transform determines which measurements contribute to a coefficient. In a multispectral image, that can mean the spectrum at one pixel, spectra from a neighborhood, or samples at a set of wavelengths. The prior imposed on the resulting coefficients is a [separate choice](latent-structure.md).

![Survey Figure 1. Transform families from the DFT through linear, nonlinear, group-tube, continuous, and spatially irregular models.](../figures/transform-design.png)

[Linear](#linear-transforms) · [Nonlinear](#nonlinear-transforms) · [Group-tube](#group-tube-transforms) · [Functional](#functional-transforms) · [Spatially irregular](#spatially-irregular-transforms)

## t-SVD foundations

In the classical t-product, a DFT along mode 3 turns circular convolution between tubes into elementwise multiplication. Each pair of corresponding frontal slices can then be multiplied as matrices. The tensor singular value decomposition (t-SVD) uses the same change of coordinates to compute one matrix SVD per transformed frontal slice.

For the DFT, truncating each transformed slice to rank $k$ gives a best approximation of tubal rank at most $k$ in Frobenius norm. A nonzero scalar multiple of a unitary transform preserves this argument up to scaling [50]. Invertibility alone lets us map the result back, but the Frobenius norm may change differently in different directions. [Exact recovery from incomplete observations](benchmarks.md#recovery-guarantees) requires additional sampling and incoherence assumptions.

For the matrix operations behind these steps, see [Börgers](https://doi.org/10.1137/1.9781611976922.ch23) [59] and [Golub and Kahan](https://doi.org/10.1137/0702016) [60].

| Ref. | Paper | Venue | Year |
| --- | --- | --- | ---: |
| 49 | [Factorization strategies for third-order tensors](https://doi.org/10.1016/j.laa.2010.09.020) | Linear Algebra Appl. | 2011 |
| 61 | [Third-order tensors as operators on matrices: a theoretical and computational framework with applications in imaging](https://doi.org/10.1137/110837711) | SIAM J. Matrix Anal. Appl. | 2013 |
| 62 | [Novel methods for multilinear data completion and de-noising based on tensor-SVD](https://doi.org/10.1109/CVPR.2014.485) | CVPR | 2014 |
| 63 | [Tensor-tensor products with invertible linear transforms](https://doi.org/10.1016/j.laa.2015.07.021) | Linear Algebra Appl. | 2015 |
| 64 | [Tensor robust principal component analysis with a new tensor nuclear norm](https://doi.org/10.1109/TPAMI.2019.2891655) · [Code](https://github.com/canyilu/Tensor-Robust-Principal-Component-Analysis-TRPCA) | IEEE TPAMI | 2020 |
| 65 | [Exact Tensor Completion Using t-SVD](https://doi.org/10.1109/TSP.2016.2639466) | IEEE TSP | 2017 |
| 50 | [Tensor-tensor algebra for optimal representation and compression of multiway data](https://doi.org/10.1073/pnas.2015851118) | PNAS | 2021 |

## Linear transforms

### Fixed bases and learned dictionaries

A square transform can rotate the tube coordinates. A rectangular map can project onto a smaller subspace or use an overcomplete dictionary. In the [traffic experiment](benchmarks.md#traffic-speeds), TNN and DCTTNN use fixed Fourier and cosine bases, UTNN estimates a basis from an initial reconstruction, and DTNN updates the dictionary during recovery.

| Ref. | Paper | Venue | Year |
| --- | --- | --- | ---: |
| 66 | [DCT based weighted adaptive multi-linear data completion and denoising](https://doi.org/10.1016/j.neucom.2018.08.038) | Neurocomputing | 2018 |
| 67 | [A fast algorithm for cosine transform based tensor singular value decomposition](https://arxiv.org/abs/1902.03070) | arXiv | 2019 |
| 68 | [Low-rank tensor completion with a new tensor nuclear norm induced by invertible linear transforms](https://ieeexplore.ieee.org/document/8953215) · [Code](https://github.com/canyilu/Tensor-robust-PCA-and-tensor-completion-under-linear-transform) | CVPR | 2019 |
| 69 | [Robust tensor completion using transformed tensor singular value decomposition](https://doi.org/10.1002/nla.2299) · [Code](https://github.com/xjzhang008/Transformed-Tensor-SVD) | Numer. Linear Algebra Appl. | 2020 |
| 70 | [Tensor completion by multi-rank via unitary transformation](https://doi.org/10.1016/j.acha.2023.03.007) | Appl. Comput. Harmon. Anal. | 2023 |
| 52 | [Framelet Representation of Tensor Nuclear Norm for Third-Order Tensor Completion](https://ieeexplore.ieee.org/document/9115254) · [Code](https://github.com/TaiXiangJiang/Framelet-TNN) | IEEE TIP | 2020 |
| 80 | [Slim Is Better: Transform-Based Tensor Robust Principal Component Analysis](https://doi.org/10.1109/TSP.2025.3577762) | IEEE TSP | 2025 |
| 81 | [Tensor Q-rank: new data dependent definition of tensor rank](https://doi.org/10.1007/s10994-021-05987-8) | Machine Learning | 2021 |
| 82 | [Projected tensor-tensor products for efficient computation of optimal multiway data representations](https://doi.org/10.1016/j.laa.2025.09.018) | Linear Algebra Appl. | 2026 |
| 83 | [Dictionary Learning With Low-Rank Coding Coefficients for Tensor Completion](https://ieeexplore.ieee.org/document/9525838) · [Demo](https://taixiangjiang.github.io/demos/dtnn/demo_index.html) | IEEE TNNLS | 2023 |
| 84 | [Bayesian Dictionary Learning on Robust Tubal Transformed Tensor Factorization](https://doi.org/10.1109/TNNLS.2023.3248156) · [Code](https://github.com/Qilun-Luo/Variational-Bayesian-Dictionary-Learning-on-Tensor-Factorization) | IEEE TNNLS | 2024 |

### Other priors and observation models

The same linear transform can support different penalties and noise models. For example, Poisson observations [73] change the data term, whereas a nonconvex rank surrogate [71, 72] changes how singular values are penalized.

| Ref. | Paper | Venue | Year |
| --- | --- | --- | ---: |
| 51 | [Low-Tubal-Rank Plus Sparse Tensor Recovery With Prior Subspace Information](https://doi.org/10.1109/TPAMI.2020.2986773) | IEEE TPAMI | 2021 |
| 58 | [Robust Low-Tubal-Rank Tensor Recovery From Binary Measurements](https://doi.org/10.1109/TPAMI.2021.3063527) | IEEE TPAMI | 2022 |
| 71 | [Low-Rank Tensor Learning by Generalized Nonconvex Regularization](https://doi.org/10.1109/TPAMI.2025.3650712) | IEEE TPAMI | 2026 |
| 72 | [Generalized Nonconvex Approach for Low-Tubal-Rank Tensor Recovery](https://doi.org/10.1109/TNNLS.2021.3051650) · [Code](https://github.com/wanghailin97/Generalized-Nonconvex-Approach-for-Low-Tubal-Rank-Tensor-Recovery) | IEEE TNNLS | 2022 |
| 73 | [Low Rank Tensor Completion With Poisson Observations](https://ieeexplore.ieee.org/document/9354598) · [Code](https://github.com/xjzhang008/LRTCPoisson) | IEEE TPAMI | 2022 |
| 74 | [Robust Low Transformed Multi-Rank Tensor Completion With Deep Prior Regularization for Multi-Dimensional Image Recovery](https://doi.org/10.1109/TBDATA.2023.3254156) · [Code](https://github.com/xjzhang008/Deep-Prior) | IEEE TBD | 2023 |
| 75 | [PALADIN: a novel plug-and-play 3D CS-MRI reconstruction method](https://doi.org/10.1088/1361-6420/adb8c6) | Inverse Problems | 2025 |
| 76 | [Degradation accordant plug-and-play for low-rank tensor recovery](https://doi.org/10.1016/j.patcog.2025.112612) · [Demo](https://taixiangjiang.github.io/demos/dap-plus/demo_index.html) | Pattern Recognition | 2026 |
| 77 | [Patched-tube unitary transform for robust tensor completion](https://doi.org/10.1016/j.patcog.2019.107181) | Pattern Recognition | 2020 |
| 78 | [Grouped tensor low-rank representation for multi-dimensional image recovery](https://doi.org/10.3934/ipi.2025055) | Inverse Problems and Imaging | 2026 |
| 79 | [OTLRM: Orthogonal Learning-based Low-Rank Metric for Multi-Dimensional Inverse Problems](https://doi.org/10.1609/aaai.v39i20.35427) · [Code](https://github.com/xianggkl/OTLRM) | AAAI | 2025 |

## Nonlinear transforms

NTTNN [85] adds an elementwise nonlinearity to a learned mode-3 projection. S2NTNN [86] stacks nonlinear layers and learns them from the observations. Both still regularize latent slices. A model that *generates* those slices makes a different choice about [latent structure](latent-structure.md#neural-representations).

| Ref. | Paper | Venue | Year |
| --- | --- | --- | ---: |
| 85 | [Nonlinear Transform Induced Tensor Nuclear Norm for Tensor Completion](https://doi.org/10.1007/s10915-022-01937-1) · [Code](https://github.com/benzhengli/NTTNN-code) | J. Sci. Comput. | 2022 |
| 86 | [Self-Supervised Nonlinear Transform-Based Tensor Nuclear Norm for Multi-Dimensional Image Recovery](https://ieeexplore.ieee.org/document/9780890) · [Code](https://github.com/YisiLuo/S2NTNN) | IEEE TIP | 2022 |
| 87 | [Fusion of low-rankness and smoothness under learnable nonlinear transformation for tensor completion](https://doi.org/10.1016/j.knosys.2024.111917) | Knowledge-Based Systems | 2024 |
| 88 | [Tensor recovery using the tensor nuclear norm based on nonconvex and nonlinear transformations](https://www.sciencedirect.com/science/article/abs/pii/S0165168424000197) | Signal Processing | 2024 |
| 89 | [Nonconvex Nonlinear Transformation of Low-Rank Approximation for Tensor Completion](https://www.mdpi.com/2076-3417/14/24/11895) | Applied Sciences | 2024 |
| 90 | [A nonlinear high-order transformations-based method for high-order tensor completion](https://www.sciencedirect.com/science/article/abs/pii/S0165168424001336) | Signal Processing | 2024 |
| 91 | [MNT-TNN: spatiotemporal traffic data imputation via compact multimode nonlinear transform-based tensor nuclear norm](https://www.sciencedirect.com/science/article/abs/pii/S0968090X25003523) · [Code](https://github.com/Luoauoa/MNT-TNN) | Transp. Res. C | 2025 |
| 92 | [Multidimensional nonlinear transform-based tensor representation for high-dimensional image reconstruction](https://www.sciencedirect.com/science/article/abs/pii/S0031320325003942) | Pattern Recognition | 2025 |
| 93 | [Nonlinear Transformed Low-Rank Quaternion Tensor Total Variation for Multidimensional Color Image Completion](https://ieeexplore.ieee.org/document/11421614) | IEEE TIP | 2026 |

## Group-tube transforms

![A single input tube at left and a spatial neighborhood of tubes at right. Each produces one output tube.](../figures/group-tube.png)

GTNN [95] combines a mode-3 map with spatial filtering. NTNN [97] learns sparse weights over a wider neighborhood. DELTA [96] combines convolution and attention with low-rank regularization on self-representation coefficients. The useful neighborhood depends on the image. A large window may mix materials across an edge.

| Ref. | Paper | Venue | Year |
| --- | --- | --- | ---: |
| 95 | [A Learnable Group-Tube Transform Induced Tensor Nuclear Norm and Its Application for Tensor Completion](https://doi.org/10.1137/22M1531907) | SIAM J. Imaging Sci. | 2023 |
| 96 | [DELTA: Deep Low-Rank Tensor Representation for Multi-Dimensional Data Recovery](https://doi.org/10.1109/TPAMI.2025.3630339) · [Demo](https://taixiangjiang.github.io/demos/DELTA_DEMO/demo_index.html) | IEEE TPAMI | 2026 |
| 97 | [Importance-aware nonlocal tensor nuclear norm for high-dimensional image recovery](https://doi.org/10.1088/1361-6420/ae2ef7) | Inverse Problems | 2026 |

## Functional transforms

Suppose the missing data correspond to an entire time interval. A functional model can evaluate a slice at a new time by weighting latent matrices with functions of that time. FT-SVD [53] uses functional atoms for this purpose. FLRTF [101] learns the coordinate map and matrix factors jointly. LRTFR [16] provides a related continuous Tucker model.

| Ref. | Paper | Venue | Year |
| --- | --- | --- | ---: |
| 16 | [Low-Rank Tensor Function Representation for Multi-Dimensional Data Recovery](https://doi.org/10.1109/TPAMI.2023.3341688) · [Code](https://github.com/YisiLuo/Continuous-Tensor-Toolbox) | IEEE TPAMI | 2024 |
| 53 | [Functional Tensor Singular Value Decomposition](https://doi.org/10.1137/24M1644687) | SIAM J. Sci. Comput. | 2025 |
| 98 | [Towards a Geometric Understanding of Tensor Learning via the t-Product](https://neurips.cc/virtual/2025/loc/san-diego/poster/120278) · [Code](https://github.com/pingzaiwang/BTR4tGeometry) | NeurIPS | 2025 |
| 99 | [Generalized Tensor Decomposition for Understanding Multi-Output Regression under Combinatorial Shifts](https://proceedings.neurips.cc/paper_files/paper/2024/hash/54ece32fe923c26b3de15d0da182e008-Abstract-Conference.html) · [Code](https://github.com/pingzaiwang/FtSVD4MORCDS) | NeurIPS | 2024 |
| 101 | [Functional Transform-Based Low-Rank Tensor Factorization for Multi-dimensional Data Recovery](https://doi.org/10.1007/978-3-031-72751-1_3) | ECCV | 2024 |
| 102 | [HiNCoT: Hierarchical Nonlinear Continuous Transform-based Tensor Representation for Multi-Dimensional Data Recovery](https://ojs.aaai.org/index.php/AAAI/article/view/39982) | AAAI | 2026 |
| 103 | [Gaussian Splatting-based Low-Rank Tensor Representation for Multi-Dimensional Image Recovery](https://cvpr.thecvf.com/virtual/2026/poster/38121) | CVPR | 2026 |
| 104 | [Neural Operator-Grounded Continuous Tensor Function Representation and Its Applications](https://arxiv.org/abs/2603.01812) | arXiv | 2026 |
| 105 | [Neural Operator-Based Continuous Tensor Representation for Thick Cloud Removal in Multiresolution Remote Sensing Images](https://doi.org/10.1109/TGRS.2026.3731463) | IEEE TGRS | 2026 |

The survey cites the [preprint of GSLR](https://arxiv.org/abs/2511.14270) as [103]. The table links to the conference version. See also the [RKFIT algorithm](https://doi.org/10.1137/15M1025426) [100] for rational approximation.

## Spatially irregular transforms

A spot outside the measured domain and a missing value at a valid spot play different roles. In LTA-TSVD [111], a learned spatial map combines the valid tubes into a rectangular latent grid. Each tube retains its original length. The observation constraint still acts at the measured locations. [See the irregular-support benchmark](benchmarks.md#spatial-transcriptomics).

| Ref. | Paper | Venue | Year |
| --- | --- | --- | ---: |
| 106 | [Separable Decomposition for Ragged Tensors](https://doi.org/10.1109/TPAMI.2026.3679727) | IEEE TPAMI | 2026 |
| 109 | [Superpixel-based robust tensor low-rank approximation for multimedia data recovery](https://doi.org/10.1016/j.knosys.2023.110812) | Knowledge-Based Systems | 2023 |
| 110 | [A convolutional low-rank continuous tensor representation for multi-dimensional data recovery](https://doi.org/10.1016/j.patcog.2026.114978) | Pattern Recognition | 2027 |
| 111 | [Learnable Transform-Assisted Tensor Decomposition for Spatio-Irregular Multidimensional Data Recovery](https://doi.org/10.1145/3701235) · [Code](https://github.com/haozhangSWJTU/Irregular-Tensor-Toolbox) | ACM TKDD | 2024 |

For background on these measurements see [GNTD](https://doi.org/10.1038/s41467-023-44017-0) [107] and [spatially informed deconvolution](https://doi.org/10.1038/s41587-022-01273-7) [108]. The year for [110] is its assigned journal issue year.

[Survey bibliography](../references.bib) · [Latent tensor structure](latent-structure.md)
