## Goals:  
Make the configuration and running of MET Plus as seamless as possible for the end-user (less of an engineering focus, more of a scientist end-user).  Remove any redundancies, unnecessary dependencies, provide validation of output.

### Issues:
* Min/Max logic displays inconsistent behavior (noticed at fhr=66, and produces error message)

### constants_pdef.py organization  

   * VAR_LIST already defines the variables of interest, extract the variables from this source to subset the fields  
 from  the grib2 files in extract_tiles (currently, the user has to define this in the GRIB2_RECORDS, which is  
 redundant)  


* Pass STAT_LIST and VAR_LIST to MET config files via environment variables (e.g. $NAME environment variable is used  

  by the MET config file SeriesAnalysisConfig. )  


### All modules:  

* Whenever filtering, create temporary files to be used for validating that the expected filtered files are actually getting used by the next application (validation).  

### TC_STAT   
* Provide support for computing the SLP difference between analysis and forecast tracks.  Command line is done this way:  

bin/tc_stat \  

-lookin tutorial/out/tc_pairs/tc_pairs_sandy.tcst \  

-job summary \  

-column TK_ERR -column AMAX_WIND-BMAX_WIND  
  
  

