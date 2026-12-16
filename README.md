# Image Compression with Principal Component Analysis (from scratch, MATLAB)

Lossy image compression with **PCA implemented from scratch**. The steps are covariance, eigendecomposition, projection onto the top-*K* principal components, and reconstruction. Each RGB channel is compressed separately.

![Bluebird: original vs. K = 5, 30, 100](images/bluebird_comparison.jpg)

## How it works

| File | Purpose |
|---|---|
| `findPCs.m` | Covariance matrix → eigendecomposition → top-*K* eigenvectors (principal components), sorted by eigenvalue |
| `PCAtransform.m` | Projects the mean-centered data onto the components: `Xt = X·W` |
| `PCAtransform_inv.m` | Reconstructs the data from the reduced representation: `X̂ = Xt·Wᵀ` |
| `assignmentPCA.m` | For each RGB channel: center the columns, find the PCs, compress, reconstruct, add the means back, save |

## Results (187 × 125 px images)

| K | Variance kept | MSE | PSNR | Stored values vs. original (70,125) |
|---|---|---|---|---|
| 5 | 81.9% | 252.37 | 24.11 dB | 5,241 (13.4 : 1) |
| **30** | **97.9%** | **29.08** | **33.49 dB** | **28,641 (2.45 : 1)** |
| 100 | ~100% | 0.0006 | 80.46 dB | 94,161 (larger than the original) |

*K = 30* gave the best balance between quality and compression.

### A harder image

The same method on a texture-heavy woodpecker photo, at the same size:

![Woodpecker: original vs. K = 5, 30, 100](images/woodpecker_comparison.jpg)

| K | Bluebird PSNR | Woodpecker PSNR | Woodpecker variance kept |
|---|---|---|---|
| 5 | 24.11 dB | 20.61 dB | 61.3% |
| 30 | 33.49 dB | 28.63 dB | 93.9% |
| 100 | 80.46 dB | 48.40 dB | 99.9% |

Fine texture such as bark spreads its variance across many components. At the same *K*, the woodpecker keeps less of its information than the smooth-background bluebird.

**PCA compared with JPEG:** PCA learns an image-specific basis, which compresses smooth structure well but has to store the basis and the means. JPEG uses a fixed 8 × 8 DCT basis, so it needs no extra storage per image, but it shows blocking artifacts at high compression.

**Possible improvements:** reuse one decomposition across several values of *K*; use a truncated SVD for large images; quantize and entropy-code the scores and the basis to measure real file sizes.

## Run it

Requires MATLAB (Image Processing Toolbox for `im2double`).

```matlab
cd pca-image-compression
assignmentPCA   % set K in the script; the output is saved as bluebird_compressed.jpeg
```

---
Coursework for a university Machine Learning course. The course provided the script scaffolding; I wrote the algorithm implementation, ran the experiments and did the analysis.

See also: [K-means image compression](https://github.com/An25az/kmeans-image-compression)
