## Multi-objective Optimization of Amine-Based Natural Gas-Fired Post-Combustion Carbon Capture Using ML Surrogate Modeling

[![DOI](https://img.shields.io/badge/DOI-10.1016/j.energy.2026.137890-blue)](https://doi.org/10.1016/j.energy.2026.137890)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

### Overview

This repository contains the code, datasets, and workflows associated with the paper **"Multi-objective optimization of the amine-based natural gas-fired post-combustion carbon capture process using machine learning surrogate modeling"**. The repository is intended to support transparency and reproducibility.

Post-combustion carbon capture (PCC) is critical for retrofitting existing power plants, yet its performance is heavily dependent on complex operating conditions and solvent properties. This project presents an integrated framework combining rigorous Aspen Plus simulation, Machine Learning (ML), and multi-objective optimization (NSGA-II) to enhance PCC performance in natural gas-fired systems.

#### Key Highlights

- **Comprehensive Dataset:** 4,426 simulation points generated across five different amines via a Python–Aspen interface.
- **ML Benchmarking:** Evaluation of six algorithms (ANN, TabPFN, PSO-XGBoost, PSO-GBR, PSO-CatBoost, PSO-AdaBoost). ANN achieved the most balanced accuracy ($R^2 > 0.993$) for predicting CO₂ recovery, purity, and specific energy consumption (SEC).
- **Surrogate-Assisted Optimization:** Coupling ANN and XGBoost surrogates with NSGA-II to explore trade-offs between capture efficiency, purity, and energy demand.
- **Optimal Performance:** Identified an operating point achieving **97.6% recovery**, **99.1% purity**, and a reduced SEC of **10,914 kJ/kg** (43% energy reduction from baseline).
- **Solvent Selection:** Diglycolamine (35.9 wt%) identified as the most technically promising solvent among those examined.

### Citation

If you use this code, dataset, or methodology in your research, please cite our paper:

```bibtex
@article{pcc_ml_optimization_2026,
  title = {Multi-objective optimization of the amine-based natural gas-fired post-combustion carbon capture process using machine learning surrogate modeling},
  journal = {Energy},
  volume = {XXX},
  pages = {137890},
  year = {2026},
  issn = {0360-5442},
  doi = {10.1016/j.energy.2026.137890},
  url = {https://www.sciencedirect.com/science/article/abs/pii/S0360544226012387},
  keywords = {Post-combustion carbon capture, Machine learning, Multi-objective optimization, NSGA-II, Amine solvents, Natural gas power plants}
}
```

Note: The **`CodeLibrary.py`** file in this repository has been modified and tailored to meet the specific requirements of this study.
