## Goals:  
Make the configuration and running of MET Plus as seamless as possible for the end-user (less of an engineering focus, more of a scientist end-user).  Remove any redundancies, unnecessary dependencies, and provide a means for validation of output.

### Issues:
* In the series analysis script, the Min/Max logic exhibits inconsistent behavior (esp.at fhr=66, produces error message)

### constants_pdef.py organization  

   * VAR_LIST already defines the variables of interest, extract the variables from this source to subset the fields from the grib2 files in extract_tiles (currently, the user has to define this in the GRIB2_RECORDS, which is redundant)  


* Pass STAT_LIST and VAR_LIST to MET config files via environment variables (e.g. $NAME environment variable is used  by the MET config file SeriesAnalysisConfig. )  


### All modules:  

* Whenever filtering, create temporary files to be used for validating that the expected filtered files are actually  getting used by the next application- a useful way to validate that we are using the correct data and to troubleshoot when we observe unexpected plots. 
 
* Separate output into logical directories.  Currently, the extract tiles and series analysis output is saved in the  series_analysis directory. This is especially important now that there are multiple opportunities to filter data  prior to performing extract_tiles or series analysis.  


### TC_STAT   
* Provide support for computing the SLP difference between analysis and forecast tracks.  Example of how something like this via the command line:  

    _bin/tc_stat \  _

         _-lookin tutorial/out/tc_pairs/tc_pairs_sandy.tcst \  _

         _-job summary \  _

         _-column TK_ERR -column AMAX_WIND-BMAX_WIND_  
          
    _In this example, we summarize all of the track (TK_ERR) and intensity (AMAX_WIND-BMAX_WIND) error values_  


### Series Analysis  
* Support turning on/off the background map.  (Set this to a default value of False in constants_pdef.py and the   
  user can set this to True to print the background map).  This is how it is disabled from the command line:  
     _ plot_data_plane   _
             _wrfprs_ruc13_12.tm00_G212  _
             _test.ps  _
             _'name="TMP"; level="Z2";map_data={source=[];}'_

 
  
### Future
*  Support creation of simple plots (ie histograms) of things like track errors, etc.
