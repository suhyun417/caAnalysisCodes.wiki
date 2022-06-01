modified 6/1/22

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
* doAssembleCellCenterInfoAcrossSession.m
  * Extract cells across daily sessions by pooling the center coordinates (position in the given FOV) in the pixel space, after applying shifts computed from doRegisterSession. Spits out the cell identities across sessions in FOV pixel space for a series of sessions collected using a given FOV.
* Temp_registerSession.m (THIS HAS BEEN SPLIT INTO TWO FUNCTIONS ABOVE: BELOW EXPLANATION REQUIRES REVISION)
  * Longitudinal registration of sessions using NoRMCorre
  * Motion correction template of the first session will be used as the reference image
  * Motion correction template of the following sessions will be aligned to the reference image
  * normcorre.m will be used to perform alignment between two 2D images
  * NoRMCorre uses DFT upscaling methods so essentially the actual 2D alignment algorithm is DFT upscaling based on cross-correlation. So I could use the DFT package directly.
  * But, NoRMCorre package has some useful additional things such as patch-based (piecework) approach where they split the FOV into multiple patches (and further into sub-patches), so decided to use the NoRMCorre package
  * After the registration, instead of applying the shifts to the images/frames directly, the shifts will be saved in each preproc directory
  * Then the shifts can be applied to "neuron.A" after reshaping it into the same 2D size
  * In the end, what I need is:
    * Cell indices across days and the correspondence
    * Comparison of cell locations
      * Possibly relative to the reference image? Summation of all the images?
    * Eye-balling of 20191113/20191114/20191116 : some cells movie responses were similar across sessions, but some cells from seemingly same location did not show the same responses. Some functional measures need to be evaluated.


* getValidIndCell_Max.m
  * Excluding Max's cells where the FOV included inner cannula and edge of the lens, this script saves the indices of cells that are valid for each session
  * This is just one-time running script
  * validIndCells.mat is saved in each of the main procdata_session directory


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
	

# Plotting (and playing) of high-level results
Mostly "genFig*.m"

* genFig_cellTracesFromInscopix.m
* genFig_stimSortedTS_BPMDFL.m
  * genFig_stimSortedTS_BPM.m
  * genFig_stimSortedTS_DFL.m
* genFig_functionalMapFOV.m
* genFig_Lntalk.m
* genFig_dataMining_DFL.m
  * Digging DFL data to get something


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

