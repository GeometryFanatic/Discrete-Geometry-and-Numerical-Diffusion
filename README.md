# Discrete Geometry & Numerical Diffusion

A from-scratch 2D PDE solver and numerical experiment studying how mesh quality, boundary curvature, and discrete Laplacian operators affect 2D advection-diffusion and Poisson problems on unstructured triangle meshes.

## Overview

This project investigates how geometric mesh distortion introduces artificial diffusion, phase error, conservation loss, and linear-system ill-conditioning across domains such as the unit square, an annulus, and a channel with a circular obstacle. It evaluates solver behavior along three the axes below.

- **Mesh Quality:** Uniform vs. graded meshes and skewed/stretched triangles with degraded aspect ratios and small minimum angles,
- **Boundary Curvature:** Coarse piecewise-linear boundary approximations vs. refined boundary-fitted meshes, and
- **Discrete Operators:** Finite-element cotangent-Laplacian formulations vs. basic finite-volume or combinatorial graph-Laplacian approximations.

The codebase also links cell-level geometric diagnostics (aspect ratio, circumcenter quality, discrete angle defect) and matrix conditioning to iterative solver convergence (CG and GMRES) and local discretization error.

## Project Roadmap

1. **Geometry & Meshes:** Build 2D triangle meshes (`scipy.spatial.Delaunay`, `meshzoo`, or `pygmsh`), compute element quality metrics, and verify the Euler characteristic.
2. **Discrete Laplacian:** Assemble cotangent stiffness and mass matrices from scratch (`numpy`, `scipy.sparse`) and validate convergence on Poisson's equation.
3. **Advection-Diffusion:** Run implicit time-stepping (Crank-Nicolson or backward Euler) under rotational or channel velocity fields and examine smearing/oscillations across Péclet numbers.
4. **Geometric Stress-Testing:** Perturb vertices or stretch elements, then track solver iterations, condition numbers, and local error against a fine reference solution.
5. **Portfolio Polish:** Generate error heatmaps, diagnostic scatter plots, clean scripts, and a 2-page technical summary.

## Tech Stack

- **Core & Sparse Linear Algebra:** `numpy`, `scipy` (`scipy.spatial.Delaunay`, `scipy.sparse`, `scipy.sparse.linalg`)
- **Visualization:** `matplotlib` (`triplot`, `tripcolor`, `tricontourf`)
- **Optional Cross-Checks:** `meshio`, `scikit-fem`

## Repository Structure

```text
├── meshes/          # Mesh generation and geometric quality metrics
├── operators/       # Cotangent FEM vs. graph/FV discrete operators
├── solvers/         # Poisson and implicit advection-diffusion solvers
├── experiments/     # Stress tests, convergence studies, and error diagnostics
└── figures/         # Heatmaps, scatter plots, and summary visuals
