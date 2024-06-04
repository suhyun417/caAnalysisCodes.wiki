modified 2024/06/04

***

Welcome to the caAnalysisCodes wiki!

* This is a general overview of the entire set of codes
* Scripts (usually for batch processing across sessions, runs) are named as "run*.m"
* Functions are named as "do*.m" "compute*.m"

# Preprocessing & Extract time series
* runInitPreproc_CNMFE.m
  * Initial preprocessing (spatial downsampling and motion correction) before cell segmentation using CNMF-e
  * doSpatialDS : spatial downsampling
  * doMotionCorrection
* runConcatAllRuns.m
  * Call "doConcatRuns.m" to concatenate all the preprocessed runs
* runSourceExtraction_CNMFE.m
  * Save ../_preproc/ConcatRuns_all_source_extraction/Sources2D_all*.mat
* runSaveSortedTimeSeries.m
  * Load RUNNAME_sDS_cat.mat
  * BPM_ts.mat, DFL_ts.mat, RS_ts.mat
* runAnalyzeML.m
  * Save timing information from corresponding .bhv file
  * Save the info to BPM_n_tML.mat (or DFL_n_tML.mat) for nth run
* runSaveCaTS_BPMsorted.m
  * Load BPM_ts.mat
  * Save sorted time series for each cell and condition to BPM_ts_tML.mat
* runSaveCaTS_DFLsorted.m
  * Save sorted time series for each cell and movie to DFL_ts_tML.mat

# Longitudinal registration, cell quality check
* doRegisterSession.m
  * Compute the translational (x and y) shifts in pixels between daily sessions and the reference session
  * Motion correction template of the first session will be used as the reference image
  * Motion correction template of the following sessions will be aligned to the reference image
  * Use rigid-body registration in NoRMCorre toolbox
  * Save the shifts for each FOV of each animal (e.g. Tabla_FOV1_shifts.mat)
* doAlignCellsAcrossSessions.m
  * Save the correspondence between cell IDs across daily sessions for a given FOV using the shifts saved in SUBJ_FOV#_shifts.mat
  * Load the spatial component (neuron.A) from each session, then apply spatial smoothing (medfilt2), apply threshold (0.2), apply shifts, then assign the cell ID to the selected (above threshold) indices of the image matrix. Save this cell ID spatial component matrix for each session (cellAcrossDay(iSession).stackCell).
  * Start from cell 1 of session 1, gather the cell ID from each session from the corresponding spatial location from the matrix saved above.  If there is at least one cell matched to the location of this particular cell, record the cell ID(s) in a separate matrix (cellIDAcrossDay).
  * During the process, criteria on the validity of cells (based on spatial cluster, fov outlier, SNR, invalid cell list that are saved in the struct "infoCells" in "Tabla_FOV1_cellQC.mat") are applied
  * Results are saved as SUBJ_FOV#_cellAcrossDay.mat (this final matrix already reflects the criteria from cell QC) 
* doAssembleCellCenterInfoAcrossSessions.m
  * Extract cells across daily sessions
  * Pool the center coordinates (position in the given FOV) in the pixel space, after applying shifts computed from doRegisterSession. 
  * Save the cell identities across sessions in FOV pixel space for a series of sessions collected from a given FOV: e.g. Tabla_FOV1_stackedCenter.mat
* getValidIndCell_Max.m
  * Excluding Max's cells where the FOV included inner cannula and edge of the lens, this script saves the indices of cells that are valid for each session
  * This is just one-time running script
  * validIndCells.mat is saved in each of the main procdata_session directory
* runSaveCellQC.m
  * Load each session and save the SNR, PNR, variance of noise (neuron.C_raw - neuron.C), and indices for valid cells based on spatial component criteria etc.
  * Two criteria on the spatial component
    1. localized enough (to get an output from neuron.get_contours) at the level of top 20% of the spatial component (neuron.A)
    2. near the edge of the FOV or the cannula (in case of Max: use the indices saved from "getValidIndCell_Max.m")

# Analyses of time series and eye signal
Mostly "analCa_*.m"

* analCa_pairwiseCorr.m
  * pairwiseCorr.mat
  * Figs_pairwiseCor_Tabla.pptx
* analCa_pairwiseCorr_summary.m
* analCa_pairwiseCorr_concatRuns.m
  * Compute the pairwise correlation of concatenated time series for each BPM and DFL conditions
  * Saved results as "pairwiseCorr_20sSM_concat.mat"
* analCa_covariation.m : seems to be obsolete (old version of analCa_pairwiseCorr.m)
* analCa_ttestBPM.m
* analCa_coherogram.m : unfinished
* analCa_pupilSignal.m
* analCa_acrossSessionCells_ResponseLevel_BPMDFLRS.m
  * For each neuron, compute the response level (mean response before normalization) and noise level for each condition
  * Use the cell registration matrix to perform the analysis on the entire population
  * Save the results as "SUBJ_FOV#_cellAcrossDay_responseLevel.mat" 	

# Plotting (and playing) of high-level results
Mostly "genFig*.m"

* genFig_cellTracesFromInscopix.m
* genFig_stimSortedTS_BPMDFL.m
  * genFig_stimSortedTS_BPM.m
  * genFig_stimSortedTS_DFL.m
* genFig_functionalMapFOV.m
* genFig_LNtalk.m
* genFig_dataMining_DFL.m
  * Digging DFL data to get something
* genFig_2022SFN.m
* genFig_responseConsistenty.m
  * To visualize the response consistency over trials or sessions
  * focus on finding the most effective way to show consistency of 
    * example neurons, populations
    * over different timescale
    * over different aspects, e.g. selectivity, fluctuations, etc.
* genFig_registerSessions_FOVs.m
  * plotting extracted sources from each day
  * plotting FOV with superimposed daily extracted sources 
  * entire population of cells 
* genFig_registerSessions_cellTrackingResults.m
  * plotting cell tracking results. histogram of tracked cells over time (sessions, days)
  * mapping the tracked duration over the FOV
* genFig_exampleFOV_TS.m
  * generated figure of example FOV and calcium traces
* genFig_fig2.m (now obsolete)
  * Visualization of the consistency across trials and sessions
* genFig_registerSessions.m (now obsolete)
  * Visualization of the registration across sessions (histogram of registered cells etc.)


# Doxycycline related
* readInfoSession_dox.m
* runInitPreproc_CNMFE_dox.m
* runConcatAllRuns_dox.m
* runSourceExtraction_CNMFE_dox.m
* runSaveAvg_dox.m
* analCa_Dox_ROI.m
* analCa_Dox_neuron.m
* genFig_Dox_resultsNeuron.m
* genFig_Dox_resultsFOV.m

