# Data for ASB-PI-DeepONet

This repository provides the numerical datasets and dataset
generation scripts associated with the paper:

**Auxiliary-Source-Based Physics-Informed Deep Operator Network
for Solving Two-Dimensional PEC Scattering Problems**

## 1. Overview

The datasets are developed for two-dimensional electromagnetic
scattering problems involving perfectly electrically conducting
(PEC) boundaries.

Two scattering configurations are considered:

- Line-source excitation above locally deformed PEC ground surfaces.
- Plane-wave scattering by closed PEC obstacles.

Reference scattered fields are computed using the method of
moments (MoM).

## 2. Available Datasets

| Dataset | Test | OOD | Total |
|---|---:|---:|---:|
| B-spline | 510 | 408 | 918 |
| Smooth | 510 | 408 | 918 |
| Closed PEC | 500 | 400 | 900 |
| **Total** | **1520** | **1216** | **2736** |

## 3. Data Download

The datasets and corresponding generation scripts are available
in the [Releases](https://github.com/lyhuestc/Data-for-ASB-PI-DeepONet/releases)
section.

### Locally Deformed PEC Ground

- PI-DeepONet_PEC_Datasets.zip

### Closed PEC Obstacles

- PI-DeepONet_Closed_PEC_Dataset.zip

## 4. Package Contents

Each archive contains:

- Dataset generation scripts
- Dataset generation commands
- Test and out-of-distribution datasets
- MoM reference field solutions
- Dataset metadata
- Usage instructions

## 5. Requirements

- Python
- NumPy
- SciPy
- PyTorch
- tqdm

Please refer to the README file included in each archive
for detailed instructions.
