# Brain Bolt 2026 — 4-DOF Robotic Forearm

Team Echelon Five · Regional Round · Siemens Lightweight Forearm Link Design Challenge

## Overview

The Siemens problem statement asks for the design, structural validation, and lightweight optimization of a robotic forearm link for a 4-DOF pick-and-place robot serving an automotive wiring-harness line. The robot must handle connector housings up to **2 kg** and place them at a reach of **400 mm from the elbow joint**. The challenge is to balance strength, stiffness, mass, manufacturability, and cost while preserving the joint interfaces.

The team selected a nature-inspired articulated arm. The presentation explains that a Cartesian layout loses the bio-inspired concept, while a rigid parallelogram linkage constrains bending and can suffer rod/frame collisions that reduce the working envelope. The documented workflow takes the forearm from a solid baseline through structural analysis and topology optimization. The presentation reports low stress utilization, high factor of safety, and negligible tip displacement under an elbow-fixed gravity case; it describes an optimized truss-like form following principal load paths with substantially reduced mass. Numerical FEA extrema and mass reduction percentages are not stated in the supplied report.

## Engineering workflow and system

```mermaid
flowchart TD
    A[Brain Bolt Siemens challenge] --> B[Requirements: 4-DOF pick-and-place, 2 kg payload, 400 mm elbow reach]
    B --> C[Explore bio-inspired concepts and functional interfaces]
    C --> D[Select articulated arm; preserve elbow and wrist mounting regions]
    D --> E[Parametric baseline CAD: 300 mm forearm, 60 x 40 mm section]
    E --> F[Assign Al 7075-T6 and record baseline mass]
    F --> G[Define elbow fixed support, wrist forces, and gravity]
    G --> H[Static FEA: stress, displacement, and factor of safety]
    H --> I[Topology optimization: preserve interfaces; remove noncritical material]
    I --> J[Refine optimized truss-like forearm and create engineering drawing]
    J --> K[Review structural safety, manufacturability, and design evidence]
    subgraph Robot architecture
      R1[Base / hip plate] --> R2[Shoulder and arm links]
      R2 --> R3[Elbow interface]
      R3 --> R4[Optimized forearm link]
      R4 --> R5[Wrist interface and gripper]
    end
    E -. integrates into .-> R4
    subgraph Analysis pipeline
      P1[CAD geometry] --> P2[Material and boundary conditions]
      P2 --> P3[Baseline FEA]
      P3 --> P4[Topology optimization]
      P4 --> P5[CAD refinement and validation]
    end
    E -. source geometry .-> P1
```

## Key specifications

| Parameter | Value / definition | Source |
|---|---|---|
| Challenge | Siemens Lightweight Forearm Link Design Challenge, IMECE India 2026 Regional Level | Problem statement |
| Robot / use case | 4-DOF pick-and-place robot, automotive wiring-harness assembly | Problem statement |
| Maximum payload | 2 kg (connector housings) | Problem statement |
| Reach | 400 mm from elbow joint | Problem statement |
| Forearm center distance | 300 mm, elbow to wrist | Problem statement / drawing |
| Baseline cross-section | 60 × 40 mm rectangular | Problem statement |
| Elbow interface | Ø80 mm flange, 10 mm thick; 4 × Ø6.5 mm holes on Ø60 mm BCD | Problem statement |
| Wrist interface | Ø60 mm flange, 8 mm thick; 4 × Ø5.5 mm holes on Ø45 mm BCD | Problem statement |
| Junction fillets | 5 mm | Problem statement |
| Material | Aluminum Alloy 7075-T6; E = 71 GPa; yield strength = 503 MPa; density = 2810 kg/m³ | Problem statement |
| Wrist loads | 25 N downward (−Y), 10 N lateral (+X) | Problem statement |
| Gravity / support | 9.81 m/s²; elbow flange face fully fixed (all 6 DOF) | Problem statement |
| Minimum factor of safety | ≥ 2.5 | Problem statement |
| Drawing tolerances | Elbow-hole true position Ø0.25 mm; wrist-face perpendicularity 0.05 mm; wrist-hole true position Ø0.20 mm; body flatness 0.08 mm | Problem statement |
| Surface finish | Flanges Ra 1.6 µm; body Ra 3.2 µm | Problem statement |
| Presentation FEA summary | Low stress utilization, high FoS, negligible tip displacement for elbow-fixed gravity case; no numerical extrema supplied | Regional presentation, conclusion |
| Optimized geometry | Truss-like load paths; report states significant mass reduction while retaining comparable strength (no percentage supplied) | Regional presentation, conclusion |

## Visual showcase

### Assembly and form

![Robotic arm isometric view](images/Isometric%20view.png)

![Robotic arm orthographic views](images/ALl%20views.png)

### Structural and optimization evidence

![Load analysis displacement](images/Load%20analysis%20Displacement.png)

![Forearm link stress](images/arm%20link%20stress.jpeg)

![Maximum stress](images/arm%20max%20stress.jpeg)

![Principal stress](images/arm%20principal%20stress.jpeg)

![Factor of safety](images/arm%20factor%20of%20safety.jpeg)

![Forearm link displacement](images/arml%20link%20displacemnt.jpeg)

## Repository structure

```text
.
├── cad/
│   └── 4 DOF Robotic arm assembly.zip       # original SolidWorks assembly and assets
├── docs/
│   ├── Regional Round Presentation.pdf
│   ├── Siemens Digiatal -Problem statement.pdf
│   └── drawings/                            # component drawings (PDF)
├── images/                                  # renders and analysis plots
├── .gitattributes                           # Git LFS rules
├── .gitignore
└── README.md
```

The original assembly archive and document filenames are preserved. The assembly ZIP is larger than GitHub's 100 MB regular-file limit and is stored through Git LFS; source files remain unchanged.
