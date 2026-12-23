# Neonatal_IPL_Parcellation

Custom scripts and brain atlas for the neonatal IPL parcellation paper.

This project provides an analysis pipeline for multi-modal brain imaging (structural T2w / functional fMRI) in neonates (dHCP dataset) and adults (HCP dataset). It covers surface preprocessing, multi-modal parcellation fusion, independent component analysis (ICA), functional/structural fingerprint extraction, lateralization analysis, and MSM-based cross-age surface registration.

## Repository Structure

```text
Atlas/                                Brain atlas files (32k surface, GIFTI)
├── 11_Functional_Networks/           WTA 11-network maps
├── FC_Parcellations/                 Functional connectivity based IPL parcellation (k = 2–8)
├── SC_Parcellations/                 Structural connectivity based IPL parcellation (k = 2–8)
├── Multimodal_Parcellations/         Multimodal fused IPL parcellation (k = 2–8)
├── neonatal.IPL.{L,R}.32k.func.gii
└── Neonatal_IPL_Consensus_Parcellation_{L,R}.32k.func.gii

Scripts/
├── 1_Parcellation/                   Functional / structural parcellation and multimodal fusion
├── 2_ICA_Network/                    Group ICA, 11-network definition and fingerprint extraction
├── 3_Fingerprint_Lateralization/     Lateralization statistics and visualization
└── 4_Adult_Comparison/               MSM registration from neonate to adult (HCP) space
```

## Atlas Data

All atlas files are GIFTI `.func.gii` files on the 32k surface (neonate: dhcpSym 32k; adult: fs_LR 32k). `L` / `R` denote the left / right hemisphere.

| Path | Contents | Description |
| --- | --- | --- |
| `Atlas/neonatal.IPL.L.32k.func.gii`<br>`Atlas/neonatal.IPL.R.32k.func.gii` | 2 files | Neonatal IPL region-of-interest boundary maps |
| `Atlas/Neonatal_IPL_Consensus_Parcellation_L.32k.func.gii`<br>`Atlas/Neonatal_IPL_Consensus_Parcellation_R.32k.func.gii` | 2 files | Final neonatal IPL consensus parcellation |
| `Atlas/11_Functional_Networks/` | 24 files | `Combined_Parcellation_11Net_{L,R}_masked.func.gii` (combined 11-network labels) and `WTA_component_{01,06,07,08,09,11,12,14,15,16,19}_{L,R}_masked.func.gii` (binary masks of the 11 resting-state networks) |
| `Atlas/FC_Parcellations/` | 14 files | `fc_IPL.{L,R}.{k}.32k.func.gii`, `k = 2–8`: functional connectivity based parcellations |
| `Atlas/SC_Parcellations/` | 14 files | `sc_IPL.{L,R}.{k}.32k.func.gii`, `k = 2–8`: structural connectivity based parcellations |
| `Atlas/Multimodal_Parcellations/` | 14 files | `Group_Fused_NC.{L,R}.{k}.32k.func.gii`, `k = 2–8`: multimodal fused parcellations (consensus-first + neighborhood voting) |

## Scripts

> All scripts contain hard-coded server paths (e.g. `/dat05/users/zhanghuihua/...`) and environment-specific subject lists. Update the path variables at the top of each file before running it. Steps prefixed with **F**, **S**, **L**, **M** belong to the functional, structural, lateralization and neonate-to-adult branches respectively.

### 1. Parcellation (`Scripts/1_Parcellation`)

Functional connectivity branch:

- **`F1_volume_to_surface.sh`** — Projects dHCP resting-state fMRI volumes onto each subject's midthickness surface and masks the medial wall.
- **`F1_zscore_surface.sh`** — Z-scores the projected surface BOLD time series for each subject and hemisphere.
- **`F2_roi_parcellation_group_fz.m`** — Fisher-Z functional connectivity ROI parcellation of the group data for `k = 2–10`.
- **`F2_roi_parcellation_indiv_fz.m`** — Same ROI parcellation performed at the single-subject level.
- **`F3_fuse_roi_to_whole_brain.m`** — Fuses individual IPL subregion labels into the whole brain and extracts whole-brain FC maps for each subregion (C1–C4).
- **`F4_fuse_T_Maps_masked_fewp001.m`** — Vertex-wise one-sample t-tests on individual subregion FC maps (3 mm smoothing), producing T maps with FWE-corrected masks.
- **`F5_fuse_fc_group_out2.m`** — Averages individual subregion FC maps across subjects to group-level mean maps (C1–C4, both hemispheres).
- **`F8_paired_t_fdrp_test_out3.py`** — Paired t-tests on smoothed (3 mm) individual FC maps with permutation-based FDR correction (`p_fdr < 0.01`).

Structural connectivity branch (tractography):

- **`S0_registration.sh`** — Registers each subject's T2w image to the week-40 neonatal template (BET + FNIRT) and produces forward/inverse transforms.
- **`S1_probtrack_surftest_human.sh`** — Runs probabilistic tractography (FSL `probtrackx2`) from the IPL ROI and maps streamline counts onto the native surface via `surf2surf`.
- **`S2_parcella_FisherZ_indiv_human.m`** — Single-subject structural connectivity parcellation of the IPL ROI (streamline counts, Fisher-Z transformed).
- **`S2_parcella_FisherZ_group_human.m`** — Group-level structural connectivity parcellation of the IPL ROI.
- **`S3_fuse_probtrack_cluster4.sh`** — Seeds `probtrackx2` from each cluster (C1–C4) of the fused parcellation and projects the results to the native surface.
- **`S4_fuse_stand_fina.sh`** — Log-transforms (`log(x+1)`) and max-normalizes streamline counts per subject, then averages them across subjects to obtain standardized SC maps.
- **`S5_fuse_mpm.sh`** — Computes the Maximum Probability Map (MPM) and consensus boundaries from the C1–C4 structural projections.

