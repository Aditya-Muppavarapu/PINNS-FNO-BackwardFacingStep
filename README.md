# Physics-Informed Neural Networks and Fourier Neural Operators for Backward-Facing Step Flow

**ENM 5310 – Data Driven Modeling: Methods and Simulation**  
University of Pennsylvania | Fall 2026  
**Author:** Aditya Muppavarapu

## Abstract

This study investigates physics-informed neural networks (PINNs) and Fourier neural operators (FNOs) for predicting steady, laminar flow and temperature transport over a backward-facing step. A finite-volume solver was developed to obtain numerical reference solutions for 84 combinations of Reynolds number ($Rey$), Prandtl number ($Pran$) and inlet thermal interface height. Fourier feature mapping, feature-wise linear modulation (FiLM) and global mass conservation were investigated for parametric PINNs, while standard and FiLM-conditioned FNOs were trained using numerical solutions. The models were evaluated at two unseen Reynolds numbers using three random seeds. Fourier features reduced the mean relative $L_2$ error of the PINN from 51.41\% to 35.59\%, while FiLM provided only marginal improvement. Incorporating global mass conservation further reduced the mean error to 28.29\% and the flow-rate error from 4.79\% to 0.85\%, although reattachment was not consistently predicted. The addition of FiLM to the FNO reduced the mean field error from 13.01\% to 11.71\%, compared with 17.81\% for linear interpolation. However, the mass-constrained PINN conserved mass more accurately than both FNO models, while interpolation provided the most accurate temperature and reattachment predictions. The results demonstrate that improved field accuracy does not necessarily ensure better physical consistency and highlight the trade-off between prediction accuracy, availability of numerical training data and satisfaction of physical constraints.

## Repository Structure

| Folder | Description |
|---|---|
| [notebooks](./notebooks) | Numerical solver, PINN and FNO implementation notebooks. |
| [data](./data) | Numerical reference solutions generated using the finite-volume solver. |
| [results](./results) | Experimental results and model evaluation metrics for PINN and FNO. |

## Notebooks

### 1. Numerical Solver

Finite-volume solver for steady laminar flow and passive
temperature transport over a backward-facing step,
including mesh convergence analysis and numerical
dataset generation.

### 2. Physics-Informed Neural Networks (PINNs)

Implementation of parametric PINNs and investigation
of Fourier features, FiLM conditioning, and global
mass conservation loss.

### 3. Fourier Neural Operators (FNOs)

Implementation and comparison of standard and
FiLM-conditioned FNOs using the numerical reference
solutions.

## Execution Order

1. Numerical Solver
2. Physics-Informed Neural Networks
3. Fourier Neural Operators

The generated numerical data and experimental results
are available in their respective folders.
