modified 12/14/21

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
* doRegisterSession.m
  * Compute the translational (x and y) shifts in pixels between daily sessions and the reference session
* doAssembleCellCenterInfoAcrossSession.m
  * Extract cells across daily sessions by pooling the center coordinates (position in the given FOV) in the pixel space, after applying shifts computed from doRegisterSession. Spits out the cell identities across sessions in FOV pixel space for a series of sessions collected using a given FOV.

# Analyses of time series and eye signal
Mostly "analCa_*.m"

	• analCa_pairwiseCorr.m
		○ pairwiseCorr.mat
		○ Figs_pairwiseCor_Tabla.pptx
	• analCa_pairwiseCorr_summary.m
	• analCa_pairwiseCorr_concatRuns.m
		○ Compute the pairwise correlation of concatenated time series for each BPM and DFL conditions
		○ Saved results as "pairwiseCorr_20sSM_concat.mat"
	• analCa_covariation.m : seems to be obsolete (old version of analCa_pairwiseCorr.m)
	• analCa_ttestBPM.m
	• analCa_coherogram.m : unfinished
	• analCa_pupilSignal.m
	

# Plotting (and playing) of high-level results
Mostly "genFig*.m"

	• genFig_cellTracesFromInscopix.m
	• genFig_stimSortedTS_BPMDFL.m
		○ genFig_stimSortedTS_BPM.m
		○ genFig_stimSortedTS_DFL.m
	• genFig_functionalMapFOV.m
	• genFig_Lntalk.m
	• genFig_dataMining_DFL.m
		○ Digging DFL data to get something


# Doxycycline related
	• readInfoSession_dox.m
	• runInitPreproc_CNMFE_dox.m
	• runConcatAllRuns_dox.m
	• runSourceExtraction_CNMFE_dox.m
	• runSaveAvg_dox.m
	• analCa_Dox_ROI.m
	• analCa_Dox_neuron.m
	• genFig_Dox_resultsNeuron.m
	• genFig_Dox_resultsFOV.m

