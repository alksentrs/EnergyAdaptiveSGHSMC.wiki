# Energy-Adaptive SGHSMC Particle Filter for Quadrupedal Robot Tracking

Welcome to the project wiki for the **Energy-Adaptive Stochastic Gradient Hamiltonian Monte Carlo (SGHSMC) Particle Filter**. This repository provides a MATLAB implementation of the advanced particle filter described in:

> Kang, C. H., & Kim, S. Y. (2023). Energy-Adaptive SGHSMC: A Particle-Efficient Nonlinear Filter for High-Maneuver Target Tracking. Sejong University & Kunsan National University.

## Overview

Tracking targets with nonlinear and high-maneuver motion is a challenging problem in robotics and state estimation. The Energy-Adaptive SGHSMC filter combines adaptive energy dynamics with efficient particle sampling, using a novel energy function that automatically adapts to target dynamics and minimizes the need for resampling. This approach integrates Hamiltonian Monte Carlo sampling with stochastic gradient techniques, resulting in:

- Up to 40% reduction in computational overhead compared to traditional particle filters
- Improved tracking accuracy (up to 77% better than EKF in experiments)
- Robustness to rapid state changes and irregular motion patterns

## Features

- Full MATLAB implementation of the SGHSMC particle filter
- Adaptive mass and energy parameters for efficient sampling
- Simulation of noisy measurements and target trajectories
- Visualization tools for tracking performance

## Getting Started

1. **Clone the repository** and open `main.m` in MATLAB.
2. **Run the script** to simulate a circular target trajectory, generate noisy measurements, and track the target using the SGHSMC filter.
3. **Visualize results** with provided plotting functions.

## Key Files

- `main.m`: Main simulation and filter loop
- `compute_gradient.m`: Computes the negative gradient of the log-posterior
- `plot_results.m`: Visualization of tracking and estimation
- `doc/gradient_computation.md`: Detailed explanation of the gradient computation

## Documentation

- See the [Gradient Computation](gradient_computation.md) page for a detailed explanation of the mathematics and implementation.
- Explore the code comments and function docstrings for further details.

## Reference

If you use this code, please cite the original paper:

> Kang, C. H., & Kim, S. Y. (2023). Energy-Adaptive SGHSMC: A Particle-Efficient Nonlinear Filter for High-Maneuver Target Tracking. Sejong University & Kunsan National University.

--- 
