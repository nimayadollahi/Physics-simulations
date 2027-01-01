# Computational Physics Simulations

![Python](https://img.shields.io/badge/Python-3.12%2F3.13-blue?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)
![Topics](https://img.shields.io/badge/Topics-Chaos%20%7C%20Fluids%20%7C%20Statistical%20Mechanics%20%7C%20Molecular%20Dynamics-purple)

A collection of numerical physics simulations implemented from scratch in Python, covering topics from chaotic dynamical systems and fluid dynamics to statistical mechanics and molecular dynamics. Built as part of a **Numerical Simulation** course at the bachelor's level.

---

## Explore the notebooks

| Topic | Notebook | What to explore |
|---|---|---|
| Chaos | [Lorenz system](Chaos/chaotic%20dynamics.ipynb) | Chaotic trajectories and phase space |
| Classical mechanics | [Double pendulum](Double_pendulum/Double_pendulum.ipynb) | Coupled nonlinear motion and animation |
| Fluid dynamics | [Navier–Stokes](Fluid%20dynamics/Navier-Stokes.ipynb) | Numerical velocity fields |
| Statistical mechanics | [Ising model](Phase%20transition/ising%20model%28ferromagnetism%29.ipynb) | Monte Carlo spin configurations |
| Molecular dynamics | [Verlet integration](Molcular%20dynamics/Verlet%20Algorithm.ipynb) | Particle trajectories and interactions |
| Numerical methods | [Runge–Kutta methods](ODEs/rung%20kutta.ipynb) | Euler, RK2 and RK4 examples |
| Electrostatics | [Laplace equation](Electrostatics/laplace%20equation.ipynb) | Potential and electric fields |

Start with the ODE or electrostatics notebook if you are new to numerical physics. The notebooks are educational implementations; independently validate the models, convergence and numerical accuracy before using results for research.

---

## 📌 Simulations

### 🌀 Chaotic Dynamics & Lorenz System
**Notebook:** [chaotic dynamics.ipynb](Chaos/chaotic%20dynamics.ipynb)

Explores deterministic chaos through the famous **Lorenz attractor** — a system of three coupled ODEs originally derived to model atmospheric convection. Demonstrates sensitive dependence on initial conditions (the "butterfly effect") and visualizes the iconic strange attractor in 3D phase space.

![Demo1](./Results/Fig_5.1.png)

**Key concepts:** Strange attractors · Lyapunov exponents · Phase space trajectories · Sensitivity to initial conditions

---

### Double pendulum

**Notebook:** [Double_pendulum.ipynb](Double_pendulum/Double_pendulum.ipynb)

Explores nonlinear coupled pendulum motion with numerical integration and an animation of the moving masses. The notebook allows changes to masses, arm lengths and initial angular positions and velocities.

**Key concepts:** Coupled equations of motion · Numerical integration · Nonlinear dynamics · Animation

---

### 💧 Navier-Stokes Fluid Simulation
**Notebook:** [Navier-Stokes.ipynb](Fluid%20dynamics/Navier-Stokes.ipynb)

Numerically solves the incompressible **Navier-Stokes equations** on a 2D grid to simulate viscous fluid flow. Implements pressure-velocity coupling and visualizes velocity fields and streamlines, giving insight into fundamental fluid dynamics behavior such as vortex formation.

![Demo2](./Results/mu=1e-8.gif)

**Key concepts:** Finite difference methods · Incompressible flow · Vorticity

---

### ⚛️ Ising Model — Ferromagnetism
**Notebook:** [ising model(ferromagnetism).ipynb](Phase%20transition/ising%20model%28ferromagnetism%29.ipynb)

Simulates the **2D Ising model** of ferromagnetism using the Metropolis-Hastings Monte Carlo algorithm. Models a lattice of magnetic spins and demonstrates the **phase transition** from an ordered (ferromagnetic) to a disordered (paramagnetic) state as temperature increases past the critical Curie temperature.

**Key concepts:** Monte Carlo simulation · Metropolis algorithm · Phase transitions · Statistical mechanics · Magnetization

---

### 🧪 Molecular Dynamics (MD) Simulation
**Notebook:** [Verlet Algorithm.ipynb](Molcular%20dynamics/Verlet%20Algorithm.ipynb) · [MD simulation.pdf](Molcular%20dynamics/MD%20simulation.pdf)

Implements a **molecular dynamics simulation** using the **Verlet integration algorithm** to evolve particle positions and velocities over time under a Lennard-Jones potential. Tracks thermodynamic observables like total energy and temperature, and demonstrates how microscopic particle interactions give rise to macroscopic behavior.

![Demo4](./Results/MD_simulation_for_50_particle.gif)

**Key concepts:** Verlet integration · Lennard-Jones potential · Energy conservation · Newton's equations of motion

---

### 🔗 Coupled Differential Equations
**Notebook:** [rung kutta.ipynb](ODEs/rung%20kutta.ipynb)

Explores Euler, second-order Runge–Kutta and fourth-order Runge–Kutta examples for coupled population equations. The included analytical comparison uses fixed parameters; adapt the exact solution to your chosen initial values and decay constant, and check the integration formulas before quantitative use.

**Key concepts:** Coupled ODEs · Euler method · RK2 · RK4

---

### ⚡ Laplace Equation — Electrostatics
**Notebook:** [laplace equation.ipynb](Electrostatics/laplace%20equation.ipynb)

Solves the **Laplace equation** (∇²φ = 0) in 2D to find electrostatic potential distributions using iterative relaxation methods (Jacobi/Gauss-Seidel). Visualizes equipotential lines and electric field vectors for various boundary conditions.

![Demo4](./Results/Potential.png)

**Key concepts:** Finite difference method · Boundary value problems · Relaxation methods · Electrostatic potential

---

## 🔌 Installation & Usage

The notebook metadata records Python 3.12.7 for six notebooks and Python 3.13.2 for the double pendulum. A fresh virtual environment is recommended.

```bash
git clone https://github.com/nimayadollahi/Physics-simulations.git
cd Physics-simulations
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter notebook
```

On Windows, use `.venv\Scripts\activate` to activate the environment.

Open a notebook from the table above and run cells in order. Some experiments request input parameters or generate image and animation files. Package versions in the dependency list are not locked; record the versions for reproducible research runs.

### Dependencies overview

| Package | Purpose |
|---|---|
| `numpy` | Array operations, linear algebra |
| `scipy` | Integration, interpolation and sparse linear algebra |
| `matplotlib` | Plotting and animations |
| `numba` | JIT compilation for the Ising model |
| `pillow` | Image handling and GIF creation |
| `cmasher` | Scientific color maps |
| `tqdm` | Progress indicators |
| `jupyter` | Interactive notebook environment |

---

## Methods Summary

| Simulation | Numerical Method |
|---|---|
| Lorenz / Chaotic Dynamics | Runge-Kutta 4th order (RK4) |
| Navier-Stokes | Finite difference, pressure projection |
| Ising Model | Metropolis Monte Carlo |
| Molecular Dynamics | Verlet integration |
| Coupled ODEs | Euler, RK2, RK4 examples |
| Double pendulum | RK4 time stepping |
| Laplace Equation | Jacobi / Gauss-Seidel relaxation |

---

## 📁 Repository Structure

```
Physics-simulations/
├── Chaos/
├── Double_pendulum/
├── Electrostatics/
├── Fluid dynamics/
├── Molcular dynamics/
├── ODEs/
├── Phase transition/
├── Results/
├── requirements.txt
├── LICENSE
└── README.md
```

---

## 💳 License

This project is open source and available under the [MIT License](LICENSE).

---

## 📟 Author

[![LinkedIn](https://img.shields.io/badge/-Nima%20Yadollahi-0077B5?style=flat-square&logo=LinkedIn&logoColor=white)](https://www.linkedin.com/in/nima-yadollahi-669893279/)
[![GitHub](https://img.shields.io/badge/-@nimayadollahi-181717?style=flat-square&logo=GitHub&logoColor=white)](https://github.com/nimayadollahi)
---

*If you find this repository useful, please consider giving it a ⭐ — it helps others discover it!*

<img src="https://media1.giphy.com/media/v1.Y2lkPTc5MGI3NjExaGk1YjAxd3BvcWU5dWwwMHFwNjZ5dWNkbnllOXBwazMzcjB2cnRnMCZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/l0HlRWOxvtUYYAC7m/giphy.gif" width="600">

