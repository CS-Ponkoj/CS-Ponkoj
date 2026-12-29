# Autonomous Robot Environment

**[Home](../README.md) · [Projects](../projects.md) · [Research](../research.md) · [Experience](../experience.md)**

A simulation-first MuJoCo environment for a differential-drive robot in a furnished office.

[![Repository](https://img.shields.io/badge/SOURCE-GitHub-2563EB?style=flat-square&logo=github)](https://github.com/CS-Ponkoj/Autonomous-Robot-Environment) [![Results](https://img.shields.io/badge/EVIDENCE-129%20runs-0F766E?style=flat-square)](https://cs-ponkoj.github.io/Autonomous-Robot-Environment/report.html)

| At a glance | Details |
| :--- | :--- |
| **Type** | Public robotics simulation and learning environment |
| **Scope** | Sensor-based indoor navigation with dynamic obstacles |
| **Evaluation** | 129 training and test runs across 13 model families |
| **Status** | Simulation research; physical transfer unvalidated |
| **Stack** | MuJoCo · Gymnasium · Python · NumPy · Numba |

## What I Built

- Robot model with lidar, camera observations, and wheel encoders
- Office scenes with furniture, doorways, and dynamic cat obstacles
- Manual control, baseline navigation, and a Gymnasium interface
- Command-boundary safety intervention and navigation telemetry

## System architecture

```mermaid
flowchart LR
    A["MuJoCo Robot + World"] --> B["Lidar / Camera / Encoders"]
    B --> C["Rule-Based or Learned Controller"]
    C --> D["Command Safety Layer"]
    D --> A
    A --> E["Navigation Metrics + Seeded Test Drives"]
    classDef entry fill:#dceaff,stroke:#80a7de,color:#173b66,stroke-width:1px;
    classDef process fill:#f1f6fc,stroke:#9bb0cb,color:#263c59,stroke-width:1px;
    classDef result fill:#def7f3,stroke:#70bdb2,color:#14534f,stroke-width:1px;
    class A entry;
    class B,C,D process;
    class E result;
```

## Simulation Screenshots

| Reception and telemetry | Corridor navigation |
| :---: | :---: |
| ![Simulated robot in the furnished reception area with robot-camera inset and lidar panel](./images/autonomous-robot-environment/reception.png) | ![Simulated office corridor with a cat ahead](./images/autonomous-robot-environment/corridor.png) |
| Furnished reception, camera inset, lidar and navigation telemetry. | Open doorways and a dynamic obstacle. |

| Sitting obstacle | Laboratory robot-camera view |
| :---: | :---: |
| ![Simulated robot facing a sitting cat in the corridor](./images/autonomous-robot-environment/cat_sitting.png) | ![Robot camera view of laboratory cabinets, a green goal marker, and lidar](./images/autonomous-robot-environment/lab_robot_camera.png) |
| Obstacle from the external and robot-camera views. | Low-mounted camera view of the lab and goal marker. |

![Cat near the goal from the robot camera](./images/autonomous-robot-environment/robot_camera_cat.png)

*Camera view of the goal marker and a cat, with navigation telemetry and lidar visualization.*

## Status and Evaluation

[![Simulated hybrid controller: 57 of 60 goals versus 54 of 60 map-enabled baseline; 19 of 20 held-out goals and zero observed hybrid collisions](https://raw.githubusercontent.com/CS-Ponkoj/CS-Ponkoj/2a54cff7e6b72f621c685cd209bf9885e7d592d1/docs/images/portfolio/navigation-benchmark.svg)](https://cs-ponkoj.github.io/Autonomous-Robot-Environment/report.html)

The project supports local navigation experiments and controller development. The public benchmark records 129 training and test runs across 13 model families. The best hybrid controller reached 57 of 60 goals with zero collisions in these simulated tests (19 of 20 on the held-out exam), compared with 54 of 60 for the map-enabled rule-based baseline.

A safety layer is an implemented mechanism, not a guarantee of collision-free operation. Simulation results do not establish physical-robot performance or observation-only autonomous navigation.

## Technology

Python, MuJoCo, Gymnasium, NumPy, Numba, Pygame, pytest.

## Evidence

- [Training and evaluation report](https://cs-ponkoj.github.io/Autonomous-Robot-Environment/report.html)
- [Source repository](https://github.com/CS-Ponkoj/Autonomous-Robot-Environment)
- [Portfolio case study](https://ponkoj.com/case-studies/autonomous-robot-environment)

---

[↑ Back to project portfolio](../projects.md) · [Research record](../research.md) · [Experience](../experience.md) · [Profile home](../README.md)
