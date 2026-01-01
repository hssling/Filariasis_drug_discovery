# Filariasis Host-Directed Therapy Pipeline

[![CI](https://github.com/hssling/Filariasis_drug_discovery/workflows/CI/badge.svg)](https://github.com/hssling/Filariasis_drug_discovery/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## Overview

Computational pipeline for identifying host-directed therapy (HDT) targets for **Lymphatic Filariasis** morbidity management, addressing the 40 million people living with lymphedema and hydrocele globally.

## Key Findings

### Priority Targets

| Rank | Target | Pathway | Rationale |
|------|--------|---------|-----------|
| 1 | **TGFB1** | Fibrosis | Master fibrosis driver |
| 2 | **TNF** | Inflammation | Inflammatory damage |
| 3 | **IL6** | Inflammation | Acute episodes |
| 4 | **VEGFC** | Lymphatic | Lymphangiogenesis |
| 5 | **TLR2** | Wolbachia | Endosymbiont sensing |

### Three-Tier Treatment Strategy

| Tier | Population | Treatment |
|------|------------|-----------|
| **Prevention** | Endemic population | MDA (IDA triple drug) |
| **Early** | Early lymphedema | Doxycycline 8wk + MMDP |
| **Established** | Advanced disease | Antifibrotics + Surgery |

## Project Structure

```
Filariasis_HDT_Pipeline/
├── config/filaria_config.yaml
├── data/gene_signature.csv
├── outputs/figures/, tables/
├── manuscripts/
│   ├── Manuscript_Filariasis_HDT.docx
│   └── CoverLetter_Filariasis_PLoS.docx
└── scripts/
```

## Quick Start

```bash
git clone https://github.com/hssling/Filariasis_drug_discovery.git
cd Filariasis_drug_discovery
pip install pandas numpy matplotlib seaborn python-docx
python scripts/run_pipeline.py
```

## India's 2030 Elimination Goal

- 40% of global LF burden in India
- 15 million with lymphedema, 25 million with hydrocele
- MDA for transmission + MMDP for morbidity = dual approach

## Author

**Dr. Siddalingaiah H S**  
SIMS Tumkur, Karnataka, India  
hssling@yahoo.com | ORCID: 0000-0002-4771-8285

## License

MIT License
