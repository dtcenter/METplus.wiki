### Explanation of some keys used in the constants_pdef.py file:  
**STAT_LIST**  
A list of statistics to be computed

**VAR_LIST**  
A list of variables of interest with their levels 

**Nx, Ny**  
Dimensions of the tile


**Dx, Dy**  
Resolution of data in degrees


### Issues ###  
We need to indicate that TOTAL must be in the VAR_LIST 

### Summary of modules:  
**run_tc_pairs.py:**  
   * Wrapper for tc_pairs, which is used "to match a tropical cyclone model forecast to a  
     corresponding reference dataset" [MET User Reference]  
   * Rewrites existing files if run with TRACK_DATA_MOD_FORCE_OVERWRITE and TC_PAIRS_FORCE_OVERWRITE flags set to False in constants_pdef.py  



**run_tc_stat.py:**
   * A very simple wrapper for MET Tool tc_stat, which provides summary statistics and filtering jobs on TCST output 
    files.  
   * Pass in the reference to constants_pdef, logger, the argument string consisting of the options and values, and 
     output directory.  Currently the reference to constants_pdef isn't being used any longer, but is left in for 
     possible future needs.   
   * This is invoked by extract_tiles, series_by_init and series_by_lead  



**extract_tiles.py:**
   * Uses data from run_tc_pairs.py as input
   * Takes tc_pairs output and regrid the a-track and b-track cyclone to a 30 deg x 30 deg grid 
   * Performs filtering as requested in constants_pdef.py  
   * Invokes regrid_data_plane to perform any regridding
   * Output is stored in EXTRACT_OUT_DIR dir defined in constants_pdef.py  
 
 
**series_by_init.py:** 
   * Performs a series analysis on the specified data based on init times using the series_analysis MET tool, the   SeriesAnalysisConfig_by_init config file, and the STAT_LIST environment variable.
   * Initial input is the data created by extract_tiles.py  
   * Performs any filtering as requested in constants_pdef.py
   * If filtering is requested, results are stored in the SERIES_INIT_FILTERED_OUT_DIR defined in the constants_pdef.py file.  The data in this directory will be used as input to the series_analysis MET tool.  Two additional files are created: tmp_fcst_regridded.txt and tmp_anly_regridded.txt, which contain a list of the fcst and anly files that met the filter criteria.  These files are to be used or any troubleshooting.  
   * If no results, or no additional filtering was requested, then the analysis proceeds by using all the available  data in the EXTRACT_OUT_DIR file and no SERIES_INIT_FILTERED_OUT_DIR will be created.  
   * Final series analysis files are stored in the SERIES_INIT_OUT_DIR defined in constants_pdef.py  
     The data is arranged by subdirs based on init time, and further subdirs based on the storm id:  
     e.g. YYYYMMDD_hh/ML1232014  
   * The subdirectories for each storm contains the Postcript, PNG and the netCDF file (from which  
     which these are derived via _convert_).  The netCDF file was created by series_analysis and the  
     .ps and .png files correspond to each variable and statistic requested in constants_pdef.py
  


**series_by_lead.py:** 
   * Performs a series analysis on the specified init times based on lead time (forecast hr), using the 
     series_analysis MET tool and the SeriesAnalysisConfig_by_lead config file and the STAT_LIST environment   variable.  
   * Initial input is the data created by extract_tiles.py
   * If filtering is requested, results are stored in the SERIES_LEAD_FILTERED_OUT_DIR defined in the   constants_pdef.py file.  The data in this directory will be used as input for the series_analysis MET tool.  
     Two additional files are created: tmp_fcst_regridded.txt and tmp_anly_regridded.txt, which  
     contain a list of the fcst and anly files that met the filter criteria.  These files are to be used  
     for any troubleshooting.
   * If there were no results from filtering, or no additional filtering is requested, then the data in the 
     EXTRACT_OUT_DIR will be used to perform the series analysis and no SERIES_LEAD_FILTERED_OUT_DIR will be created.
   * Final series analysis by lead files are stored in the SERIES_LEAD_OUT_DIR in directories named series_analysis:  
     series_Fhhh where hhh is the lead time.  
   * The series_animate directory contains the animation files in .gif 
   * The series_Fhhh directories contain the PostScript, PNG files corresponding to the requested variables and statistics defined in constants_pdef.py. The .ps and .png files are created using _convert_ on the netCDF 
     file created by series_analysis.
   


**met_util.py:**
   * A module consisting of functions that are used by other modules.