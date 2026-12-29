# Transient Thermal Analysis of a SiC Power Module (COMSOL Multiphysics)

3D finite element thermal simulation of a multi-chip silicon carbide (SiC) power module, based on the geometry reported by Y. Lu et al. (IEEE ECCE Europe, 2025).

**Author:** Muskan Singh
**Guide:** Dr. Sandeep Kumar Samal, School of Electrical and Computer Sciences

## Highlights

- Built a layered 3D model of the module with temperature-dependent thermal conductivity and specific heat capacity.
- Ran transient heat transfer studies with a volumetric heat source in the SiC chips and convective cooling at the baseplate.
- Swept the heat transfer coefficient *h* from 1000 to 5000 W/m²·K. Peak temperature fell from **455.23 K to 403.97 K (about 11.3%)**.

## Problem

Chips in a SiC module sit close together, so heat from one raises the temperature of its neighbours. The thermal properties of SiC and AlN also change strongly with temperature, so constant-property models lose accuracy.

## Module structure

```mermaid
flowchart TD
    A[SiC chips: MOSFET and SBD] --> B[Chip solder, SnAgCu]
    B --> C[Upper copper]
    C --> D[AlN ceramic]
    D --> E[Lower copper]
    E --> F[Baseplate solder, SnAgCu]
    F --> G[Copper baseplate]
    G --> H[Convective cooling]
```

![Geometry side view](images/01_geometry_side_view.jpg)

## Method

| Item | Setting |
|---|---|
| Software | COMSOL Multiphysics 6.4 |
| Physics | Heat Transfer in Solids |
| Study | Time-dependent with parametric sweep, 0 to 100 s |
| Heat source | Volumetric, in the SiC chips |
| Cooling | Convection at the baseplate |
| Materials | Temperature-dependent k and Cp |

## Results

### Temperature distribution (h = 1500 W/m²·K, t = 10 s)

![Surface temperature](images/02_temperature_surface_h1500_t10s.jpg)

The chips are the hottest region, and heat spreads between neighbouring chips.

### Isosurfaces

![Temperature isosurfaces](images/03_temperature_isosurfaces.jpg)

### Effect of cooling

![Parametric sweep table](images/04_parametric_sweep_table.jpg)

Better cooling lowers the peak temperature, with diminishing returns at high *h*: going from 4000 to 5000 W/m²·K gains only about 4 K.

### Transient response (h = 5000 W/m²·K)

![Transient response](images/05_transient_response.jpg)

The temperature rises quickly in the first 10 s and is essentially steady by about 20 s.

Numerical results are in [`data/`](data/).

## Scope and future work

This repository covers the finite element thermal simulation. Natural next steps:

- Extract a thermal network (Foster or Cauer) from the transient results.
- Quantify self and mutual thermal impedance between chips.
- Run a mesh independence study.
- Compare against the reference paper and experimental data.

## Reference

Y. Lu et al., "Thermal Network Model of SiC Power Module Considering Material Temperature Variation Effect and Chip Thermal Coupling Effect," IEEE ECCE Europe, 2025.

This is an independent student study and is not affiliated with the paper's authors or IEEE.
