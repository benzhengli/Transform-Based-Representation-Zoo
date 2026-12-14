# Transform-Based Tensor Representation Zoo

**[Transform design](docs/transform-design.md) · [Latent tensor structure](docs/latent-structure.md) · [Extensions](docs/extensions.md) · [Benchmarks](docs/benchmarks.md) · [BibTeX](references.bib)**

A companion to *Tensor Representations in Light of Transforms: An Overview and Perspectives*, under review at [IEEE Transactions on Neural Networks and Learning Systems](https://ieeexplore.ieee.org/xpl/RecentIssue.jsp?punumber=5962385).

In a multispectral image, a transform can act on one pixel's spectrum or combine spectra from nearby pixels. In the resulting domain, a model can factor each slice separately or generate the whole tensor jointly. The survey organizes these choices around two questions.

- **Transform design** · Which measurements contribute to each coefficient?
- **Latent tensor structure** · What structure do we expect the coefficients to share?

## Slices, fibers, and tubes

<p align="center">
  <img src="figures/tensor-slices-and-fibers.png" alt="Three orientations of vector fibers above three orientations of matrix slices. The rightmost panels show mode-3 tubes and frontal slices." width="720">
</p>

A **fiber** is a vector obtained by fixing two indices of a third-order tensor. A **slice** is a matrix obtained by fixing one. For a multispectral image `X(height, width, band)`, the two rightmost panels illustrate the two steps of classical tensor singular value decomposition (t-SVD).

- **(c) Tube** · `X(i,j,:)` is the spectrum at one pixel. Apply a discrete Fourier transform (DFT) along every tube.
- **(f) Frontal slice** · `X(:,:,k)` is an image at one band. After the DFT, each frontal slice is a matrix of Fourier coefficients. Compute a matrix SVD on each of these transformed slices.

### From a single tube to a neighborhood

![A single-tube transform uses one spectrum. A group-tube transform combines a three-by-three neighborhood to produce one transformed tube.](figures/group-tube.png)

If a pixel's entire spectrum is missing, a single-tube transform has no observations at that pixel to work with. A group-tube transform can use nearby spectra directly. The example shows a 3 × 3 neighborhood. [Compare local filters, nonlocal weights, and attention](docs/transform-design.md#group-tube-transforms).

## Reading guide

| Survey section | Question | Start here |
| --- | --- | --- |
| II, III-A | When does a slice-wise SVD give a best tubal-rank approximation? | [t-product and linear transforms](docs/transform-design.md#t-svd-foundations) |
| III-A–E | What changes when data are sampled irregularly or a whole slice is missing? | [Linear, nonlinear, group-tube, functional, and spatially irregular transforms](docs/transform-design.md) |
| III-F | How can a model reduce the cost of repeated SVDs or share information across slices? | [Factorizations, sampling, sketches, and generators](docs/latent-structure.md) |
| III-G | What can a tensor network or a neural network represent in this framework? | [Tensor networks](docs/latent-structure.md#tensor-networks) · [Neural representations](docs/latent-structure.md#neural-representations) |
| IV, VI | How do these ideas extend to more modes, different tasks, and streaming data? | [Extensions and open questions](docs/extensions.md) |
| V | How do sampling patterns affect the comparison? | [Recovery guarantees, optimization, and experiments](docs/benchmarks.md) |

The tables link to papers and external implementations. Reference numbers follow the revised survey. [Import the bibliography](references.bib) for all 171 distinct works. References [14] and [136] identify the same paper and share one record.

## Applications and datasets

| Data | What is missing? | What is measured? |
| --- | --- | --- |
| [CAVE multispectral images](docs/benchmarks.md#multispectral-images) | 95% of entries, sampled at random | Band-averaged PSNR and SSIM |
| [Guangzhou traffic speeds](docs/benchmarks.md#traffic-speeds) | 15, 22, or 36 consecutive time slices | MAPE and RMSE |
| [Mouse brain spatial transcriptomics](docs/benchmarks.md#spatial-transcriptomics) | 50%, 70%, or 90% of measured nonzero entries at valid spots | Relative error and PSNR |

The [benchmark guide](docs/benchmarks.md) links to the source datasets and reports results from the survey. We plan to release the adapted datasets and MATLAB scripts after peer review. For working examples, see the [Trans-TNN MATLAB toolbox](https://github.com/benzhengli/Trans-TNN-Toolbox).

## Citation

```bibtex
@article{li2026tensor,
  title   = {Tensor Representations in Light of Transforms: An Overview and Perspectives},
  author  = {Li, Ben-Zheng and Wang, Chuan and Zheng, Yu-Bang and Liu, Sheng and Luo, Yisi and Jiang, Tai-Xiang and Zhao, Xi-Le and Ng, Michael K.},
  journal = {IEEE Transactions on Neural Networks and Learning Systems},
  year    = {2026},
  note    = {Manuscript under review}
}
```

## Contact

[Suggest a paper or report a broken link](https://github.com/benzhengli/Transform-Based-Representation-Zoo/issues) or contact [Ben-Zheng Li](mailto:mathlibz@ccnu.edu.cn).
