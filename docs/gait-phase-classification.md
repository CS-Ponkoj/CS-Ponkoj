# Gait Phase Classification

**[Home](../README.md) · [Projects](../projects.md) · [Research](../research.md) · [Experience](../experience.md)**

A reproducible temporal modeling pipeline for four operational states, P0–P3, using CASIA-C thermal silhouettes.

[![Source](https://img.shields.io/badge/SOURCE-GitHub-2563EB?style=flat-square&logo=github)](https://github.com/CS-Ponkoj/TGPN-Gait-Phase-Classification) ![Research](https://img.shields.io/badge/STATUS-Research%20in%20progress-7C3AED?style=flat-square)

| At a glance | Details |
| :--- | :--- |
| **Model** | Thermal GaitPhaseNet (TGPN) |
| **Input** | 27-frame thermal silhouette clips |
| **Outputs** | Four operational states and per-frame boundary predictions |
| **Evaluation** | Subject-independent development folds, held-out safeguards and temporal ablations |
| **Status** | Implemented research pipeline; anatomical ground truth still requires independent validation |

## Model overview

```mermaid
flowchart LR
    A["27-Frame Thermal<br/>Silhouette Clip"] --> B["EfficientNet-B0<br/>Spatial Features"]
    A --> C["Adjacent-Frame<br/>Differences"]
    B --> D["Residual Temporal<br/>Convolutions"]
    C --> D
    D --> E["Self-Attention"]
    E --> F["Four-State Predictions<br/>+ Boundary Predictions"]
    classDef entry fill:#163a63,stroke:#6ba8f5,color:#ffffff,stroke-width:1px;
    classDef process fill:#24354e,stroke:#8c9db8,color:#ffffff,stroke-width:1px;
    classDef result fill:#14534f,stroke:#5eead4,color:#ffffff,stroke-width:1px;
    class A entry;
    class B,C,D,E process;
    class F result;
```

The architecture uses global and lower-half pooling, temporal convolutions with dilations 1, 2, 4 and 8, and self-attention. It combines past and future frames within a clip; no causal or real-time performance claim is made.

## What I Built

- Data inventory, provenance checks, and annotation QA
- Subject-independent folds and held-out evaluation safeguards
- Temporal models, attention, baselines, and reproducible experiment workflows
- Subject-level reporting and manuscript assets

## Evaluation design

| Comparison | Purpose |
| :--- | :--- |
| Majority, HOG-style SVM and single-frame CNN | Baseline comparisons |
| Ordered TCN vs repeated-frame or shuffled-context controls | Test whether neighboring frames and temporal order matter |
| Subject-level classification and boundary timing | Evaluate model behavior on unseen subjects |
| Privileged cycle-position diagnostic | Separate diagnostic using target-generation information, not visual input alone |

Development launchers do not open the held-out test partition. Final neural evaluation requires explicit test acknowledgement and uses fixed training duration chosen from development results.

## Status and Evaluation

Current deterministic labels are provisional. Agreement with the labeling rule does not independently validate anatomical gait phases or same-foot continuity. Publication claims require expert annotation and adjudication, leakage-controlled evaluation, and completed experiments. Dataset preparation is required separately from cloning the source.

## Technology

Python, PyTorch, temporal modeling, attention, CASIA silhouettes, data QA.

## Evidence

- [Source repository and reproduction guide](https://github.com/CS-Ponkoj/TGPN-Gait-Phase-Classification)
- [Model architecture guide](https://github.com/CS-Ponkoj/TGPN-Gait-Phase-Classification/blob/main/docs/THERMAL_GAITPHASENET.md)
- [Portfolio case study](https://ponkoj.com/case-studies/gait-phase-classification)

---

[↑ Back to project portfolio](../projects.md) · [Research record](../research.md) · [Experience](../experience.md) · [Profile home](../README.md)
