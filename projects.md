# Project Portfolio

**[Home](./README.md) · [Projects](./projects.md) · [Research](./research.md) · [Experience](./experience.md)** · [Website](https://ponkoj.com/) · [Résumé](https://ponkoj.com/resume)

Explore research systems, public code, practical applications, and production engineering. Each case study explains the problem, design, implementation, evaluation, and evidence.

## Project gallery

| [Robotics Programming Lab](./docs/ai-assisted-robotics-platform.md) | [Autonomous Robot Environment](./docs/autonomous-robot-environment.md) |
| :---: | :---: |
| [![Student workspace](https://raw.githubusercontent.com/CS-Ponkoj/Robotics-Programming-Lab-Live/main/docs/images/readme/workspace.png)](./docs/ai-assisted-robotics-platform.md) | [![Simulated robot navigation](./docs/images/autonomous-robot-environment/corridor.png)](./docs/autonomous-robot-environment.md) |
| Live student demo · test-based grading · AI feedback | Public simulator · reproducible learning benchmark |

## Featured Systems

| Timeline / status | Project | Explore |
| :--- | :--- | :--- |
| Aug 2022–Present · Live | Robotics Programming Lab | [Case study](./docs/ai-assisted-robotics-platform.md) |
| Ongoing · Simulation | Autonomous Robot Environment | [Case study](./docs/autonomous-robot-environment.md) |
| Ongoing research | Thermal GaitPhaseNet | [Case study](./docs/gait-phase-classification.md) |
| May 2026–Present · Prototype | AI-Assisted PCB Design | [Case study](./docs/ai-assisted-pcb-design.md) |
| Nov–Dec 2025 · Research pipeline | Hate and Threat Detection in Digital Forensics | [Case study](./docs/multimodal-forensics-ai.md) |
| Jun 2021–Aug 2022 · Production | Property Valuation and Geospatial Risk | [Case study](./docs/production-ml-real-estate.md) |
| Jan–May 2024 · Professional | Biomedical Pump Prediction and Control | [Case study](./docs/biomedical-ml.md) |
| Public package | pandas-eda-check | [Case study](./docs/pandas-eda-check.md) |
| Public app | Lumen TV Launcher | [Project details](#lumen-tv-launcher) |
| Ongoing · Landing page | Pitchfeed | [Project details](#pitchfeed) |
| Professional work | Business Intelligence and Data Analytics | [Case study](./docs/business-intelligence-data-analytics.md) |

## Research System

### Robotics Programming Lab

An NSF-funded research platform combining browser-based robotics programming, automated evaluation, behavioral telemetry, ROS2/Gazebo simulation, and guardrailed LLM tutoring.

- **Built:** unit tests, hidden checks, real-time failure analysis, telemetry, simulation, and tutoring workflows
- **Measures:** pass rates, attempts, time-to-recovery, edit-run cycles, accuracy, robustness, and learner experience
- **Scale:** robotics learning experiences for 100+ students across the broader NSF-funded project
- **Status:** active development and experimental evaluation in progress
- **Tech:** Python, FastAPI, Flutter, PostgreSQL, Docker, ROS 2 Jazzy, Cloudflare Tunnel, Caddy, optional OpenAI tutoring

[Try the student demo](https://rpl.ponkoj.com/app) · [Live source](https://github.com/CS-Ponkoj/Robotics-Programming-Lab-Live) · [Read the case study](./docs/ai-assisted-robotics-platform.md)

## Robotics Simulation and Temporal Vision

### Autonomous Robot Environment

A simulation-first MuJoCo office environment for differential-drive navigation research, with lidar, camera sensing, wheel encoders, dynamic cat obstacles, safety intervention, and a Gymnasium interface.

- Supports manual control and baseline navigation for repeatable experiments
- Public benchmark: 129 logged training and test runs, 13 model families; best hybrid reached 57/60 simulated goals with zero collisions in those tests
- Exposes observations and navigation metrics for controllers and learning agents
- **Status:** local simulator; physical-robot transfer and general autonomy performance remain unvalidated
- **Tech:** Python, MuJoCo, Gymnasium, NumPy, Numba, Pygame, pytest

[![Benchmark comparing 57/60 hybrid goals and 54/60 map-enabled baseline goals; 19/20 held-out hybrid goals, zero observed hybrid collisions](https://raw.githubusercontent.com/CS-Ponkoj/CS-Ponkoj/2a54cff7e6b72f621c685cd209bf9885e7d592d1/docs/images/portfolio/navigation-benchmark.svg)](https://cs-ponkoj.github.io/Autonomous-Robot-Environment/report.html)

[Read the case study](./docs/autonomous-robot-environment.md) · [Full report](https://cs-ponkoj.github.io/Autonomous-Robot-Environment/report.html) · [Repository](https://github.com/CS-Ponkoj/Autonomous-Robot-Environment)

### Gait Phase Classification

A temporal gait research pipeline using CASIA-C thermal silhouettes and four provisional operational states, P0–P3.

- Organizes dataset provenance, annotation QA, subject-independent folds, and held-out safeguards
- Compares EfficientNet-based temporal models, attention, and baselines through reproducible subject-level evaluation, including repeated-frame and shuffled-context controls
- **Status:** deterministic labels remain provisional; model agreement with these targets does not establish anatomical gait-phase accuracy
- **Tech:** Python, PyTorch, temporal modeling, attention, CASIA silhouettes, data QA

[Read the case study](./docs/gait-phase-classification.md) · [Repository](https://github.com/CS-Ponkoj/TGPN-Gait-Phase-Classification)

## Generative AI and Engineering Automation

### AI-Assisted PCB Design

A generative engineering prototype that converts natural-language sensor-board requirements into validated, structured hardware artifacts.

- Produces component selections, BOM, pin map, netlist, power budget, schematic/layout notes, and interactive PCB visualization
- Supports deterministic base parsing, local Ollama models, and Gemini API extraction
- Validates model outputs and rejects unsupported requests rather than fabricating hardware
- Provides source-grounded PCB review and exports to CSV, Markdown, and JSON
- **Tech:** Python, Streamlit, Gemini, Ollama, Graphviz, structured validation, pytest

[Try the live system](https://ai-assisted-pcb-design.streamlit.app/) · [Open the repository](https://github.com/CS-Ponkoj/AI-Assisted-PCB-Design) · [Read the case study](./docs/ai-assisted-pcb-design.md)

## Multimodal AI

### Hate and Threat Detection in Digital Forensics

A case-driven forensic pipeline that analyzes embedded text, associated messages, and image-only evidence and produces auditable fused risk scores.

- Routes image-only, OCR, and associated-text evidence through modality-aware workflows
- Uses OpenCLIP and DeBERTa-based zero-shot classification
- Preserves frozen labels, structured outputs, and reproducible experiment scripts
- Combines modality scores in an explicit fusion stage
- **Tech:** Python, OpenCLIP, Hugging Face Transformers, DeBERTa, OCR, pandas, pytest

[Read the 2026 preprint](https://arxiv.org/abs/2604.08609) · [Open the repository](https://github.com/CS-Ponkoj/Hate-and-Threat-Detection-in-Forensics) · [Read the case study](./docs/multimodal-forensics-ai.md)

## Production ML and Geospatial Intelligence

### Property Valuation and Geospatial Risk

Professional work at Softwrd Ltd combining predictive modeling, computer vision, geospatial analytics, and cloud data processing.

- Developed CatBoost valuation and ResNet152V2 image-classification workflows
- Automated processing for 8M+ images and analysis of 4M+ property records
- Evaluated property locations across 100+ geographical risk zones using PostgreSQL/PostGIS
- Built AWS Lambda, S3, RDS, and ETL workflows
- Contributed to $20K in government funding and valuation results that exceeded Zillow benchmarks

The production source is private; the case study documents architecture, ownership, scale, and results without exposing proprietary code or data.

[Read the case study](./docs/production-ml-real-estate.md)

### Related Production Projects

| Dates | Project | Contribution |
|---|---|---|
| May 2022–Jun 2022 | Norwegian Mapping Authority Property Valuation | Built boosting-based valuation workflows and multimillion-record cloud/document-database processing |
| Jan 2022–Mar 2022 | Automated Valuation Model | Developed CatBoost property-price and rental-value models on approximately 3M records |
| Nov 2021–Dec 2021 | Risk Report of Norway | Intersected property locations with environmental and geographic risk layers using a cloud-hosted spatial database |

## Biomedical AI

### Pump Prediction and Control Optimization

Professional work at Consynsys Technologies using time-series forecasting and optimization to improve biomedical pump control.

- Developed forecasting models for liquid-transfer behavior
- Applied genetic algorithms to pump-control optimization
- Reduced manual calibration effort by approximately 50%
- Added real-time monitoring, predictive-maintenance analytics, and benchmarking
- Designed AWS/GCP data and AI workflows for scalable processing and engineering analysis

[Read the case study](./docs/biomedical-ml.md)

## Application Engineering

### Pitchfeed

A web project at [sm.ponkoj.com](https://sm.ponkoj.com/) whose public landing metadata describes a place for early-stage founders to meet accredited angel investors. The site is linked here as ongoing work; account flows, investment activity, and production readiness were not verified in this profile review.

### Lumen TV Launcher

An ad-free Android/Google TV home screen with a winter scene, animated weather and lighting, favourites, recent apps, app management, and remote-friendly settings.

[![Lumen TV Launcher home screen](https://raw.githubusercontent.com/CS-Ponkoj/lumen-tv-launcher/main/docs/home-day.jpg)](https://github.com/CS-Ponkoj/lumen-tv-launcher)

- Optional weather and local-network background-photo upload
- Home-button integration through an optional accessibility service
- Source build and install instructions, with a documented TCL Google TV test device and Android TV emulator
- **Scope:** device support beyond the documented environments requires separate testing

[Repository](https://github.com/CS-Ponkoj/lumen-tv-launcher) · [Releases](https://github.com/CS-Ponkoj/lumen-tv-launcher/releases)

## Open-Source ML Tooling

### pandas-eda-check

A tested Python package for inspecting a DataFrame and comparing meaningful data-profile changes between reference and current datasets.

- Reports schema, missing-data, duplicate-rate, numerical, datetime, and categorical changes
- Handles empty frames, nullable dtypes, mixed objects, unhashable values, infinities, and all-null columns
- Returns pandas DataFrames for programmatic use
- Includes tests, CI, packaging metadata, and a public PyPI release

```bash
pip install pandas-eda-check
```

[Open PyPI](https://pypi.org/project/pandas-eda-check/) · [Open the repository](https://github.com/CS-Ponkoj/pandas_eda_check) · [Read the case study](./docs/pandas-eda-check.md)

## Business Intelligence and Analytics

Analytics work across healthcare, logistics, and product strategy:

- Healthcare dashboards, SQL datasets, data models, repeatable ETL workflows, and Microsoft Fabric integration; resolved 119,749 of 121,719 originally missing specialty values in a 426,759-referral dataset
- Regression and supply-demand analysis that contributed to a 15% improvement in customer retention
- Tableau and Power BI dashboards for operational planning, campaigns, product decisions, and stakeholder reporting

[Read the BI case study](./docs/business-intelligence-data-analytics.md) · [View professional experience](./experience.md)

---

[↑ Back to profile](./README.md) · [Research & publications](./research.md) · [Professional experience](./experience.md)
