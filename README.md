# ENHANCE Benchmark Dataset

This repository is a multi-institutional benchmark dataset and unified metadata schema for AI-powered laryngeal and head-and-neck cancer screening via flexible nasopharyngoscopy. The project targets deployment in low-resource clinical settings where specialist endoscopists are scarce.

This repository contains the per-case metadata schema, the JSON generator script that standardises data from four source institutions, and the standardised metadata for all 1025 cases.

> **Associated paper**: In preparation. This repository will be updated with the DOI upon publication.



## Dataset Overview

The benchmark draws on four source institutions across three countries.

| Institution | Abbreviation | Country | Cases | Modality |
|---|---|---|---|---|
| Duke University Health System | Duke | USA | 132 | Video (MP4) |
| Bangladesh NICRH | BD_NICRH | Bangladesh | 496 | Mainly Images (BMP) |
| Bangladesh Labaid Hospital | BD_Labaid | Bangladesh | 311 | Mainly Images (BMP) |
| Singapore General Hospital ENT | SGH | Singapore | 86 | Video (MP4) + frame annotations |
| **Total** | | | **1025** | |

### Source Characteristics

**Duke** provides 132 paediatric flexible laryngoscopy videos (191,000 frames, H.264 MP4), with 14 named binary clinical attributes and referral grade labels (Grade 1 / 2 / 3). No free-text procedural reports are available; binary flags are transformed to natural language in the schema.

**Bangladesh NICRH** provides 496 adult flexible laryngoscopy cases. Each case includes a narrative PDF procedure report (extraction pipeline included) and associated BMP report images. No binary ground-truth label is available; the indication field reflects referral reason only.

**Bangladesh Labaid** provides 311 adult cases with structured text columns and binary flags per anatomical subsite, plus BMP images and narrative procedure reports.

**SGH ENT** provides 86 adult cases of flexible nasopharyngoscopy with dual-lighting (white light / NBI) video recordings, case-level diagnosis labels (normal / cancer / benign / post-treatment), and frame-level temporal annotations per anatomical subsite. This is the only subset with frame-level ground truth.



## Metadata Schema (v3.1)

Each case is represented by a single JSON file following schema version 3.1. The schema is fully documented in `Unified Per-Case JSON Schema.docx` including design rationale, anatomical subsite reference tables, the Duke binary-to-natural-language mapping, and institution-to-field mapping tables.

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

**Uniform `disorder_status` vocabulary.** `"healthy" | "not_healthy" | null` is used at all levels: within `clinical_evaluation` (case level), at each anatomical region, and at each subsite. The case-level field lives inside `clinical_evaluation`, not at the top level.

**Literature-derived subsites.** Anatomical subsites are defined from clinical anatomy literature, not from what current datasets happen to contain. All five primary regions have a fully specified subsite list drawn from StatPearls, Pathology Outlines, and published imaging reviews; datasets populate the subset relevant to their reporting practice.

**Duke binary-to-natural-language mapping.** Duke's 14 binary clinical attributes (e.g., `laryngomalacia`, `leukoplakia`) carry no laterality or subsite context in the raw data. They are transformed into natural language text in the appropriate anatomical subsite (e.g., `epiglottis.text_description = "Laryngomalacia observed"`). This mapping requires validation with the Duke clinical collaborator before the Duke subset is finalised.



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

Expected output:

```
[Duke] Processed 132 cases.
[BD-NICRH] Processed 496 cases.
[BD-Labaid] Processed 311 cases.
[SGH] Processed 86 cases.

Done. Total JSON files written: 1025
```



**`Introduction References of the Benchmark Dataset Paper.docx`**

> A reference tracking document for the benchmark dataset paper introduction. Each row maps a specific claim in the introduction (e.g., specialist scarcity, AI diagnostic accuracy, data limitations) to the exact paper, URL, and location within that paper where the claim can be verified. Intended as a living document to be updated as the introduction is drafted.

**`Paper_Draft.md`**

> A structured outline for the benchmark dataset paper, covering the intended argument flow of the Introduction, the Methods sections on data sources and annotation procedure, and placeholders for Results, Discussion, and Acknowledgements. Serves as a shared working document for the team to align on paper scope and section responsibilities before full drafting begins.



## Licence

Metadata and scripts in this repository are released under the [MIT Licence](./LICENSE). Raw video and image data remain subject to individual institutional data governance agreements and IRB approvals. Redistribution of raw data is not permitted without express written consent from the respective source institutions.

