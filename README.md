# Robotics Simulations

A collection of industrial robotics and serial manipulator simulations developed in **ABB RobotStudio** and **RoboAnalyzer**.

## Repository Structure

```text
robotics-simulations/
├── abb-material-handling/
│   ├── Material_Handling_Number_64.zip    # ABB RobotStudio station, virtual controller & RAPID code
│   └── Material Handling - 64.mp4         # Pick-and-place simulation recording
└── custom-14dof-manipulator/
    ├── Assignment.xml                     # RoboAnalyzer 14-DoF DH parameter configuration
    └── PRPPRPRRPRPRPR DOF 14.mkv          # Kinematic simulation recording
```

---

## 1. ABB RobotStudio — Material Handling Pick-and-Place Cell (`abb-material-handling/`)

An automated material-handling workcell simulated in **ABB RobotStudio** using an **ABB IRB 1520ID-4/1.5** industrial robot running **RobotWare 6.15.02.00**.

- **Task:** Picks and places **21 boxes** (`box1`–`box21`) across 21 sequential RAPID routines (`Path_10` through `Path_210`, orchestrated by `Main_Path` in `Module1.mod`) to arrange them into the pattern **`64`**.
- **Contents:**
  - `Material_Handling_Number_64.zip` — Complete RobotStudio project (`.rsproj`, station `.rsstnx`, virtual controller backup, and `RAPID/TASK1/PROGMOD/Module1.mod`).
  - `Material Handling - 64.mp4` — Full simulation video.

---

## 2. RoboAnalyzer — Custom 14-DoF `PRPPRPRRPRPRPR` Manipulator (`custom-14dof-manipulator/`)

A custom **14-Degree-of-Freedom (14-DoF)** serial manipulator configured with alternating prismatic (`P`) and revolute (`R`) joints in the **`PRPPRPRRPRPRPR`** sequence using **RoboAnalyzer**.

### Denavit–Hartenberg (DH) Parameters (`Assignment.xml`)

| Joint | Type | Link Length $a_i$ | Twist $\alpha_i$ (°) | Joint Offset $d_i$ | Joint Angle $\theta_i$ (°) | Motion Range |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| J1 | Prismatic (P) | 100 | 0 | $d_1$ (var) | 90 | `[0, 100]` |
| J2 | Revolute (R) | 100 | 0 | 30 | $\theta_2$ (var) | `[0, 90]` |
| J3 | Prismatic (P) | 100 | 0 | $d_3$ (var) | 90 | `[0, 200]` |
| J4 | Prismatic (P) | 100 | 0 | $d_4$ (var) | 90 | `[0, 200]` |
| J5 | Revolute (R) | 100 | 90 | 60 | $\theta_5$ (var) | `[0, 90]` |
| J6 | Prismatic (P) | 100 | 45 | $d_6$ (var) | 90 | `[0, 100]` |
| J7 | Revolute (R) | 100 | 23 | 90 | $\theta_7$ (var) | `[0, 90]` |
| J8 | Revolute (R) | 100 | 990 | 120 | $\theta_8$ (var) | `[0, 90]` |
| J9 | Prismatic (P) | 100 | 0 | $d_9$ (var) | 90 | `[0, 100]` |
| J10 | Revolute (R) | 100 | 0 | 150 | $\theta_{10}$ (var) | `[0, 90]` |
| J11 | Prismatic (P) | 100 | 123 | $d_{11}$ (var) | 90 | `[0, 100]` |
| J12 | Revolute (R) | 100 | 5 | 180 | $\theta_{12}$ (var) | `[0, 90]` |
| J13 | Prismatic (P) | 100 | 0 | $d_{13}$ (var) | 90 | `[0, 100]` |
| J14 | Revolute (R) | 100 | 45 | 210 | $\theta_{14}$ (var) | `[0, 90]` |

- **Contents:**
  - `Assignment.xml` — Importable RoboAnalyzer custom robot configuration.
  - `PRPPRPRRPRPRPR DOF 14.mkv` — Recorded 14-DoF manipulator motion simulation.
