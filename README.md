# Transcriptomic Analysis of Hippocampal Neuroinflammation Induced by $PM_{2.5}$ Exposure

[![R Version](https://img.shields.io/badge/R-4.5%2B-blue.svg)](https://www.r-project.org/)
[![Bioconductor](https://img.shields.io/badge/Bioconductor-3.20%2B-success.svg)](https://bioconductor.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 📖 Overview
This repository contains the complete, 100% reproducible bioinformatics pipeline used to investigate the transcriptomic impacts of fine particulate matter ($PM_{2.5}$) exposure on the hippocampal transcriptome (based on dataset **GSE147842**). 

The study evaluates whether environmental air pollution triggers coordinated neuroinflammatory pathways, integrating systems biology, differential gene expression, and functional enrichment analyses (Gene Ontology and KEGG) within a **Planetary Brain Health** framework.

---

## 🗂️ Repository Structure
```text
├── Springer_Nature_Final_Figures/   # High-resolution TIFF/PDF figures (PCA, Volcano, GSEA, KEGG)
├── Tabelas_Resultados/              # Processed annotation and enrichment result tables (.csv)
├── run_analysis.R                   # Master R script containing the full reproducible pipeline
└── README.md                        # Project documentation
