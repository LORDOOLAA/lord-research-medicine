# lord-research-medicine

The full research lifecycle plus the clinical-research, imaging and regulatory skills a medical study runs on, written to research boundaries rather than care. 21 field skills sit on the same pipeline, checkers and review panel as every other area.

For a clinician-researcher, a health-data scientist or a medical-imaging group: a cohort study, a prediction model, a trial analysis, a pathology pipeline, a regulatory evidence package.

This repository is self-contained: 21 field skills plus 128 lifecycle skills, all in `skills/`. It carries the shared pipeline at core commit `5d2103f` (5d2103f352596a5cafe91886802c20c6b7b75a2b).

## Start

```bash
git clone https://github.com/LORDOOLAA/lord-research-medicine
cd lord-research-medicine
python3 skills/capability-profile/scripts/profile.py --interview   # the entry interview, eleven questions
python3 skills/capability-profile/scripts/profile.py --check       # blocks on anything unanswered
python3 skills/capability-profile/scripts/profile.py --route       # which journey, and how deep the study can go
```

Then follow the route it prints. If you already have a research question, ideation is skipped and you start at the prior-art check; if you only have an area, ideation runs first. The weeks to your deadline set the depth tier, and the tier caps how many experiments, baselines and ablations the plan may contain.

## What this area covers

- Clinical data and models: `pyhealth`, `clinical-decision-support`, `clinical-reports`, `treatment-plans`.
- Pharmacology: `pkpd-modeling` (NCA, compartmental and population PK, exposure-response, bioequivalence, DDI under ICH M12).
- Imaging and pathology: `pydicom`, `imaging-data-commons`, `pathml`, `histolab`, `cellprofiler`, `deepspot-m` is in the biology repo.
- Cancer and variant evidence: `depmap`, `folklore-variant-evidence`, `database-lookup`.
- Preclinical animal work: `relsa-severity-assessment`.
- Regulatory and standards: `iso-standards-readiness`, `analytical-method-validation` is in the chemistry repo.
- Lab automation and records: `benchling-integration`, `labarchive-integration`, `opentrons-integration`, `pylabrobot`, `protocolsio-integration`, `ginkgo-cloud-lab`.

## Field skills in this repository (21)

| Skill | What it does |
|---|---|
| `clinical-decision-support` | Prepares and validates research-only clinical decision-support evaluation, evidence-profile, cohort, survival, biomarker/model, privacy, and governance artifacts. |
| `clinical-reports` | Creates safety-bounded draft structures and runs local deterministic checks for clinical case, diagnostic, trial, safety, and aggregate research reports. |
| `treatment-plans` | Formats and structurally validates local treatment-plan documentation after clinical decisions have already been supplied and verified by authorized licensed professionals. |
| `pyhealth` | Builds and validates PyHealth clinical machine-learning pipelines for EHR, signals, imaging, and medical codes. |
| `pkpd-modeling` | Pharmacokinetic and pharmacodynamic modelling and simulation - non-compartmental analysis, compartmental and population PK, PK/PD and exposure-response, TMDD, PBPK orientation, bioequivalence,... |
| `imaging-data-commons` | Queries and downloads public cancer imaging data from NCI Imaging Data Commons. |
| `pydicom` | Reads, inspects, writes, transforms, and preflights local DICOM datasets and pixel data. |
| `pathml` | Supports local computational pathology research with PathML: slide loading and tiling, preprocessing and QC, h5path storage, multiplex quantification, spatial graphs, and bounded model inference. |
| `histolab` | Extracts and preprocesses whole-slide histology image tiles with Histolab. |
| `cellprofiler` | Runs reproducible CellProfiler microscopy pipelines for nuclear segmentation, cell counts, and per-object fluorescence measurements. |
| `relsa-severity-assessment` | Supports multivariate severity assessment and exploratory endpoint-time score forecasting for laboratory animal studies using the RELSA (RELative Severity Assessment) score and ARIMA-based foRcast... |
| `iso-standards-readiness` | Prepares and structurally reviews readiness evidence for ISO management-system and laboratory-competence standards - ISO 13485 medical device QMS, ISO 14971 device risk management, ISO/IEC 17025... |
| `folklore-variant-evidence` | Retrieves ClinGen gene-disease validity assertions for a public gene or disease, and reviews source-linked public evidence and literature for one supported GRCh38 germline nuclear SNV or simple... |
| `depmap` | Retrieves and analyzes Cancer Dependency Map (DepMap) release data, including CRISPR Chronos gene effects, cancer model annotations, omics biomarkers, and PRISM drug sensitivity. |
| `database-lookup` | Queries documented public database APIs with explicit endpoints, filters, pagination, and provenance. |
| `opentrons-integration` | Authors, reviews, migrates, simulates, and troubleshoots official Opentrons Python Protocol API v2 protocols for Flex and OT-2 robots. |
| `benchling-integration` | Benchling Python SDK and REST API integration for registry entities, inventory, ELN entries, workflows, Benchling Apps, and Data Warehouse queries. |
| `labarchive-integration` | Integrates with the official LabArchives ELN REST-like API and Inventory API v1. |
| `protocolsio-integration` | Reads, validates, and safely exports protocols.io data with current official REST/MCP contracts, or creates non-executing mutation plans. |
| `pylabrobot` | Develops and reviews PyLabRobot lab-automation resources, liquid-handling plans, offline simulations, and supported-device integrations. |
| `ginkgo-cloud-lab` | Guides protocol selection, input preparation, pricing checks, and browser ordering on Ginkgo Bioworks Cloud Lab (cloud.ginkgo.bio). |

## What this repository does not cover

- Nothing here diagnoses, treats or recommends care. `clinical-decision-support` and `treatment-plans` are research and formatting aids with explicit boundaries, and they need a licensed clinician.
- No clinical trial operations: no EDC, no randomisation service, no regulatory submission gateway.
- No EHR connection or PHI handling beyond what you supply locally. De-identification is your responsibility and your ethics approval's.
- No ISO certification, accreditation or inspection outcome. `iso-standards-readiness` prepares evidence; a qualified RA/QA reviewer and the certification body decide.

It also does not carry the upstream catalogue's cross-field extras: paper-search APIs, poster and slide templates, image generation, market research. The shared pipeline already does those jobs (`literature-research`, `paper-reader`, `latex-posters`, `scientific-slides`, `scientific-visualization`), so they are not duplicated here. The full list of what was left out and why is in `CREDITS.md`.

## Licence

MIT for the pipeline and for everything written for this repository (`LICENSE`, Copyright 2026 Adel Abbas). The vendored skills keep their own licences: MIT for the 21 field skills from `K-Dense-AI/scientific-agent-skills`, and MIT or Apache-2.0 for the lifecycle skills, each recorded in `CREDITS.md` and `upstream.lock`, with `ORIGIN.md` and `LICENSE-UPSTREAM` in every vendored folder. Nothing vendored has been modified.

Changes to this repository are listed in `CHANGELOG.md`.
