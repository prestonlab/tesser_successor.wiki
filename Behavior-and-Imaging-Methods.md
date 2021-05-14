Methods and code for analyzing data from the Tesser fMRI study using Successor Representation modeling.

## Stimuli
The stimuli used in the experiment consisted of images of 21 novel, computer generated 3D objects (Schlichting et al., 2015, Hsu et al., 2014)

## Experiment
Experiment code, stimuli, and instructions are located in: `Dropbox/tesser_successor/TesserScan`

## Data
Behavioral data are located in: `Dropbox/tesser_successor/Data` and also `/corral-repl/utexas/prestonlab/tesser/behav`

37 total participants, and within each of their folders are the following .txt files with recorded behavior:
  * StructLearn_Part1_Run1, 2, 3, 4, 5
  * StructLearn_Part2_Run1, 2, 3, 4, 5, 6
  * InductGen
  * StructParse
  * FinalGraph

Neuroimaging data are located in: `/corral-repl/utexas/prestonlab/tesser`

## Image acquisition
Imaging data from the latter, scanned half of the temporal structure learning was collected with a 3T Siemens Skyra. There were a total of six functional scans acquired using a T2*-weighted multiband-accelerated EPI pulse sequence (TR: 2000ms, TE: 30ms, flip angle: 73°, FOV: 220mm, 75 slices, 1.7x1.7x1.7 mm voxels, multiband factor: 3, GRAPPA factor: 2, phase partial Fourier: 7/8). A field map (TR = 628ms, TE = 5ms/7.46ms, flip angle = 5°, 64 slices, 1.7×1.7×2mm voxels) was collected prior to the first and fourth functional scan to correct for distortions in the magnetic field. Two oblique coronal T2-weighted structural images were acquired perpendicular to the main axis of the hippocampus (TR: 13150ms, TE: 82 ms, flip angle: 150°, 60 slices, 0.4 x 0.4 mm in-plane resolution, 1.5 mm through-plane resolution). These images were co-registered and averaged to generate a mean coronal image for each participant. One T1-weighted 3D MPRAGE volumes was collected (TR: 1900ms, TE: 2.43ms, flip angle: 9°, FOV: 256 mm, 192 slices, 1x1x1mm voxels) to facilitate alignment and normalization of the functional data to the MNI-152 anatomical template (resampled to the resolution of the functional scans, 1.7mm isotropic voxels). 

