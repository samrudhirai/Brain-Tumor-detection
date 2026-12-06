# Brain Tumor Segmentation from Contrast-Enhanced MRI

**K-Means clustering vs. a 2D U-Net, with a Transformer outlook**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/<username>/<repo>/blob/main/<path>/notebook.ipynb)

## Overview

Outlining brain tumors by hand on MRI is slow and varies between radiologists. This project compares a training-free classical baseline (K-Means) with a learned 2D U-Net on the same unseen-patient test set. Each model takes one T1-weighted contrast-enhanced slice and outputs a binary tumor mask, scored with Dice and IoU against the expert outline.

## Dataset

[Figshare brain tumor dataset](https://doi.org/10.6084/m9.figshare.1512427) (Cheng et al.)

- 3,064 T1 contrast-enhanced slices from 233 patients, each with an expert tumor mask
- Three tumor types: meningioma, glioma, pituitary
- Patient-wise split (seed 42), so no patient appears in more than one set:

| Set        | Patients | Slices |
| Train      | 165      | 2,138  |
| Validation | 34       | 406    |
| Test       | 34       | 520    |

**Preprocessing:** resize to 256×256, clip intensities at the 1st/99th percentiles and scale to [0, 1], binarize masks. No skull stripping.
**Augmentation (train only):** flips, rotation up to ±15°, scaling ±10%, small shifts, brightness ±10%.

## Methods

**K-Means baseline.** Cluster head-region pixels (intensity > 0.05) into k = 4 groups, take the brightest cluster as the tumor, apply binary opening (2 iterations), and keep the largest blob. k was fixed, not tuned.

**2D U-Net** (~7.8M parameters). Encoder blocks of two 3×3 convs with batch norm and ReLU, a 512-channel bottleneck, a transposed-conv decoder with skip connections, and a 1×1 conv with sigmoid output.

- Loss: Dice + binary cross-entropy
- Optimizer: Adam, lr 1e-3 with cosine decay
- 40 epochs, batch size 16, mixed precision
- Checkpoint: epoch 33 (best validation Dice, 0.745), evaluated once on the test set

**Transformers** (TransUNet, Swin UNETR) were discussed but not trained.

## Results

Evaluated on 520 test slices from 34 unseen patients.

| Model        | Dice              | IoU               | Median Dice |
| K-Means      | 0.036 ± 0.170     | 0.031 ± 0.148     | 0.000       |
| **2D U-Net** | **0.741 ± 0.262** | **0.642 ± 0.263** | **0.840**   |

U-Net inference: 7.2 ms per slice (GPU, batch size 1).

**By tumor type**

| Tumor type | Slices | U-Net Dice | K-Means Dice | Precision | Recall |
| Meningioma | 109    | 0.902      | 0.139        | 0.928     | 0.914 |
| Glioma     | 255    | 0.635      | 0.000        | 0.720     | 0.632 |
| Pituitary  | 156    | 0.800      | 0.024        | 0.824     | 0.757 |

### Key findings

- K-Means fails because it assumes the tumor is the brightest region, but skull, scalp and vessels are also bright and no skull stripping was done.
- The U-Net localises the tumor on 94.6% of test slices. Median Dice (0.840) sits above the mean because 28 of 520 slices (5.4%) have no overlap with the tumor, most of them gliomas.
- Gliomas are the hardest class, likely due to irregular, less distinct borders (this explanation was not tested).

## Limitations

- 2D slices of a single MRI sequence only
- Single split and single training run, so no confidence intervals
- The K-Means result reflects this baseline, not all classical methods (a skull-stripped pipeline was not tried)
- No performance claims are made for Transformer models

## Team

P. Tharuna[24ETAI410076], Radhe S[24ETAI410403], Dhanu Praveena[24ETAI410402], Samrudhi J Rai[24ETAI410062]
