# ENHANCE Benchmark Dataset

A multi-institutional benchmark dataset and unified metadata schema for AI-powered laryngeal and head-and-neck cancer screening via flexible nasopharyngoscopy. The project targets deployment in low-resource clinical settings where specialist endoscopists are scarce.

This repository contains the per-case metadata schema, the JSON generator script that standardises data from four source institutions, and the standardised metadata for all 1025 cases.

> **Associated paper**: In preparation — targeting *Nature Scientific Data*. This repository will be updated with the DOI upon publication.

---

## Dataset Overview

The benchmark draws on four source institutions across three countries.

| Institution | Abbreviation | Country | Cases | Modality |
|---|---|---|---|---|
| Duke University Health System | Duke | USA | 132 | Video (MP4) |
| Bangladesh NICRH | BD_NICRH | Bangladesh | 496 | Mainly Images (BMP) |
| Bangladesh Labaid Hospital | BD_Labaid | Bangladesh | 311 | Mainly Images (BMP) |
| Singapore General Hospital ENT | SGH | Singapore | 86 | Video (MP4) + frame annotations |
| **Total** | | | **1,025** | |

### Source Characteristics

**Duke** provides 132 paediatric flexible laryngoscopy videos (191,000 frames, H.264 MP4, 480x480 px, 30 fps), with 14 named binary clinical attributes and referral grade labels (Grade 1 / 2 / 3). No free-text procedural reports are available; binary flags are transformed to natural language in the schema. Glottis bounding box annotations are available for all 132 videos and were used to train the YOLOv11 object detection model.

**Bangladesh NICRH** provides 496 adult flexible laryngoscopy cases. Each case includes a narrative PDF procedure report (extraction pipeline included) and associated BMP images. No binary ground-truth label is available; the indication field reflects referral reason only.

**Bangladesh Labaid** provides 311 adult cases with structured text columns and binary flags per anatomical subsite, plus BMP images and narrative procedure reports.

**SGH ENT** provides 86 adult cases of flexible nasopharyngoscopy with dual-lighting (white light / NBI) video recordings, case-level diagnosis labels (normal / cancer / benign / post-treatment), and frame-level temporal annotations per anatomical subsite. This is the only subset with frame-level ground truth.

---

## Benchmark Tasks

ENHANCE is structured to support four computer vision task groups within a single evaluation framework. No existing laryngoscopy dataset supports all four tasks.

| Task | Description | Supported by |
|---|---|---|
| **Classification** | Video-level referral grade (Grade 1/2/3) and binary normal/refer; multi-label attribute classification (14 binary findings) | Duke |
| **Object Detection** | Glottis bounding box localisation within frames | Duke + BAGLS (YOLOv11 baseline trained) |
| **Segmentation** | Pixel-level glottal gap delineation | BAGLS component (pixel-level masks); Duke and SGH segmentation planned |
| **Visual Question Answering (VQA)** | Natural language questions answered from laryngoscopy images | Bangladesh (free-text report-image pairs); Duke QA pairs in development |

> Segmentation coverage across Duke and SGH datasets and full VQA ground truth are planned annotation steps. See the paper draft for full task definitions and evaluation protocols.

---

## Novelty

ENHANCE makes four contributions not present in any existing laryngoscopy dataset.

**1. First multi-institutional laryngoscopy benchmark.** The only two existing public laryngoscopy datasets — BAGLS (Gomez et al., 2020, *Scientific Data*) and GIRAFE (Andrade-Miranda et al., 2025, *Data in Brief*) — are each limited to a single imaging task (glottis segmentation) and do not cross continents or income levels. ENHANCE spans three countries and two income levels (USA/Singapore as high-income; Bangladesh as LMIC).

**2. First laryngoscopy benchmark with LMIC data.** Bangladesh has the world's highest age-standardised incidence rate for head and neck cancer (ASR 23.7 per 100,000; Huang et al., 2025, *MedComm*, using GLOBOCAN 2022 data), yet no publicly available laryngoscopy dataset exists from South Asia. ENHANCE is the first to include this population.

**3. First multi-task laryngoscopy benchmark.** BAGLS and GIRAFE each support classification, segmentation, and object detection (via mask-to-bounding-box conversion). ENHANCE adds VQA and paired free-text procedure reports, and is the only laryngoscopy dataset structured for benchmarking across all four task types simultaneously.

**4. First laryngoscopy dataset with paired free-text procedure reports.** The Bangladesh data pairs narrative clinical procedure reports to laryngoscopy images, enabling NLP-based label extraction, report generation research, and report-image alignment tasks. Unlike MIMIC-CXR (Johnson et al., 2019, *Scientific Data*) -- where one static image corresponds to one report -- ENHANCE pairs a full video (hundreds to thousands of frames) with a single narrative report, introducing a temporal and spatial alignment challenge unique to procedural video datasets.

---

## Metadata Schema (v3.1)

Each case is represented by a single JSON file following schema version 3.1. The schema is fully documented in `Unified Per-Case JSON Schema.docx`, including design rationale, anatomical subsite reference tables, the Duke binary-to-natural-language mapping, and institution-to-field mapping tables.

### Top-Level Structure

