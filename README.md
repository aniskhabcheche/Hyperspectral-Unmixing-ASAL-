# Hyperspectral Unmixing with Graph Attention Networks

## Overview

This is my Final Year Studies Project, carried out at the Algerian Space Agency (ASAL). A hyperspectral pixel often mixes several materials. This project proposes a Multi-Scale Graph Attention Autoencoder that estimates the pure material spectra (endmembers) and their proportions (abundances) in one differentiable model.

**Thesis title:** *A Graph Spectral Theory Framework for Differentiable Endmember Discovery and Nonlinear Unmixing*

## Theoretical Study

- Linear and nonlinear spectral mixing models.
- Graph spectral theory and graph neural networks.
- Review of classical, deep learning and graph-based unmixing.

## Practical Implementation

- Spatial-spectral graph construction.
- Differentiable graph clustering for endmember estimation.
- Graph attention with a nonlinear residual correction.
- Multi-scale spatial consistency.
- Comparison with nine baseline methods, and an ablation study.

## Technologies Used

- Python and Jupyter Notebook
- PyTorch and PyTorch Geometric
- NumPy, SciPy, Scikit-learn, NetworkX and CVXOPT
- Matplotlib
- LaTeX

## Key Results

Lower values are better. SAD measures endmember error, and RMSE measures abundance error.

| Dataset      | Materials | Mean SAD | Mean RMSE |
|--------------|:---------:|:--------:|:---------:|
| Samson       | 3         | 9.62°    | 0.190     |
| Jasper Ridge | 4         | 10.61°   | 0.212     |
| Urban        | 5         | 10.30°   | 0.255     |

- Best SAD on Jasper Ridge and Urban among the ten compared methods.
- Best RMSE on Urban, and second best on Samson.
- Some baselines do better on Samson (SAD and RMSE) and Jasper Ridge (RMSE).

## Repository Structure

- `data/`: Samson, Jasper Ridge and Urban datasets.
- `notebooks/`: One experiment notebook per dataset.
- `deliverables/`: Thesis, presentation and poster.
- `requirements.txt`: Python libraries.

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook
```

Then open a notebook in the `notebooks/` folder.

## Author

- Anis Khabcheche

**Supervisor:** Dr. Mohamed El Amine Larabi (ASAL)
**Co-supervisor:** Dr. Iftene Meziane (ASAL)

National Higher School of Mathematics (NHSM), Algeria, 2025–2026
