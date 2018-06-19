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

In addition, users can have the MET tc-pairs tool invoked with upper-level directories, or by filtering via the wrapper, for init time, region/basin, and cyclone (pairing A-deck and B-deck files).  This is selected by setting the TOP_LEVEL_DIRS value to either _yes_ or _no_ (to be consistent with the config files for other use cases.  The default is set to _no_.  If the filtering is unsuccessful, then each A-deck file is paired with each B-deck file (essentially equivalent to invoking MET tc-pairs with top-level directories).  

Users can now configure the filtering parameters for MODEL, STORM_ID, BASIN, CYCLONE, STORM_NAME, and DLAND_FILE in the use case configuration file, rather than in the MET config file. 


# How to run:

Use case configuration files are located in METplus/parm/use_cases/track_and_intensity

For the SBU GFS extra tropical cyclone data (non-ATCF):

python master_metplus -c ../parm/use_cases/track_and_intensity/track_and_intensity.conf 

where you replace the /path/to with the appropriate location for

in the directory section, with the header _[dir]_

PROJ_DIR  directory where you project will reside

OUTPUT_BASE directory where you want your output files to be saved

TRACK_DATA_DIR   directory where the input track data resides

MET_INSTALL_DIR  directory where MET has been installed 

METPLUS_BASE  base directory where MET+ source code is located

in the config section, with the header _[config]_:

INIT_BEG    the initialization start time in YYYYMMDD format

INIT_END    the initialization end time in YYYYMMDD format

INIT_INCREMENT  the increment 



