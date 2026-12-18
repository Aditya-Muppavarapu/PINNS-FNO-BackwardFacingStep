# Physics-Informed Neural Networks and Fourier Neural Operators for Backward-Facing Step Flow

**ENM 5310 Data-driven Modeling and Probabilistic Scientific**  

Aditya Muppavarapu

## Abstract

This study investigates physics-informed neural networks (PINNs) and Fourier neural operators (FNOs) for predicting steady, laminar flow and temperature transport over a backward-facing step. A finite-volume solver was developed to obtain numerical reference solutions for 84 combinations of Reynolds number ($Re$), Prandtl number ($Pr$) and inlet thermal interface height. Fourier feature mapping, feature-wise linear modulation (FiLM) and global mass conservation were investigated for parametric PINNs, while standard and FiLM-conditioned FNOs were trained using numerical solutions. The models were evaluated at two unseen Reynolds numbers using three random seeds. Fourier features reduced the mean relative $L_2$ error of the PINN from 51.41\% to 35.59\%, while FiLM provided only marginal improvement. Incorporating global mass conservation further reduced the mean error to 28.29\% and the flow-rate error from 4.79\% to 0.85\%, although reattachment was not consistently predicted. The addition of FiLM to the FNO reduced the mean field error from 13.01\% to 11.71\%, compared with 17.81\% for linear interpolation. However, the mass-constrained PINN conserved mass more accurately than both FNO models, while interpolation provided the most accurate temperature and reattachment predictions. The results demonstrate that improved field accuracy does not necessarily ensure better physical consistency and highlight the trade-off between prediction accuracy, availability of numerical training data and satisfaction of physical constraints.

<img width="667" height="603" alt="image" src="https://github.com/user-attachments/assets/69a6d9fe-b15c-4588-8f7c-0a577dc822b2" />
*Sample finite-volume numerical solutions of velocity, pressure and temperature at Re = 150, Pr = 7 and y_c/h = 1.5 on the coarse grid (96 × 16).*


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

## Execution Order and Data Dependencies

### 1. Numerical Solver

Generates numerical reference solutions for 84 parameter combinations.
The generated dataset is available in the `data/` folder and is used
by both the PINN and FNO notebooks.

### 2. Physics-Informed Neural Networks (PINNs)

Trains parametric PINNs using governing equations, boundary conditions,
and collocation points. The numerical reference solutions available
in the `data/` folder are used for evaluation and comparison of the
predicted fields.

The saved PINN experimental results and evaluation metrics are
available in the `results/` folder.

### 3. Fourier Neural Operators (FNOs)

The numerical reference solutions available in the `data/` folder
are used for supervised training and evaluation of standard and
FiLM-conditioned FNOs.

The saved FNO experimental results and evaluation metrics are
available in the `results/` folder.

The provided numerical dataset and saved experimental results can
be used to review the findings without repeating the numerical
simulations and model training.
