# Deep Learning-Based Stochastic Control for Trading with Transaction Costs

This repository contains the code accompanying the bachelor thesis:

**"Deep Learning-Based Stochastic Control for Trading with Transaction Costs"**
Albin Kun & Alexander Enbom
Mälardalen University, May 2026
Supervisor: Magnus Perninge

## Overview

This project implements a neural-network-based stochastic control method for learning trading strategies on a single financial asset when transaction costs are explicitly taken into account. Rather than relying on closed-form solutions, the approach uses simulated asset trajectories and deep learning to approximate the optimal trading policy.

The method combines:

- A **calibrated two-regime Markov-switching return model** for generating simulated price paths
- A **Hamilton filter** providing regime probabilities as part of the state representation
- A **fully connected feedforward neural network** (7 → 64 → 64 → 64 → 64 → 1) approximating the value function
- A **dynamic programming procedure** with Bellman targets and policy iteration
- **Transaction costs** modeled with fixed, proportional, and convex components
- **Inventory, solvency, and cooldown constraints** on admissible actions

The learned policy is evaluated against a buy-and-hold benchmark on both simulated out-of-sample paths and a historical AAPL test period.

## Contents

- `Deep_Stochastic_Control_Trading.ipynb` — main Jupyter notebook containing the full implementation, training procedure, and numerical experiments reported in the thesis.

## Requirements

The notebook is written in Python and requires the following main libraries:

- `numpy`
- `pandas`
- `matplotlib`
- `torch` (PyTorch)
- `scikit-learn`
- `yfinance` (for downloading historical price data)

## How to Run

1. Clone or download this repository.
2. Open the notebook in Jupyter, JupyterLab, or VS Code.
3. Run the cells sequentially from top to bottom.

The notebook is provided with all output cells preserved, so the figures and tables reported in the thesis can be inspected directly without re-running the code.

## Reproducibility Note

Some parts of the training involve stochastic sampling (random initialization, simulated paths). Exact numerical results may vary slightly between runs unless random seeds are fixed.

## License

This code is provided for academic purposes accompanying the thesis. Please cite the thesis if used in derivative work.
