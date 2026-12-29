# pandas-eda-check

**[Home](../README.md) · [Projects](../projects.md) · [Research](../research.md) · [Experience](../experience.md)**

[PyPI](https://pypi.org/project/pandas-eda-check/) · [Repository](https://github.com/CS-Ponkoj/pandas_eda_check)

| At a glance | Details |
| :--- | :--- |
| **Type** | Public open-source Python package |
| **Distribution** | PyPI |
| **Status** | Tested and installable |

[![PyPI](https://img.shields.io/badge/INSTALL-PyPI-0F766E?style=flat-square&logo=pypi)](https://pypi.org/project/pandas-eda-check/) [![Source](https://img.shields.io/badge/SOURCE-GitHub-2563EB?style=flat-square&logo=github)](https://github.com/CS-Ponkoj/pandas_eda_check)

## Problem

Exploratory analysis repeatedly requires column-quality checks, while production data work also needs a clear view of how schema, completeness, distributions, date ranges, and categories changed between dataset versions.

## Package

`pandas-eda-check` supports both one-DataFrame inspection and reference-versus-current profile comparison.

```bash
pip install pandas-eda-check
```

```python
import pandas as pd
from pandas_eda_check import check, compare

reference_df = pd.DataFrame({"age": [20, 25, 30], "status": ["active", "active", "pending"]})
current_df = pd.DataFrame({"age": [20, None, 40], "status": ["active", "pending", "pending"]})

quality_report = check(current_df, display=False)
change_report = compare(reference_df, current_df, display=False)
print(quality_report)
print(change_report["overview"])
```

## How it works

```mermaid
flowchart LR
    A["Reference / Current<br/>DataFrames"] --> B["Column Profiles<br/>Schema + Data Quality"]
    B --> C["Profile Comparison<br/>Thresholds + Severity"]
    C --> D["DataFrame Reports<br/>Overview + Details"]
    classDef entry fill:#dceaff,stroke:#80a7de,color:#173b66,stroke-width:1px;
    classDef process fill:#f1f6fc,stroke:#9bb0cb,color:#263c59,stroke-width:1px;
    classDef result fill:#def7f3,stroke:#70bdb2,color:#14534f,stroke-width:1px;
    class A entry;
    class B,C process;
    class D result;
```

The comparison is by column profile, not individual row or cell. No join key or equal shape is required. The example above uses synthetic data.

## What I Built

- `check(df)` for one-row-per-column data-quality reporting
- `compare(reference, current)` for meaningful structural, quality, and profile changes
- Schema, missing-data, duplicate-rate, numerical, datetime-range, and categorical comparisons
- Configurable thresholds and status/severity reporting
- Safe handling for empty DataFrames, nullable dtypes, mixed object values, unhashable values, infinities, and all-null columns
- DataFrame-based outputs for programmatic use
- Tests, GitHub Actions workflows, packaging metadata, and an MIT license

## Technology

Python 3.9+, pandas, pytest, PyPI packaging, GitHub Actions.

## Evidence

- [Install from PyPI](https://pypi.org/project/pandas-eda-check/)
- [Review source, tests, and documentation](https://github.com/CS-Ponkoj/pandas_eda_check)

---

[↑ Back to project portfolio](../projects.md) · [Research record](../research.md) · [Experience](../experience.md) · [Profile home](../README.md)