## Analysis software
Functional and anatomical images were preprocessed using FMRIB Software Library version 5.0 (FSL: http://fsl.fmrib.ox.ac.uk/fsl/) and Advanced Normalization Tools (ANTS). 

## Image processing
The first field map was used to unwarp the first three runs’ scans; the second field map was used to unwarp remaining three runs’ scans. This was done to provide equally optimal unwarping for both scanned phases of the experiment, as any movements during the intervening break may have caused small changes in the magnetic field. Functional scans were motion corrected using MCFLIRT in FSL and then registered to the fourth functional run using affine transformations in ANTS. Non-brain structures were removed from the functional scans and MPRAGE using BET in FSL. Additional data processing was carried out using FEAT (FMRI Expert Analysis Tool) Version 6.00, part of FSL. The following pre-statistics processing was applied: field map-based EPI unwarping using FUGUE (Jenkinson, 2003); spatial smoothing using a Gaussian kernel of FWHM (full width at half maximum) 4.0mm; grand-mean intensity normalization of the entire 4D dataset by a single multiplicative factor; highpass temporal filtering. 

Each participant’s MPRAGE and mean coronal structural images were registered to their functional data and using affine transformations implemented in ANTS. Functional data was also aligned and normalized to the MNI-152 anatomical template. Transformations were computed for the MPRAGE and the mean coronal image to the MPRAGE. Appropriate transformations were concatenated and applied such that all structural images were moved to functional space and resampled to functional dimensions. For each registration to functional space (MPRAGE and mean coronal), resampling occurred only once. Brain extraction for the mean coronal image was performed using the brain mask from the MPRAGE. All analyses were carried out in the native functional space of each participant.

The preprocessing scripts used for the image processing steps detailed above can be found in `/corral-repl/utexas/prestonlab/tesser/batch/preprocessing`. They are comprised of the following bash files:
* run_setup_subject.sh
* run_cleanup_subject.sh
* run_freesurfer.sh
* run_bias_correction.sh
* run_register_bold.sh
* brain_extraction.sh
* run_mni_warp.sh
* run_unwarp_filter_smooth.sh
* run_register_anatomy.sh

## Anatomical template and ROIs
The scripts used for generating anatomical templates and ROIs can also be found in `/corral-repl/utexas/prestonlab/tesser/batch/preprocessing`. They are comprised of the following bash files: 
* rois_mni.sh
* rois_freesurfer.sh
* run_segmentation.sh
* run_ants_warp.sh
* rois_ants.sh

We generated left, right, and bilateral hippocampal ROIs, and their head, body, and tail. We also generated hippocampal subfield ROIs. The ROIs can be found in `/corral-repl/utexas/prestonlab/tesser/batch/rois`

## Unwarp filter smooth for Item-Level RSA and LS-Means Averaged RSA differed
* `unwarp_fiter_smooth_notemp_xxx.fsf` was used for item-level RSA and `unwarp_filter_smooth_xxx.fsf` was used for LS-means averaged RSA. You can find these .fsf files in `/corral-repl/utexas/prestonlab/tesser/batch/preprocessing/unwarp_filter_smooth`

# Item-Level activation representational similarity analysis (RSA)
* `export_onsets_rsa2_all_participants.m` creates 6 .txt files for each participant. Each of these text files contains six columns: ***1.*** trial number ***2.*** onset time (in seconds) ***3.*** TR number ***4.*** sequence type (0 = fixation, 1 = random walk, 2 = true-random) ***5.*** object number ***6.*** item duration (all set as 0 to model impulse function with spike instead of boxcar HRF). There are 151 rows in each of the .txt files, each of which corresponds to the the trials presented to the participants during the scan. These text files are located in: `/corral-repl/utexas/prestonlab/tesser/batch/analysis/rsa_beta/rsa_event_textfiles`
* `createbseries_rsa2_4mm_allevents.py` uses the function detailed in `create_beta_matrix.py` to create the beta series .nii.gz images for each trial for a given participant and run
* `merge_betas_rsa2_4mm_allevents.sh` and `run_mergebetas_allevents.sh` merge the beta series images. These can be found in `/corral-repl/utexas/prestonlab/tesser/tesser_xxx/model/rsa2_4mm_betaseries_allevents`
* `rsa2_4mm_allevents.py` and `run_rsa2_4mm_allevents.sh` run the RSA and saves .txt files by participant and ROI in `/corral-repl/utexas/prestonlab/tesser/resutlts/rsa2_4mm_smooth_allevents`
* These are saved on Dropbox in `tesser_successor/Data/item_betas`
* For a given .txt file within /item_betas, they are titled as [SubjNum]\_betas\_[ROI].txt. Each of these files contains a 906x906 array comparing each trial in the scanned portion of the experiment to another. There were 6 runs with 151 trials (or TRs) presented in each of the 6 runs (for a total of 906 trials). In a given run, the first 2 trials and the last 2 trials of a given run (4 total TRs) correspond to fixation crosses presented. The remaining 147 trials correspond to the objects presentations to participants. You can find the information corresponding for the trials for each of the runs in `Dropbox/tesser_successor/Data/tesserScan_[SubjNum]` within the scanned structure learning text files titled titled `tesserScan_[SubjNum]_StructLearn_Part2_Run_[RunNum].txt`

# LS-Means Averaged representational similarity analysis (RSA)
* `tesser_volinfo.m`
creates a .mat file that has ***four*** columns, which correspond to ***1.*** run, ***2.*** node/object (1-21), ***3.*** community member (1, 2, 3), ***4.*** community boundary (1) or non-boundary (0). This script generates the markers for each of the experimental trials for the analysis. There are 126 rows, each of which corresponds to the eventually averaged presentation of the two true-random trials of a run.
* `export_onsets_rsa2.m` 
creates 126 .txt files for each participant. Each of these files corresponds to one of the 6 runs, and one of the 21 objects presented during the true-random trials within that run. Each of these text files contain three columns: ***1.*** onset time (in seconds) ***2.*** item duration (set as 0 to model impulse function with spike instead of boxcar HRF) ***3.*** item weight (set as 1). There are two rows in each of the .txt files, each of which corresponds to the the two appearances of the object during the true-random trials. The two appearances of these objects are averaged for the RSA. These text files are located in: `/corral-repl/utexas/prestonlab/tesser/batch/analysis/rsa_beta/rsa2_textfiles`
* within `/corral-repl/utexas/prestonlab/tesser/batch/analysis/rsa_beta/` the `rsa2_template.fsf` is used as a template to create .fsf files using the onset files generated above. More specifically, the `modelmaker_rsa2.sh` script is used to create the .fsf betas file, which can be found in `/corral-repl/utexas/prestonlab/tesser/batch/analysis/rsa_beta/rsa2_designfsf` There are 228 .fsf files that are generated. 
* `matmaker_rsa2_all.m` creates the design matracies for the beta series. The output are 228 .mat files, one for each of the 6 runs of the subjects, and can be found in `/corral-repl/utexas/prestonlab/tesser/batch/analysis/rsa_beta/rsa2_designmat`
* `createbetaseries_rsa2_4mm.py` creates the beta series .nii.gz images for each individual subject. This results in 126 beta files, and these files are located in `/corral-repl/utexas/prestonlab/tesser/tesser_xxx/model/rsa2_4mm_betasall` 
* `merge_betas.sh` zips together all those 126 generated betas within `/corral-repl/utexas/prestonlab/tesser/tesser_xxx/model/rsa2_4mm_bertaseries`
* `rsa2_4mm.py` runs the RSA and saves out the results in `/corral-repl/utexas/prestonlab/tesser/resutlts/rsa2_4mm_smooth` This creates huge .txt files with a matrix saved out for each area of the brain that the RSA has been run on for a given subject.
* These are saved on Dropbox in `tesser_successor/Data/scrambled_betas`
* For a given .txt file within /scrambled_betas, they are titled as [SubjNum]\_betas\_[ROI].txt. Each of these files contains a 126*126 array comparing each trial from the scrambled walks in the scanned portion of the experiment to another. Within each of the 6 runs, there were 2 scrambled walks with 21 trials each which were averaged, and thus across all of the 6 runs there was a total of 126 trials (in order) from scrambled walks compared against one another. You can find the information corresponding for the trials for each of the runs in `/Users/athulapudhiyidath/Dropbox/Experiments/tesser_successor/TesserScan/rsa_scram_info` within the text file titled `tesser_scram_volinfo.txt`

# Generating community-level and object-level similarity from Item-Level RSA and LS-Means Averaged RSA 
## Item-Level RSA -- Scrambled Portions of Runs
* `RSA_allevents_scrambled.ipynb`

The above scripts generate a set of .csv files of averaged RSAs of the 21 objects (in a 21x21 similarity matrix) by ROI and subject, which can be found in:
`tesser_successor/Data/scrambled_betas/averaged/[ROI]/[SubjNum]_[ROI]_LSmeans_scrambled_ItemSim.csv`
and a matrix averaged across all subjects: `tesser_successor/Data/items_betas/averaged/[ROI]/overall_[ROI]_LSMeans_scrambled_ItemSim.csv`

The above scripts also generate a set of .csv files of averaged within- and across-community RSA similarity across subjects for each ROI, which can be found in `tesser_successor/Data/scrambled_betas/averaged` within: 
+ `LSMeans_scrambled_roi_WithinAcross_Subject.csv` 
This has overall within/across community similarity by subject and ROI. 
 
+ `LSMeans_scrambled_roi_WithinAcross_Overall.csv`
This has overall within/across community by ROI, i.e. averaged across all subjects. 


##  LS-Means Averaged RSA -- Scrambled Portions of Runs 
* `RSA_LSMeans_scrambled.ipynb`

The above script generate a set of .csv files of averaged RSAs of the 21 objects (in a 21x21 similarity matrix) by ROI and subject, which can be found in:
`tesser_successor/Data/items_betas/averaged/[ROI]/[SubjNum]_[ROI]_allevents_scrambled_ItemSim.csv`
and a matrix averaged across all subjects: `tesser_successor/Data/items_betas/averaged/[ROI]/overall_[ROI]_allevents_scrambled_ItemSim.csv`

The above scripts also generate a set of .csv files of averaged within- and across-community RSA similarity across subjects for each ROI, which can be found in `tesser_successor/Data/item_betas/averaged` within: 
+ `allevents_scrambled_roi_WithinAcross_Subject.csv` 
This has overall within/across community similarity by subject and ROI. 

+ `allevents_scrambled_roi_WithinAcross_Overall.csv`
This has overall within/across community by ROI, i.e. averaged across all subjects. 

# Comparing behavioral and neural response
