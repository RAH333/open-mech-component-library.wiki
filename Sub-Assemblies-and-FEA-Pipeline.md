# Pair-Wise Sub-Assemblies & Open-Source FEA Pipeline

## 1. Shaft + Parallel Sunk Key Sub-Assembly (`assemblies/04_shaft_key_gear_pair.py`)
When transmitting torque $T = 45,000\text{ N}\cdot\text{mm}$ through a $d = 20\text{ mm}$ shaft using a $6 \times 6 \times 28\text{ mm}$ parallel key:

1. **Tangential Force at Shaft Surface:** $F = \frac{2T}{d} = 4,500\text{ N}$
2. **Key Shear Stress:** $\tau = \frac{F}{w \cdot L_{\text{key}}}$
3. **Keyway Bearing / Crushing Stress:** $\sigma_c = \frac{F}{(h/2) \cdot L_{\text{key}}}$

---

## 2. Gmsh & CalculiX Simulation Workflow (`simulation/`)
1. **3D Meshing (`mesh_component.geo`):** Imports `.step` files via OpenCASCADE and generates second-order quadratic tetrahedra (`C3D10`, `Mesh.ElementOrder = 2`) to eliminate shear locking.
2. **FEA Solver (`static_analysis.inp`):** Executes static elasticity (`*STATIC`) in CalculiX (`ccx`).

### Mandatory `N–mm–MPa–tonne/mm³` Unit Contract

| Parameter | Unit | AISI 1045 Steel | ASTM A228 Spring Steel |
| :--- | :--- | :--- | :--- |
| **Length** | `mm` | `140.0` | `75.0` |
| **Force / Torque** | `N` / `N·mm` | `45,000.0` | `450.0` |
| **Elastic Modulus ($E$)** | `MPa` | `205,000.0` | `207,000.0` |
| **Density ($\rho$)** | `tonne/mm³` | `7.85e-9` | `7.85e-9` |
