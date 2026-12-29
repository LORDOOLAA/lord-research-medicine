# lord-research-medicine

Twenty-one agent skills for a medical study, on top of the 128-skill research pipeline: clinical data and prediction models, pharmacology, medical imaging and pathology, cancer variant evidence, and regulatory readiness.

It is for a clinician-researcher, a health-data scientist or a medical-imaging group: a cohort study, a prediction model, a trial analysis, a pathology pipeline, a regulatory evidence package. Everything here is written to research boundaries rather than to care: the skills produce research artefacts and drafts for a qualified professional to check, not clinical advice, and several of them say so in their own text.

The twenty-one field skills are vendored from public repositories, unchanged, with their upstream commits in `CREDITS.md`. The 128 lifecycle skills are the shared pipeline at core commit `5d2103f` (5d2103f352596a5cafe91886802c20c6b7b75a2b).

## Start

```bash
git clone https://github.com/LORDOOLAA/lord-research-medicine
cd lord-research-medicine
python3 skills/capability-profile/scripts/profile.py --init        # writes capabilities.yaml
python3 skills/capability-profile/scripts/profile.py --interview   # the entry interview, eleven questions
python3 skills/capability-profile/scripts/profile.py --check       # blocks on anything unanswered
python3 skills/capability-profile/scripts/profile.py --route       # which journey, and how deep the study can go
```

Then follow the route it prints. If you already have a research question, ideation is skipped and you start at the prior-art check; if you only have an area, ideation runs first. The weeks to your deadline set the depth tier, and the tier caps how many experiments, baselines and ablations the plan may contain.

## What this area covers

- Clinical data and models: `pyhealth`, `clinical-decision-support`, `clinical-reports`, `treatment-plans`.
- Pharmacology: `pkpd-modeling` for non-compartmental, compartmental and population PK, exposure-response, bioequivalence and DDI work under ICH M12.
- Imaging and pathology: `pydicom`, `imaging-data-commons`, `pathml`, `histolab`, `cellprofiler`. The spot-detection skill `deepspot-m` is in the bio repository.
- Cancer and variant evidence: `depmap`, `folklore-variant-evidence`, `database-lookup`.
- Preclinical animal work: `relsa-severity-assessment`.
- Regulatory readiness: `iso-standards-readiness`. Analytical method validation under ICH Q2(R2)/Q14 is in the chemistry repository.
- Lab automation and records: `benchling-integration`, `labarchive-integration`, `opentrons-integration`, `pylabrobot`, `protocolsio-integration`, `ginkgo-cloud-lab`.

## Field skills in this repository (21)

| Skill | What it does |
|---|---|
| `benchling-integration` | Benchling Python SDK and REST API integration for registry entities, inventory, ELN entries, workflows, Benchling Apps, and Data Warehouse queries. |
| `cellprofiler` | Runs reproducible CellProfiler microscopy pipelines for nuclear segmentation, cell counts, and per-object fluorescence measurements. |
| `clinical-decision-support` | Prepares and validates research-only clinical decision-support evaluation, evidence-profile, cohort, survival, biomarker/model, privacy, and governance artifacts. |
| `clinical-reports` | Creates safety-bounded draft structures and runs local deterministic checks for clinical case, diagnostic, trial, safety, and aggregate research reports. |
| `database-lookup` | Queries documented public database APIs with explicit endpoints, filters, pagination, and provenance. |
| `depmap` | Retrieves and analyzes Cancer Dependency Map (DepMap) release data, including CRISPR Chronos gene effects, cancer model annotations, omics biomarkers, and PRISM drug sensitivity. |
| `folklore-variant-evidence` | Retrieves ClinGen gene-disease validity assertions and the source-linked evidence for one germline variant. |
| `ginkgo-cloud-lab` | Guides protocol selection, input preparation, pricing checks, and browser ordering on Ginkgo Bioworks Cloud Lab (cloud.ginkgo.bio). |
| `histolab` | Extracts and preprocesses whole-slide histology image tiles with Histolab. |
| `imaging-data-commons` | Queries and downloads public cancer imaging data from NCI Imaging Data Commons. |
| `iso-standards-readiness` | Prepares and reviews the evidence an ISO management-system or laboratory-competence audit asks for, including ISO 13485, 14971, 17025 and 15189. |
| `labarchive-integration` | Integrates with the official LabArchives ELN REST-like API and Inventory API v1. |
| `opentrons-integration` | Authors, reviews, migrates, simulates, and troubleshoots official Opentrons Python Protocol API v2 protocols for Flex and OT-2 robots. |
| `pathml` | Supports local computational pathology research with PathML: slide loading and tiling, preprocessing and QC, h5path storage, multiplex quantification, spatial graphs, and bounded model inference. |
| `pkpd-modeling` | Fits and reports pharmacokinetic and pharmacodynamic models, from non-compartmental analysis through population PK and exposure-response to bioequivalence and first-in-human dose. |
| `protocolsio-integration` | Reads, validates, and safely exports protocols.io data with current official REST/MCP contracts, or creates non-executing mutation plans. |
| `pydicom` | Reads, inspects, writes, transforms, and preflights local DICOM datasets and pixel data. |
| `pyhealth` | Builds and validates PyHealth clinical machine-learning pipelines for EHR, signals, imaging, and medical codes. |
| `pylabrobot` | Develops and reviews PyLabRobot lab-automation resources, liquid-handling plans, offline simulations, and supported-device integrations. |
| `relsa-severity-assessment` | Supports multivariate severity assessment and exploratory endpoint-time score forecasting for laboratory animal studies using the RELSA (RELative Severity Assessment) score and ARIMA-based foRcast forecasting. |
| `treatment-plans` | Formats and structurally validates local treatment-plan documentation after clinical decisions have already been supplied and verified by authorized licensed professionals. |

## What this repository does not cover

- No clinical decision-making, diagnosis or prescribing: the skills stop at research artefacts and drafts for a licensed professional.
- No trial protocol authoring, no statistical analysis plan template, no regulatory submission assembly beyond the ISO readiness check.
- No genetics or wet-lab benchwork beyond the records and automation integrations; variant interpretation for germline work sits in the bio repository.
- No health-economics or budget-impact modelling.

## How this pipeline changes for this field

Medicine changes the pipeline at every gate, because the failure modes are different. The design stage has to fix the estimand, the cohort definition and the reporting standard (STROBE, TRIPOD, CONSORT) before any model is fit, and `clinical-decision-support` is where that gets written down. Leakage is the main statistical threat, so the core's `data-leakage-audit` and `experiment-audit` matter more than any modelling skill. Privacy and governance constraints arrive earlier than in other fields, which is why several skills here are explicit about what they will not produce.

The field layer is broad but uneven: twenty-one skills, strong on imaging, pathology and pharmacology, thinner on trial operations and health economics.

## Licence and credits

MIT for the 21 skills written for the pipeline and for everything written for this repository (`LICENSE`, Copyright 2026 Adel Abbas). The vendored skills keep their own licences: MIT for all twenty-one field skills here, and MIT or Apache-2.0 across the lifecycle layer. Each is recorded with its upstream commit in `CREDITS.md` and `upstream.lock`, and every vendored folder carries `ORIGIN.md` and `LICENSE-UPSTREAM`. Nothing vendored has been modified.

Changes to this repository are listed in `CHANGELOG.md`.
