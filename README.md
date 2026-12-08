# AT-PINNs
### Adaptive Time Physics-Informed Neural Networks

**Independent Research and Algorithm Development for Computational Mechanics and Structural Dynamics**

---

## 1. Overview

This repository is dedicated to the independent research, development, and implementation of advanced Physics-Informed Neural Network (PINN) frameworks, with a particular focus on time-dependent problems in computational mechanics and structural dynamics.

The primary research direction is inspired by the Adaptive Time Physics-Informed Neural Network (AT-PINN) methodology and its subsequent developments, including AT-PINN-HC.

The main objective is to investigate and develop improved neural network architectures, hard-constraint formulations, activation functions, and numerical strategies to enhance the accuracy, stability, convergence, and computational efficiency of PINNs for solving complex differential equations.

The repository is intended to serve as a growing research platform for developing, testing, and evaluating new ideas in physics-informed machine learning.

## 2. Research Motivation and Independent Algorithm Development

Following successful applications of the AT-PINN methodology to my own research problems, I became interested in exploring new approaches and independently developing computational frameworks that could contribute to the further advancement of these algorithms.

Rather than limiting the work to reproducing existing implementations, my objective is to investigate alternative architectures, mathematical formulations, and numerical techniques that may improve the performance of time-dependent PINNs.

The current research and development activities include:

- Investigating advanced hard-constraint formulations for satisfying initial and boundary conditions.
- Developing and evaluating the AT-PINN-HC3 architecture.
- Exploring adaptive sine activation functions and trainable frequency parameters.
- Investigating alternative neural network parameterizations.
- Improving the representation of initial displacement and velocity conditions.
- Studying convergence behavior, numerical stability, and training efficiency.
- Exploring alternative optimization strategies for physics-informed neural networks.
- Extending the methodology to more challenging structural dynamics and computational mechanics problems.

These developments are independent research efforts inspired by the broader AT-PINN research direction. They should not be interpreted as exact reproductions of the original published algorithms.

**Implementation note:** The Re-Optimizer algorithm presented in the original AT-PINN and AT-PINN-HC publications is not implemented in the current codebase. The optimization procedures used in this repository are considered separately as part of the independent algorithm development.

## 3. Main Research Areas

The research activities associated with this repository cover several interconnected areas:

### 3.1 Physics-Informed Neural Networks (PINNs)

- Physics-informed deep learning.
- Time-dependent differential equations.
- Neural network-based numerical solvers.
- Hard and soft constraint formulations.
- Adaptive training strategies.
- Convergence and stability analysis.

### 3.2 Adaptive Time-Marching Methods

- Adaptive temporal domain decomposition.
- Sequential time-domain learning.
- Information transfer between consecutive time segments.
- Initial-condition propagation.
- Long-time dynamic response prediction.

### 3.3 Hard-Constrained Neural Network Architectures

- Analytical enforcement of boundary conditions.
- Hard enforcement of initial displacement and velocity.
- Constraint-compatible neural network parameterizations.
- Investigation of higher-order hard-constraint formulations.

### 3.4 Structural Dynamics and Vibration Analysis

- Euler–Bernoulli beam vibrations.
- Forced and free vibration problems.
- Simply supported and other boundary conditions.
- Beams with variable cross-sections.
- Nonlinear foundation models.
- Vibration of pipes and structural components.
- Dynamic response under external excitation.

### 3.5 Computational Mechanics and Numerical Methods

- Galerkin-based numerical solutions.
- Finite Element Method (FEM).
- Numerical integration and quadrature.
- Reference-solution development.
- Comparative evaluation of PINNs and conventional numerical methods.

## 4. Current Development Directions

The following methods and concepts are among the main subjects of investigation in this repository.

| Method / Component | Research Status |
|---|---|
| AT-PINN methodology | Research foundation |
| AT-PINN-HC methodology | Research foundation |
| AT-PINN-HC3 architecture | Independent development |
| Adaptive sine activation functions | Under investigation |
| Trainable frequency parameters | Under investigation |
| Advanced hard constraints | Under development |
| Alternative optimization strategies | Under investigation |
| Re-Optimizer | Not implemented in the current codebase |
| Galerkin and FEM comparisons | Numerical validation |