```json
{
  "schema_version": "3.1",
  "case_id": "SGH_AI002",
  "source_institution": "Duke | BD_NICRH | BD_Labaid | SGH",
  "source_cohort": "pediatric | adult | null",
  "data_split": "train | test | null",

  "demographics": { "age": "<integer | null>", "gender": "Male | Female | null" },

  "clinical_evaluation": {
    "indication": "<string | null>",
    "findings": "<string | null>",
    "disorder_status": "healthy | not_healthy | null",
    "referral_grade": "<string | null>",
    "medication": "<string | null>",
    "advice": "<string | null>"
  },

  "anatomical_regions": {
    "nasal_cavity":  { "text_description": null, "disorder_status": null, "subsites": { "..." } },
    "nasopharynx":   { "text_description": null, "disorder_status": null, "subsites": { "..." } },
    "oropharynx":    { "text_description": null, "disorder_status": null, "subsites": { "..." } },
    "hypopharynx":   { "text_description": null, "disorder_status": null, "subsites": { "..." } },
    "larynx":        { "text_description": null, "disorder_status": null, "subsites": { "..." } }
  },

  "file_paths": {
    "images_path": "<string | null>",
    "video_path": "<string | null>",
    "annotation_paths": {
      "classification": "<path/to/per-frame-labels.csv | null>",
      "segmentation": "<path/to/directory | null>",
      "object_detection": "<path/to/directory | null>"
    }
  },

  "other_information": {
    "visit_date": "<string | null>",
    "device": "<string | null>",
    "procedure": "<string | null>",
    "resolution": "<string | null>",
    "image_size": "<string | null>",
    "light_source": "WLE | NBI | null",
    "image_file_format": "<string | null>",
    "video_file_format": "<string | null>"
  }
}
```

### Key Design Principles

**No cascading, no inference.** Data is recorded exactly as reported in each source document. If a doctor describes the larynx at the regional level, individual subsites are left `null`; if a subsite is described, the region level is left `null`. The schema preserves each institution's native reporting granularity — downstream users aggregate as needed.

**Null over not-available.** `null` is used uniformly for all absent values. There is no `"not_available"` sentinel.

**Uniform `disorder_status` vocabulary.** `"healthy" | "not_healthy" | null` is used at all levels: within `clinical_evaluation` (case level), at each anatomical region, and at each subsite.

**Literature-derived subsites.** Anatomical subsites are defined from clinical anatomy literature, not from what current datasets happen to contain. All five primary regions have a fully specified subsite list drawn from StatPearls, Pathology Outlines, and published imaging reviews.

**Duke binary-to-natural-language mapping.** Duke's 14 binary clinical attributes (e.g., `laryngomalacia`, `leukoplakia`) are transformed into natural language text in the appropriate anatomical subsite (e.g., `epiglottis.text_description = "Laryngomalacia observed"`). This mapping requires validation with the Duke clinical collaborator before the Duke subset is finalised.

---

## Generating the JSON Files

### Requirements

```bash
pip install pandas openpyxl PyMuPDF python-docx
```

### Configuration

Open `benchmark dataset.ipynb` and update the `PATH_CONFIG` dictionary at the top to point to your local copies of the source data files:

```python
PATH_CONFIG = {
    "nicrh_csv":   "path/to/bangladesh_combined_description.csv",
    "nicrh_json":  "path/to/all_bangladesh_reports_combined.json",
    "labaid_csv":  "path/to/labaid_data_description.csv",
    "labaid_json": "path/to/all_labaid_reports.json",
    "duke_csv":    "path/to/duke_labels_full.csv",
    "sgh_labels":  "path/to/labelled_from_fnames.csv",
    "sgh_video":   "path/to/Video_Annotation_complete.xlsx",
}

OUTPUT_DIR = "metadata"
```

### Running

```bash
jupyter nbconvert --to notebook --execute "benchmark dataset.ipynb"
```

Expected output:

```
[Duke] Processed 132 cases.
[BD-NICRH] Processed 496 cases.
[BD-Labaid] Processed 311 cases.
[SGH] Processed 86 cases.

Done. Total JSON files written: 1025
```

---

## Repository Contents

| File / Folder | Description |
|---|---|
| `benchmark dataset.ipynb` | JSON generator script — reads source CSVs and PDFs, writes one JSON per case |
| `metadata/` | Output folder containing 1,025 per-case JSON files organised by institution |
| `Unified Per-Case JSON Schema.docx` | Full schema documentation including design rationale, subsite tables, and institution mapping |
| `Introduction References of the Benchmark Dataset Paper.docx` | Reference tracking document mapping each introduction claim to its exact paper, URL, and page/section location |
| `Paper_Draft.md` | Structured paper outline covering the Introduction argument flow, Methods sections, and section placeholders |
| `LICENSE` | MIT Licence (applies to metadata and scripts only; see Licence section) |

---

## Paper Status

The benchmark dataset paper is currently in active preparation, targeting *Nature Scientific Data*. The sprint-based writing workflow is tracked in the team Obsidian vault (Dropbox-synced).

| Section | Status |
|---|---|
| Introduction | Draft complete (Week 1) |
| Comparative benchmark table | Complete — 10 datasets including ENHANCE |
| Methods — Data sources | In progress (Week 2) |
| Methods — Annotation procedure | In progress (Week 2) |
| Methods — Modelling tasks and baselines | Pending — awaiting team alignment on task scope |
| Results | Pending |
| Discussion | Pending |

---

## Licence

Metadata and scripts in this repository are released under the [MIT Licence](./LICENSE). Raw video and image data remain subject to individual institutional data governance agreements and IRB approvals. Redistribution of raw data is not permitted without express written consent from the respective source institutions.
