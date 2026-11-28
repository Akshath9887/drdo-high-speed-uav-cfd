# High-Speed Interceptor Quadcopter UAV — Aerodynamic Design & Parametric CFD Analysis

> **Defense Research Internship Project at Solid State Physics Laboratory (SSPL), DRDO, New Delhi**  
> **Author:** Akshath Mishra | B.Tech Mechanical Engineering, BML Munjal University  
> **Duration:** May – July 2026 (8 Weeks) | **Industry Mentor:** Mr. Mayank Singhal  
> **Tools:** ANSYS Fluent (RANS SST k-ω), ANSYS SpaceClaim, FreeCAD, SolidWorks, Excel

[![Recruiter Project Report](https://img.shields.io/badge/Project_Report-PDF-1D4ED8?style=for-the-badge)](report/DRDO_SSPL_Project_Report.pdf)
[![CFD Solver](https://img.shields.io/badge/ANSYS_Fluent-37_Parametric_Runs-0F766E?style=for-the-badge)](#parametric-cfd-results)
[![CAD](https://img.shields.io/badge/CAD-FreeCAD_%26_SolidWorks-334155?style=for-the-badge)](#3d-cad-architecture)

---

## Executive Summary

Conventional quadcopters rely on flat plates and exposed cylindrical arms that generate severe parasitic drag at high forward speeds. At **200 km/h (55.56 m/s)**, drag scales quadratically with velocity and becomes the dominant limit on range, speed, and battery endurance.

During my internship at **DRDO SSPL**, I designed a streamlined, **missile-inspired torpedo-body quadcopter airframe** engineered to house FPV flight electronics and executed a **37-variant parametric CFD campaign** in **ANSYS Fluent** to isolate the aerodynamic contribution of each structural subsystem.

| Key Metric | Result |
|---|---|
| **Optimal Baseline Drag (Variant V1)** | **6.0804 N** at 200 km/h (55.56 m/s) |
| **Compact Projected Frontal Area** | **0.0196 m²** |
| **Vertical Lift Balance (V1)** | **+0.00042 N** (aerodynamically neutral) |
| **Primary Drag Driver** | **Arm Span (+32.82% drag** from 145 mm → 235 mm) |
| **Secondary Drag Driver** | **Tail Fin Span (+17.9% drag**, −0.40 N downforce spike at 175 mm) |
| **Negligible Drivers** | **Nose Cone (±1.1%)** & **Motor Nacelle Cone (±2.1%)** |

---

## 3D CAD Architecture

The baseline airframe (`V1`) combines an axisymmetric ogive torpedo fuselage (`148 mm` nose), four swept **NACA 0015** airfoil structural arms (`145 mm` span), four aft **NACA 0012** cruciform stabilizing fins (`85 mm` span), and protective motor nacelles (`60 mm` cone).

| Baseline Parametric CAD (FreeCAD `V1`) | Full Hardware Assembly (SolidWorks `turb_assem2`) |
| :---: | :---: |
| ![Baseline V1 Isometric](images/cad_v1_baseline_iso.png) | ![SolidWorks Assembly](images/cad_solidworks_full_assembly.png) |

| Extended Arms (`V10` — 235 mm) | Extended Fins (`X10` — 175 mm) | Shortened Nose (`Z10` — 58 mm) |
| :---: | :---: | :---: |
| ![Variant V10](images/cad_v10_extended_arms.png) | ![Variant X10](images/cad_x10_extended_fins.png) | ![Variant Z10](images/cad_z10_short_nose.png) |

---

## ANSYS Fluent CFD Setup & Flow Field Visualization

- **Domain:** Far-field rectangular enclosure (`5L` upstream, `10L` downstream wake, `5L` lateral symmetry boundaries).
- **Mesh:** Unstructured **Poly-Hexcore** volume mesh with boundary-layer prism inflation layers (`y+ ≈ 1`) and localized leading/trailing-edge refinement.
- **Solver:** Steady-state incompressible RANS (`M ≈ 0.16`), **Menter SST k-ω** turbulence model, Coupled pressure-velocity solver, second-order upwind discretization at `55.56 m/s` (`200 km/h`), `0°` AoA.

| ANSYS Fluent Velocity Contour (200 km/h) | Solver Drag Force Convergence History |
| :---: | :---: |
| ![ANSYS Fluent Velocity Contour](images/ansys_fluent_velocity_contour.png) | ![Fluent Convergence](images/chart_fluent_convergence.png) |

---

## Parametric CFD Results (37 Variants)

![Parametric Drag Sensitivity](images/chart_parametric_drag.png)

| Parameter Group | Variants | Swept Dimension | Drag Force Range (N) | Δ Drag vs. V1 | Engineering Conclusion |
|---|---|---|---|---|---|
| **Baseline** | `V1` | 145 mm arm / 85 mm fin | **6.0804 N** | 0.0% | Optimal low-drag, zero-lift baseline |
| **Group V (Arm Span)** | `V2–V10` | 155 – 235 mm | 6.39 – 8.08 N | **+5.2% to +32.8%** | Dominant drag driver; keep arms as compact as prop clearance permits |
| **Group X (Tail Fin)** | `X2–X10` | 95 – 175 mm | 6.37 – 7.17 N | **+4.8% to +17.9%** | Moderate linear drag growth; boundary breakdown at 175 mm (−0.40 N lift) |
| **Group Z (Nose Cone)** | `Z2–Z10` | 138 – 58 mm | 6.11 – 6.21 N | +0.5% to +2.2% | Negligible drag sensitivity; prioritize internal seeker/camera packaging |
| **Group A (Motor Cone)** | `A2–A10` | 55 – 15 mm | 6.15 – 6.34 N | +1.1% to +4.3% | Negligible drag sensitivity; shorter cones save mass without drag penalty |

---

## Repository Structure

```text
drdo-high-speed-uav-cfd/
├── report/
│   ├── DRDO_SSPL_Project_Report.pdf        # Recruiter-ready executive engineering report
│   ├── DRDO_SSPL_Project_Report.html       # Printable HTML source
│   └── original/                           # Original DRDO PS-II academic report & 1-page summary
├── cad/
│   ├── freecad/                            # Parametric FreeCAD (.FCStd) & STEP assemblies (V1, V10, X10, Z10, A10)
│   └── solidworks/                         # Full SolidWorks assembly & part files (.SLDASM, .SLDPRT, .STEP)
├── cfd/
│   ├── A/, V/, X/, Z/                      # ANSYS Workbench (.wbpj) projects & Fluent drag convergence monitors (.out)
├── data/
│   └── simulations.xlsx                    # Complete 37-variant design matrix & aerodynamic force dataset
└── images/                                 # High-resolution CAD studio renders, ANSYS contours, and charts
```

> **Note on ANSYS Binary Caches:** Multi-gigabyte Fluent mesh/solution caches (`*.cas.h5`, `*.dat.h5`, `*.msh.h5`) are excluded via `.gitignore` per standard CFD repository practice. All Workbench project definitions (`.wbpj`), CAD geometry (`.step`/`.FCStd`), convergence histories (`*-rfile.out`), and quantitative results (`simulations.xlsx`) are included.