The repository will be updated as new implementations, numerical experiments, and research findings become available.

## 5. Computational Frameworks and Technologies

The development of the research codes may involve the following tools and technologies:

- **Python:** Scientific computing and algorithm development.
- **JAX:** Automatic differentiation, accelerated numerical computation, and GPU-based training.
- **PyTorch:** Deep learning implementation and experimentation.
- **NumPy:** Numerical operations and data processing.
- **SciPy:** Scientific algorithms and numerical methods.
- **Matplotlib:** Visualization of numerical results.
- **CUDA:** GPU-accelerated computation where supported.

The specific dependencies may vary between individual implementations and examples.

## 6. Repository Organization

The repository is designed to evolve as the research progresses. A possible organization is:

## 7. Publications and Research References

The research direction of this repository is connected to the following publications.

### 7.1 Related Research Publication

**Physics-Informed Neural Networks Techniques for Analyzing Forced Vibrations of Simply Supported Beams Featuring Variable Cross-Sections**

Authors: S. M. Sahebdad, M. Eftekhari, M. Eftekhari

*International Journal of Engineering (IJE)*

DOI: [10.5829/ije.2026.39.05b.01](https://doi.org/10.5829/ije.2026.39.05b.01)

[Read the paper](https://www.ije.ir/article_222605.html)

### 7.2 Foundational AT-PINN Research

**AT-PINN: Advanced time-marching physics-informed neural network for structural vibration analysis**

Authors: Zhaolin Chen, Siu-Kai Lai, Zhichun Yang

*Thin-Walled Structures, 196, 2024*

DOI: [10.1016/j.tws.2023.111423](https://doi.org/10.1016/j.tws.2023.111423)

### 7.3 Foundational AT-PINN-HC Research

**AT-PINN-HC: A refined time-sequential method incorporating hard-constraint strategies for predicting structural behavior under dynamic loads**

Authors: Zhaolin Chen, Siu-Kai Lai, Zhicheng Yang, Yi-Qing Ni, Zhichun Yang, Ka Chun Cheung

*Computer Methods in Applied Mechanics and Engineering, 436, 2025*

DOI: [10.1016/j.cma.2024.117691](https://doi.org/10.1016/j.cma.2024.117691)

The AT-PINN and AT-PINN-HC publications provide important methodological foundations for the research presented in this repository. The implementations and extensions developed here are pursued independently.

## 8. Research Objectives

The long-term objectives of this research include:

1. Developing more accurate and stable PINN architectures for dynamic problems.
2. Improving the enforcement of initial and boundary conditions.
3. Reducing training difficulties in higher-order differential equations.
4. Investigating adaptive activation functions and trainable network parameters.
5. Improving the prediction of long-time structural responses.
6. Establishing reliable comparisons with conventional numerical methods.
7. Extending physics-informed learning approaches to more complex engineering applications.

## 9. Collaboration

I welcome research collaborations and opportunities to exchange scientific ideas with researchers, academics, engineers, and developers working in related fields.

I would be particularly pleased to collaborate on research involving:

- Physics-Informed Neural Networks (PINNs).
- Adaptive Time-Marching Neural Networks.
- Computational Mechanics.
- Structural Dynamics and Vibration Analysis.
- Numerical Methods and Finite Element Analysis.
- Scientific Machine Learning.
- Advanced Neural Network Architectures for Engineering Applications.

If you are interested in collaborating, discussing research ideas, sharing scientific experiences, or contributing to the further development of these methods, please feel free to contact me.

**Email:** eng.seyedmersadsahebdad@outlook.com

I would be glad to connect with researchers from different universities, research groups, and institutions worldwide.

## 10. Disclaimer

This repository is an independent research and development project.

The original AT-PINN and AT-PINN-HC methodologies are acknowledged through their respective publications. Any new architectures, implementations, numerical experiments, or extensions developed within this repository are independent research contributions unless explicitly stated otherwise.

The repository is continuously evolving, and not all research directions described here necessarily have a completed implementation.

---

**Research Focus:** Physics-Informed Neural Networks | Computational Mechanics | Structural Dynamics | Vibration Analysis | Numerical Methods | Scientific Machine Learning

**Contact:** eng.seyedmersadsahebdad@outlook.com
