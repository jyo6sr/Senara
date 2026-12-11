# SENARA

SENARA is a research prototype for detection-grounded mammography report generation. It evaluates whether a vision-language model bases its findings on supplied lesion evidence and how it responds when detector evidence is missing, shifted, incorrect, or otherwise corrupted.

## Current repository contents

The repository currently contains the CBIS-DDSM dataset audit and patient-level split preparation:

```text
Senara/
├── dataset_audit/
│   └── phase0/
│       ├── audit_summary.json
│       ├── exclusions.csv
│       ├── manifest.csv
│       ├── splits.csv
│       ├── splits.sha256
│       └── overlays/
├── notebooks/
│   └── SENARA_Dataset_Audit.ipynb
├── reports/
│   └── audit_report.md
├── .gitignore
└── README.md
```

## Dataset audit result

The audit was run on the Kaggle mirror of CBIS-DDSM. It resolved mammograms, ROI masks, lesion boxes, lesion descriptors, and patient-level splits.

Key results:

- Input annotation rows: 3,568
- Resolved manifest rows: 3,567
- Excluded rows: 1
- Final split rows: 3,484
- Train rows: 2,380
- Validation rows: 400
- Test rows: 704
- No patient overlap between splits
- 40 visual overlays generated for manual review

The 83-row difference between the resolved manifest and final split is due to removing training rows belonging to patients also present in the official test set. This prevents patient leakage.

The single excluded row is recorded in `dataset_audit/phase0/exclusions.csv`.

## Split fingerprint

The current deterministic split fingerprint is:

```text
7160dd62c1fd34a0686e8315ee76390f79165c7b1caf3ce820514dfa92ac924c
```

Do not change `splits.csv` after the audit is frozen. Any changed split must receive a new fingerprint and be documented as a new split version.

## Manual review requirement

Before treating the audit as formally frozen:

1. Review all 40 overlays.
2. Check both mass and calcification cases.
3. Check CC and MLO views.
4. Check left- and right-breast cases.
5. Review unusual or ambiguous cases.
6. Obtain second-team-member sign-off.

## Data policy

The CBIS-DDSM images and masks are not included in this repository. Download the dataset separately from its approved source and configure the notebook to use the local dataset path.

Generated normalized masks are also excluded because they can be recreated from the source data. The audit metadata, split files, report, hash, notebook, and review overlays are retained for reproducibility.

## Reproducibility files

- `manifest.csv`: resolved lesion-level records and bounding boxes
- `splits.csv`: patient-level train/validation/test assignments and folds
- `exclusions.csv`: annotation rows that could not be processed
- `audit_summary.json`: machine-readable audit summary
- `audit_report.md`: human-readable audit report
- `splits.sha256`: deterministic split fingerprint
- `overlays/`: visual quality-control samples
- `notebooks/SENARA_Dataset_Audit.ipynb`: Kaggle audit notebook