Multimodal fusion and evaluation:

- **`fuse_group_neighborhood_consensus.py`** — Resolves conflicts between structural (T2w) and functional (fMRI) parcellations with a "consensus-first + neighborhood voting" algorithm, generating the fused group-level parcellation.
- **`calculate_dice_group.m`** — Computes group-level Dice coefficients between structural and functional parcellations, hemisphere symmetry indices and overall optimality scores across `k` to select the optimal partition scheme.

### 2. ICA and Network Definition (`Scripts/2_ICA_Network`)

- **`Step0_smooth_4mm.sh`** — Applies 4 mm FWHM Gaussian surface smoothing (`sigma = 1.6985`) to the projected surface BOLD data.
- **`Step1_ica_Separate_Files.m`** — Concatenates left and right hemisphere surfaces into 4D pseudo-NIfTI files per subject and writes the input file list for MELODIC.
- **`Step2_migp.sh`** — Runs FSL MELODIC group ICA (15 components) with MIGP dimensionality reduction and variance normalization.
- **`Step3_melodic_indiv.m`** — Splits `melodic_IC.nii.gz` into individual components and each component into left (32,492 vertices) / right hemisphere `.func.gii` files.
- **`Step5_winner_takes_all_11.m`** — Applies the "Winner-Takes-All" (WTA) algorithm to the 11 selected components (1, 6, 7, 8, 9, 11, 12, 14, 15, 16, 19) to remove spatial overlap and generate non-overlapping network maps.
- **`Step5_wta_mask.m`** — Converts the WTA network maps into binary masks.
- **`Step6_opt11_mask_FC_C1_C4_csv.m`** — Extracts the functional connectivity fingerprint (mean FC within each of the 11 network masks across the 4 subregions, L/R) and writes `OPT11_Functional_Fingerprint_C1-C4.csv`.
- **`Step6_opt11_mask_SC_C1_C4_csv.m`** — Extracts the structural connectivity fingerprint (mean SC within the 11 network masks across the 4 subregions, L/R) and writes `OPT11_Structure_Function_Fingerprint_C1-C4.csv`.
- **`Step7.py`** — Generates 2×4 radar charts comparing left and right hemisphere network functional fingerprints across the 4 subregions.

### 3. Fingerprints and Lateralization (`Scripts/3_Fingerprint_Lateralization`)

- **`L1_FC_11Net_csv_z.py`** — Computes mean z-scored FC within each of the 11 network masks for every subregion and hemisphere, and writes per-subregion fingerprint CSV files.
- **`L2_ttest_rel_z.py`** — Performs paired-sample t-tests between left and right hemisphere fingerprints, applies Benjamini-Hochberg (FDR) correction, and determines lateralization direction.
- **`L3_map_tstat_to_brain.py`** — Maps significant lateralization T-values back to the surface to generate bilateral lateralization T-maps for each subregion.
- **`Plot1_t_star_z.py`** — Generates subregion (C1–C4) × network lateralization heatmaps with overlaid significance asterisks.
- **`Plot2_1.py`** — Generates grouped bar charts of left/right lateralization difference values across networks for the 4 subregions, with error bars and significance markers.

### 4. Neonate-to-Adult Comparison (`Scripts/4_Adult_Comparison`)

- **`H0_volume_to_surface.sh`** — Projects adult HCP resting-state fMRI volumes onto the fs_LR 32k midthickness surface.
- **`H0_zscored_merged.sh`** — Z-scores and merges the LR and RL resting-state runs for each adult subject.
- **`M1_resample_adult_164k_32k.sh`** — Resamples the adult reference sulcal depth map (`refsulc`, 164k) to 32k fs_LR.
- **`M2_msm_newborn_adult.sh`** — Runs Multimodal Surface Matching (MSM) between neonatal (dhcpSym 32k) and adult (fs_LR 32k) spheres using sulcal depth, producing the neonate-to-adult registration spheres (`.reg.surf.gii`).
- **`M3_resample_ica_to_adult.sh`** — Uses the MSM registration spheres to resample the 11 neonatal network maps into adult space, rounds to integer labels and masks the medial wall.
- **`M3_ICA_mask.m`** — Generates binary masks of the adult-space ICA networks.
- **`M4_fuse_roi_to_whole_brain.m`** — Computes whole-brain FC maps of the 4 adult HCP IPL subregions.
- **`M5_fuse_fc_group.m`** — Averages the adult individual FC maps to group-level mean maps.
- **`M6_opt11_mask_FC_C1_C4_csv.m`** — Extracts the adult functional connectivity fingerprint CSV (11 networks × 4 subregions).
- **`M7_fn_Plot_fingerprints_opt11_indiv.py`** — Generates radar charts of the adult 11-network fingerprints across the 4 subregions.

## Prerequisites & Environment

- **Operating System**: Linux (recommended CentOS / Ubuntu, verified on server cluster environments)
- **Core Neuroimaging Tools**:
  - [Workbench (`wb_command`)](https://www.humanconnectome.org/software/connectome-workbench) (v1.4+)
  - [FSL](https://fsl.fmrib.ox.ac.uk/) — `melodic`, `bet`, `fnirt`, `probtrackx2`
  - [MSM (Multimodal Surface Matching)](https://github.com/ecr05/MSM_HOCR)
  - `surf2surf` (CIVET surface file converter, used in the tractography scripts)
- **Python Dependencies**:

```bash
pip install numpy pandas nibabel scipy statsmodels matplotlib seaborn
```

- **MATLAB Dependencies**:
  - MATLAB (R2018b or newer)
  - [GIFTI Toolbox for MATLAB](https://www.artefact.tk/software/matlab/gifti/)