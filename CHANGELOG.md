# Changelog

All notable changes to this project are documented in this file.

## [1.1.0] - 2026-12-21

### Changed

- Tighten the mitochondrial QC threshold from 15 to 10 in `scripts/02_qc_cluster_marker.R` for revision 1
- Update QC parameters and revision notes in `docs/analysis_notes.md`

## [1.0.0] - 2026-12-21

### Added

- Initial Seurat workflow scripts: `scripts/01_create_seurat_object.R` and `scripts/02_qc_cluster_marker.R`
- Project documentation: `README.md`, `docs/analysis_notes.md`, `docs/advanced_usage.md`
- `.gitignore` rules to keep large sequencing data and Seurat objects out of Git
- GitHub issue templates and Pull Request template
- GitHub Actions workflow `r-script-check.yml` for R script syntax checking
- Version tag `v1.0.0`
