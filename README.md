# 2D-Synthetic-Travel-Time-Tomography-Using-Simplified-Finite-Frequency-Sensitivity-Kernels
2D synthetic travel-time tomography comparing Born/Fréchet kernels and Fat-Ray approximations
# 2D Synthetic Travel-Time Tomography Using Simplified Finite-Frequency Sensitivity Kernels

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/therezafialho/2D-Synthetic-Travel-Time-Tomography-Using-Simplified-Finite-Frequency-Sensitivity-Kernels)
![Python](https://img.shields.io/badge/Python-3.9%2B-blue)
![License](https://img.shields.io/badge/License-MIT-green)

Numerical workflow and Python notebooks investigating **2D finite-frequency travel-time tomography** within a synthetic crustal framework $(100\,\text{km} \times 80\,\text{km}$, $c_0 = 6.0\,\text{km/s}$, $f = 1.0\,\text{Hz}$, $\lambda = 6.0\,\text{km}$).

This repository contrasts analytical paraxial **Born/Fréchet sensitivity kernels** (capturing oscillatory Fresnel diffraction sidelobes) against strictly positive **Fat-Ray approximations**, evaluating spectral conditioning, Tikhonov regularization, formal model resolution ($\mathbf{R}_m$), localized impulse (*spike*) recovery, and linearized frequentist uncertainty ($\mathbf{C}_m$).

---

## Repository Structure

```text
2D-Synthetic-Travel-Time-Tomography-Using-Simplified-Finite-Frequency-Sensitivity-Kernels/
├── notebooks/
│   ├── Notebook_1_Finite-frequency_kernels.ipynb
│   ├── Notebook_2_Geometric_2D_Extension.ipynb
│   └── Notebook_3_Synthetic_Tomography_Inversion.ipynb
