# Hate and Threat Detection in Digital Forensics

**[Home](../README.md) · [Projects](../projects.md) · [Research](../research.md) · [Experience](../experience.md)**

[Repository](https://github.com/CS-Ponkoj/Hate-and-Threat-Detection-in-Forensics)

| At a glance | Details |
| :--- | :--- |
| **Type** | Public multimodal-AI project |
| **Role** | Designer and developer |
| **Timeline** | Nov 2025–Dec 2025 |
| **Status** | Reproducible public research pipeline; 2026 arXiv preprint |
| **Evaluation** | Evidence-source routing, explicit score fusion, frozen labels |

[![Preprint](https://img.shields.io/badge/PREPRINT-arXiv-7C3AED?style=flat-square)](https://arxiv.org/abs/2604.08609) [![Source](https://img.shields.io/badge/SOURCE-GitHub-2563EB?style=flat-square&logo=github)](https://github.com/CS-Ponkoj/Hate-and-Threat-Detection-in-Forensics)

## Problem

Digital-forensic evidence can include screenshots, embedded text, nearby messages, or image-only content. A single text or vision model can miss important signals when evidence is noisy, incomplete, or distributed across modalities.

## System

```mermaid
flowchart LR
    A["Input Evidence"] --> B["Case Routing"]
    B --> C["OCR Text"]
    B --> D["Associated Text"]
    B --> E["Image Evidence"]
    C --> F["DeBERTa<br/>Zero-Shot Scoring"]
    D --> F
    E --> G["OpenCLIP<br/>Visual Scoring"]
    F --> H["Auditable<br/>Score Fusion"]
    G --> H
    H --> I["Structured Output"]
    classDef entry fill:#163a63,stroke:#6ba8f5,color:#ffffff,stroke-width:1px;
    classDef process fill:#24354e,stroke:#8c9db8,color:#ffffff,stroke-width:1px;
    classDef result fill:#14534f,stroke:#5eead4,color:#ffffff,stroke-width:1px;
    class A entry;
    class B,C,D,E,F,G,H process;
    class I result;
```

## What I Built

- Case-driven routing for OCR, associated-text, and image-only evidence
- OpenCLIP visual scoring and transformer-based zero-shot text classification
- Frozen labels and explicit prompt/model configuration
- Structured intermediate CSV outputs and official fusion output
- Score-level fusion across available modalities
- Repeatable command-line entry points, regression tests, and experiment scripts

## Reproducibility

The repository separates configuration, raw inputs, generated outputs, active pipeline modules, experiments, legacy scripts, and tests. The README documents the exact run order from evidence routing through final fusion.

## Evaluation interpretation

The research evaluates image-only, embedded-text and associated-text evidence using source-aware routing. Intermediate CSV outputs record modality scores and final fused decisions for inspection. Changes in a fused decision alone do not establish that it is more accurate; evaluation is against the manually labeled evidence. This is a research pipeline, not a validated operational forensic decision system.

## Technology

Python, OpenCLIP, Hugging Face Transformers, DeBERTa, Tesseract OCR, pandas, pytest.

## Evidence

- [2026 arXiv preprint](https://arxiv.org/abs/2604.08609)
- [Public repository](https://github.com/CS-Ponkoj/Hate-and-Threat-Detection-in-Forensics)
- [Related IEEE Big Data publication](https://doi.org/10.1109/BigData52589.2021.9671955)

---

[↑ Back to project portfolio](../projects.md) · [Research record](../research.md) · [Experience](../experience.md) · [Profile home](../README.md)
