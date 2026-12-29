# Robotics Programming Lab

**[Home](../README.md) · [Projects](../projects.md) · [Research](../research.md) · [Experience](../experience.md)**

[Live app](https://rpl.ponkoj.com/app)

A classroom and research platform for robotics programming, developed through NSF-funded research at the University of Nevada, Reno.

[![Try the live student demo](https://img.shields.io/badge/LIVE-Student%20demo-0F766E?style=flat-square)](https://rpl.ponkoj.com/app) [![Source](https://img.shields.io/badge/SOURCE-GitHub-2563EB?style=flat-square&logo=github)](https://github.com/CS-Ponkoj/Robotics-Programming-Lab-Live)

| At a glance | Details |
| :--- | :--- |
| **Role** | Graduate research assistant and developer |
| **Research scope** | NSF-funded robotics learning, automated grading, learning telemetry, and optional AI feedback |
| **Scale** | 100+ students supported across the broader research project |
| **Status** | Live classroom, ongoing experimental evaluation |
| **Stack** | Flutter/Dart · FastAPI · PostgreSQL · Docker · ROS 2 Jazzy |

## Live product tour

| Student coding workspace | Visual simulation replay |
| :---: | :---: |
| [![Browser code editor after a test run](https://raw.githubusercontent.com/CS-Ponkoj/Robotics-Programming-Lab-Live/main/docs/images/readme/workspace.png)](https://rpl.ponkoj.com/app) | [![ROS 2 simulation replay](https://raw.githubusercontent.com/CS-Ponkoj/Robotics-Programming-Lab-Live/main/docs/images/readme/simulation.png)](https://rpl.ponkoj.com/app) |
| Write and run code, review test results and feedback. | Inspect robot behavior separately from the automated grade. |

[Open the temporary student demo](https://rpl.ponkoj.com/app). Refreshing resets the demo; no work is saved.

## Student Workflow

- Two current ROS 2 Jazzy assignments (wall stopping and open-side turning), with six earlier Python/ROS 2 assignments retained under Old assignments
- Current ROS 2 mobile-robotics topic with pre-test, lessons, animations, interactive tools, worked answers and quiz; six earlier topics remain available
- Browser code editor, terminal output, Results panel, progressive hints, and version-specific drafts
- Ungraded input playground with route maps and polar VFH visualization

## Grading and Instructor Tools

Public and server-only hidden tests determine assignment grades. Traditional, TDD, and TDD + AI feedback modes are enforced by the server; the same grading rules apply across modes. Each submission runs in a resource-limited Docker container without network access. Optional AI tutoring is off by default and does not determine grades.

Instructor Studio supports assignment publishing, account management, assignment-version analytics, data-health checks, and CSV/Excel research exports using participant codes rather than login IDs.

## Architecture

```mermaid
flowchart LR
    A["Student / Instructor<br/>Flutter Web"] --> B["Cloudflare + Caddy"]
    B --> C["FastAPI"]
    C --> D["PostgreSQL<br/>Accounts + Attempts"]
    C --> E["Isolated Docker Grading<br/>Python / ROS 2"]
    C --> F["Optional AI Tutor<br/>Feedback Only"]
    C --> G["Instructor Studio<br/>Analytics + Exports"]
    classDef entry fill:#163a63,stroke:#6ba8f5,color:#ffffff,stroke-width:1px;
    classDef process fill:#24354e,stroke:#8c9db8,color:#ffffff,stroke-width:1px;
    classDef result fill:#14534f,stroke:#5eead4,color:#ffffff,stroke-width:1px;
    class A entry;
    class B,C,D,E,F process;
    class G result;
```

Flutter web communicates with FastAPI through Cloudflare Tunnel and Caddy at one public address. FastAPI stores accounts, versioned assignments, attempts, and study data in PostgreSQL 17 and dispatches Python or ROS 2 Jazzy grading containers.

The live system is self-hosted. Local development uses a separate private Neon staging database. Production and staging are distinct environments.

## Evaluation Status

The public repository documents the implemented platform and deployment. The broader research has supported 100+ students through robotics learning experiences; this does not establish usage of every current feature or measured learning gains. Learning-outcome and intervention claims require separate experimental evidence.

Current features are documented in the public live repository. The profile summary does not constitute a new classroom, grading, or deployment QA run.

## Research evaluation

| Dimension | Evidence collected / planned |
| :--- | :--- |
| Correctness and robustness | Test outcomes across versioned assignments |
| Learning process | Attempts, editing and run cycles, time-to-recovery |
| Experience | Learner experience measures, separate from grading |

These are evaluation dimensions, not claims that the intervention has already improved learning outcomes.

## Evidence

- [Live application](https://rpl.ponkoj.com/app)
- [Live release repository and architecture](https://github.com/CS-Ponkoj/Robotics-Programming-Lab-Live)
- [IEEE FIE 2024 paper](https://doi.org/10.1109/FIE61694.2024.10893417)
- [ASEE 2024 paper](https://peer.asee.org/47002)
- [Research record](../research.md)

---

[↑ Back to project portfolio](../projects.md) · [Research record](../research.md) · [Experience](../experience.md) · [Profile home](../README.md)
