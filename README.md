# Computational RNA-seq Analysis of Neural Stem Cell Differentiation

![R](https://img.shields.io/badge/R-4.5+-276DC3?logo=r)
![Bioconductor](https://img.shields.io/badge/Bioconductor-3.22-green)
![RNA--seq](https://img.shields.io/badge/Analysis-Bulk%20RNA--seq-blue)
![Status](https://img.shields.io/badge/Status-Completed-success)

---

# Overview

This repository presents a reproducible bulk RNA-seq analysis workflow for investigating transcriptional changes associated with neural stem cell differentiation in mouse.

The project demonstrates an end-to-end computational transcriptomics pipeline using Bioconductor, beginning with processed gene count data and culminating in biological interpretation through pathway enrichment analysis.

The primary objective was to identify differentially expressed genes and biological processes associated with neural lineage differentiation using established RNA-seq analytical methods.

---

# Biological Background

Neural stem cells (NSCs) are multipotent progenitor cells capable of differentiating into neurons, astrocytes, and oligodendrocytes. Differentiation is accompanied by extensive transcriptional reprogramming involving lineage commitment, cell-cycle regulation, extracellular matrix remodeling, and signaling pathway activation.

Bulk RNA sequencing provides genome-wide measurement of transcript abundance, enabling systematic identification of genes and biological pathways associated with developmental transitions.

This project applies standard computational transcriptomics methodologies widely used in contemporary neuroscience and developmental biology research.

---

# Objectives

The workflow was designed to:

- Perform reproducible differential gene expression analysis
- Identify significantly regulated genes
- Annotate Ensembl gene identifiers
- Visualize transcriptomic changes
- Identify enriched biological pathways
- Interpret functional changes using GO, KEGG, and GSEA
- Generate publication-quality figures
- Produce an automated analysis report

---

# Dataset

**Species**

- Mus musculus

**Data type**

- Bulk RNA sequencing

**Input files**

- Gene count matrix
- Sample metadata

---

# Complete Analysis Workflow

```text
Raw Count Matrix
        │
        ▼
Quality Control
        │
        ▼
Gene Filtering
        │
        ▼
DESeq2 Differential Expression
        │
        ▼
Gene Annotation
        │
        ├────────► Volcano Plot
        │
        ├────────► MA Plot
        │
        ├────────► Heatmap
        │
        ├────────► GO Enrichment
        │
        ├────────► KEGG Enrichment
        │
        ├────────► GSEA
        │
        ▼
Publication Figures
        │
        ▼
HTML Analysis Report
```

---

# Repository Structure

```text
rna_seq_neural_stem_cell/

README.md
LICENSE
CHANGELOG.md
CITATION.cff
requirements.txt
environment.yml
sessionInfo.txt

scripts/

data/
    raw/
    processed/

results/
    DEG_covariate/
    Volcano/
    MA_plot/
    Heatmap/
    GO/
    KEGG/
    GSEA/
    Publication_Figures/

docs/

figures/

rna_seq_neural_stem_cell.Rproj
```

---

# Analysis Pipeline

| Script | Purpose |
|----------|---------|
| 01_download_data.R | Import RNA-seq count matrix |
| 02_quality_control.R | Initial quality assessment |
| 03_deseq2_preprocessing.R | Dataset preparation |
| 04b_covariate_adjusted_DESeq2.R | Differential expression analysis |
| 04c_gene_annotation.R | Gene annotation using org.Mm.eg.db |
| 05_volcano_plots.R | Volcano plot visualization |
| 06_MA_plot.R | MA plot generation |
| 07_heatmap_top50.R | Heatmap of top differentially expressed genes |
| 08_GO_enrichment.R | Gene Ontology enrichment analysis |
| 09_KEGG_enrichment.R | KEGG pathway enrichment |
| 10_GSEA_analysis.R | Gene Set Enrichment Analysis |
| 11_top_DEG_expression.R | Expression visualization |
| 12_publication_figures.R | Publication-quality figure generation |
| 13_final_report.Rmd | Automated HTML report |

---

# Software

Analysis performed using:

- R (4.5.x)
- Bioconductor
- DESeq2
- clusterProfiler
- EnhancedVolcano
- enrichplot
- pheatmap
- ggplot2
- AnnotationDbi
- org.Mm.eg.db

---

# Major Outputs

The workflow generates:

- Differential expression tables
- Annotated gene tables
- Volcano plots
- MA plots
- Heatmaps
- GO Biological Process enrichment
- KEGG pathway enrichment
- Gene Set Enrichment Analysis
- Publication-quality figures
- Reproducible HTML report

---

# Reproducibility

Clone the repository:

```bash
git clone https://github.com/<YOUR_USERNAME>/rna_seq_neural_stem_cell.git
```

Open the project:

```text
rna_seq_neural_stem_cell.Rproj
```

Run the analysis scripts sequentially.

The analysis report can be regenerated using:

```r
rmarkdown::render("13_final_report.Rmd")
```

---

# Skills Demonstrated

This project demonstrates practical experience with:

- Bulk RNA-seq analysis
- Differential gene expression analysis
- Bioconductor workflows
- Statistical hypothesis testing
- Functional enrichment analysis
- Gene annotation
- Scientific visualization
- Reproducible research
- R programming
- Computational biology best practices

---

# Future Extensions

Potential future improvements include:

- Gene co-expression network analysis (WGCNA)
- Protein-protein interaction network analysis
- Single-cell RNA-seq comparison
- Multi-omics integration
- Interactive Shiny dashboard

---

# Author

**Priya Dharshani V**

M.Sc. Biochemistry 

Research interests

- Computational Biology
- Transcriptomics
- Immunology
- Systems Biology
- Bioinformatics
- RNA Sequencing

---

# License

This repository is distributed under the MIT License.