# Paper Draft

## Abstract

## Reference table

| Section | Topic | Notes | Link to paper |
| --- | --- | --- | --- |
| Introduction | Laryngoscopy triage and screening  | dlksdksl | https://dsds |
| Intrdocution | Challenges: Lack of data for training and validation | This paper says blah balh | https:// |
| Introduction | Challenges: Model performance and validation | This paper says no models are being used becuase not validated sufficiently | https:// |

## Introduction

1. Describe the **clinical or healthcare need**: triage and screening to through endoscopy procedures
    1. Topic sentence: [Purpose and benefits of triage and screening in healthcare, *supported with references*]
2. Describe the **challenges to usual practice**: [*Support with references*]
    1. Topic sentence: However, triage and screening processes are often challenged by …
    2. Requires a trained specialist to identify relevant findings
    3. Access to procedure are often in tertiary care settings
    4. While low-cost portable scoping devices are now available, clinical practice are still constrained by the lack of trained specialists in interpreting findings.
    5. Screening yield can be increased through right-siting of these procedures from tertiary to primary care settings.
3. Describe **existing literature that position AI-based clinical decision support tools**. [*Support with references*]
    1. Topic sentence: AI methods have been used to distill specialist knowledge to aid high volume workflows, where such specialists resources may be constrained. 
    2. Give examples of studies that do this (preferrably medical imaging or computer vision related)
4. Challenge/limitation: **Argue the limitation of AI-methods: Highly dependent on training data** (annotated training datasets).
    1. Healthcare data access is constrained by privacy and protection requirements. 
    2. At the same time, rigorous validation is inherently data-intensive.
    3. **Exiting dataset/benchmarks - How does this study compare.**
5. Challenge/limitation: **Argue the limitation of existing computer-aided diagnosis/screening/triage in upper-aerodigestive endoscopy domain.** [*Min and Pin Ting’s inputs will be valuable*]
    1. Limitations of existing literature (methods-wise)
6. **Positioning of the paper: Why is our work relevant?** 
    1. Address how we contribute to #4 challenge/limitation
    2. Address how we contribute to #5 challenge/limitation

## Methods

1. Data sources and cohort description
    1. Describe the open source datasets (BAGLS, GIRAFFE, add more if any)
    2. Describe the proprietary/private datasets (Duke, Bangladesh, SGH ENT)
    3. Summary Table (to compare the different datasets)
        1. Imaging devices used
        2. Color (RGB, or grayscale)
        3. Image sizes (height, width, or ranges) in pixels
        4. Video (count, frame rate, number of frames, length seconds/minutes, file format)
        5. Images per video or per case (aggregate, min, max, file format)
        6. Source country (demographic distribution, male/female, race (if available)).
2. Data preparation and annotation
    1. Raw files
        1. SGH ENT - describe  (.csv for labels, folders per case,  video per case, label format is classification and then timestamp per nasopharynx subsite)
        2. DHS - describe (.csv for labels, raw videos)
        3. Bangladesh - describe
        4. BAGLS - describe
        5. GIRAFFE - describe
    2. Processed files format
    3. Annotation procedure:
        1. Available annotations: (1) frames per subsite, (2) video/case level labels: abnormal/healthy flag, specific findings, (3) other case information (demographic info, age, clinical indication, etc)
        2. Label extraction from file
        3. PDF extraction
        4. (label to file matching, JSON format of case/video/image metadata)
3. ***Min and Pin Ting’s inputs:*** Experiments and evaluation pipeline
    1. Evaluation metrics
    2. Models used (cite MICCAI conference paper once published)
    3. Training set-up

## Results

1. Annotation concordance (report if we manage to get the segmentation by Dr Walter and Colby in time)
2. Modeling results

## Discussion

1. Discuss results
2. Discuss advantages of the Benchmark Dataset
3. Benchmark dataset accessibility statement

## Conculsion

## Acknowledgement

- Author of open-source datasets
- Authors of open-source models used
- CVAT use in annotation
- SAM model used in annotation