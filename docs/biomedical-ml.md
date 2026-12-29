# Biomedical Pump Prediction and Control Optimization

**[Home](../README.md) · [Projects](../projects.md) · [Research](../research.md) · [Experience](../experience.md)**

[Professional experience](../experience.md#ai-software-engineer-intern)

| At a glance | Details |
| :--- | :--- |
| **Context** | AI software engineering internship, Consynsys Technologies |
| **Role** | AI Software Engineer Intern |
| **Timeline** | Jan 2024–May 2024 |
| **Status** | Professional project; implementation details summarized without proprietary source |

> **Approximately 50% reduction in manual calibration effort.** Engineering project outcome; not a clinical performance claim.

## Problem

Biomedical pump calibration required repeated manual experiments and tuning. The engineering goal was to predict liquid-transfer behavior, optimize control settings, monitor performance, and reduce calibration effort.

## System

```mermaid
flowchart LR
    A["Pump Sensor +<br/>Test Data"] --> B["Time-Series<br/>Feature Pipeline"]
    B --> C["Forecasting<br/>Model"]
    C --> D["Genetic Algorithm<br/>Optimization"]
    D --> E["Control + Calibration<br/>Recommendation"]
    E --> F["Real-Time Monitoring<br/>+ Benchmarking"]
    F --> B
    classDef entry fill:#163a63,stroke:#6ba8f5,color:#ffffff,stroke-width:1px;
    classDef process fill:#24354e,stroke:#8c9db8,color:#ffffff,stroke-width:1px;
    classDef result fill:#14534f,stroke:#5eead4,color:#ffffff,stroke-width:1px;
    class A entry;
    class B,C,D,E process;
    class F result;
```

## What I Built

- Time-series forecasting models for biomedical pump liquid-transfer behavior
- Genetic algorithms and optimization logic for pump-control software
- Real-time monitoring and predictive-maintenance analytics from sensor and test data
- Benchmarking workflows for model and system behavior
- Deployment-readiness improvements for ML workflows
- AWS and GCP pipelines for scalable processing, inference support, experiment tracking, and engineering analysis

## Outcome

The calibration-effort improvement above refers to the engineering calibration process measured during the internship project, not a clinical outcome.

## Verification scope

Forecasting, optimization, monitoring and benchmarking were implemented during the internship. The outcome refers to reduced manual engineering effort, and does not establish clinical effectiveness or patient outcomes.

## Technology

Python, time-series forecasting, genetic algorithms, sensor/test data, real-time monitoring, predictive maintenance, AWS, GCP, benchmarking.

## Evidence and Confidentiality

The project source and data are proprietary. The accomplishment and measurement context are documented in the [professional experience record](../experience.md#ai-software-engineer-intern).

---

[↑ Back to project portfolio](../projects.md) · [Research record](../research.md) · [Experience](../experience.md) · [Profile home](../README.md)
