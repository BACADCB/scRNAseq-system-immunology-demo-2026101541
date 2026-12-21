# scRNAseq-system-immunology-demo-2026101541

![R script syntax check](https://github.com/BACADCB/scRNAseq-system-immunology-demo-2026101541/actions/workflows/r-script-check.yml/badge.svg)

## Project overview

This repository contains R scripts for a basic scRNA-seq analysis workflow using Seurat.

The project is designed for medical omics and systems immunology research, especially for immune cell heterogeneity analysis, quality control, clustering and marker gene visualization.

## Research field

Medical omics and systems immunology.

## Analysis workflow

This demo contains two R scripts:

1. `01_create_seurat_object.R`  
   Load 10X Genomics scRNA-seq data and create a Seurat object.

2. `02_qc_cluster_marker.R`  
   Perform quality control, normalization, dimensional reduction, clustering, UMAP visualization, marker gene analysis and immune marker visualization.

## Directory structure

```text
scRNAseq-system-immunology-demo-2026101541/
│
├── README.md
├── .gitignore
├── CHANGELOG.md
│
├── .github/
│   ├── ISSUE_TEMPLATE/
│   ├── pull_request_template.md
│   └── workflows/
│       └── r-script-check.yml
│
├── scripts/
│   ├── 01_create_seurat_object.R
│   └── 02_qc_cluster_marker.R
│
├── data/
│   ├── raw/
│   └── metadata/
│
├── results/
│   ├── objects/
│   └── tables/
│
├── figures/
│   └── figure1/
│
└── docs/
    ├── analysis_notes.md
    └── advanced_usage.md
```

## Input data

The expected input data are 10X Genomics formatted files stored locally in:

```text
data/raw/filtered_feature_bc_matrix/
```

This folder usually contains:

```text
barcodes.tsv.gz
features.tsv.gz
matrix.mtx.gz
```

## Running order

```bash
Rscript scripts/01_create_seurat_object.R
Rscript scripts/02_qc_cluster_marker.R
```

## Output files

Main output files include:

```text
results/objects/01_raw_seurat_object.rds
results/objects/02_processed_seurat_object.rds
results/tables/cluster_markers.csv
figures/figure1/QC_violin_before_filtering.pdf
figures/figure1/UMAP_clusters.pdf
figures/figure1/marker_dotplot.pdf
figures/figure1/featureplot_marker_genes.pdf
```

## GitHub collaboration workflow

This repository follows a simple branching model:

```text
main        Stable, reviewed versions
revision_1  Changes prepared for the next revision / Pull Request
```

Advanced GitHub usage prepared in this project:

- **Issues**: task and bug tracking with templates in `.github/ISSUE_TEMPLATE/`.
- **Projects**: a kanban board used to track issue status.
- **Pull Request**: `revision_1` is ready to be merged into `main` through a PR.
- **GitHub Actions**: `.github/workflows/r-script-check.yml` validates the R scripts on push and PR.
- **Tags / Releases**: `v1.0.0` marks the initial stable version.

See [`docs/advanced_usage.md`](docs/advanced_usage.md) for the step-by-step instructions.

## Version history

| Version | Tag | Description |
|---------|-----|-------------|
| 1.0.0 | `v1.0.0` | Initial stable version of the scRNA-seq analysis workflow |
| 1.1.0 | `v1.1.0` | Tighten mitochondrial QC threshold from 15 to 10 and update revision notes |

## Notes

Large sequencing data and large Seurat objects are not uploaded to GitHub.

This repository is used to store code, documentation and small result files only.
