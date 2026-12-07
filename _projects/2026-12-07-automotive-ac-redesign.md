---
title: "Automotive Air-Conditioning Redesign"
description: "Refrigerant conversion from R-134a to R-1234yf at a fixed 6.50 kW cooling load."
technologies: [Thermodynamics, Vapor-compression refrigeration, Property-table interpolation]
image: /assets/images/automotive-ac-redesign.png
imagealt: "Bar chart comparing changes in mass flow, suction volume flow, compressor power, and cooling COP."
featured: true
---

## Design objective

This MAE 2210 project compares two automotive vapor-compression cycles at a 6.50 kW cooling load, a 5 °C evaporator saturation temperature, and a 50 °C condenser saturation temperature. Both cycles use 75% compressor isentropic efficiency.

## Method

The R-1234yf saturation tables gave the evaporator and condenser pressures and the compressor inlet and condenser outlet properties. A quality calculation located the ideal compressor discharge just inside the saturation dome. Applying the compressor efficiency moved the actual discharge into the superheated region. The calculated enthalpies were then used to size the refrigerant flow and compare cycle performance.

## Results

| Quantity | R-134a | R-1234yf | Change |
|:--|--:|--:|--:|
| Refrigerant mass flow (kg/s) | 0.05031 | 0.06724 | +33.65% |
| Compressor inlet volume flow (m³/h) | 10.19 | 11.676 | +14.58% |
| Compressor power (kW) | 1.79 | 1.978 | +10.52% |
| Cooling COP | 3.63 | 3.285 | −9.49% |
| Condenser heat rejection (kW) | 8.29 | 8.478 | +2.27% |

At equal compressor speed and volumetric efficiency, the higher suction volume flow requires **14.58% more compressor displacement**. The expansion valve must accommodate the higher refrigerant mass flow at a lower pressure drop.

[Read the full calculation report (PDF)]({{ '/assets/projects/MAE2210_HW11_Solution.pdf' | relative_url }})
