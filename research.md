# Research and Publications

**[Home](./README.md) · [Projects](./projects.md) · [Research](./research.md) · [Experience](./experience.md)** · [Website](https://ponkoj.com/) · [Résumé](https://ponkoj.com/resume) · [Google Scholar](https://scholar.google.com/citations?user=Wfm3Z_YAAAAJ&hl=en)

My research develops intelligent systems that support learning, automated assessment, human-centered decision-making, robotics education, multimodal analysis, and optimization.

![Publication record: six peer-reviewed publications, 170+ reported citations as of July 2026, and two selected recent preprints](https://raw.githubusercontent.com/CS-Ponkoj/CS-Ponkoj/051d2fa1bc368cb3887c1894ad15c7020793ba51/docs/images/portfolio/research.svg)

[Publication details and citation record on Google Scholar](https://scholar.google.com/citations?user=Wfm3Z_YAAAAJ&hl=en)

## Research Evidence

| Evidence | Current Record |
|---|---|
| Current program | Ph.D. in Computer Science, University of Nevada, Reno |
| Laboratory | Robotics Research Lab |
| Research support | NSF-funded AI-assisted education research |
| Robotics learning experiences | Supported 100+ students in the broader project |
| Simulation benchmark | 129 training/test runs · 13 model families · [public report](https://cs-ponkoj.github.io/Autonomous-Robot-Environment/report.html) |

## Current Research Direction

### AI-Assisted TDD for Robotics Learning

I develop a browser-based learning environment that combines robotics programming, automated tests, hidden checks, simulation, behavioral telemetry, and guardrailed LLM feedback for self-guided practice.

**Built:** evaluation, telemetry, simulation, and tutoring workflows<br>
**Measures:** accuracy, efficiency, recovery, robustness, and learner experience<br>
**Status:** active development; experimental evaluation in progress

[Read the case study](./docs/ai-assisted-robotics-platform.md) · [Read the IEEE FIE paper](https://doi.org/10.1109/FIE61694.2024.10893417)

### Intelligent Tutoring and Behavioral Telemetry

My work studies how attempts, pass rates, time-to-recovery, edit-run cycles, stuck states, and learning outcomes can support personalized feedback. LLM workflows use prompt engineering and guardrails to explain errors and guide learners without disclosing complete solutions.

### Multimodal AI

I build systems that combine visual evidence, OCR, associated text, and transformer-based reasoning. The current digital-forensics pipeline emphasizes modality-aware routing, frozen labels, structured outputs, reproducible experiments, and auditable score fusion.

[Read the digital-forensics preprint](https://arxiv.org/abs/2604.08609) · [Case study](./docs/multimodal-forensics-ai.md) · [Repository](https://github.com/CS-Ponkoj/Hate-and-Threat-Detection-in-Forensics)

### Simulation-First Autonomy and Temporal Gait Modeling

Recent work includes a MuJoCo/Gymnasium navigation environment with sensing, dynamic obstacles, and safety intervention, plus subject-independent temporal gait classification using CASIA-C thermal silhouettes. Simulator results require separate physical-robot validation. Gait labels are deterministic operational targets; anatomical interpretation requires independent expert annotation.

**Benchmark:** 57/60 simulated goals with the best hybrid controller; 19/20 on the held-out exam and zero collisions observed in these tests. The map-enabled rule-based baseline reached 54/60. [Full report](https://cs-ponkoj.github.io/Autonomous-Robot-Environment/report.html)

[Autonomous robot case study](./docs/autonomous-robot-environment.md) · [Gait case study](./docs/gait-phase-classification.md)

### Physical-Robot Human–Robot Interaction

Related research uses NAO and ROS with speech recognition, NLP, spoken responses, and interaction logging to collect and analyze participant interaction data. Ongoing manuscripts and experiments are separate from the peer-reviewed record below. [Read the HRI preprint](https://arxiv.org/abs/2403.14293).

## Selected Publications

**Peer-reviewed work**

### 2025 · ASEE Annual Conference

**FORE: A Student-Centered Framework for Accessible Robotics Education through Simulation and Interactive Learning**

Co-author · Accessible robotics education · Simulation · Interactive learning

[Paper](https://peer.asee.org/56585)

### 2024 · IEEE Frontiers in Education

**WIP: A Unit Testing Framework for Self-Guided Personalized Online Robotics Learning**

First author · Automated assessment · Robotics education · Test-driven development

[DOI](https://doi.org/10.1109/FIE61694.2024.10893417)

### 2024 · ASEE Annual Conference

**Undergraduate Robotics Education with General Instructors Using a Student-Centered Personalized Learning Framework**

Co-author · Personalization · Engineering education · Robotics learning

[Paper](https://peer.asee.org/47002)

### 2023 · IEEE Frontiers in Education

**WIP: Development of a Student-Centered Personalized Learning Framework to Advance Undergraduate Robotics Education**

First author · Personalized learning · Robotics education

[DOI](https://doi.org/10.1109/FIE58773.2023.10343234)

### 2023 · IFIP Internet of Things

**A Schedule of Duties in the Cloud Space Using a Modified Salp Swarm Algorithm**

Co-author · Optimization · Cloud scheduling · Intelligent infrastructure

[DOI](https://doi.org/10.1007/978-3-031-45878-1_5)

### 2021 · IEEE Big Data

**Multi-modal Hate Speech Detection Using Machine Learning**

Co-author · Multimodal machine learning · NLP · Computer vision

[DOI](https://doi.org/10.1109/BigData52589.2021.9671955)

### Recent preprints (not counted as peer-reviewed publications)

| Manuscript | Research focus | Evidence |
| :--- | :--- | :--- |
| **Detection of Hate and Threat in Digital Forensics: A Case-Driven Multimodal Approach** (2026) | Evidence-aware routing, OCR, contextual text and vision-language models | [arXiv](https://arxiv.org/abs/2604.08609) · [Project case study](./docs/multimodal-forensics-ai.md) |
| **Human-Robot Interaction and Perceived Irrationality: A Study of Trust Dynamics and Error Acknowledgment** (revised 2026) | Physical-robot HRI study, responses to errors and trust dynamics | [arXiv](https://arxiv.org/abs/2403.14293) |

[Complete Scholar record](https://scholar.google.com/citations?user=Wfm3Z_YAAAAJ&hl=en) · [ORCID](https://orcid.org/0009-0005-8963-5882).

## Research-to-System Workflow

```mermaid
flowchart LR
    A["Research Question"] --> B["Hypothesis + Measures"]
    B --> C["System / Intervention"]
    C --> D["Telemetry + Evaluation"]
    D --> E["Statistical Analysis"]
    E --> F["Evidence + Publication"]
    F --> G["System Improvement"]
    G --> C
    classDef entry fill:#dceaff,stroke:#80a7de,color:#173b66,stroke-width:1px;
    classDef process fill:#f1f6fc,stroke:#9bb0cb,color:#263c59,stroke-width:1px;
    classDef result fill:#def7f3,stroke:#70bdb2,color:#14534f,stroke-width:1px;
    class A entry;
    class B,C,D,E,F process;
    class G result;
```

## Research Interests

- Intelligent learning and automated assessment
- LLM tutoring, guardrails, and human-centered feedback
- Robotics education, ROS2, and simulation-supported learning
- Multimodal learning, computer vision, and digital forensics
- Experiment design, behavioral telemetry, and model evaluation
- Optimization and intelligent infrastructure

---

[↑ Profile home](./README.md) · [Project portfolio](./projects.md) · [Professional experience](./experience.md)
