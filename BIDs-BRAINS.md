barebones outline of the BIDs structure
```text
bids_outline/
├── CHANGES
├── README
├── code
│   ├── baw.sh
│   └── deface.py
├── datset_description.json
├── derivatives
│   ├── README
│   ├── freesurfer
│   │   ├── README
│   │   └── sub-##
│   │       └── ses-##
│   │           └── data-type
│   │               ├── sub-##_ses-##_space-LPS_ATRR-VAL_tag.json
│   │               ├── sub-##_ses-##_space-LPS_ATRR-VAL_tag.nii.gz
│   │               └── sub-##_ses-##_space-LPS_ATRR-VAL_tag.tsv
│   └── surfaces
│       ├── README
│       └── sub-##
│           └── ses-##
│               └── data-type
│                   ├── sub-##_ses-##_space-LPS_ATRR-VAL_tag.json
│                   ├── sub-##_ses-##_space-LPS_ATRR-VAL_tag.nii.gz
│                   └── sub-##_ses-##_space-LPS_ATRR-VAL_tag.tsv
├── participants.tsv
└── sub-##
    └── ses-##
        └── data-type
            ├── sub-##_ses-##_space-LPS_ATRR-VAL_tag.json
            ├── sub-##_ses-##_space-LPS_ATRR-VAL_tag.nii.gz
            └── sub-##_ses-##_space-LPS_ATRR-VAL_tag.tsv
```