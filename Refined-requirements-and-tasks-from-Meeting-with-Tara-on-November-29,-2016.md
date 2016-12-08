## Goals:  
Make the configuration and running of MET Plus as seamless as possible for the end-user (less of an engineering focus, more of a scientist end-user).  Remove any redundancies, unnecessary dependencies, and provide a means for validation of output.

### Issues:
* In the series analysis script, the Min/Max logic exhibits inconsistent behavior (esp.at fhr=66, produces error message)

### constants_pdef.py organization  

   * VAR_LIST already defines the variables of interest, extract the variables from this source to subset the fields from the grib2 files in extract_tiles (currently, the user has to define this in the GRIB2_RECORDS, which is redundant)  


* Pass STAT_LIST and VAR_LIST to MET config files via environment variables (e.g. $NAME environment variable is used  by the MET config file SeriesAnalysisConfig. ) 

* Do some "tidying" of the directory definitions (i.e. define the "base" directories early in the constants_pdef.py file and make use of os.path.join to create project and output directories).  Ideally, the user will only need to specify a few base directories at the top of the constants_pdef.py file.


### All modules:  

* Whenever filtering, create temporary files to be used for validating that the expected filtered files are actually  getting used by the next application- a useful way to validate that we are using the correct data and to troubleshoot when we observe unexpected plots. 
 
* Separate output into logical directories.  Currently, the extract tiles and series analysis output is saved in the  series_analysis directory. This is especially important now that there are opportunities to filter data  prior to performing extract_tiles or series analysis.  

* Because filtering could lead to empty directories and files, make sure to check for these and remove them to avoid any performance degradation and/or errors when performing subsequent tasks.  

### extract_tiles.py  
* Replace regridding of tiles via wgrib2 and egrep with regrid_plot_data  (_checked into repo by Minna_)  

### TC_STAT   
* Provide support for computing the SLP difference between analysis and forecast tracks.  Example of how something like this via the command line:  

    **bin/tc_stat \**  

         -lookin tutorial/out/tc_pairs/tc_pairs_sandy.tcst \  

         -job summary \  

         -column TK_ERR -column AMAX_WIND-BMAX_WIND  
          
    _In this example, we summarize all of the track (TK_ERR) and intensity (AMAX_WIND-BMAX_WIND) error values_  


### Series Analysis  
* Support turning on/off the background map.  (Set this to a default value of False in constants_pdef.py and the   
  user can set this to True to print the background map).  This is how it is disabled from the command line:  
      **plot_data_plane**  

             wrfprs_ruc13_12.tm00_G212  

             test.ps  

             'name="TMP"; level="Z2";map_data={source=[];}'

 
  (_done, needs to be checked in_)
### Future
*  Support creation of simple plots (ie histograms) of things like track errors, etc.
