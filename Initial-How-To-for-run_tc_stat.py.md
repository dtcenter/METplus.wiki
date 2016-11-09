The latest code is set up on 'eyewall', in the /d1/SBU_util directory. 

IMPORTANT: Make sure your PYTHONPATH is set to /d1/SBU_util/parm:/d1/SBU_util/ush:<your location of libs/python/src/ConfigMaster>  
   

 
### Running run_tc_stat.py stand-alone:

1.  Update the constants_pdef.py file for the following: 
 
    EXTRACT_TILES_FILTER_OPTS="<fill in your args here>"
   
    **NOTE**:  _SERIES_ANALYSIS_FILTER_OPTS is not fully implemented, so you can currently only use   _
           _EXTRACT_TILES_FILTER_OPTS_   

2.  Indicate your initial times in the constants_pdef.py file to include the dates of the data of interest:  

    INIT_LIST = ["yyyymmdd_hh"]  

 
3.  If you wish to define a different output directory, then update the OUTPUT_BASE and OUT_DIR values.  

    By default, the OUTPUT_BASE is set to /d1/SBU_util/out and the OUT_DIR is set to $OUTPUT_BASE/series_analysis.
  
4.  The log file will be located at /d1/SBU_util/out/logs, and will be named master_met_plus.yyyymmdd.log    

5.  If you plan on running extract_tiles.py and don't want to run TC-STAT again, set the overwrite flag:  

    OVERWRITE_TRACK = False  

    but if you wish to run TC_STAT again, then set OVERWRITE_TRACK = True  

6.  Set FILTER_OUT_DIR = OUT_DIR if you want to save the filter files in the series_analysis output directory, 
 
    otherwise, indicate your preferred location.

7.  cd to /d1/SBU_util/ush  

    to run run_tc_stat.py:

    ./run_tc_stat.py

    This reads the init times in the INIT_LIST and the options above to determine how to create the  
    
    argument list to the MET tool TC-STAT.  






### Running run_tc_stat.py within extract_tiles.py:  

1.  If you wish to run extract_tiles with additional filter options, specify these  

    options in the constants_pdef.py file for EXTRACT_TILES_FILTER_OPTS  



2.  If you don't have any additional filtering, then set EXTRACT_TILES_FILTER_OPTS = "" (empty string, no space)  
  

3.  Set OVERWRITE_TRACK = False if you don't want to overwrite existing filter files, True otherwise.  

4.  Set the  FILTER_OUT_DIR = OUT_DIR  if you want to save the filter files in the series analysis output directory, 

    or wherever you wish to save them.



