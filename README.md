# RMF: Retinex Memory Fourier Neural Operator

**A Retinex Memory Fourier Neural Operator Network with Structure-Conditioned Dual-Timescale Refinement for Low-Light Image Enhancement**

> **Coming soon: source code and pretrained weights.** The source code will be open-sourced after the paper is formally published. This repository currently contains the method overview, dataset sources, and reported results.

## Method

RMF uses reflectance-derived structure to guide the aggregation of illumination features. This guidance conditions a shared proposal that combines neighborhood responses with image-wide Fourier interactions. Two memory states track the proposal through ordered exponential writes. The short-timescale state takes up more of the current response, while the long-timescale state retains more of its accumulated context. A separate readout gate combines the updated states to form the latent representation for the next step. Tracking-energy analysis separates contraction during a write from the change in error when the proposal shifts.

RMF uses six refinement steps and approximately 0.133 million trainable parameters. RMF-Nano retains both timescales with three steps and 487 trainable parameters.

![RMF overview: Retinex decomposition, structure-conditioned representation, recurrent refinement, and reconstruction](rmf-overview.png)

<details>
<summary>Local–spectral proposal and dual-timescale memory diagrams</summary>

![Local–spectral proposal generation](rmf-local-spectral-proposal.png)

![Structure-conditioned dual-timescale memory](rmf-dual-timescale-memory.png)

</details>

## Datasets and splits

| Benchmark | Author project | Download | Train / test pairs |
| --- | --- | --- | ---: |
| LOLv1 | [RetinexNet](https://github.com/weichen582/RetinexNet) | [LOLv1 archive](https://drive.google.com/file/d/1L-kqSQyrmMueBh_ziWoPFhfsAh50h20H/view?usp=sharing) | 485 / 15 |
| LOLv2-real | [LOL-v2 project](https://github.com/flyywh/CVPR-2020-Semi-Low-Light) | [LOL-v2 archive](https://drive.google.com/file/d/1Ou9EljYZW8o5dbDCf9R34FS8Pd8kEp2U/view?usp=sharing) | 689 / 100 |
| LOLv2-synthetic | [LOL-v2 project](https://github.com/flyywh/CVPR-2020-Semi-Low-Light) | [LOL-v2 archive](https://drive.google.com/file/d/1Ou9EljYZW8o5dbDCf9R34FS8Pd8kEp2U/view?usp=sharing) | 900 / 100 |
| SDSD-indoor | [SDSD](https://github.com/JIA-Lab-research/SDSD) | [Static SDSD datasets](https://drive.google.com/drive/folders/14TF0f9YQwZEntry06M93AMd70WH00Mg6) | 1,655 / 308 |
| SDSD-outdoor | [SDSD](https://github.com/JIA-Lab-research/SDSD) | [Static SDSD datasets](https://drive.google.com/drive/folders/14TF0f9YQwZEntry06M93AMd70WH00Mg6) | 2,650 / 500 |
| MIT–Adobe FiveK | [MIT–Adobe FiveK](https://data.csail.mit.edu/graphics/fivek/) | [Prepared FiveK pairs](https://drive.google.com/file/d/11HEUmchFXyepI4v3dhjnDnmhW_DgwfRR/view?usp=sharing) | 4,500 / 500 |

Download links are provided by the [Retinexformer dataset instructions](https://github.com/caiyuanhao1998/Retinexformer#2-prepare-dataset). FiveK uses the Retinexformer split with Expert C references. SDSD follows the public Retinexformer data-loading protocol: segments from the same base sequence stay in the same split, and scores are computed per test frame. Dataset files are not redistributed here; see the original projects for their terms.

## Reported results

PSNR (dB) and SSIM are measured per RGB test image and averaged over each test set. A separate model is trained for each dataset. Evaluation is at original resolution without resizing, tiling, border cropping, ground-truth mean correction, or test-time augmentation.

| Benchmark | RMF PSNR | RMF SSIM | RMF-Nano PSNR | RMF-Nano SSIM |
| --- | ---: | ---: | ---: | ---: |
| LOLv1 | 23.87 | 0.809 | 20.38 | 0.804 |
| LOLv2-real | 23.56 | 0.843 | 22.31 | 0.829 |
| LOLv2-synthetic | 25.24 | 0.924 | 21.54 | 0.884 |
| SDSD-indoor | 28.67 | 0.865 | 27.54 | 0.872 |
| SDSD-outdoor | 28.78 | 0.855 | 24.50 | 0.818 |
| MIT–Adobe FiveK | 25.08 | 0.908 | — | — |

A dash means that a result is not reported.

### Jetson Orin NX

RMF-Nano reaches **430.3 FPS at 600 × 400** and **220.1 FPS at 960 × 512** in FP16. These are batch-one forward-pass measurements with GPU-resident inputs, not end-to-end application throughput.
