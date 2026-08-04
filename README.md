# Multi-objective Optimization of Amine-Based Natural Gas-Fired PCC Using ML Surrogate Modeling

This repository contains the code and data associated with the study on optimizing amine-based post-combustion carbon capture (PCC) processes for natural gas-fired power plants. The project integrates rigorous Aspen Plus simulations, machine learning surrogate modeling, and multi-objective optimization to enhance capture performance while minimizing energy consumption.

## Overview

Post-combustion carbon capture (PCC) using amine-based absorption is a mature technology for retrofitting existing power plants, yet its performance is highly sensitive to operating conditions and solvent properties. This work presents an integrated framework that combines:

- **Rigorous Process Simulation:** A dataset of 4,426 simulation points across five different amines generated via a Python–Aspen interface.
- **Machine Learning Surrogates:** Evaluation of six ML algorithms (ANN, TabPFN, PSO-XGBoost, PSO-GBR, PSO-CatBoost, PSO-AdaBoost). Artificial Neural Networks (ANN) achieved the most balanced accuracy (R² > 0.993) for predicting CO₂ recovery, purity, and specific energy consumption (SEC), with TabPFN as the second-best performer.
- **Multi-Objective Optimization:** Coupling ANN and XGBoost surrogates with NSGA-II to explore trade-offs between capture efficiency, purity, and energy demand.

### Key Findings

Aspen-validated Pareto solutions demonstrated an average error of less than 10% across all targets in feasible solutions. The optimization identified an optimal operating point achieving:

- **97.6%** CO₂ recovery
- **99.1%** CO₂ purity
- **10,914 kJ/kg** specific energy consumption (a 43% reduction from baseline)

Diglycolamine (35.9 wt%) emerged as the most technically promising solvent among those examined for natural gas-fired systems.

## Citation

If you use this code, data, or methodology in your research, please cite our paper:

```
@article{HANIFI2026141133,
title = {Multi-objective optimization of the amine-based natural gas-fired post-combustion carbon capture process using machine learning surrogate modeling},
journal = {Energy},
volume = {355},
pages = {141133},
year = {2026},
issn = {0360-5442},
doi = {https://doi.org/10.1016/j.energy.2026.141133},
url = {https://www.sciencedirect.com/science/article/pii/S0360544226012387},
author = {Kiarash Hanifi and Mohammad Rahmani and Mostafa Haghighi},
keywords = {Post-combustion carbon capture, Amine-based absorption, Machine learning, ANN, TabPFN, Multi-objective optimization, NSGA-II}
}
```

## Links

- **Paper:** [Multi-objective optimization of the amine-based natural gas-fired post-combustion carbon capture process using machine learning surrogate modeling](https://doi.org/10.1016/j.energy.2026.141133)
- **License:** [MIT License](LICENSE)
