# Earthing — Electrical Substation Grounding Analysis

[![PyPI](https://img.shields.io/pypi/v/earthing)](https://pypi.org/project/earthing/)
[![License: GPL v3](https://img.shields.io/github/license/manuvarkey/Earthing)](https://github.com/manuvarkey/Earthing/blob/main/LICENSE)
[![Python](https://img.shields.io/badge/python-3.6%2B-blue)](https://www.python.org/)

A Python library for modeling and evaluating earthing networks used in electrical substations. The project includes analytical resistance and safety-voltage functions, a discretized network solver, and 2D/3D visualization tools.

> **Repository note:** This repository is a fork of [manuvarkey/Earthing](https://github.com/manuvarkey/Earthing). The original author and upstream project remain the source of the library. This fork provides an independently maintained entry point for exploring the code, examples, and documentation.

## What the library covers

- Earth-grid design calculations referencing IEEE 80 and ENA EREC S34.
- Earth-electrode resistance calculations for plates, pipes, strips, grids, and grids with rods.
- Numerical earthing-network modeling using boundary discretization.
- Ground potential rise and point-potential calculations.
- Mesh-voltage and step-voltage evaluation.
- 2D surface-potential plots and 3D geometry/current-distribution visualizations.
- Supporting calculations including fault current, maximum current density, and parallel resistance.

## Example outputs

The repository includes example figures illustrating geometry, solved networks, and voltage distributions.

| Geometry and solution | Surface potential | Mesh and step voltage |
|---|---|---|
| ![Problem geometry](images/Figure_1.png) | ![Surface potential distribution](images/Figure_3.png) | ![Mesh voltage profile](images/Figure_4.png) |

Additional example: [Step voltage profile](images/Figure_5.png).

## Installation

Install the published package from PyPI:

```bash
python -m pip install earthing
```

The package metadata specifies Python 3.6 or newer and the following runtime dependencies:

- NumPy (>= 1.22.0)
- Matplotlib (>= 3.5.0)

## Quick start: model a uniform earth grid

The following example follows the public `Network` API implemented in `earthing/__init__.py`.

```python
from earthing import Network

# Soil resistivity in ohm-m and injected grid current in amperes.
soil_resistivity = 100
grid_current = 1000

network = Network(soil_resistivity, grid_current)

# Define a 20 m × 20 m grid with 5 conductors in each direction.
# Coordinates and conductor width are in metres.
network.add_mesh(
    loc=(0, 0, -0.5),
    Lx=20,
    Ly=20,
    Nx=5,
    Ny=5,
    w=0.05,
)

# Discretize the geometry, formulate the model, and solve it.
network.mesh_geometry(desc_size=0.5)
network.generate_model()
network.solve_model()

print("Grid resistance (ohm):", network.get_resistance())
print("Ground potential rise (V):", network.gpr())
```

This is an API illustration, not a validated engineering design. Select inputs and interpret outputs using the applicable project requirements and engineering standards.

## API overview

The package exports the following principal interfaces:

### Network model

- `Network` — define an earthing network, add subnets and electrode geometry, generate and solve the numerical model, and evaluate potentials.
- Geometry methods include `add_strip()`, `add_rod()`, `add_mesh()`, and `add_plate()`.
- Solution and evaluation methods include `mesh_geometry()`, `generate_model()`, `solve_model()`, `get_resistance()`, `gpr()`, `get_point_potential()`, `solve_surface_potential()`, `mesh_voltage()`, and `step_voltage()`.
- Visualization methods include `plot_surface_potential()` and `plot_geometry_3d()`.

### Calculation functions

- Resistance: `resistance_plate()`, `resistance_pipe()`, `resistance_strip()`, `resistance_grid()`, and `resistance_grid_with_rods()`.
- Touch and step voltage: `e_step_70()`, `e_touch_70()`, and `e_mesh_step_grid()`.
- Fault and conductor calculations: `fault_current()`, `max_current_density()`, and `current_ratio()`.
- Utility functions: `resistance_parallel()` and `rectangle()`.

For parameter definitions, assumptions, and return values, consult the docstrings in [earthing/__init__.py](earthing/__init__.py).

## Worked notebooks

Use the notebooks in this repository to explore worked examples:

- [Earth design simulation](Earth%20design%20simulation.ipynb)
- [Earth design using formula](Earth%20design%20using%20formula.ipynb)

Open them in Jupyter Notebook or JupyterLab after installing the package and its dependencies.

## Development

Clone this fork and install the package in editable mode:

```bash
git clone https://github.com/ViviBeri/Earthing.git
cd Earthing
python -m pip install -e .
```

The repository contains a `tests/` directory. Test execution and coverage are not claimed by this README; inspect the current test files and project configuration before relying on a test result.

## Engineering and safety notice

Earthing-system design is safety-critical. Results depend on soil models, geometry, fault-current assumptions, surface-layer properties, shock duration, and the applicable standard and edition. Independently verify calculations, assumptions, software limitations, and design outputs with a qualified electrical engineer before using them in a real installation. This library and its examples do not replace a formal engineering study, site measurements, or statutory requirements.

## Upstream project and license

- Upstream source: [manuvarkey/Earthing](https://github.com/manuvarkey/Earthing)
- Package: [earthing on PyPI](https://pypi.org/project/earthing/)
- License: [GNU General Public License v3.0](LICENSE)

Please direct upstream bug reports and feature requests to the original project's issue tracker unless they concern changes specific to this fork.

## Daily repository maintenance

<!-- DAILY_MAINTENANCE_TIMESTAMP -->2026-12-18 14:05:56 IST<!-- /DAILY_MAINTENANCE_TIMESTAMP -->
