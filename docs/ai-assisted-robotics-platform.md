# Robotics Programming Lab

[Back to Projects](../projects.md) · [Back to README](../README.md) · [Live app](https://rpl.ponkoj.com/app)

A classroom and research platform for robotics programming, developed through NSF-funded research at the University of Nevada, Reno.

## Student Workflow

- Six versioned assignments: four Python navigation exercises and two ROS 2 Jazzy exercises
- Six course topics with lessons, diagrams, exercises, and server-graded quizzes
- Browser code editor, terminal output, Results panel, progressive hints, and version-specific drafts
- Ungraded input playground with route maps and polar VFH visualization
- Temporary student demo that resets on refresh without saving progress

## Grading and Instructor Tools

Public and server-only hidden tests determine assignment grades. Each submission runs in a resource-limited Docker container without network access. Optional AI tutoring is off by default and does not determine grades.

Instructor Studio supports assignment publishing, account management, assignment-version analytics, data-health checks, and CSV/Excel research exports using participant codes rather than login IDs.

## Architecture

Flutter web communicates with FastAPI through Cloudflare Tunnel and Caddy at one public address. FastAPI stores accounts, versioned assignments, attempts, and study data in PostgreSQL 17 and dispatches Python or ROS 2 Jazzy grading containers.

The live system is self-hosted. Local development uses a separate private Neon staging database. Production and staging are distinct environments.

## Evaluation Status

The public repository documents the implemented platform and deployment. The broader research has supported 100+ students through robotics learning experiences; this does not establish usage of every current feature or measured learning gains. Learning-outcome and intervention claims require separate experimental evidence.

This profile update reviewed public documentation and confirmed the site responds; it did not rerun classroom, grading, or deployment QA.

## Evidence

- [Live application](https://rpl.ponkoj.com/app)
- [Live release repository and architecture](https://github.com/CS-Ponkoj/Robotics-Programming-Lab-Live)
- [IEEE FIE 2024 paper](https://doi.org/10.1109/FIE61694.2024.10893417)
- [ASEE 2024 paper](https://peer.asee.org/47002)
- [Research record](../research.md)
