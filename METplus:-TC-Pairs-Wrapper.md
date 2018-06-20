# Background:

## Original Implementation:
Provided a wrapper to MET tc_pairs for the SBU GFS extra tropical cyclone data, which is not in ATCF format.  The SBU data provided for development is organized into year-month sub-directories with the format YYYYMM. The corresponding A-deck and B-deck filenames are similar, thus facilitating the matching of A-deck and B-deck filename pairs when invoking MET tc-pairs: 

amlq2012093018.gfso.0001 

bmlq2012093018.gfso.0001

## Latest Implementation:
Changes were made based on the following agile stories:

Agile #46380, #47725

https://vlab.ncep.noaa.gov/redmine/issues/46380

Support remains for the SBU GFS data, but now ATCF formatted data is also supported.  ATCF vs non-ATCF formatted data is determined by the TRACK_TYPE value found in the [config] header in the use case configuration file (or the user's custom configuration file).  Set TRACK_TYPE to _extra_tropical_cyclone_ for the SBU data, and anything else for ATCF data.

In addition, users can have the MET tc-pairs tool invoked with upper-level directories, or by filtering via the wrapper, for init time, region/basin, and cyclone (pairing A-deck and B-deck files).  This is selected by setting the TOP_LEVEL_DIRS value to either _yes_ or _no_ (to be consistent with the config files for other use cases).  The default is set to _no_.  If the filtering is unsuccessful, then each A-deck file is paired with each B-deck file (essentially equivalent to invoking MET tc-pairs with top-level directories).  

Users can now configure the filtering parameters for MODEL, STORM_ID, BASIN, CYCLONE, STORM_NAME, and DLAND_FILE in the use case configuration file, rather than in the MET config file. 


# How to run:

Use case configuration files are located in METplus/parm/use_cases/track_and_intensity

### For the SBU GFS extra tropical cyclone data (non-ATCF):

    python master_metplus -c ../parm/use_cases/track_and_intensity/track_and_intensity.conf 

where you replace the /path/to with the appropriate location for

### in the directory section, with the header _[dir]_, set the following:

* PROJ_DIR  directory where you project will reside

* OUTPUT_BASE directory where you want your output files to be saved

* MET_INSTALL_DIR  directory where MET has been installed 

* METPLUS_BASE  base directory where MET+ source code is located

* ADECK_TRACK_DATA_DIR  - the directory where ADECK input data is located

* BDECK_TRACK_DATA_DIR  - verify that this is set to ADECK_TRACK_DATA_DIR since the SBU B-deck data is located in the same directory as the A-deck data.

### in the config section, with the header _[config]_, set the following:

* INIT_BEG    the initialization start time in YYYYMMDD format

* INIT_END    the initialization end time in YYYYMMDD format

* INIT_INCREMENT  the increment time in seconds (21600 is 6 hours)

* INIT_HOUR_END  the last hour you want to include in your time window

* INIT_INCLUDE   a list of times in YYYYMMDD format you want to explicitly include from your evaluation

* INIT_EXCLUDE   a list of times in YYYYMMDD format you want to explicitly exclude from your evaluation

* TRACK_TYPE     verify that this is set to 'extra_tropical_cyclone'

* ADECK_FILE_PREFIX  verify that this is set to 'amlq'

* BDECK_FILE_PREFIX   verify that this is set to 'bmlq'

* OVERWRITE_TRACK     set to 'yes' if you wish to have this overwritten upon subsequent runs, 'no' otherwise

* TRACK_DATA_MOD_FORCE_OVERWRITE  set to 'yes' if you wish to have this overwritten upon subsequent runs, 'no' otherwise

* TC_PAIRS_FORCE_OVERWRITE  set to 'yes' if you wish to have the output overwritten upon subsequent runs, 'no' otherwise

* MODEL  set to any models of interest

* STORM_ID  provide a list of storm ids of interest, separated by commas or whitespace

* BASIN     provide a list of basins (aka regions).  ATCF regions are two-letter designations: AL, WP, CP, EP, SH, IO, LS

* CYCLONE   provide a list of annual cyclone numbers (typically 01-99 but three-digit numbers are also observed)

* DLAND_FILE  provide the path to the dland file you wish to use, the default value is the default set in the MET config file


### For ATCF data:

    python master_metplus -c ../parm/use_cases/track_and_intensity/examples/track_and_intensity_ATCF.conf 



### in the config section, with the header _[config]_, set the following:

* INIT_BEG    the initialization start time in YYYYMMDD format

* INIT_END    the initialization end time in YYYYMMDD format

* INIT_INCREMENT  the increment time in seconds (21600 is 6 hours)

* INIT_HOUR_END  the last hour you want to include in your time window

* INIT_INCLUDE   a list of times in YYYYMMDD format you want to explicitly include from your evaluation

* INIT_EXCLUDE   a list of times in YYYYMMDD format you want to explicitly exclude from your evaluation

* TRACK_TYPE     verify that this is NOT set to 'extra_tropical_cyclone'

* OVERWRITE_TRACK     set to 'yes' if you wish to have this overwritten upon subsequent runs, 'no' otherwise

* TRACK_DATA_MOD_FORCE_OVERWRITE  set to 'yes' if you wish to have this overwritten upon subsequent runs, 'no' otherwise

* TC_PAIRS_FORCE_OVERWRITE  set to 'yes' if you wish to have the output overwritten upon subsequent runs, 'no' otherwise

* MODEL  set to any models of interest

* STORM_ID  provide a list of storm ids of interest, separated by commas or whitespace

* BASIN     provide a list of basins (aka regions).  ATCF regions are two-letter designations: AL, WP, CP, EP, SH, IO, LS

* CYCLONE   provide a list of annual cyclone numbers (typically 01-99 but three-digit numbers are also observed)

* DLAND_FILE  provide the path to the dland file you wish to use, the default value is the default set in the MET config file

### in the filename_templates section, with the header _[filename_templates]_, set the following:

FORECAST_TMPL  if applicable, indicate the filename (full filepath) format for the A-deck input files with one or more of the following encapsulated in the filename:  date, region, cyclone.  Leave this empty or omit if not applicable. 
Use '%s' to define the format for region and cyclone, and either '%Y', '%Y%m', '%y%m%d', or '%Y%m%d%h' for the date format:
/d1/METplus_TC/adeck/atcfunix.gfso.{date=%Y%m%d%h}.dat

REFERENCE_TMPL if applicable, indicate the filename (full filepath) format of the B-deck input files with one or more of the following encapsulated in the filename: date, region, cyclone.  Leave empty or omit if not applicable.  Use '%s' to define the format for region and cyclone, and either '%Y', '%Y%m', '%y%m%d', or '%Y%m%d%h' for the date format:
/d1/METplus_TC/bdeck/b{region?fmt=%s}{cyclone?fmt=%s}{date=%Y}.dat